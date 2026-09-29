# Language Runtime Model

## Python: Request Code And Worker Code Are Different Runtimes

Concept: Python code in this repo runs in web requests, Celery workers, management commands, tests, and setup/import time. The same model import can be safe in a request and expensive in a worker startup path.

Why it matters: A request should validate and enqueue quickly; a worker can spend time OCRing, indexing, and writing files. Upload follows this split: [`PostDocumentView.post`](../../../src/documents/views.py#L3098-L3160) writes scratch data and queues [`consume_file`](../../../src/documents/tasks.py#L123-L220).

Failure modes:

- Doing OCR or IMAP polling synchronously inside a request.
- Importing heavy parser registries during worker process init. The Celery app deliberately registers built-in parsers quickly in [`src/paperless/celery.py`](../../../src/paperless/celery.py#L69-L82).
- Assuming in-memory state is shared between web and worker processes.

Drill: find every value passed from `PostDocumentView` to `consume_file`. Mark whether it is a primitive, file path wrapper, model id, or object-like metadata.

Self-grade: strong answers identify the serialization boundary and what would fail if Redis were unavailable.

## Python Exceptions And Transaction Boundaries

Concept: exceptions are part of the contract between validation, domain work, and task retry/failure visibility.

Real code: [`consume_file`](../../../src/documents/tasks.py#L181-L213) catches plugin stop, duplicate, and unexpected exceptions differently. Archive regeneration wraps DB changes in [`transaction.atomic`](../../../src/documents/tasks.py#L318-L335).

Failure modes:

- Swallowing an exception and leaving a document partially indexed.
- Raising after a file move but before a DB update.
- Logging an error without setting a visible task status.

Drill: annotate `tasks.py:181-213` with "recoverable", "expected rejection", and "unexpected failure."

## TypeScript And Browser Runtime

Concept: TypeScript types disappear at runtime; Angular services still receive untrusted JSON from the backend. Runtime checks, tests, and API contracts matter.

Real code: `WebsocketStatusService` parses websocket JSON in [`websocket-status.service.ts`](../../../src-ui/src/app/services/websocket-status.service.ts#L178-L204) and then branches by `type`. `DocumentService.uploadDocument` returns raw HTTP events in [`document.service.ts`](../../../src-ui/src/app/services/rest/document.service.ts#L315-L320).

Failure modes:

- Treating `event.body` as a fixed shape when backend compatibility changes. The upload service already handles `event.body['task_id'] ?? event.body.toString()` in [`upload-documents.service.ts`](../../../src-ui/src/app/services/upload-documents.service.ts#L38-L40).
- Using `any` for bulk-edit args and silently sending malformed parameters.
- Assuming UI permission checks secure data.

Drill: write the runtime shapes for `STATUS_UPDATE`, `DOCUMENT_UPDATED`, and `DOCUMENTS_DELETED` messages.

## RxJS: Streams, Subscription Lifetime, And UI State

Concept: Angular services often return Observables; the caller decides subscription lifetime and error handling.

Real code: upload subscribes directly and stores subscriptions by file name in [`upload-documents.service.ts`](../../../src-ui/src/app/services/upload-documents.service.ts#L17-L60). Websocket status exposes Subjects for document events in [`websocket-status.service.ts`](../../../src-ui/src/app/services/websocket-status.service.ts#L111-L118).

Failure modes:

- Memory leaks from long-lived subscriptions.
- Race between upload response and websocket completion.
- File-name keyed status collision for two files with the same name.

Drill: trace what happens if two files named `scan.pdf` are uploaded before the first finishes.

## Concurrency And Idempotency

Concept: workers, web requests, and scheduled jobs can observe the same document. Code must tolerate repeated or overlapping work.

Real code: mail processing skips already processed `(rule, uid, folder)` records in [`mail.py`](../../../src/paperless_mail/mail.py#L689-L697). Search writes use a batch context for bulk updates in [`_backend.py`](../../../src/documents/search/_backend.py#L814-L831). Share bundle rebuild starts by removing prior file and setting `PROCESSING` in [`tasks.py`](../../../src/documents/tasks.py#L656-L670).

Failure modes:

- Duplicate document creation.
- Two workers rebuilding an index or share bundle concurrently.
- Scheduled workflow triggering repeatedly without a recurrence guard.

Drill: define idempotency for mail consumption, search indexing, and share-link bundle build.
