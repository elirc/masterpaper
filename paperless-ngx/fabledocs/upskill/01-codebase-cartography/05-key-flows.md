# Key Flows

Seven end-to-end traces. Later modules rotate across these — none of them reuses one favorite flow. Anchors verified 2026-07-11 against v2.20.15.

---

## Flow 1: Upload a document → searchable record (UI → API → worker)

Why this flow matters: it is the product. It also demonstrates the single most transferable backend pattern here — *accept fast, process async, report progress out-of-band*.

Open these files first:
- [upload-documents.service.ts#L19-L61](../../../src-ui/src/app/services/upload-documents.service.ts#L19-L61) — FormData + progress events
- [views.py#L3093-L3160](../../../src/documents/views.py#L3093-L3160) — `PostDocumentView`
- [tasks.py#L124-L220](../../../src/documents/tasks.py#L124-L220) — the plugin pipeline
- [consumer.py#L408-L784](../../../src/documents/consumer.py#L408-L784) — `ConsumerPlugin.run`

Trace:

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | Angular | upload-documents.service.ts#L20-L23 | FormData `document` + `from_webui`; WS status entry created | `File` | filename collisions keyed per-name in `uploadSubscriptions` map |
| 2 | DRF | views.py#L3098-L3102 | `add_document` model perm check, then `PostDocumentSerializer` validation | multipart → `(name, bytes)` | perm check is *global*, not object-level — correct for create |
| 3 | DRF | views.py#L3117-L3125 | Sanitized filename written to scratch dir | temp path | disk pressure; scratch must be same host as worker? No — shared volume in Docker |
| 4 | DRF | views.py#L3149-L3160 | `consume_file.apply_async(...)`; **returns Celery task id** | `ConsumableDocument` + `DocumentMetadataOverrides` dataclasses | contract: client gets task id, not document id |
| 5 | Celery | tasks.py#L140-L155 | Plugin order: Preflight → AsnCheck → Collate → Barcode → AsnCheck (again!) → WorkflowTrigger → Consumer | plugin chain | order is load-bearing; barcodes can *change* the ASN, hence the re-check |
| 6 | Worker | consumer.py#L979-L1030 | Duplicate check by SHA256 of original **and** archive checksums, trash-aware | queryset | TOCTOU: two concurrent identical uploads can both pass (checksum not unique in DB, models.py#L216-L221) |
| 7 | Worker | consumer.py#L427-L470 | MIME sniff via libmagic (not file extension!), qpdf recovery, parser registry lookup | mime string | unsupported type → fail with status message |
| 8 | Worker | consumer.py#L505-L553 | Parse (OCR), thumbnail, date extraction, page count | text/date/paths | slowest step; progress 20→90% |
| 9 | Worker | consumer.py#L587-L729 | `transaction.atomic()`: DB row, `document_consumption_finished` signal (matching runs here), then **file copy under FileLock**, then save | Document row + files | files copied *inside* the transaction so failure rolls DB back; DB and disk can still drift if the process dies between write and commit |
| 10 | Worker | consumer.py#L737-L743 | Only on success: delete original + working copy | — | crash-safe: originals survive failures |
| 11 | Channels | consumers.py#L46-L50 | Progress events pushed to `status_updates` group, permission-filtered per subscriber | JSON frames | WS auth checked on connect *and* per message |

Validation and authorization: perm check at [views.py#L3099](../../../src/documents/views.py#L3098-L3100); serializer validation L3101-L3102; ASN range/uniqueness at [consumer.py#L1067-L1101](../../../src/documents/consumer.py#L1067-L1101); WS visibility at [consumers.py#L23-L34](../../../src/paperless/consumers.py#L23-L34).

Persistence and side effects: DB write + 2–3 file writes + search index update (via `document_consumption_finished` receivers, [handlers.py#L794-L800](../../../src/documents/signals/handlers.py#L794-L800)) + optional post-consume script subprocess ([consumer.py#L339-L406](../../../src/documents/consumer.py#L339-L406)).

Tests that cover it: [test_consumer.py](../../../src/documents/tests/test_consumer.py), [test_api_documents.py](../../../src/documents/tests/test_api_documents.py), [test_tasks.py](../../../src/documents/tests/test_tasks.py).

What juniors usually miss: the response is a **task id**; the document doesn't exist yet. Any client that immediately GETs a document will race the worker.

What seniors notice: the transaction wraps the file copy (rollback story), the deliberate double ASN check, and that `pre_check_duplicate` is advisory rather than a DB constraint — they'd ask "what enforces this under concurrency?"

Interview angle: "Design a file-upload pipeline" — this flow *is* the answer: sync validation, async processing, progress channel, idempotence-ish dedupe, crash-safety of originals.

Drill: kill the worker (conceptually) at step 8 and at step 9 pre-commit. Write down system state for each: DB? disk? original file? Self-grade — Basic: originals survive. Solid: temp cleanup via context managers. Strong: you identify the narrow window where archive/thumbnail files exist on disk but the transaction rolls back, and name the janitor ([sanity_checker.py](../../../src/documents/sanity_checker.py)).

---

## Flow 2: Document list with filters (UI state → queryset)

Why this flow matters: the most-used screen; and it shows how a rich filter UI becomes SQL without N+1s.

Open these files first:
- [document-list-view.service.ts](../../../src-ui/src/app/services/document-list-view.service.ts) — filter rules, sort, selection state
- [document.service.ts#L80-L160](../../../src-ui/src/app/services/rest/document.service.ts#L80-L160) — permission-aware sort fields
- [views.py#L943-L1066](../../../src/documents/views.py#L943-L1066) — `DocumentViewSet`
- [filters.py](../../../src/documents/filters.py) — `DocumentFilterSet`

Trace:

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | Angular | document-list-view.service.ts | `FilterRule[]` (typed rule ids) held in a service, survives navigation | `{rule_type, value}[]` | service is a singleton — stale state across views is a real bug class |
| 2 | Angular | utils/query-params.ts | rules → query params | `?tags__id__all=1,2&…` | param names are a public contract with the backend FilterSet |
| 3 | DRF | views.py#L956-L962 | Filter backends chain: DjangoFilter → Search → Ordering → **ObjectOwnedOrGrantedPermissionsFilter** | queryset | authorization-as-filter: forgetting this backend = data leak |
| 4 | DRF | views.py#L1035-L1066 | Root docs only, `effective_content` annotation, `select_related` ×4, `prefetch_related` ×4 | annotated queryset | this block is the N+1 defense; any new serializer field must be fed here |
| 5 | DRF | serialisers.py#L989 | `DocumentSerializer` with dynamic `fields=` param | JSON page | `truncate_content` avoids shipping megabytes of OCR text |

Validation and authorization: permission filtering is *in the queryset* (a guardian-backed filter backend), plus object checks on detail routes ([permissions.py#L44-L51](../../../src/documents/permissions.py#L44-L51)).

Tests: [test_api_documents.py](../../../src/documents/tests/test_api_documents.py), [test_api_permissions.py](../../../src/documents/tests/test_api_permissions.py), [test_api_filter_by_custom_fields.py](../../../src/documents/tests/test_api_filter_by_custom_fields.py).

What juniors miss: `fields=id,title` and `truncate_content` — bandwidth shaping is part of the API contract, not an afterthought.

What seniors notice: list authorization done as a filter (scales, one code path) vs detail authorization done per-object; and that `custom_field_` ordering (views.py#L977) needs special SQL.

Interview angle: "How do you avoid N+1 queries?" Point at views.py#L1047-L1065 and explain what breaks (per-row queries for tags/custom fields) if a teammate adds a serializer field without touching `get_queryset`.

Drill: add a hypothetical `has_notes` boolean to the list response — write down (don't code) every place it touches: queryset annotation, serializer, TS `Document` interface, maybe a filter. Strong = you also mention the OpenAPI schema and API versioning.

---

## Flow 3: Full-text search (query language → Tantivy → permission-filtered results)

Why this flow matters: search is a *derived store* — the index is rebuildable state that must respect the same authorization as the DB.

Open these files first:
- [search/_query.py#L493-L560](../../../src/documents/search/_query.py#L493-L560) — user query parsing
- [search/_query.py#L413-L456](../../../src/documents/search/_query.py#L413-L456) — `build_permission_filter`
- [search/_backend.py#L238-L886](../../../src/documents/search/_backend.py#L238-L886) — `TantivyBackend`
- [views.py#L2233-L2455](../../../src/documents/views.py#L2233-L2455) — `UnifiedSearchViewSet`

Trace:

| Step | Owner | File | What happens | Risk |
| --- | --- | --- | --- | --- |
| 1 | Angular | document.service.ts (searchQuery param) | `?query=invoice created:[2024 to 2025]` | query syntax is user-facing contract |
| 2 | DRF | views.py#L2247-L2249 | `_is_search_request` branches list() between ORM path and index path | two code paths must stay behaviorally aligned (ordering, permissions, pagination) |
| 3 | Search | _query.py#L339-L410 | natural-date rewrites (`today`, 8-digit dates, legacy whoosh ranges) | i18n/timezone pitfalls |
| 4 | Search | _query.py#L413-L456 | permission filter ANDed into the Tantivy query | **authorization inside the index query** — if the index stored stale owners, this leaks |
| 5 | Search | _backend.py (WriteBatch, L155) | index updates batched; `SearchIndexLockError` on contention | writer lock = single-writer invariant |
| 6 | DRF | serialisers.py#L1275 | `SearchResultSerializer` adds highlights/score | — |

Persistence: index updated on save via signal ([handlers.py#L794-L800](../../../src/documents/signals/handlers.py#L794-L800)) and in batches from tasks ([tasks.py#L267-L269](../../../src/documents/tasks.py#L253-L275)); fully rebuildable by management command (`document_index` — [management/commands/](../../../src/documents/management/commands/)).

Tests: [tests/search/](../../../src/documents/tests/search/), marker `search` ([pyproject.toml#L316](../../../pyproject.toml#L308-L318)).

Juniors miss: search results and list results are *different serializers* on the same route.

Seniors notice: dual-path `list()` is a maintenance tax; permission data is denormalized into the index, so permission changes must reindex the document — trace who does that before trusting it (*investigate*: follow `bulk_update_documents` from [bulk_edit.py#L405-L432](../../../src/documents/bulk_edit.py#L405-L432)).

Interview angle: classic system design — "add full-text search to your app." Talk index-as-derived-store, rebuildability, write batching, and authorization pushed into the query.

Drill: write the narrowing steps you'd take if a user reports "I can see a doc in search that I can't open." Strong = stale index permissions vs serializer leak vs share-link confusion, with a probe for each.

---

## Flow 4: Mail ingestion (scheduled background flow)

Why this flow matters: a second ingestion entry that reuses the same consumption pipeline — a good test of whether the pipeline abstraction actually holds.

Open these files first:
- [paperless_mail/models.py](../../../src/paperless_mail/models.py) — `MailAccount`, `MailRule` (criteria + action + assignment)
- [paperless_mail/mail.py#L440+](../../../src/paperless_mail/mail.py#L440-L520) — `MailAccountHandler`
- [paperless_mail/mail.py#L79-L208](../../../src/paperless_mail/mail.py#L79-L208) — post-consume mail actions (delete/mark-read/move/flag/tag)
- [paperless_mail/tasks.py](../../../src/paperless_mail/tasks.py) — the periodic task

Trace (condensed): beat schedules mail check → handler logs into IMAP ([mail.py#L211-L239](../../../src/paperless_mail/mail.py#L211-L239), incl. OAuth token refresh via [oauth.py](../../../src/paperless_mail/oauth.py)) → rules turn into IMAP search criteria ([mail.py#L383-L412](../../../src/paperless_mail/mail.py#L383-L412)) → attachments/eml queued through `queue_consumption_tasks` ([mail.py#L334-L360](../../../src/paperless_mail/mail.py#L334-L360)) with `DocumentMetadataOverrides` → **same `consume_file` pipeline as Flow 1** → after success, the mail action mutates the mailbox (delete/move/flag) via `post_consume`.

Reliability notes: `ProcessedMail` records prevent re-ingesting the same message (dedupe by bookkeeping, not just checksum); mailbox mutation happens *after* queuing, so failure semantics are worth studying — if consumption later fails, the mail may already be marked processed (*investigate* the exact ordering in [mail.py#L241-L332](../../../src/paperless_mail/mail.py#L241-L332)).

Juniors miss: OAuth-refresh-in-a-worker (no user session to lean on).

Seniors notice: the **at-least-once vs at-most-once** choice — deleting mail only after successful queueing trades duplicate risk against loss risk. Be ready to argue which side this errs on.

Interview angle: "Design an email-attachment importer" — criteria matching, idempotency ledger (`ProcessedMail`), and post-success side effects on an external system you don't control.

Drill: list the three external systems this flow touches (IMAP server, filesystem, DB) and what happens if each fails at each step. Strong = you name the compensation gap (mailbox action can't be rolled back) and propose the outbox-style fix.

---

## Flow 5: Share link (anonymous access boundary)

Why this flow matters: the only *unauthenticated* read path to document bytes — every decision here is a security decision.

Open these files first:
- [views.py#L4408-L4470](../../../src/documents/views.py#L4408-L4470) — `SharedLinkView` (`authentication_classes = []`)
- [models.py#L868-L1034](../../../src/documents/models.py#L868-L1034) — `ShareLink`, `ShareLinkBundle` (slug, expiration, file_version)
- [tasks.py#L657-L745](../../../src/documents/tasks.py#L657-L745) — async zip bundle build
- [views.py#L4473-L4522](../../../src/documents/views.py#L4473-L4522) — `serve_file` + RFC 5987 filename handling

Trace:

| Step | File | What happens | Risk |
| --- | --- | --- | --- |
| 1 | urls.py#L292 | `share/<slug>` outside `/api/`, no auth | capability URL: slug **is** the credential — entropy/logging matter |
| 2 | views.py#L4413-L4419 | slug lookup, expiry check → redirect to login with a reason param | expired links leak *existence* via distinct redirect params (minor, deliberate UX tradeoff) |
| 3 | views.py#L4420-L4424 | serve original or archive per link's `file_version` | serves bytes directly through Django (no signed URL / CDN offload) |
| 4 | views.py#L4433-L4452 | bundles: 202 while building, 503 if failed | async build status surfaces as HTTP semantics — nice pattern |
| 5 | tasks.py#L686-L720 | zip built in scratch, `shutil.move` into place, status transitions PENDING→PROCESSING→READY/FAILED | state machine on a row; `last_error` JSON for debuggability |

Authorization: creating share links requires document permissions ([views.py#L4247-L4283](../../../src/documents/views.py#L4247-L4283) `ShareLinkViewSet` — *creation* is authorized; *consumption* is capability-based).

Juniors miss: `authentication_classes = []` is intentional, not a bug — but only because the slug is unguessable and expiring.

Seniors notice: no rate limiting visible on the share endpoint (*possible risk* — enumeration is impractical against a long random slug but worth confirming slug entropy at [models.py#L868-L927](../../../src/documents/models.py#L868-L927)); bytes streamed through the app server ties share traffic to web capacity.

Interview angle: "How would you implement 'share with a link'?" — capability URLs, expiry, revocation (delete the row), and why you *don't* put these behind normal auth.

Drill: threat-model this endpoint for 10 minutes: enumerate attacker goals (guess slug, replay expired, use bundle in FAILED state to probe). Strong = you check each against the code and cite the line that blocks it.

---

## Flow 6: Workflow → webhook action (automation side effect + SSRF defense)

Why this flow matters: user-configurable HTTP calls from your server = SSRF territory. This repo's defense is textbook and interview gold.

Open these files first:
- [handlers.py#L854-L973](../../../src/documents/signals/handlers.py#L854-L973) — `run_workflows` engine
- [workflows/actions.py#L190-L275](../../../src/documents/workflows/actions.py#L190-L275) — webhook action assembly
- [workflows/webhooks.py](../../../src/documents/workflows/webhooks.py) — **read all 138 lines**
- [paperless/network.py](../../../src/paperless/network.py) — `is_public_ip`, `resolve_hostname_ips`, `validate_outbound_http_url`

Trace: document event fires trigger → `run_workflows` matches document against trigger filters ([matching.py#L642](../../../src/documents/matching.py#L642-L709)) → actions run in explicit order (`order`, `pk` — [handlers.py#L918](../../../src/documents/signals/handlers.py#L916-L961)) → webhook action enqueues `send_webhook` Celery task → task validates scheme/port ([webhooks.py#L86-L92](../../../src/documents/workflows/webhooks.py#L86-L95)) → custom `WebhookTransport` resolves DNS **once**, rejects private IPs *when `allow_internal` is false* (L43-L48), then connects to the vetted IP while preserving Host header and SNI ([webhooks.py#L32-L68](../../../src/documents/workflows/webhooks.py#L32-L68)) → retries with backoff on HTTP status errors (L71-L75), `follow_redirects=False` (L124).

Why each piece exists: resolving then connecting-by-IP defeats **DNS rebinding** (attacker's DNS answers public IP for the check, private IP for the connect); no-redirects defeats redirect-based SSRF; Host/SNI preservation keeps TLS and virtual hosting working despite connecting by IP.

Caveat (verified 2026-10-06): the private-IP block is **opt-in**. `WEBHOOKS_ALLOW_INTERNAL_REQUESTS` defaults to `"true"` ([settings/__init__.py#L1158-L1161](../../../src/paperless/settings/__init__.py#L1158-L1161)), so a default install will POST to `localhost`, RFC1918 or cloud-metadata addresses. Scheme allowlist (default `http,https`), optional port allowlist, DNS pinning, no-redirects and the 5s timeout always apply. Anyone who can create a workflow can aim it inward unless the operator sets the env var to `false`.

Juniors miss: the vulnerability exists at all ("it's just an HTTP POST").

Seniors notice: `max_retries=3` with backoff but no idempotency key sent — receivers may see duplicates; and the 5s timeout bounds worker occupancy.

Interview angle: "A user can configure a webhook URL — what could go wrong?" Walk: SSRF → private-IP block → DNS rebinding → pinning → redirects → retries/duplicates. Few candidates get past step 2; this code takes you to step 6.

Drill: write the fake "naive" version (`httpx.post(url)`) and list every attack it allows that `WebhookTransport` blocks. Strong = you also explain the one it *doesn't* block (a fully public attacker-controlled server receiving your document payload — by design, that's the feature).

---

## Flow 7: Delete → trash → purge (soft-delete lifecycle)

Why this flow matters: deletion is where data-loss bugs live, and the soft-delete pattern changes *every* query in the app.

Open these files first:
- [models.py#L157](../../../src/documents/models.py#L157) — `Document(SoftDeleteModel, ...)`; note `objects` vs `global_objects` vs `deleted_objects` managers
- [views.py#L1204-L1220](../../../src/documents/views.py#L1204-L1220) — `destroy` on the viewset
- [views.py#L5083+](../../../src/documents/views.py#L5083-L5145) — `TrashView`
- [tasks.py#L399-L432](../../../src/documents/tasks.py#L399-L432) — `empty_trash`
- [handlers.py#L342-L403](../../../src/documents/signals/handlers.py#L342-L403) — `cleanup_document_deletion` (file removal)

Trace: DELETE → soft delete (row keeps files!) → trash lists `deleted_objects` → beat runs `empty_trash` after `EMPTY_TRASH_DELAY` days → hard delete with the file-cleanup signal handler **temporarily connected** ([tasks.py#L416-L432](../../../src/documents/tasks.py#L413-L432)) → files unlinked, empty dirs pruned, audit-log rows for gone documents purged.

The subtle bit: `cleanup_document_deletion` is *not* permanently connected to `post_delete` — it's attached only inside `empty_trash` (connect → delete → `finally` disconnect). That's the difference between "move to trash" (files stay) and "purge" (files go). A junior reading only the model would predict files vanish on first delete — they don't.

Also here: duplicate detection consults `global_objects` (includes trash — [consumer.py#L984](../../../src/documents/consumer.py#L983-L986)), which is why the UI can tell you "duplicate is in the trash."

Juniors miss: three managers with different visibility; using the wrong one is an entire bug class (e.g., ASN uniqueness must consider trashed docs — [consumer.py#L1087-L1096](../../../src/documents/consumer.py#L1087-L1101)).

Seniors notice: signal connect/disconnect in a `finally` is clever but global — concurrent code in the same process could hard-delete during that window and trigger cleanup unexpectedly (*investigate*: Celery prefork isolation makes this unlikely in practice; name the assumption).

Interview angle: "Implement undo for deletes" — soft delete, retention window, visibility rules per manager, and the two-phase file cleanup.

Drill: for each manager (`objects`, `global_objects`, `deleted_objects`) find one call site and justify the choice. Strong = you find a place where the choice is load-bearing for correctness, not just filtering (the ASN check qualifies).
