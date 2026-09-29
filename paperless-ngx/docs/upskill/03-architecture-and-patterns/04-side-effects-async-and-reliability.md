# Side Effects, Async, And Reliability

## Side Effect Map

| Side Effect | Anchor | Reliability Concern |
| --- | --- | --- |
| Temp file write before consumption | [`PostDocumentView`](../../../src/documents/views.py#L3117-L3125) | cleanup if dispatch fails |
| Celery consume pipeline | [`consume_file`](../../../src/documents/tasks.py#L123-L220) | plugin failure, duplicate detection, progress status |
| Search index update | [`bulk_update_documents`](../../../src/documents/tasks.py#L252-L275), [`batch_update`](../../../src/documents/search/_backend.py#L814-L831) | DB/index consistency |
| Archive regeneration | [`update_document_content_maybe_archive_file`](../../../src/documents/tasks.py#L278-L335) | DB/filesystem partial failure |
| Scheduled workflows | [`check_scheduled_workflows`](../../../src/documents/tasks.py#L435-L470) | recurrence and idempotency |
| Webhooks/emails | workflow serializers at [`serialisers.py`](../../../src/documents/serialisers.py#L3009-L3045) | external failure and SSRF |
| Mail IMAP actions | [`apply_mail_action`](../../../src/paperless_mail/mail.py#L240-L304) | message state vs processed record |
| Share bundle zip creation | [`build_share_link_bundle`](../../../src/documents/tasks.py#L656-L670) | stale file, status, retry |
| Websocket status | [`ProgressManager`](../../../src/documents/plugins/helpers.py#L119-L180) | nondurable, permission-filtered visibility |

## Concepts

**Idempotency:** repeating the operation should be safe or have bounded effects. Mail duplicate checks in [`mail.py`](../../../src/paperless_mail/mail.py#L689-L697) are an idempotency guard.

**Retries:** a retry can happen after partial work. If you add retries, first identify which files, rows, external actions, and websocket messages can be repeated.

**Outbox pattern:** write intended external side effects to a durable table in the same DB transaction, then a worker sends them. This is useful for webhooks/emails because it separates "document updated" from "external system notified."

**Backpressure:** when OCR or mail ingestion is faster than workers, the queue grows. Celery worker concurrency and time limit are configured in `src/paperless/settings/__init__.py:652-681`.

**Timeouts:** external calls need timeouts. SMTP has `EMAIL_TIMEOUT = 30.0` in `src/paperless/settings/__init__.py:288-297`; mail and webhook paths should be reviewed similarly when changed.

## Risky Places To Review

- API actions that perform external network calls, such as mail account test in [`paperless_mail/views.py`](../../../src/paperless_mail/views.py#L125-L155).
- Workflows with webhook/email actions because they combine user configuration and external side effects.
- File operations that must align with DB state, such as archive regeneration.

## Drill

Pick one side effect and write:

- idempotency key;
- retry policy;
- timeout;
- user-visible failure state;
- regression test.

Strong answer: explains how to roll back or compensate when DB succeeds and side effect fails.
