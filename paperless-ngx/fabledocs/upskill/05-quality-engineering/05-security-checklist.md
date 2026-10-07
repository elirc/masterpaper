# Security Checklist

Threat-by-threat map to real code, then the pre-merge checklist. This repo is unusually good security study material — it handles hostile *files*, hostile *URLs*, and anonymous *readers* simultaneously.

| Threat | Where handled | Notes |
| --- | --- | --- |
| **Authorization / IDOR** | [permissions.py](../../../src/documents/permissions.py); filter backends ([views.py#L956-L961](../../../src/documents/views.py#L956-L961)); bulk re-checks ([views.py#L2645-L2733](../../../src/documents/views.py#L2645-L2733)); count subqueries; search-query filter ([_query.py#L413-L456](../../../src/documents/search/_query.py#L413-L456)) | The leak channels beyond GET-by-id: lists, counts, search, suggestions, websocket frames ([consumers.py#L23-L34](../../../src/paperless/consumers.py#L23-L34)) |
| **Input validation (files)** | libmagic MIME sniffing, never extension ([consumer.py#L427](../../../src/documents/consumer.py#L425-L470)); filename sanitization `pathvalidate` ([views.py#L3119-L3121](../../../src/documents/views.py#L3117-L3123)); filename length fallback ([consumer.py#L672-L682](../../../src/documents/consumer.py#L670-L682)) | Path traversal via crafted filename is the classic upload bug — sanitize-then-join, as here |
| **SSRF** | [webhooks.py](../../../src/documents/workflows/webhooks.py) full treatment: scheme/port allowlist, private-IP block, DNS pinning, no redirects | The private-IP block only runs when `PAPERLESS_WEBHOOKS_ALLOW_INTERNAL_REQUESTS=false`; the default is `true` ([settings/__init__.py#L1158-L1161](../../../src/paperless/settings/__init__.py#L1158-L1161)) — a deployment-hardening item to raise with operators. See Flow 6; check any NEW outbound call against this bar (remote parser, mail preprocessors — *investigate*) |
| **XSS** | Angular auto-escapes interpolation; `bleach` dependency for HTML sanitization ([pyproject.toml#L19](../../../pyproject.toml#L19)) — used for email/HTML content (*investigate call sites*) | Danger zones: anywhere `innerHTML`/`bypassSecurityTrust` appears in src-ui (grep before merge); search-result **highlights** injected into templates ([serialisers.py#L1275](../../../src/documents/serialisers.py#L1275-L1316)) |
| **CSRF** | Django CSRF + `ensure_csrf_cookie` on index ([urls.py#L412-L416](../../../src/paperless/urls.py#L412-L416)); frontend [csrf.interceptor.ts](../../../src-ui/src/app/interceptors/csrf.interceptor.ts) | Token auth endpoints are exempt by nature; session-cookie routes are not |
| **Injection (SQL)** | ORM parameterization throughout | Watch raw-ish edges: search query strings go to Tantivy's parser, not SQL — DoS-y queries are the risk there, and ReDoS is handled for user regexes via `safe_regex_search` ([regex.py](../../../src/documents/regex.py), used at [matching.py#L224](../../../src/documents/matching.py#L223-L236)) |
| **Open redirect** | share-link failures redirect to fixed local paths ([views.py#L4419-L4428](../../../src/documents/views.py#L4413-L4431)) | Any redirect taking a `next=` style param needs allowlisting — check allauth config |
| **Secrets** | env-driven config; `SECRET_KEY` from env; test key clearly fake ([pyproject.toml#L321](../../../pyproject.toml#L320-L326)) | Mail account passwords / OAuth tokens stored in DB ([paperless_mail/models.py](../../../src/paperless_mail/models.py)) — *investigate* encryption-at-rest story before claiming either way |
| **Dependency risk** | lockfiles (uv.lock, pnpm-lock.yaml), pinned package manager, CodeQL + static-analysis workflows ([.github/workflows/](../../../.github/workflows)) | Renovate/dependabot cadence *investigate* |
| **Uploads (DoS)** | size limits *investigate* (check `DATA_UPLOAD_MAX_MEMORY_SIZE` in [settings](../../../src/paperless/settings/__init__.py)); scratch-dir usage bounded by temp dirs per task | OCR itself is the amplification vector — a 10k-page PDF costs minutes of worker CPU; queue isolation is the mitigation |
| **Webhooks (as receiver)** | n/a — paperless only *sends* webhooks | — |
| **Cookies/session** | Django session settings; MFA via allauth ([urls.py#L403-L407](../../../src/paperless/urls.py#L402-L410)); token throttle rate exists (`PAPERLESS_TOKEN_THROTTLE_RATE`, [pyproject.toml#L326](../../../pyproject.toml#L320-L326)) | Rate limiting beyond token endpoint: *investigate* (share-link lookups notably) |
| **Anonymous access** | share links: capability slugs + expiry ([views.py#L4408-L4470](../../../src/documents/views.py#L4408-L4470)) | Creation gated by document perms; consumption ungated by design |

## Pre-merge security checklist (use on every PR you write here)

- [ ] Every new read path (endpoint, aggregate, export, socket event) applies owner/object-perm filtering — cite the line in the PR description.
- [ ] Every new write path validates in a serializer AND enforces race-sensitive invariants at the DB.
- [ ] File/user input crosses a sanitizer before touching paths, HTML, or subprocess args.
- [ ] Any new outbound HTTP goes through validated egress (compare to webhooks.py) with a timeout.
- [ ] No new `bypassSecurityTrust*`/`innerHTML` in src-ui without a sanitization argument in the PR.
- [ ] Redirects only to fixed or allowlisted targets.
- [ ] Nothing secret in code, fixtures, or test env; new config is env-driven.
- [ ] Deny-path tests exist (403/404/absence), not just allow-path.

Drill: run the checklist against review katas 4, 7, and 9 — each violates a different line. Interview angle: this table is your answer bank for "what do you look for in a security review?"; the SSRF story is your differentiator. See also [09-reference/risk-register.md](../09-reference/risk-register.md).
