# Validation, Authentication, and Permissions

## The validation layers (map them, in order)

| Layer | Example | Catches |
| --- | --- | --- |
| Frontend forms/guards | dirty-check guards ([guards/](../../../src-ui/src/app/guards)); typed unions ([document.service.ts#L32-L40](../../../src-ui/src/app/services/rest/document.service.ts#L27-L47)) | honest mistakes; **UX only, zero security value** |
| DRF serializers | `PostDocumentSerializer` ([serialisers.py#L2088](../../../src/documents/serialisers.py#L2088-L2260)); `is_valid(raise_exception=True)` at [views.py#L3101-L3102](../../../src/documents/views.py#L3098-L3102) | shape, types, existence of referenced ids |
| Domain checks | ASN range/uniqueness ([consumer.py#L1067-L1101](../../../src/documents/consumer.py#L1067-L1101)); filename length fallback ([consumer.py#L672-L682](../../../src/documents/consumer.py#L670-L714)) | business invariants that need DB state |
| DB constraints | unique ASN, unique filenames, conditional version constraint ([models.py#L341-L350](../../../src/documents/models.py#L341-L350)) | races the upper layers can't see |
| Content sniffing | libmagic MIME detection ([consumer.py#L427](../../../src/documents/consumer.py#L425-L470)) — never trusts extension or client content-type | malicious/wrong uploads |
| Outbound validation | webhook URL scheme/port/IP checks ([webhooks.py#L86-L104](../../../src/documents/workflows/webhooks.py#L86-L104)) | SSRF — validating *your own* outbound traffic |

Senior point: layers 1–2 give good errors; layers 4+ give *guarantees*. If a rule matters under concurrency, it must exist at the DB layer — everything above is best-effort. Note the deliberate gap: checksum duplication is procedural only (see [02-data-model](02-data-model-and-persistence.md)).

## Authentication (who are you)

django-allauth handles login/signup/MFA/social ([urls.py#L330-L410](../../../src/paperless/urls.py#L330-L410)); DRF token auth for API clients (`/api/token/`, L218-L221); session auth for the SPA with CSRF (`ensure_csrf_cookie` on the index view, L412-L416, plus the frontend [csrf.interceptor.ts](../../../src-ui/src/app/interceptors/csrf.interceptor.ts)); WebSocket connections re-check `scope["user"]` on connect *and* every message ([consumers.py#L36-L50](../../../src/paperless/consumers.py#L36-L50)); share links are deliberately **unauthenticated capability URLs** ([views.py#L4408-L4410](../../../src/documents/views.py#L4408-L4424)).

## Authorization (what may you do) — the owner/object-perms model

The rule, encoded in `PaperlessObjectPermissions` ([permissions.py#L28-L51](../../../src/documents/permissions.py#L28-L51)): **owner → full access; no owner → everyone; otherwise → explicit django-guardian object permission required.** Grants are written by `set_permissions_for_object` ([permissions.py#L93-L163](../../../src/documents/permissions.py#L93-L163)) — note `change` implies `view` (L131-L137), a sensible dependency baked into the write path.

Three enforcement styles, each fitting its access pattern:

1. **Detail routes:** per-object check (`has_object_permission`, guardian lookup).
2. **List routes:** authorization *as queryset filtering* — `ObjectOwnedOrGrantedPermissionsFilter` in the filter backend chain ([views.py#L956-L961](../../../src/documents/views.py#L956-L961)). Nothing unauthorized is ever serialized.
3. **Aggregates:** counts filtered through `_permitted_document_ids` subquery ([permissions.py#L166-L255](../../../src/documents/permissions.py#L166-L255)) so a tag's `document_count` doesn't leak the existence of documents you can't see. **This is the detail juniors never check and seniors always do** — IDOR isn't only "can I fetch object 42," it's also "does any number/count/suggestion reveal object 42."
4. **Search:** permission filter compiled *into the Tantivy query* ([search/_query.py#L413-L456](../../../src/documents/search/_query.py#L413-L456)).
5. **Bulk ops:** explicit ownership/perm re-check over the whole id set before dispatch (`_has_document_permissions`, [views.py#L2658-L2732](../../../src/documents/views.py#L2645-L2733)).

**IDOR drill (multi-user isolation):** user B owns document 7; user A calls `PATCH /api/documents/7/`, `GET /api/documents/7/download/`, `POST /api/documents/bulk_edit/ {ids:[7]}`, and `GET /api/documents/?query=secret`. For each, find the exact line that stops A. Solid = four anchors. Strong = you also test the *count* channel (tag document_count) and the websocket channel ([consumers.py#L23-L34](../../../src/paperless/consumers.py#L23-L34)) — and note tests covering this live in [test_api_permissions.py](../../../src/documents/tests/test_api_permissions.py).

## What a junior misses vs what a senior checks

| Junior assumes | Senior verifies |
| --- | --- |
| "The UI hides the button, so it's protected" | server-side check on the *route*, not the button |
| "The list is filtered, so detail is too" | separate mechanisms — both must exist |
| "Validation in the serializer is enough" | race-condition rules need DB constraints |
| "Internal endpoints are safe" | outbound requests (webhooks) are attacker-influenced input too |
| "Superuser bypass is fine everywhere" | superuser paths skip filters ([permissions.py#L179-L180](../../../src/documents/permissions.py#L175-L204)) — audit-log implications |

Interview angle: this file is the source for "how do you prevent IDOR," "where should validation live," and "design multi-user permissions" — [08-.../03-api-and-data-modeling-questions.md](../08-interview-prep/03-api-and-data-modeling-questions.md) Q6–Q8 and the security round in [05-debugging-and-code-review-rounds.md](../08-interview-prep/05-debugging-and-code-review-rounds.md).
