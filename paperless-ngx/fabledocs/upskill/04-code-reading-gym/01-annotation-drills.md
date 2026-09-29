# Annotation Drills

For each excerpt, produce six annotations: **Inputs** (incl. hidden ones: settings, globals, DB state), **Outputs** (incl. side effects), **Dependencies**, **Invariants** (what must hold before/after), **Side effects**, **Failure modes**. Then self-grade:

- **Basic:** inputs/outputs correct.
- **Solid:** + hidden inputs and side effects named.
- **Strong:** + a non-obvious invariant and a realistic 2am failure, with the line that causes it.

Time-box: 15 minutes each. Sample answers are given for #1 and #6 only — the point is the muscle, not the answer key.

---

### Drill 1 — `ConsumerPreflightPlugin.pre_check_duplicate` ([consumer.py#L979-L1030](../../../src/documents/consumer.py#L979-L1030))

Sample strong annotation: Inputs: original file path; hidden: `CONSUMER_DELETE_DUPLICATES` setting, entire Document table via `global_objects` (trash included). Outputs: none on pass; raises `ConsumeFileDuplicateError` (typed, carries duplicate id + in_trash) after progress send. Side effects: **deletes the input file** when configured (L1009) — a destructive act in a "check." Invariant assumed: checksum equality ⇒ semantic duplicate (both checksum columns checked, L985). Failure modes: TOCTOU between check and insert (no unique constraint); deleting the input on duplicate loses provenance if the "duplicate" was actually wanted as a *version*. Dependency note: `compute_checksum` re-reads the whole file — cost scales with file size.

### Drill 2 — `set_permissions_for_object` ([permissions.py#L93-L163](../../../src/documents/permissions.py#L93-L163))
Focus: what does `merge=False` remove, and why does `change` also grant `view` (L131-L137)? What happens with an id in the payload that doesn't exist? (Silently filtered by `.filter(id__in=...)` — is that validation's job or this function's?)

### Drill 3 — `listAll` / `getCached` ([abstract-paperless-service.ts#L79-L108](../../../src-ui/src/app/services/rest/abstract-paperless-service.ts#L79-L108))
Focus: what exactly is cached (an Observable, not data), when does it refetch, and what does `getCached(id)` return for an unknown id? (`undefined` inside an Observable — trace who handles that.)

### Drill 4 — `empty_trash` ([tasks.py#L399-L432](../../../src/documents/tasks.py#L399-L432))
Focus: the connect/`finally`-disconnect of `cleanup_document_deletion`; why capture `deleted_document_ids` *before* `.delete()`; what the audit-log purge does and why it must happen here and not in the signal.

### Drill 5 — `matches` ([matching.py#L169-L263](../../../src/documents/matching.py#L169-L263))
Focus: input normalization differences between MATCH_ALL/ANY (word boundaries via `_split_match`) and MATCH_FUZZY (punctuation stripped); what `safe_regex_search` (L224) protects against that plain `re.search` doesn't (ReDoS on user-supplied patterns — check [regex.py](../../../src/documents/regex.py)).

### Drill 6 — `send_webhook` ([webhooks.py#L71-L138](../../../src/documents/workflows/webhooks.py#L71-L138))

Sample strong annotation: Inputs: url/data/headers/files from the workflow action; hidden: `WEBHOOKS_ALLOWED_SCHEMES/PORTS`, `WEBHOOKS_ALLOW_INTERNAL_REQUESTS`, DNS answers (attacker-influenced!). Outputs: HTTP POST; raises to trigger Celery retry. Invariants: connection only ever made to an IP vetted *in the same resolution* (transport, L38-L57); Host header never attacker-set (stripped at L110). Side effects: external POST — at-least-once (retries), so receivers may see duplicates. Failure modes: `autoretry_for` covers only `HTTPStatusError` — connect errors (incl. SSRF blocks) don't auto-retry; 5s timeout may abort slow-but-legit receivers. 2am story: webhook "sometimes fires twice" → retry after a 500 whose side effect had already committed receiver-side.

### Drill 7 — `_create_version_from_root` ([consumer.py#L256-L295](../../../src/documents/consumer.py#L256-L295))
Focus: why `select_for_update` on the root; why `global_objects` for the max-index scan (trashed versions still hold indexes); which fields are inherited from root vs fresh.

### Drill 8 — `uploadFile` ([upload-documents.service.ts#L19-L61](../../../src-ui/src/app/services/upload-documents.service.ts#L19-L61))
Focus: `uploadSubscriptions` keyed by file *name* — what happens uploading two files with the same name concurrently? Error branch: which failures show `error.error.document` vs generic HTTP text, and why 400 is special (serializer validation errors).

### Drill 9 — `check_scheduled_workflows` custom-field branch ([tasks.py#L485-L524](../../../src/documents/tasks.py#L485-L524))
Focus: the 365-day scan cap (performance guard trading completeness for bounded work — an explicit, commented tradeoff); date vs datetime conversion with `timezone.make_aware`; why dedupe needs `WorkflowRun` (L536-L563).

### Drill 10 — `StatusConsumer` ([consumers.py#L18-L62](../../../src/paperless/consumers.py#L18-L62))
Focus: auth on connect AND per-message (sessions can die mid-connection); `_can_view` inputs come from the *event payload* — who wrote them and could they be stale? (`_send_progress` at [consumer.py#L213-L232](../../../src/documents/consumer.py#L213-L232) snapshots permissions at send time.)
