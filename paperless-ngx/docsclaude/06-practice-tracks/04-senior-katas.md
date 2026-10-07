# Senior Katas

These are design and reasoning challenges. The goal is not to produce a correct answer — it's to practice the reasoning that distinguishes mid-level from senior engineers. Each kata has a rubric describing what a strong answer looks like.

---

## Kata 1: The Missing Service Layer

**The situation:** paperless-ngx has no service layer. Business logic is distributed across serializers, signal handlers, Celery tasks, and standalone modules (Module 04).

**The question:** Imagine you're onboarding to this codebase as a new senior engineer. In your first week, you want to propose a service layer refactor. Write a one-page proposal that covers:
1. The specific problem you're solving (with concrete examples from the codebase)
2. The proposed `DocumentService` interface (method signatures)
3. Two things that would become easier after the refactor
4. Two costs or risks of doing the refactor
5. A recommendation: do it now, do it in a future sprint, or don't do it — with reasoning

**Strong answer indicators:** Names specific code locations. Acknowledges Django signals as implicit callers that can't be easily moved. Correctly identifies that "moving code to a service" doesn't automatically remove the signals — they need to become thin wrappers. Proposes a realistic rollout plan (start with one domain, not all at once). Takes a clear position.

---

## Kata 2: Distributed Transaction Problem

**The situation:** The consumption pipeline does three things: (1) inside one `transaction.atomic()` block, write the document row, run the `document_consumption_finished` handlers, and copy the files into the media dirs (the filesystem part cannot roll back); (2) later file renames via `update_filename_and_move_files`; (3) a search index update via the `add_to_index` signal handler. These operations cannot all be atomic together. (Corrected 2026-10-06: an earlier version said the initial file move was outside the transaction.)

**The question:** Design a recovery mechanism better than the current sanity checker. Your design should:
1. Detect inconsistencies automatically (not require a periodic sanity check)
2. Distinguish "file missing because consumption is still in progress" from "file missing because something went wrong"
3. Handle the case where the search index is out of sync with the database
4. Be implementable without changing the core transaction structure

**Strong answer indicators:** Proposes a state machine on the `PaperlessTask` or `Document` model (e.g., `status` field with `CONSUMING`, `CONSUMED`, `FAILED` states). Notes that "file on disk with no row" is expected during the short window before the consumer's transaction commits. Proposes a delayed check (run after N minutes) rather than an immediate check. Identifies that search index sync is a separate problem from file sync. Avoids proposing a two-phase commit (correct instinct: too complex for this use case).

---

## Kata 3: Multi-Tenant Scale

**The situation:** paperless-ngx is designed for personal or small-team use. Imagine you're building a hosted multi-tenant version with 10,000 users, each with up to 50,000 documents.

**The question:** Identify the top 3 architecture changes required to scale from personal to multi-tenant SaaS. For each change:
1. What breaks at scale (with specific numbers)
2. The proposed change
3. The migration path from the current architecture

**Strong answer indicators:** Identifies (1) guardian object-level permissions generating millions of `UserObjectPermission` rows, (2) Tantivy's single shared index not supporting per-tenant isolation, (3) file storage being local to one server. Proposes row-level security at the database for permissions (not guardian), per-tenant Tantivy indices or a hosted search service, and S3/object storage for files. Correctly identifies that guardian rows are the biggest scaling blocker (it's the least obvious but most impactful). Acknowledges that migration from guardian to row-level security is a significant effort.

---

## Kata 4: The Celery Worker Crash

**The situation:** A document is being consumed. The Celery worker process receives SIGKILL mid-task (e.g., OOM kill). The task had completed the `transaction.atomic()` block and was halfway through moving the file.

**The question:** What is the exact state of the system after this crash? Write a recovery plan that:
1. Identifies what state needs to be checked
2. Determines how to distinguish "recoverable" from "unrecoverable"
3. Describes the automated recovery steps
4. Describes the manual intervention required for unrecoverable cases

**Strong answer indicators:** Correctly identifies three possible states: (1) file partially moved (incomplete copy), (2) file fully moved but DB filename not updated, (3) DB updated but archive file not moved. Identifies that a partial file copy results in a corrupt file with the wrong checksum. Proposes checksum verification against the DB record as the recovery step. Acknowledges that a partially-copied file (neither the original nor the new location has the complete file) may be irrecoverable and requires user action.

---

## Kata 5: The Workflow Action Ordering

**The situation:** Workflows execute in order. When two workflows both match a document and both set the `correspondent`, the second one wins. This is documented as "last writer wins."

**The question:** Design a conflict resolution system for workflow actions that:
1. Allows users to understand which workflow will "win" without running the pipeline
2. Handles the case where one workflow sets and another unsets the same field
3. Provides a mechanism for users to test workflows against a document without consuming it (a dry-run mode)
4. Does not require changing the data model significantly

**Strong answer indicators:** Proposes a UI simulation mode that calls `run_workflows(dry_run=True)` and shows the final state. Notes that `set_correspondent(dry_run=True)` already exists — the system is halfway there. Identifies that "set + unset" conflict is the hardest case and proposes explicit priority ordering on workflow actions. Correctly notes that the current `document.refresh_from_db()` in the workflow loop means workflows see each other's changes — this is a feature, not a bug, but it makes prediction harder.

