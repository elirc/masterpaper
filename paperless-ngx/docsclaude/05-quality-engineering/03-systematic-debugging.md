# Systematic Debugging

Debugging by luck is inserting `print` statements until you find the problem. Systematic debugging is narrowing the search space by reasoning about what is and isn't possible, then verifying with targeted probes.

---

## The Debugging Methodology

**Step 1: Form a falsifiable hypothesis.**

"The document isn't being created" is not a hypothesis — it's a symptom. "The pre-flight plugin is rejecting the file because it's already in the database" is a hypothesis. It's falsifiable: you can check whether the duplicate check is passing or failing.

**Step 2: Find the minimum reproducible case.**

If the bug appears with a 50MB PDF, does it appear with a 1-byte file? If not, it's size-related. If yes, it's not. Each reduction narrows the search space.

**Step 3: Read the error before the traceback.**

Python tracebacks show where the exception propagated to, not where the bug is. The exception type and message tell you what went wrong. The call stack tells you the execution path. Read both.

**Step 4: Check assumptions, not code.**

When you say "X should be Y at this point," check it. Add a temporary assertion. Don't just read the code and assume it's doing what you think.

---

## Reading the Consumption Pipeline Stack

The consumption pipeline goes through Celery → task → plugin chain → consumer. A failure can originate at any layer.

The typical failure pattern:
1. A document is consumed
2. No error is shown in the UI
3. The document doesn't appear in the library

**Diagnosis protocol:**

1. Check `PaperlessTask` records: `PaperlessTask.objects.filter(task_type="consume_file").order_by("-date_created")[:10]` — look for `status=FAILURE` and the `result_data` JSON, which contains `error_type` and `error_message`.

2. Check the Celery logs. The consumer writes structured log messages at INFO and DEBUG levels with a `logging_group` UUID that ties related log messages together.

3. Check the Django logs for `paperless.consumer` logger entries.

4. If the task is `PENDING` forever: the Celery worker is not running, or the task is stuck in the queue.

---

## Reading Signal Failures

Signal handlers run implicitly on model events. A failure in a signal handler that is caught internally may log but not raise — the document is created, but a side effect silently failed.

The `update_filename_and_move_files` handler in `signals/handlers.py` wraps its body in `try/except (OSError, DatabaseError, CannotMoveFilesException)` and logs a warning. If the file move fails, the document DB record exists but the file is at the wrong path. The sanity checker detects this.

**Pattern: find signal handlers by searching for `@receiver`:**

```python
grep -r "@receiver" src/documents/
```

This lists all signal handlers. For each model event, you know which handlers will run and in what order (registration order, which is import order).

---

## Debugging N+1 Queries

**Symptom:** A list endpoint takes 500ms with 10 results and 5000ms with 100 results. Linear scaling with result count implies N+1.

**Diagnosis:**

Use Django's `connection.queries` in a test or Django shell:
```python
from django.db import connection, reset_queries
from django.conf import settings

settings.DEBUG = True
reset_queries()

# Run the code under test
response = client.get("/api/documents/")

print(len(connection.queries))  # total query count
for q in connection.queries:
    print(q["sql"][:200])  # truncated SQL
```

A list of 25 documents with 25 identical `SELECT ... FROM documents_correspondent WHERE id = X` queries is an N+1 on `correspondent`.

**Fix pattern:** Add the missing `select_related` or `prefetch_related` to `get_queryset()`.

**Verification:** Run the query count check again after the fix. The count should drop from `1 + N` to `1 + small_constant`.

---

## Debugging Permission Failures

Permissions have three layers (Module 03). A 403 or 404 on a request that should succeed can come from:

1. Model-level: the user doesn't have the `view_document` permission globally
2. Object-level: guardian doesn't have a row granting this user access to this document
3. QuerySet filter: `get_queryset()` returned an empty queryset for this user

**Diagnosis:**

