# Security Checklist

## Repo-Specific Risks

| Risk | Check | Anchors |
| --- | --- | --- |
| Authorization/IDOR | Every id is scoped by owner/grant/unowned rules. | [`permissions.py`](../../../src/documents/permissions.py#L28-L52), [`filters.py`](../../../src/documents/filters.py#L950-L961) |
| Search leakage | Index query includes permission filter. | [`_query.py`](../../../src/documents/search/_query.py#L416-L442) |
| Websocket leakage | Event includes permission data and consumer filters. | [`helpers.py`](../../../src/documents/plugins/helpers.py#L30-L45), [`consumers.py`](../../../src/paperless/consumers.py#L46-L62) |
| File uploads | MIME validated; paths sanitized; size/memory considered. | [`serialisers.py`](../../../src/documents/serialisers.py#L2160-L2178), [`views.py`](../../../src/documents/views.py#L3119-L3123) |
| Public links | Slug treated as bearer credential; expiration checked. | [`SharedLinkView`](../../../src/documents/views.py#L4410-L4465) |
| SSRF/webhooks | URL validator and allowed settings applied; new outbound calls reuse `validate_outbound_http_url`/`WebhookTransport` (DNS pinning, no redirects, timeout). Note internal targets are allowed by default (`WEBHOOKS_ALLOW_INTERNAL_REQUESTS=true`). | [`serialisers.py`](../../../src/documents/serialisers.py#L3028-L3030), [`webhooks.py`](../../../src/documents/workflows/webhooks.py#L15-L138), `src/paperless/settings/__init__.py:1148-1161` |
| CSRF/CORS | trusted origins and CORS configured deliberately. | `src/paperless/settings/__init__.py:413-430` |
| Secrets | mail passwords/tokens not logged. | [`MailAccount`](../../../src/paperless_mail/models.py#L43-L80) |
| Celery serialization | signed-pickle HMAC depends on secret key and broker isolation. | [`paperless/celery.py`](../../../src/paperless/celery.py#L13-L55) |
| Dependency risk | CI/dependabot/static analysis should be watched. | `.github/workflows/`, `.github/dependabot.yml` |
| Command/file injection | path and filename templates need validation. | [`StoragePath`](../../../src/documents/models.py#L147-L155) |
| Rate limiting | token throttle configured in tests/settings. | [`pyproject.toml`](../../../pyproject.toml#L320-L326) |

## Pre-Merge Security Checklist

- Did I add a new endpoint? Identify auth, object visibility, and tests.
- Did I accept a URL? Check SSRF policy, schemes, ports, internal host restrictions, and timeout.
- Did I accept a file? Check MIME, size, path sanitization, temp cleanup, and parser behavior.
- Did I add a websocket event? Include permission fields or prove it is global.
- Did I change search/index fields? Verify permission filters and reindex behavior.
- Did I expose public links? Treat URLs as credentials.
- Did I touch secrets? Ensure no logs, errors, or tests print them.

Strong review blocks correctness/security first, then maintainability.
