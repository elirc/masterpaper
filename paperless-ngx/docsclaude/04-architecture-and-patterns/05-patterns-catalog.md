# Patterns Catalog

Named patterns with file anchors. Each entry: what the pattern is, why this codebase chose it, and what breaks when it's misapplied.

---

## 1. Plugin Chain

**What it is:** A list of handler objects with a shared interface. Each plugin runs in order. Any plugin can stop the chain by raising `StopConsumeTaskError`.

**Where:** [src/documents/plugins/base.py](../../src/documents/plugins/base.py) — `ConsumeTaskPlugin` ABC with `able_to_run()`, `setup()`, `run()`, `cleanup()`

[src/documents/tasks.py](../../src/documents/tasks.py) — the plugin list, iterated in `consume_file`

**Why:** Adding new consumption behavior (barcode scanning, ASN assignment, collation) doesn't require modifying the core consumer. Each plugin is independently testable. The ordering matters and is explicit — not implicit via signal priorities.

**Break condition:** If two plugins both write to the same override field without the `update()` merge semantics, the last writer wins silently.

---

## 2. Accumulator / Command Object

**What it is:** A mutable object that multiple callers write partial results into. After all callers complete, the accumulator is read once to produce the final output.

**Where:** [src/documents/data_models.py:12-99](../../src/documents/data_models.py#L12-L99) — `DocumentMetadataOverrides`

**Why:** Workflow plugins don't write directly to the database. They write into `DocumentMetadataOverrides`. This prevents partial writes if a plugin fails mid-run, and lets the consumer apply all changes in one atomic DB write.

The `update()` method has two behaviors: scalar fields use last-write-wins (`self.title = other.title`), list fields merge and deduplicate (`self.tag_ids.extend(...)`). This is a deliberate design choice that distinguishes "replace the title" from "accumulate tags."

**Break condition:** Calling `update()` in the wrong order inverts the priority — later plugins should win on scalar fields, but if the consumer updates `base` with `workflow_override` in the wrong direction, the workflow override is discarded.

---

## 3. Enriched Error Object

**What it is:** An exception subclass that carries structured data fields, not just a message string.

**Where:** [src/documents/consumer.py](../../src/documents/consumer.py) — `ConsumeFileDuplicateError` with `duplicate_id: int` and `in_trash: bool` (keyword-only)

**Why:** The Celery task catches this exception and inspects `in_trash` to construct a user-facing message. Without structured fields, the task would parse the exception message string — fragile and untestable.

The keyword-only `in_trash` (via `*` in `__init__`) forces callers to write `in_trash=True` rather than positional `True`. With two or more booleans, positional passing is a Boolean Trap.

**Break condition:** Using `except ConsumerError` instead of `except ConsumeFileDuplicateError` discards the structured data and falls through to a generic error handler.

---

## 4. Fail-Closed Default

**What it is:** When an unexpected input arrives, the system does nothing (rejects) rather than proceeding (accepts). The safe default is rejection.

**Where:**
- MIME detection → `UNSUPPORTED_TYPE` error for unknown types ([src/documents/consumer.py:427-475](../../src/documents/consumer.py#L427-L475))
- Duplicate detection → `DOCUMENT_ALREADY_EXISTS` ([src/documents/consumer.py](../../src/documents/consumer.py)), but **only** with `CONSUMER_DELETE_DUPLICATES=true`. The default is false, which is fail-open: a warning is logged and the duplicate is consumed. The check is also a check-then-act race (see 02-validation-and-boundaries, dedupe TOCTOU).
- Workflow template errors → log and skip, use original value ([src/documents/workflows/mutations.py:56-60](../../src/documents/workflows/mutations.py#L56-L60))

**Why:** Accepting unknown inputs silently hides errors. A malformed file that "succeeds" consumption with garbage OCR output looks like a successful document — the user won't notice until they search for it.

**Break condition:** Adding an `except Exception: pass` inside consumption to "make things work" turns fail-closed into fail-open and makes the system unreliable.

---

## 5. Compensating Mechanism

**What it is:** A separate process that detects and reports inconsistencies caused by operations that can't be made fully atomic.

**Where:** `src/documents/sanity_checker.py` — detects orphaned files (file on disk, no DB record) and phantom documents (DB record, no file)

**Why:** The consumer writes files into the media dirs *inside* its `transaction.atomic()` block (`consumer.py` ~668-724). If a later step raises, the DB rolls back but the files already written stay on disk as orphans. Separately, `update_filename_and_move_files` renames files on later saves and only logs on failure, which can leave a row pointing at a file that is not there (a phantom). The sanity checker is the recovery mechanism. It doesn't fix the state — it reports it so a human or script can intervene.

**Break condition:** Disabling the sanity check (e.g., removing it from the periodic task schedule) means orphans accumulate silently. Disk usage grows, but no error is surfaced.

---

## 6. Deferred Side Effect (`transaction.on_commit`)

**What it is:** A callback registered to run only after the current transaction commits. If the transaction rolls back, the callback is discarded.

**Where:** Nowhere, in this snapshot. This is a pattern the codebase is *missing*. `grep -rn on_commit src/ --include=*.py` finds no non-test call (verified 2026-10-06). Celery dispatches such as `send_webhook.apply_async(...)` in `workflows/actions.py` go out directly, even when triggered from signal handlers running inside the consumer's `atomic()` block. Treat this entry as a recipe for a fix, not a description of current code.

**Why:** A Celery worker dispatched inside an open transaction can read the DB before the transaction commits. The newly created `Document` row doesn't exist yet from the worker's perspective. Using `on_commit` guarantees the task sees the committed state.

**Break condition:** Dispatching a Celery task directly inside `transaction.atomic()` without `on_commit`. The task runs on the worker, calls `Document.objects.get(pk=...)`, and raises `Document.DoesNotExist` because the transaction hasn't committed yet.

---

## 7. Permission Filter at QuerySet Level (IDOR Defense)

**What it is:** All object access goes through `get_queryset()`, which applies permission filtering. No view method calls `Model.objects.get(pk=...)` directly.

**Where:** [src/documents/views.py](../../src/documents/views.py) — `DocumentViewSet.get_queryset()` applies `get_objects_for_user_owner_aware()`; DRF's `get_object()` calls `get_queryset()` before doing the PK lookup.

**Why:** `Document.objects.get(pk=42)` returns the document regardless of who owns it. The filtered `get_queryset()` ensures a user can only see documents they have permission for. Without this, any authenticated user can fetch any document by guessing a PK — an IDOR (Insecure Direct Object Reference) vulnerability.

**Break condition:** Writing `obj = Model.objects.get(pk=pk)` in a ViewSet action instead of `obj = self.get_object()`. The `get_object()` call chains through `get_queryset()` → permission filter → PK lookup.

---

## 8. Bulk Permission Prefetch

**What it is:** One query per permission type for a list of objects, rather than one query per object.

**Where:** [src/documents/views.py](../../src/documents/views.py) — `BulkPermissionMixin` fetches all `UserObjectPermission` and `GroupObjectPermission` records for a page of results, then resolves permissions from the in-memory dict.

**Why:** Guardian's `get_perms(user, obj)` for a list of 25 documents makes 25*2 = 50 queries (one for user perms, one for group perms per document). The bulk fetch makes 2 queries for the entire page.

**Break condition:** Adding a new serializer field that calls `get_perms(user, obj)` for each object in a list endpoint re-introduces N+1 queries. The `BulkPermissionMixin` context must be passed to the serializer.

---

## 9. Ownership Bypass

**What it is:** The object owner always has full permissions, without needing explicit guardian permission rows.

**Where:** [src/documents/permissions.py](../../src/documents/permissions.py) — `PaperlessObjectPermissions.has_object_permission()` checks `obj.owner == request.user` before checking guardian rows.

**Why:** Requiring an explicit permission row for every document the owner creates would produce one guardian row per document per permission. For a user with 10,000 documents, that's 20,000+ rows just for the owner. The ownership bypass avoids this.

**Break condition:** Deleting `obj.owner` (setting it to null) while relying on ownership bypass for access. If `owner` is null and the user has no explicit guardian permission, they lose access.

---

## 10. Conditional Import Registration

**What it is:** An import that also registers a signal or model is placed inside an `if` guard. The import is skipped when the feature is disabled.

**Where:** [src/documents/models.py:18-19](../../src/documents/models.py#L18-L19):
```python
if settings.AUDIT_LOG_ENABLED:
    from auditlog.registry import auditlog
```

**Why:** `from auditlog.registry import auditlog` doesn't just import a name — it triggers Django signal registration for all registered models. Importing it unconditionally means signals fire even when audit logging is "disabled." The `if` guard ensures the import and registration only happen when the feature is active.

**Break condition:** Moving the import to the top of the file "for cleanliness." Audit log signals now fire always, writing audit entries regardless of `AUDIT_LOG_ENABLED`. This wastes DB space and may expose audit data in environments where it's not expected.

---

## 11. Structured Result TypedDict

**What it is:** Each distinct task outcome is a separate TypedDict with its own fields. The caller narrows on a key to determine which outcome occurred.

**Where:** [src/documents/data_models.py:190-210](../../src/documents/data_models.py#L190-L210) — `ConsumeFileDuplicateResult`, `ConsumeFileSuccessResult`, `ConsumeFileStoppedResult`

**Why:** Returning a generic `dict` with optional keys is untyped — callers must guess what keys exist. TypedDicts make the contract explicit. Callers check `if "duplicate_of" in result:` to narrow to `ConsumeFileDuplicateResult`, giving type-safe access to `result["duplicate_of"]`.

**Break condition:** Adding a new outcome type without a corresponding TypedDict. Callers resort to checking for arbitrary keys in an untyped dict, reintroducing the problem.

---

## 12. Versioned Pickle with HMAC

**What it is:** Serialized data (model file, Celery tasks) is prepended with an HMAC-SHA256 signature. Deserialization refuses to unpickle without verifying the signature.

**Where:**
- Classifier model: [src/documents/classifier.py:136-154](../../src/documents/classifier.py#L136-L154)
- Celery task payloads: [src/paperless/celery.py](../../src/paperless/celery.py) — `signed_pickle_dumps`/`signed_pickle_loads`

**Why:** `pickle.loads` executes arbitrary Python. An attacker who can write to the Redis queue or the model file path can achieve remote code execution. HMAC signing with `settings.SECRET_KEY` ensures only code that knows the secret can produce valid payloads.

**Break condition:** Using `hmac.compare(a, b)` instead of `hmac.compare_digest(a, b)`. The plain comparison is vulnerable to timing attacks that can recover the HMAC byte-by-byte.

---

## 13. `update_fields` for Targeted Saves

**What it is:** `instance.save(update_fields=("field_a", "field_b"))` writes only the listed columns to the database.

**Where:** [src/documents/signals/handlers.py:149](../../src/documents/signals/handlers.py#L149), [src/documents/signals/handlers.py:209](../../src/documents/signals/handlers.py#L209), [src/documents/signals/handlers.py:336](../../src/documents/signals/handlers.py#L336) — signal handlers save only the changed field.

**Why:** Saving a complete document row from a signal that only changed the `correspondent` field would overwrite any concurrent changes to other fields. `update_fields` issues `UPDATE documents SET correspondent_id=X WHERE id=Y` — touching only the column that changed.

**Break condition:** Using `update_fields` while forgetting to include `modified` for a model with `auto_now=True` on `modified`. The `modified` timestamp is only auto-updated if it's in `update_fields`, so the modification timestamp goes stale.

---

## 14. `Document.global_objects` vs `Document.objects`

**What it is:** Two managers on the same model — `objects` filters out soft-deleted rows; `global_objects` returns all rows including soft-deleted ones.

**Where:** [src/documents/models.py](../../src/documents/models.py) — inherited from `django-soft-delete`'s `SoftDeleteModel`

**Why:** Most application code should never see soft-deleted documents. `objects` is the safe default. `global_objects` is needed when a process must operate on all documents regardless of soft-delete state (e.g., the file cleanup handler that runs when a document is hard-deleted from the trash).

**Break condition:** Using `Document.objects.all()` in a task that should process documents in the trash. Those documents are invisible to `objects` and silently skipped.

---

## 15. `TYPE_CHECKING` Guard for Circular Imports

**What it is:** Imports needed only for type annotations are placed inside `if TYPE_CHECKING:`. At runtime, `TYPE_CHECKING` is `False` — the import never executes. At type-check time (`mypy`), it's `True` — the import is analyzed.

**Where:** [src/documents/caching.py:18-21](../../src/documents/caching.py#L18-L21):
```python
if TYPE_CHECKING:
    from django.core.cache.backends.base import BaseCache
    from documents.classifier import DocumentClassifier
```

**Why:** `caching.py` references `DocumentClassifier` only in a type annotation on `set_suggestions_cache`. Importing `classifier.py` at runtime would create a circular import: `classifier.py` imports from `caching.py`. The `TYPE_CHECKING` guard breaks the cycle.

**Break condition:** Moving the `TYPE_CHECKING` import outside the guard "to simplify things." The circular import raises `ImportError` at startup.

---

## 16. Dry-Run Mode

**What it is:** A function that accepts a `dry_run: bool = False` parameter. When `dry_run=True`, the function computes what it would do and returns the result without writing to the database.

**Where:** [src/documents/signals/handlers.py:103](../../src/documents/signals/handlers.py#L103), [src/documents/signals/handlers.py:165](../../src/documents/signals/handlers.py#L165), [src/documents/signals/handlers.py:224](../../src/documents/signals/handlers.py#L224) — `set_correspondent`, `set_document_type`, `set_tags` all accept `dry_run`.

**Why:** The suggestion API (`/api/documents/{id}/suggestions/`) needs to know what the classifier would assign without actually assigning it. Using `dry_run=True` reuses the same matching logic as the real assignment, guaranteeing suggestions match what would be applied.

**Break condition:** Duplicating the matching logic in the suggestion API view instead of calling `set_correspondent(..., dry_run=True)`. The two code paths diverge silently when the matching logic changes.

---

## 17. `only()` for Partial Reads

**What it is:** `QuerySet.only("field_a", "field_b")` loads a model instance with only the listed fields populated. Other fields are deferred — a DB query runs if you access them.

**Where:** [src/documents/caching.py:265-271](../../src/documents/caching.py#L265-L271):
```python
doc = Document.objects.only("pk", "checksum", "archive_checksum", "archive_filename").get(pk=document_id)
```

**Why:** The metadata cache validation needs only four fields. Loading all ~30 Document fields would transfer unnecessary data from the database. With `content` (potentially megabytes of OCR text), the savings are significant.

**Break condition:** Accessing a deferred field on an `only()` result in a tight loop. Each access triggers a separate SQL query — producing N queries for N documents in a list context. Use `only()` for single-object reads; use `select_related`/`values()` for list contexts.
