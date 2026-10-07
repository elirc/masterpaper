# Security Checklist

This is the attack surface of paperless-ngx: what's defended, what isn't, and what to verify before shipping new code.

---

## Trust Boundaries

The system has four trust boundaries:

1. **HTTP API:** Authenticated users. DRF handles authentication and session management.
2. **Consume folder:** Files dropped by the OS user running the Celery worker. No user authentication — the file system ACL is the only defense.
3. **Email fetch:** Messages from configured IMAP accounts. The email content is untrusted; the IMAP credentials are trusted. Note that `MailAccount.password` is a plain `models.TextField` (`src/paperless_mail/models.py`, ~line 45), so the credentials are stored **unencrypted** in the DB: anyone with a DB dump or DB read access has them.
4. **Redis/Celery queue:** Assumed to be an internal, trusted service. Messages in the queue are HMAC-signed, but Redis itself is not authenticated by default in many configurations.

---

## What's Defended

**IDOR (Insecure Direct Object Reference):**
Defended by `get_queryset()` permission filtering (Module 03). Every detail endpoint calls `self.get_object()`, which chains through the filtered queryset. A user with access to PK 42 cannot access PK 43 by changing the URL.

**Authentication:**
Django-allauth with optional MFA. Session tokens. DRF supports token authentication for the API.

**CSRF:**
Django's CSRF middleware is active for web requests. DRF exempts API endpoints authenticated via token (CSRF is a browser-only concern for session-authenticated requests, so DRF correctly requires CSRF for session auth and exempts it for token auth).

**File type spoofing:**
`python-magic` reads magic bytes, not file extension. A file named `exploit.pdf` that contains EXE bytes is detected as `application/x-executable` and rejected with `UNSUPPORTED_TYPE`.

**Pickle deserialization:**
Celery task payloads and the classifier model file are HMAC-signed with `settings.SECRET_KEY`. Tampered payloads are rejected before unpickling.

**SQL injection:**
The Django ORM parameterizes all queries. Direct SQL string interpolation is not used in the codebase (verified: no `cursor.execute(f"..." )` patterns with user-controlled data).

**Stored XSS:**
Document titles and content are not rendered as raw HTML in the Angular frontend. Template bindings use text interpolation (`{{ value }}`), which Angular escapes. The `bleach` library is in the dependencies for HTML sanitization; in this snapshot its only non-test use is the mail parser (`src/paperless/parsers/mail.py`).

---

## What's Not Defended or Only Partially Defended

**SSRF (Server-Side Request Forgery) in webhook actions:**

Workflow webhook actions send HTTP requests to user-configured URLs:

[src/documents/workflows/actions.py](../../src/documents/workflows/actions.py) — `execute_webhook_action` (~line 190) builds the payload and queues the `send_webhook` Celery task (`apply_async`); the HTTP POST itself happens in [src/documents/workflows/webhooks.py](../../src/documents/workflows/webhooks.py).

> **Status 2026-10-06 (corrected):** an earlier version of this page said there was "no URL allowlist, scheme restriction, or SSRF defense." That is wrong for this snapshot. The guard exists but is **opt-in**:
>
> - `send_webhook` calls `validate_outbound_http_url` (`src/paperless/network.py`) with `WEBHOOKS_ALLOWED_SCHEMES` (default `http`, `https`) and `WEBHOOKS_ALLOWED_PORTS` (default empty = any port).
> - `WebhookTransport` resolves the hostname once, rejects non-public IPs (`is_public_ip`: private, loopback, link-local, multicast, unspecified) **only when** `allow_internal` is false, then pins the request to the vetted IP while keeping `Host`/SNI. That closes the DNS-rebinding window between check and connect. `follow_redirects=False` closes the redirect bypass.
> - But `WEBHOOKS_ALLOW_INTERNAL_REQUESTS` comes from `PAPERLESS_WEBHOOKS_ALLOW_INTERNAL_REQUESTS` and **defaults to `"true"`** (`src/paperless/settings/__init__.py`, ~line 1158).
>
> So on a default install, a user who can create workflows can still point a webhook at `http://169.254.169.254/latest/meta-data/` (link-local) or `http://localhost:5432/`. The seam is now "secure mechanism, insecure default," which teaches better than "no defense."

Hardening: set `PAPERLESS_WEBHOOKS_ALLOW_INTERNAL_REQUESTS=false`, restrict `PAPERLESS_WEBHOOKS_ALLOWED_SCHEMES=https`, and set an explicit port list.

**Template injection in workflow title templates:**

[src/documents/templating/workflows.py](../../src/documents/templating/workflows.py) — `parse_w_workflow_placeholders` (imported by `workflows/mutations.py`) renders user-defined templates with document data. It uses Jinja2 through `_template_environment` from `src/documents/templating/environment.py`, a `SandboxedEnvironment` subclass that also refuses to call methods named `save`, `delete`, or `update`. `{{ 7*7 }}` *does* evaluate to `49`, because arithmetic is allowed in the sandbox. What the sandbox blocks is attribute walks like `__class__.__mro__`. Note `autoescape=False`: output is plain text, so it must never be rendered as HTML.

**Redis trust model:**

The signed-pickle pattern protects against tampered messages, but if an attacker has write access to Redis, they can delete all queued tasks, corrupt state, or exhaust memory. Redis should require a password (`requirepass`) and should be bound to localhost or a private network interface, not `0.0.0.0`.

**Consume folder trust:**

