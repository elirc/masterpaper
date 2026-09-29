# Security Checklist

This is the attack surface of paperless-ngx: what's defended, what isn't, and what to verify before shipping new code.

---

## Trust Boundaries

The system has four trust boundaries:

1. **HTTP API:** Authenticated users. DRF handles authentication and session management.
2. **Consume folder:** Files dropped by the OS user running the Celery worker. No user authentication — the file system ACL is the only defense.
3. **Email fetch:** Messages from configured IMAP accounts. The email content is untrusted; the IMAP credentials are trusted (stored in the DB, encrypted at rest via Django's `SECRET_KEY`).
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
Document titles and content are not rendered as raw HTML in the Angular frontend. Template bindings use text interpolation (`{{ value }}`), which Angular escapes. The `bleach` library is in the dependencies for HTML sanitization — check where it's used.

---

## What's Not Defended or Only Partially Defended

**SSRF (Server-Side Request Forgery) in webhook actions:**

Workflow webhook actions send HTTP requests to user-configured URLs:

[src/documents/workflows/actions.py](../src/documents/workflows/actions.py) — `execute_webhook_action` sends an HTTP POST to the workflow action's target URL.

A user can configure a webhook URL of `http://169.254.169.254/latest/meta-data/` (AWS metadata endpoint) or `http://localhost:5432/` (internal database). There is no URL allowlist, scheme restriction, or SSRF defense. This is a known risk in webhook-based systems.

Mitigation if you add this feature: validate the URL against an allowlist of schemes (`https` only) and optionally block private IP ranges.

**Template injection in workflow title templates:**

[src/documents/workflows/mutations.py](../src/documents/workflows/mutations.py) — `parse_w_workflow_placeholders` renders user-defined templates with document data. Verify whether this uses Jinja2 or Django's template engine and whether unsafe operations are available. If `{{ 7*7 }}` evaluates to `49` in a title template, Jinja2's default sandbox is not active.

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

`bleach.clean(text, tags=[], strip=True)` strips all HTML tags. It's likely used to sanitize document titles or content before storage, preventing HTML injection if document content is ever rendered in a context that interprets HTML.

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

1. Find `execute_webhook_action` in [src/documents/workflows/actions.py](../src/documents/workflows/actions.py). Does it validate the URL scheme? Does it block private IP ranges? What is the full SSRF attack path?

2. `parse_w_workflow_placeholders` renders a template string. Open its implementation and determine: is it using Jinja2 or Django templates? If Jinja2, is `jinja2.sandbox.SandboxedEnvironment` used? What happens if a user sets a workflow title template to `{{ config.__class__.__mro__[-1].__subclasses__() }}`?

3. The consume folder is a trust boundary. If you deploy paperless-ngx on a shared server where another user can write to the consume folder, what attacks are possible? What mitigations would you apply?

4. Review `set_permissions_for_object` in [src/documents/permissions.py](../src/documents/permissions.py). The `merge` parameter controls whether existing permissions are preserved. Find all call sites where `merge=False` is used. For each, verify whether the caller correctly handles the case where the document already has permissions that should be preserved.
