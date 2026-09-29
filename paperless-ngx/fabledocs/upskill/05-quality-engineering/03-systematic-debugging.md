# Systematic Debugging

The method: **reproduce → narrow (binary-search the pipeline) → hypothesize (one at a time) → test cheaply → fix the root cause → add regression coverage.** The discipline is refusing to skip steps — guessing feels faster and is slower. Tools in this repo: Django logs per subsystem (`paperless.consumer`, `paperless.tasks` loggers), the tasks UI (PaperlessTask rows with tracebacks), Celery worker logs with task-id correlation ([paperless/logging.py](../../../src/paperless/logging.py)), browser DevTools + the WS frames on `/ws/status/`, `manage.py shell` for ORM probes, and SQL logging via Django's `django.db.backends` logger.

Each scenario below: run the narrowing yourself before reading the likely causes. These are realistic, not confirmed bugs.

---

## Scenario 1: "My upload says success but the document never appears"

Reproduction: upload via UI; toast shows task queued; document list never updates.
First question: did consumption *fail* (task error) or *succeed invisibly* (permission/filter)?
Narrowing path: 1. Tasks view / `PaperlessTask` rows — failed? If yes → read traceback, done. 2. If succeeded: does the doc exist in admin (`/admin/`)? 3. If exists: is it filtered from *your* list — owner set? (`owner_id` in overrides comes from the uploader, [views.py#L3145](../../../src/documents/views.py#L3136-L3147)) — or is an inbox-tag filter active in the saved view? 4. If not in admin: duplicate rejection — check for `ConsumeFileDuplicateResult` in task result ([tasks.py#L198-L203](../../../src/documents/tasks.py#L198-L203)); the duplicate may be **in the trash** ([consumer.py#L995-L1030](../../../src/documents/consumer.py#L995-L1030)).
Useful probes: worker log grep by the 8-char task id prefix; `Document.global_objects.filter(checksum=...)` in shell.
Likely root causes: duplicate-in-trash (most common), saved-view filter, worker not running at all.
Regression test: consume same bytes twice → assert `ConsumeFileDuplicateResult` with `duplicate_in_trash=True` when trashed.
Senior lesson: "success" had three different meanings (HTTP 200, task success, visible-to-me); debugging is mostly disambiguating vocabulary.
Interview version: narrate the 200-vs-async distinction first — interviewers score the *ordering* of your checks.

## Scenario 2: "Search shows a document I deleted yesterday"

First question: which store is stale — DB (not deleted) or index (not updated)?
Narrowing: 1. Is it in trash (`deleted_objects`)? Soft-deleted docs should leave the index — find the code path that removes them on soft delete (*investigate*: trace `destroy` → signals → index; if soft delete only sets `deleted_at`, does the permission filter or an index removal hide it? [_query.py#L413](../../../src/documents/search/_query.py#L413-L456) filters permissions, not deletion — check what the backend indexes/removes). 2. Click the result — 404 confirms stale index. 3. Rebuild index (`document_index reindex` management command) — fixed = drift; recurs = missing removal hook.
Likely causes: missed index-removal on soft delete for some path (bulk vs single), or index update task lost.
Regression test: soft-delete → search → assert absent.
Senior lesson: derived stores need *removal* events as much as add events — adds are always remembered, removals are always forgotten.

## Scenario 3: "Tag counts differ between sidebar and filter dropdown"

First question: same endpoint or different? (Sidebar and dropdown may use `/api/tags/` vs `selection_data`.)
Narrowing: 1. DevTools: compare the two requests and responses. 2. `/api/tags/` count is permission-filtered via [permissions.py#L223-L255](../../../src/documents/permissions.py#L223-L255); `SelectionDataView` ([views.py#L3220-L3323](../../../src/documents/views.py#L3220-L3227)) counts within a *given selection* — different semantics, both "counts." 3. Check trash: one path may include soft-deleted docs (`deleted_at__isnull=True` in [permissions.py#L173](../../../src/documents/permissions.py#L166-L204)).
Likely causes: semantic mismatch (not a bug) or a genuinely missing deleted-filter on one path.
Regression test: fixture with 1 trashed + 1 owned-by-other doc; assert both endpoints agree for a limited user.
Senior lesson: before fixing a "wrong number," write down what each number *claims* to mean.

## Scenario 4: "WebSocket progress stops at 90% but documents consume fine"

First question: is progress not *sent* or not *received*?
Narrowing: 1. Worker logs show 100%/FINISHED? 2. WS frames in DevTools — does the 100% frame arrive? 3. If sent-not-received: `_can_view` gate ([consumers.py#L23-L34](../../../src/paperless/consumers.py#L23-L34)) — the finished event carries owner/permission data from overrides; uploads with an owner override for someone else would filter *your* final frame. 4. If not sent: exceptions after `_send_progress(90 …)` — date parsing at [consumer.py#L539-L548](../../../src/documents/consumer.py#L538-L553)?
Likely causes: permission payload mismatch on the last frame vs earlier frames, or frontend reconnect dropping the final message (check [websocket-status.service.ts](../../../src-ui/src/app/services/websocket-status.service.ts) reconnect logic).
Regression test: jest with `jest-websocket-mock` replaying the frame sequence incl. reconnect.
Senior lesson: streaming UIs fail at the *edges* (last frame, reconnect) — test the edges.

## Scenario 5: "After renaming a storage path, some files 404 on download"

First question: DB row points where — old or new path? (`filename` field vs disk reality.)
Narrowing: 1. Pick one broken doc; in shell compare `doc.filename` and `Path(doc.source_path).exists()`. 2. Storage-path save triggers renaming through the post_save machinery ([handlers.py#L431-L434](../../../src/documents/signals/handlers.py#L431-L434)); grep worker logs for `CannotMoveFilesException` ([handlers.py#L405](../../../src/documents/signals/handlers.py#L405-L408)). 3. Run the sanity checker ([sanity_checker.py](../../../src/documents/sanity_checker.py)) for a full drift report. 4. Check for the known hazard class: concurrent save reverting a rename (in-code comment, [handlers.py#L963-L973](../../../src/documents/signals/handlers.py#L963-L973)).
Likely causes: rename interrupted mid-batch (worker restart), or the stale-instance overwrite race.
Regression test: hard without fault injection — at minimum, a test that `update_filename_and_move_files` is idempotent when re-run after partial completion.
Senior lesson: file+DB consistency bugs need a *reconciler story*, not just a fix — your patch should leave the system able to self-heal.

---

**Interview version (general):** in a debugging round, say your narrowing question *before* touching anything: "First I want to know if this is layer A or layer B; the cheapest probe is X." That sentence, repeated, is what a strong debugging interview sounds like. Timed versions of scenarios 1, 2, and 5: [08-.../05-debugging-and-code-review-rounds.md](../08-interview-prep/05-debugging-and-code-review-rounds.md).