Files in the consume folder are processed by the Celery worker without user authentication. If an attacker can write to the consume folder (via a shared volume, misconfigured NFS, or compromised adjacent service), they can trigger document processing. MIME detection limits what parsers will handle the file, but processing still occurs.

**Email attachment content:**

The email consumer fetches and processes attachments from IMAP accounts. A malicious attachment designed to exploit a parser bug (in Tesseract, Ghostscript, or the PDF parser) would be processed. This is a content-processing attack, not a web attack. Defense: keep OCR and parsing libraries up to date; run parsers in a sandboxed environment.

---

## The `bleach` Library

`bleach` is in the dependencies. Search for its usage:

```bash
grep -r "bleach" src/
```

`bleach.clean(text, tags=[], strip=True)` strips all HTML tags. In this snapshot the grep finds exactly one non-test hit: `src/paperless/parsers/mail.py` imports `clean` and `linkify` to sanitize email HTML before it is rendered for archiving. It is **not** applied to document titles or content at storage time. Those rely on Angular's interpolation escaping.

---

## Permission Escalation Path

The multi-tenant model (Module 03) has one documented privilege escalation risk:

1. User A has `view_document` on document 42 but not `change_document`
2. User A calls `POST /api/documents/bulk_edit/` with `{"documents": [42], "method": "set_permissions", ...}`
3. The bulk edit endpoint must check whether the user has `change_document` on each document in the list

If the bulk edit endpoint checks permissions only for the operation (is the user allowed to bulk-edit?) but not for each document in the list (does the user have `change_document` on this specific document?), user A can escalate.

Verify: check `bulk_edit.py` and the `BulkEditView` for per-document permission checks on each document in the request.

---

## Secret Key Management

`settings.SECRET_KEY` is used for:
- HMAC signing of classifier pickle files
- HMAC signing of Celery task payloads
- Django session signing and CSRF tokens
- Django's internal cryptographic operations

If `SECRET_KEY` is exposed or rotated:
- All existing session tokens are invalidated
- All cached classifier files become invalid (HMAC mismatch → file deleted)
- All in-flight Celery tasks with old signatures are rejected

The key is typically set via environment variable `PAPERLESS_SECRET_KEY`. Never commit it to source control.

---

## Security Code Review Checklist

When reviewing new code, verify:

- [ ] No `Model.objects.get(pk=...)` in ViewSet methods — use `self.get_object()`
- [ ] No raw SQL with user-controlled parameters — use ORM parameterized queries
- [ ] No `pickle.loads(data)` without HMAC verification
- [ ] New webhook/HTTP-calling code validates destination URLs (scheme, IP allowlist)
- [ ] New file-processing code uses MIME detection, not extension
- [ ] New Celery tasks dispatched inside `transaction.atomic()` use `transaction.on_commit()`
- [ ] New permissions are checked at `get_queryset()` level, not in view methods
- [ ] New settings containing credentials use environment variables, not defaults in `settings.py`
- [ ] Template rendering with user-controlled content uses Django templates (auto-escaped), not raw string formatting or Jinja2 without the sandbox

---

## Pitfall Checklist

- **Trusting file extensions:** Never use `filename.endswith(".pdf")` to determine file type. `magic.from_file(path, mime=True)` is the correct check.
- **Logging sensitive data:** Avoid logging document content, user passwords, API keys, or IMAP credentials — even at DEBUG level. Log entries often end up in files or aggregation services with weaker access controls.
- **`DEBUG=True` in production:** Exposes full tracebacks (including local variables, which may contain secrets) in HTTP error responses. Always set `DEBUG=False` in production.
- **Storing absolute paths in the database:** The `filename` field stores paths relative to `ORIGINALS_DIR`. Storing absolute paths means documents break if the media directory moves. Also, absolute paths in DB queries can be used to probe the file system layout.
- **Unrestricted file type in consume folder:** If `PAPERLESS_CONSUMER_IGNORE_PATTERNS` is not set, any file type dropped in the consume folder will be attempted. MIME detection will reject unsupported types, but the file is still read and partially processed before rejection. For high-security environments, configure the ignore patterns explicitly.
- **`set_permissions_for_object` with `merge=False`:** The `merge=False` mode (default for bulk operations) replaces all existing permissions. Calling it without `merge=True` removes any permissions not in the new set — including ownership. Verify the merge mode is correct for each call site.

---

## Drills

1. Trace `execute_webhook_action` in [src/documents/workflows/actions.py](../../src/documents/workflows/actions.py) into `send_webhook` / `WebhookTransport` in `src/documents/workflows/webhooks.py`. Where is the URL scheme validated? Where are private IP ranges blocked, and under which setting? What is the full SSRF attack path on a *default* install, and which single env var closes it?

2. `parse_w_workflow_placeholders` (`src/documents/templating/workflows.py`) renders a template string through the sandboxed `JinjaEnvironment`. Confirm the sandbox class in `templating/environment.py`. What happens if a user sets a workflow title template to `{{ config.__class__.__mro__[-1].__subclasses__() }}`?

3. The consume folder is a trust boundary. If you deploy paperless-ngx on a shared server where another user can write to the consume folder, what attacks are possible? What mitigations would you apply?

4. Review `set_permissions_for_object` in [src/documents/permissions.py](../../src/documents/permissions.py). The `merge` parameter controls whether existing permissions are preserved. Find all call sites where `merge=False` is used. For each, verify whether the caller correctly handles the case where the document already has permissions that should be preserved.