---

## Kata 6: Cache Invalidation Strategy

**The situation:** The suggestion cache, metadata cache, and search index must all be kept in sync with the database. Currently they use different invalidation strategies (TTL, checksum check, signal-triggered delete).

**The question:** Propose a unified cache invalidation strategy that:
1. Applies the same mental model to all cached data
2. Reduces the risk of serving stale data
3. Doesn't require cache invalidation code scattered across signal handlers and service methods
4. Handles the case where multiple processes update the same document concurrently

**Strong answer indicators:** Proposes event sourcing or a change log as the canonical invalidation signal (every document change publishes an event; cache subscribers invalidate on the event). Notes that Django signals are already an event system — the proposal could be built on top of them. Identifies that "concurrent updates" requires comparing update times or version numbers, not just "was it updated." Acknowledges the trade-off: a unified system is more complex to build but simpler to reason about.

---

## Kata 7: The Angular Change Detection Problem

**The situation:** The document list has 200 rows visible. Each row shows the document title, correspondent, and tags. When the user updates a document (PATCH), the list should update.

**The question:** Trace the data flow from "user saves document" to "list row shows updated data." Then:
1. Identify the most expensive operation in the update flow
2. Propose a change to make the update faster (reduce unnecessary re-renders or re-fetches)
3. Describe the trade-off of your proposal

**Strong answer indicators:** Traces: WebSocket message arrives → `WebSocketStatusService` emits → `DocumentListViewService.reload()` → full list re-fetch from API → Angular re-renders all 200 rows. Identifies the full list re-fetch as the most expensive operation. Proposes either: (a) WebSocket message includes the updated document data, and the service updates the in-memory list without a re-fetch; or (b) use OnPush change detection with an immutable list update. Acknowledges that approach (a) requires the WebSocket message schema to include all fields shown in the list (coupling frontend to WebSocket schema).

---

## Kata 8: Testing the Untestable

**The situation:** The `update_filename_and_move_files` signal handler is one of the most complex functions in the codebase. It moves files, updates the database, and handles rollback if something fails. It's hard to test because it requires real files on disk.

**The question:** Design a test strategy for this function that:
1. Tests the happy path (file moves successfully, DB is updated)
2. Tests the rollback path (file move fails, DB is reverted)
3. Tests the concurrent update case (two saves queued, second refresh_from_db gets fresh data)
4. Does not require mocking the file system

**Strong answer indicators:** Uses the `sample_doc` fixture (which creates real files in temp dirs) for happy path and rollback tests. For the rollback path, creates a read-only file or a file that raises `OSError` on move. For the concurrent update test, uses two threads or processes (real concurrency test) — acknowledges this is slow but necessary to verify the `FileLock` behavior. Notes that mocking the file system would make the test pass even if the rollback logic is broken.

---

## Kata 9: The Plugin Order Problem

**The situation:** The consumption pipeline plugin order is:
`ConsumerPreflightPlugin → AsnCheckPlugin → CollatePlugin → BarcodePlugin → WorkflowTriggerPlugin → ConsumerPlugin`

A developer wants to add a `VirusCheckPlugin` that scans the file for malware before processing. They ask: where should it go in the order?

**The question:** Answer the developer's question, and also:
1. Propose a general principle for where new plugins should be placed
2. Identify two plugins whose relative ordering is critical (swapping them would change behavior)
3. Propose a change to the plugin system that would make ordering explicit and verifiable

**Strong answer indicators:** Places `VirusCheckPlugin` second (after `ConsumerPreflightPlugin` which checks file existence, but before any processing). General principle: "fail fast" plugins (checks that can reject quickly) go first; "modify" plugins go last; `ConsumerPlugin` always goes last. Identifies `BarcodePlugin` before `WorkflowTriggerPlugin` as critical (barcode may modify the document before workflows see it). Proposes explicit `depends_on` or `must_run_after` metadata on plugins that the task runner validates at startup.

---

## Kata 10: The Document Import Problem

**The situation:** A user wants to migrate from another document management system. They have 50,000 PDF files and a CSV with metadata (title, date, tags, correspondent for each file).

**The question:** Design a bulk import system for paperless-ngx that:
1. Handles 50,000 files without exhausting memory or disk space
2. Reports progress to the user
3. Handles failures (one bad file shouldn't stop the entire import)
4. Assigns correct owners, tags, correspondents based on the CSV
5. Does not bypass the existing consumption pipeline (so OCR runs and search index is updated)

**Strong answer indicators:** Proposes streaming the CSV (not loading it all into memory), dispatching one `consume_file` Celery task per document with `DocumentMetadataOverrides` pre-populated from the CSV, using a Celery group/chord to track completion and report progress. Identifies that OCR for 50,000 documents is CPU-intensive and will take hours — proposes batch processing with rate limits to avoid overwhelming the system. Notes that `before_task_publish` already creates `PaperlessTask` records — progress reporting is already wired in.
