# Transactions and Audit Logging

---

## Transaction Boundaries

The codebase's critical transaction is in `ConsumerPlugin.run()`:

[src/documents/consumer.py:586-650](../src/documents/consumer.py#L586-L650):
```python
with transaction.atomic():
    document = self._store(
        text=text, date=date, page_count=page_count, mime_type=mime_type
    )
```

`_store()` creates the document row, assigns tags, sets permissions, and writes custom fields. All of this happens atomically — either everything is written or nothing is.

**What's inside the transaction:**
- `Document.objects.create()`
- `document.tags.add(...)` (M2M through table writes)
- `set_permissions_for_object(...)` (guardian permission rows)

**What's outside the transaction:**
- File operations (the working copy is in a tempdir)
- The final file move to `ORIGINALS_DIR` — this happens after the transaction commits

**The design question:** Should file operations be inside or outside the transaction?

Inside: if the DB write fails, the file is never moved. Clean, no orphans. But file operations can be slow (NFS, network storage) and the transaction holds a DB lock during the file I/O.

Outside: the file is moved after the DB write. If the post-transaction code crashes between the move and the record save, you have a file without a DB record (orphan), or a DB record without a file (phantom). The sanity checker (`sanity_checker.py`) detects and reports these orphans.

The codebase chose "outside" for performance reasons. The sanity checker is the compensating mechanism.

---

## Audit Logging with django-auditlog

Audit logging is enabled when `settings.AUDIT_LOG_ENABLED` is `True`. The `django-auditlog` library records create/update/delete events for registered models.

[src/documents/models.py:18-19](../src/documents/models.py#L18-L19):
```python
if settings.AUDIT_LOG_ENABLED:
    from auditlog.registry import auditlog
```

This conditional import is necessary because `auditlog.registry` registers model signals, and the registration happens at import time. If `AUDIT_LOG_ENABLED` is `False`, the signals are never registered and the import never runs.

The audit log is used in two places:
1. **Automatic:** `auditlog.registry.register(Document)` captures all model changes via Django signals
2. **Manual:** `LogEntry.objects.log_create(instance, ...)` for custom events like version additions ([src/documents/consumer.py:630-641](../src/documents/consumer.py#L630-L641))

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

The paperless-ngx codebase uses `transaction.on_commit()` in some signal handlers. Check the signal handler code to see which side effects (webhook dispatch, WebSocket messages) use it and which don't.

---

## The Audit Log Actor

When a Celery task saves a document with an audit log entry, who is the "actor"? The task doesn't have a request object with a user.

[src/documents/consumer.py:605-620](../src/documents/consumer.py#L605-L620):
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
- Duplicate document → reject with `DOCUMENT_ALREADY_EXISTS` (don't create duplicates silently)
- Workflow template error → log and skip the template, use original value (don't crash the whole consumption)

The contrast: "fail-open" design would accept unknown file types and try to process them anyway. This might seem more user-friendly but hides errors and could process malicious files.

---

## Pitfall Checklist

- **Dispatching Celery tasks inside `transaction.atomic()` without `on_commit`:** The task executes in a worker that can't see the uncommitted data. Always use `transaction.on_commit(lambda: task.delay(...))`.
- **Long transactions holding locks:** `transaction.atomic()` holds a database row lock. Don't put long-running operations (file I/O, HTTP calls) inside a transaction. The lock blocks concurrent reads/writes.
- **Audit log and `update_fields`:** If you call `document.save(update_fields=("title",))`, django-auditlog records only the title change. If you then call `document.save(update_fields=("correspondent",))`, that's a second audit log entry. Multiple `save()` calls in one logical operation produce multiple audit entries — potentially confusing.
- **`on_commit` callbacks in tests:** Django's test runner wraps tests in transactions that are rolled back. `on_commit` callbacks don't run in tests because the transaction never commits. Use `TestCase` with `@transaction.non_atomic_requests` or mock `transaction.on_commit` if you need to test callback behavior.
- **Audit log disabled in tests:** The coverage report excludes `if settings.AUDIT_LOG_ENABLED:` branches. This means audit-log-specific code paths are never tested in normal test runs. If you add logic guarded by `AUDIT_LOG_ENABLED`, write a separate test with the flag enabled.
- **Soft delete and unique constraints:** If `archive_serial_number` has a unique constraint and a document with ASN 42 is soft-deleted, a new document can't be assigned ASN 42 until the old one is hard-deleted (or the unique constraint filters by `deleted_at IS NULL`). Check the `UniqueConstraint` conditions.

---

## Drills

1. Find the `transaction.atomic()` block in `ConsumerPlugin.run()`. After the block, what operations happen? What is the failure mode if the server crashes between the transaction commit and the file move?

2. The sanity checker (`src/documents/sanity_checker.py`) detects orphaned files and orphaned DB records. Read how it detects them. Would it detect a file that was renamed on disk but not in the DB?

3. Find `transaction.on_commit` in the signal handlers. Which side effects use it and which don't? For the ones that don't, what is the failure mode if the transaction rolls back after they run?

4. Open `LogEntry.objects.log_create` at [src/documents/consumer.py:630-641](../src/documents/consumer.py#L630-L641). What data does it log for a version addition? Is this enough to reconstruct a document's version history?

5. The `AUDIT_LOG_ENABLED` setting conditionally imports and registers models. What happens if you set `AUDIT_LOG_ENABLED=True` in tests that normally run with it disabled? Write the test setup needed to test audit log entries.
