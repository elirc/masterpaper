# System Design From This Repo

**The prompt you'll practice:** *"Design a document management system: users upload scans and PDFs; the system extracts text, auto-organizes, and makes everything searchable. Multi-user, self-hosted or SaaS."* You have the unfair advantage of having read a production implementation. Walk the whiteboard in six steps; at each step: what paperless-ngx chose (with anchor), why, and a stronger/simpler alternative.

Practice protocol: 35 minutes aloud, drawing as you go. Do it twice in the two-week plan.

## Step 1 — Requirements (3 min)

Functional: upload (UI/API/watched folder/email), OCR + text extraction, metadata (correspondent/type/tags/custom fields), auto-classification, full-text search, permissions/sharing, retention (trash), automation hooks.
Non-functional: documents are irreplaceable (durability first!); OCR is minutes-slow (async mandatory); multi-user privacy; self-hosted constraint = modest ops budget, no managed cloud services.
Junior answer lists features. Mid distinguishes sync vs async paths. Senior leads with *"the invariant is: never lose a document; everything else is rebuildable"* — that one sentence organizes the whole design (and is literally visible in [consumer.py#L737-L743](../../../src/documents/consumer.py#L737-L743): originals deleted only after commit).

## Step 2 — API sketch (5 min)

- `POST /documents` (multipart) → **202-style: returns task id**, not document ([views.py#L3149-L3160](../../../src/documents/views.py#L3098-L3160))
- `GET /documents?filters…` paginated; `GET /documents/{id}`; sub-actions `/download`, `/thumb`, `/suggestions`
- `GET /tasks/{id}` for progress + WS push channel ([consumers.py](../../../src/paperless/consumers.py))
- CRUD for tags/correspondents/types; `POST /documents/bulk_edit`; `GET /search?query=`
- Anonymous `GET /share/{slug}` (capability URL — [views.py#L4408](../../../src/documents/views.py#L4408-L4470))

Alternative worth naming: presigned-URL direct-to-storage upload (S3 style) — better for SaaS scale, skipped here because self-hosted keeps bytes local and the web tier is not the bottleneck (workers are).

## Step 3 — Data model (7 min)

Draw: `documents` (checksum, content text, created/added, owner, soft-delete, fk correspondent/type/storage-path, self-fk for versions) + `tags` M2M + `custom_field_instances` (typed EAV) + `share_links` + `tasks` + `workflows`. Callouts that score points:

- Files on disk/object storage; DB stores *paths + checksums* ([models.py#L264-L292](../../../src/documents/models.py#L264-L292)). Never blob-in-DB for multi-MB scans.
- Soft delete via managers ([Pattern 5](../03-architecture-and-patterns/05-pattern-catalog.md)) and its uniqueness tax.
- Versioning as self-FK with conditional unique constraint ([models.py#L341-L350](../../../src/documents/models.py#L341-L350)).
- OCR text as a `TEXT` column feeding a separate index — the DB row remains the source of truth; the index is derived ([Flow 3](../01-codebase-cartography/05-key-flows.md)).

Alternative: store extracted text only in the search engine — simpler, but loses rebuildability and makes the engine load-bearing for durability. Argue against it with the invariant from step 1.

## Step 4 — The processing pipeline (8 min — spend time here, it's the heart)

Draw: web → scratch storage → queue (Redis) → worker pool → [preflight → dedupe → barcodes → workflow overrides → parse/OCR → classify → **atomic commit** → file placement → index update] → progress events → WS.

Anchored choices to narrate: plugin pipeline with ordered stages ([tasks.py#L140-L155](../../../src/documents/tasks.py#L140-L155)); dedupe by checksum incl. trash ([consumer.py#L979-L1030](../../../src/documents/consumer.py#L979-L1030)); parser plugins by MIME sniffing ([consumer.py#L427-L470](../../../src/documents/consumer.py#L425-L470)); transaction wraps DB+files with FileLock ([consumer.py#L586-L729](../../../src/documents/consumer.py#L586-L729)); originals deleted only post-success.

Junior: "a queue and a worker." Mid: stages, failure handling per stage, progress reporting, dedupe. Senior: idempotency analysis (why this task must NOT blanket-retry — source files are consumed), crash-window analysis (what state each failure point leaves), and the reconciler (sanity checker) closing the loop.

## Step 5 — Scale & reliability (7 min)

- Scale reads: the permission-filtered list is the hot query — show the prefetch strategy ([views.py#L1035-L1066](../../../src/documents/views.py#L1035-L1066)) and the index-friendly permission subquery ([permissions.py#L166-L204](../../../src/documents/permissions.py#L166-L204)).
- Scale processing: add workers; queue absorbs bursts (backpressure); OCR is CPU-bound → process parallelism.
- Search: single-writer index with batching ([_backend.py WriteBatch](../../../src/documents/search/_backend.py#L155)); at SaaS scale swap for a search service — the module boundary makes that a contained change (the repo already swapped engines once — say this).
- Reliability vocabulary with anchors: at-least-once webhooks with backoff ([webhooks.py#L71-L75](../../../src/documents/workflows/webhooks.py#L71-L76)), no-outbox gap and its fix ([03-.../04](../03-architecture-and-patterns/04-side-effects-async-and-reliability.md)), status-machine rows for user-visible failure ([tasks.py#L657-L745](../../../src/documents/tasks.py#L656-L745)).
- Security beat: SSRF-hardened user-configured webhooks ([Flow 6](../01-codebase-cartography/05-key-flows.md)) — drop this unprompted; it is rare and memorable.

## Step 6 — Tradeoffs recap (2 min)

Close with three honest tensions: (1) three stores (DB/files/index) = reconciler needed, chosen over blob-in-DB for cost and over index-as-truth for durability; (2) procedural dedupe vs constraint — UX-friendly, race-imperfect; (3) monolith + queue vs microservices — right for self-hosted ops budget. Ending with tradeoffs *you chose knowingly* is what "senior answer" means.

---

## Variation prompts (practice each as a 10-minute delta)

1. **"Now make it SaaS multi-tenant."** Add tenant column + scoping (coarser than object perms — Q7), per-tenant storage prefixes/encryption, tenant-fair queues (noisy neighbor with 10k-page OCRs), usage metering.
2. **"10× upload traffic."** Presigned direct uploads, worker autoscaling on queue depth, dedupe check moves earlier (client-computed checksums?), index write batching already in place — cite it.
3. **"Add real-time collaborative notes."** WS channel exists ([consumers.py](../../../src/paperless/consumers.py)) — extend with per-document rooms + permission checks per event; CRDT vs lock-based for concurrent edits; where notes fit the model ([models.py#L828](../../../src/documents/models.py#L828)).
4. **"Mobile app with offline access."** The API is already version-negotiated for exactly this reason ([versioning.py](../../../src/documents/versioning.py)); add sync deltas (modified-since cursors), thumbnail-first downloads, conflict policy for metadata edits.

Self-grade: Basic = all six steps covered. Solid = ≥5 anchored "this repo chose X because Y" moments. Strong = every choice paired with a named alternative and the reason it lost, plus at least one unprompted failure-mode analysis (crash windows, duplicate delivery, stale index).
