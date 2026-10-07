# Transactions and Audit Logging

---

## Transaction Boundaries

The codebase's critical transaction is in `ConsumerPlugin.run()`:

[src/documents/consumer.py:586-767](../../src/documents/consumer.py#L586-L767) (the `try:` / `with transaction.atomic():` block opens at lines 586-587 and its `except` is at ~760):
```python
with transaction.atomic():
    document = self._store(
        text=text, date=date, page_count=page_count, mime_type=mime_type
    )
```

`_store()` creates the document row, assigns tags, sets permissions, and writes custom fields. All of this happens atomically — either everything is written or nothing is.

> **Status 2026-10-06 (corrected):** an earlier version of this section said the file copy into `ORIGINALS_DIR` happens *after* the transaction commits. Reading lines 587-758 shows the opposite: the code comment at ~668 says *"After everything is in the database, copy the files into place. If this fails, we'll also rollback the transaction."*

**What's inside the transaction (lines ~587-758):**
- `_store()` (or `_create_version_from_root()` + a manual `LogEntry` for a new version)
- the `document_consumption_finished` signal, so the matching/classifier handlers (`set_correspondent`, `set_tags`, ...) run inside it
- under `FileLock(settings.MEDIA_LOCK)`: `generate_unique_filename`, then `_write()` of the original, thumbnail, and archive file into the media dirs
- `document.save()` (which fires `update_filename_and_move_files`)
- deleting the consumed input file, working copy, and macOS `._` shadow file

**What's outside the transaction:**
- Everything before it: parsing, OCR, thumbnail generation (into a scratch tempdir)
- `run_post_consume_script(document)` and the final `FINISHED` progress message, after the block

**The design question:** Should file operations be inside or outside the transaction?

Inside (what the code does): if any DB step or file write raises, the transaction rolls back and no `Document` row survives. But the filesystem is not transactional. Files already written into `ORIGINALS_DIR`/`THUMBNAIL_DIR` before the failure stay on disk as orphans with no row. The transaction also stays open during file I/O (slow on NFS), holding row locks for that time.

Outside: the DB row commits first and files are moved afterward. A crash in between leaves a row without a file (a phantom).

The codebase chose "inside": a failure leaves orphan files rather than phantom rows. The sanity checker (`sanity_checker.py`) is the compensating mechanism for orphans. Note also that the input file is deleted *before* commit. A failure in the commit itself, which is rare, would lose the input after the copy was already written.

---

## Audit Logging with django-auditlog

Audit logging is enabled when `settings.AUDIT_LOG_ENABLED` is `True`. The `django-auditlog` library records create/update/delete events for registered models.

[src/documents/models.py:18-19](../../src/documents/models.py#L18-L19):
```python
if settings.AUDIT_LOG_ENABLED:
    from auditlog.registry import auditlog
```

This conditional import is necessary because `auditlog.registry` registers model signals, and the registration happens at import time. If `AUDIT_LOG_ENABLED` is `False`, the signals are never registered and the import never runs.

The audit log is used in two places:
1. **Automatic:** `auditlog.registry.register(Document)` captures all model changes via Django signals
2. **Manual:** `LogEntry.objects.log_create(instance, ...)` for custom events like version additions ([src/documents/consumer.py:630-641](../../src/documents/consumer.py#L630-L641))

---

## `transaction.on_commit()`: Deferred Side Effects

The correct pattern for side effects that should only run if the transaction succeeds:

```python
# Illustrative — not from the repo
with transaction.atomic():
    document = Document.objects.create(...)
    transaction.on_commit(lambda: send_webhook.delay(document.pk))
```

`transaction.on_commit()` queues a callback that runs only after the transaction commits. If the transaction rolls back, the callback is discarded.

This is the correct way to dispatch Celery tasks that depend on newly created data. Without `on_commit`, the task might execute before the transaction commits, and the worker can't find the just-created object (it's not visible yet because the transaction is open).

> **Status 2026-10-06:** `grep -rn on_commit src/ --include=*.py` finds **no** non-test use of `transaction.on_commit()` in this snapshot. Side effects such as the `send_webhook.apply_async(...)` in `workflows/actions.py` and the WebSocket status updates are dispatched directly, including from signal handlers that run inside the consumer's `atomic()` block. That makes this a live teaching seam rather than a pattern to admire. Check which of those dispatches can fire before the surrounding transaction commits.

---

## The Audit Log Actor

When a Celery task saves a document with an audit log entry, who is the "actor"? The task doesn't have a request object with a user.

[src/documents/consumer.py:605-620](../../src/documents/consumer.py#L605-L620):
```python
if settings.AUDIT_LOG_ENABLED and self.metadata.actor_id is not None:
    actor = User.objects.filter(pk=self.metadata.actor_id).first()
    if actor is not None:
        with set_actor(actor):
            original_document.save()
```

The `actor_id` is passed through `DocumentMetadataOverrides` from the API request that triggered the consumption. `set_actor(actor)` is a django-auditlog context manager that sets the current actor for audit log entries.

This means: when a user uploads a document via the API, the audit log records them as the actor. When a document is consumed from the consume folder (no user), there is no actor in the audit log.

---

## The `django-soft-delete` and Audit Consistency

When a document is soft-deleted (moved to trash), the `deleted_at` field is set. The audit log records this change. If the document is later hard-deleted (permanently removed), the audit log entries for the document remain (they reference the document PK by string, not a FK).

This is "audit log tombstoning": even after the document is deleted, the audit trail is preserved. This is the correct behavior for compliance purposes — you should always be able to answer "who deleted document 1234 and when?"

---

## Fail-Closed Design

"Fail-closed" means: if something unexpected happens, the default behavior is to do nothing (safe) rather than proceeding (potentially dangerous).

Examples in the codebase:
- Missing parser → `UNSUPPORTED_TYPE` error (don't process unknown file types)
- Duplicate document → reject with `DOCUMENT_ALREADY_EXISTS`, but only when `CONSUMER_DELETE_DUPLICATES` is on. The default is off, which is fail-*open*: a warning is logged and the duplicate is consumed. See Module 04/02's dedupe TOCTOU aside.
- Workflow template error → log and skip the template, use original value (don't crash the whole consumption)

The contrast: "fail-open" design would accept unknown file types and try to process them anyway. This might seem more user-friendly but hides errors and could process malicious files.

---

## Pitfall Checklist

- **Dispatching Celery tasks inside `transaction.atomic()` without `on_commit`:** The task executes in a worker that can't see the uncommitted data. Always use `transaction.on_commit(lambda: task.delay(...))`.
- **Long transactions holding locks:** `transaction.atomic()` holds a database row lock. Don't put long-running operations (file I/O, HTTP calls) inside a transaction. The lock blocks concurrent reads/writes.
- **Audit log and `update_fields`:** If you call `document.save(update_fields=("title",))`, django-auditlog records only the title change. If you then call `document.save(update_fields=("correspondent",))`, that's a second audit log entry. Multiple `save()` calls in one logical operation produce multiple audit entries — potentially confusing.
- **`on_commit` callbacks in tests:** Django's test runner wraps tests in transactions that are rolled back. `on_commit` callbacks don't run in tests because the transaction never commits. Use `TestCase` with `@transaction.non_atomic_requests` or mock `transaction.on_commit` if you need to test callback behavior.
- **Audit log invisible to coverage:** The coverage report excludes `if settings.AUDIT_LOG_ENABLED:` branches (`pyproject.toml` `exclude_also`). The flag itself defaults to **true** (`PAPERLESS_AUDIT_LOG_ENABLED`), and a few tests use `@override_settings(AUDIT_LOG_ENABLED=True)`. But a missing test for a new guarded branch never shows up as a coverage drop, so write one explicitly.
- **Soft delete and unique constraints:** If `archive_serial_number` has a unique constraint and a document with ASN 42 is soft-deleted, a new document can't be assigned ASN 42 until the old one is hard-deleted (or the unique constraint filters by `deleted_at IS NULL`). Check the `UniqueConstraint` conditions.

---

## Drills

1. Find the `transaction.atomic()` block in `ConsumerPlugin.run()`. Which file writes happen *inside* it? What is the failure mode if `_write()` of the archive file raises after the original and thumbnail were already written? What if the process is killed after the input file is unlinked but before COMMIT?

2. The sanity checker (`src/documents/sanity_checker.py`) detects orphaned files and orphaned DB records. Read how it detects them. Would it detect a file that was renamed on disk but not in the DB?

3. Confirm there is no `transaction.on_commit` in `src/` (outside tests). List the side effects dispatched from inside the consumer's `atomic()` block (Celery tasks, WebSocket messages, webhooks). For each, what is the failure mode if the transaction rolls back after it was sent?

4. Open `LogEntry.objects.log_create` at [src/documents/consumer.py:630-641](../../src/documents/consumer.py#L630-L641). What data does it log for a version addition? Is this enough to reconstruct a document's version history?

5. The `AUDIT_LOG_ENABLED` setting conditionally imports and registers models, and it defaults to true. What happens if a test uses `@override_settings(AUDIT_LOG_ENABLED=False)` (as `test_api_documents.py` does)? Which branches see `False`, and which registrations were already made at import? Write the test setup needed to truly disable audit entries for one test.