```python
# In Django shell or test
from guardian.shortcuts import get_perms
from documents.models import Document
from django.contrib.auth.models import User

user = User.objects.get(username="alice")
doc = Document.objects.get(pk=42)

# Global permissions
print(user.has_perm("documents.view_document"))

# Object-level guardian permissions
print(get_perms(user, doc))

# Is the user the owner?
print(doc.owner == user)

# Does the viewset queryset include the doc?
from documents.views import DocumentViewSet
from django.test import RequestFactory
request = RequestFactory().get("/")
request.user = user
vs = DocumentViewSet()
vs.request = request
vs.kwargs = {}
print(doc in vs.get_queryset())
```

---

## Debugging File Path Mismatches

The document's `filename` in the database is relative to `ORIGINALS_DIR`. The actual file is at `ORIGINALS_DIR / filename`. If the DB says `2024/01/invoice.pdf` but the file is at `2024/01/invoice_1.pdf`, the document is broken.

The sanity checker detects this:
```bash
# Run the sanity check manually
python manage.py sanity_check
```

Or via Celery:
```python
from documents.tasks import sanity_check
sanity_check.delay()
```

The sanity checker logs a report of:
- Documents whose files don't exist on disk
- Files on disk not referenced by any document
- Documents whose checksums don't match the file on disk

---

## The `django-rich` Shell

The `django-rich` package adds `python manage.py shell_plus --print-sql` which automatically imports all models and prints every SQL query. For interactive debugging of query counts:

```bash
python manage.py shell_plus --print-sql
```

Then run any ORM query and see the generated SQL immediately.

---

## Reading Celery Task Results

The `PaperlessTask` model stores task outcomes:

```python
# Find recent failures
from documents.models import PaperlessTask
failures = PaperlessTask.objects.filter(
    status=PaperlessTask.Status.FAILURE,
).order_by("-date_created")[:5]

for task in failures:
    print(task.task_type, task.result_data)
```

`result_data` for failures contains `error_type`, `error_message`, and up to 5000 characters of `traceback`. This is written by `task_failure_handler` in `signals/handlers.py`.

---

## Pitfall Checklist

- **Trusting log messages without checking the source:** A log message saying "Assigned correspondent X" doesn't mean the save succeeded. Check the DB: `document.refresh_from_db(); print(document.correspondent)`.
- **Debugging the wrong process:** In a multi-process setup (Granian + Celery), a log statement in the Django WSGI process won't appear in the Celery log and vice versa. Check both log outputs.
- **`DEBUG=True` in production for query logging:** Setting `DEBUG=True` in production activates query logging that stores every SQL query in memory. Under load, this causes memory exhaustion. Never enable `DEBUG=True` on a production instance.
- **Mock side effects hiding bugs:** If your test mocks `Document.objects.create` and the test passes, you haven't tested that the document is created — you've tested that your code tries to create it. The mock hides the actual creation. Prefer testing with a real database (the test DB) for critical paths.
- **`refresh_from_db()` needed after signal side effects:** After a signal runs and modifies the document, the in-memory `document` object may have stale data. Call `document.refresh_from_db()` before asserting on fields modified by a signal handler.
- **Celery `ALWAYS_EAGER` in tests:** Setting `CELERY_TASK_ALWAYS_EAGER=True` makes tasks run synchronously in the calling process. This is convenient but changes behavior: exception handling differs, and the Django database transaction the task runs inside is the test's transaction (not a separate one). This can mask real concurrency bugs.

---

## Drills

1. A test for the suggestion API is failing with "Document matching query does not exist." The document was created with `DocumentFactory()` in the test. What are the three possible reasons the query might fail?

2. You run a test and it passes locally but fails in CI. The failure message is "FileNotFoundError: /tmp/pytest-of-root/test_foo/0/media/documents/originals/0000001.pdf". What fixture is missing, and what would you add to fix it?

3. The document title is not being set from the workflow override. Write a debugging protocol: what would you check in what order to find where the title override is being lost?

4. You add a new signal handler connected to `post_save` on `Document`. After adding it, an existing test that saves a document starts failing with a 500 error. How do you determine whether your new handler is the cause?
