# Interview Preparation

50 questions grounded in this specific stack. For each question: the question, what a strong answer covers, and a reference to where in the curriculum the answer lives.

The questions are grouped by topic. The last section covers behavioral questions.

---

## Python Language

**Q1:** What is the difference between `@dataclass` and `@dataclass(frozen=True)`? When would you use each?

Strong answer: `frozen=True` makes instances immutable — attempts to set attributes after creation raise `FrozenInstanceError`. Use `frozen=True` for cache values, value objects, and anything that should be hashable and safe to share. Use regular dataclasses when the instance needs to accumulate changes (like `DocumentMetadataOverrides`). Reference: Module 01.

---

**Q2:** What is `TYPE_CHECKING` and why is it used?

Strong answer: `typing.TYPE_CHECKING` is `False` at runtime and `True` when a static type checker runs. Imports inside `if TYPE_CHECKING:` are never executed at runtime, only analyzed by mypy. This breaks circular import cycles that would cause `ImportError` at runtime but are harmless for type analysis. Reference: Module 01, Module 04 (pattern #15).

---

**Q3:** What is the difference between `TypedDict` and a regular class for representing structured data?

Strong answer: `TypedDict` defines the expected keys and value types of a `dict`. Instances are plain dicts at runtime — no class overhead, no methods. `TypedDict` is for data you receive from external sources (JSON responses, query results) or return as structured output, where you want type safety without the overhead of a class. Reference: Module 01.

---

**Q4:** Explain the Python GIL. How does it affect Celery workers?

Strong answer: The GIL (Global Interpreter Lock) prevents multiple threads from executing Python bytecode simultaneously. For CPU-bound work, this means threading doesn't parallelize. Celery uses separate processes (not threads), so each Celery worker is a separate Python process with its own GIL. CPU-bound tasks (OCR, ML inference) parallelize by running in multiple Celery workers, not threads. Reference: Module 01.

---

**Q5:** What does `__post_init__` do in a dataclass? When is it called?

Strong answer: `__post_init__` is called after `__init__` finishes. It's where you put validation or derived-field computation that depends on the initialized values. Example: `ConsumableDocument.__post_init__` computes `mime_type` by reading the file with `python-magic` after the `original_file` path is set. Reference: Module 01.

---

## Django ORM

**Q6:** What is an N+1 query and how do you detect one?

Strong answer: N+1 is one query for the list and one query per item for a related object — N queries plus the original 1. Detect by counting queries: enable `DEBUG=True` and check `len(connection.queries)`, or use `django_assert_num_queries` in tests. Fix with `select_related` (FK/OneToOne) or `prefetch_related` (M2M/reverse FK). Reference: Module 03.

---

**Q7:** What is the difference between `select_related` and `prefetch_related`?

Strong answer: `select_related` generates a SQL JOIN — one query with the related table joined. Used for FK and OneToOne fields. `prefetch_related` makes a second query and joins in Python. Used for M2M and reverse FK. Using `select_related` on an M2M is silently ignored. Reference: Module 03.

---

**Q8:** What is `transaction.atomic()` and what does it guarantee?

Strong answer: `transaction.atomic()` wraps a block of code in a database transaction. Either all DB operations inside the block commit together, or none do (if an exception is raised, the transaction rolls back). It guarantees atomicity at the database level, not at the filesystem level — file operations inside the block are not rolled back if the transaction fails. Reference: Module 04.

---

**Q9:** What is `transaction.on_commit()` and when would you use it?

Strong answer: `transaction.on_commit(callback)` registers a callback that runs only after the current transaction commits. If the transaction rolls back, the callback is discarded. Use it to dispatch Celery tasks that depend on newly created data — dispatching inside the transaction can cause the worker to query for data that hasn't committed yet. Reference: Module 04.

---

**Q10:** Explain Django signals. What are their risks?

Strong answer: Signals are a publish-subscribe mechanism. `post_save`, `pre_delete`, etc. fire on model events. Receivers are registered with `@receiver(post_save, sender=Document)`. Risks: "action at a distance" (a `document.save()` triggers 3 handlers invisibly), ordering dependency, and difficulty testing (signals fire on any save, not just in signal-specific tests). Reference: Module 04.

---

**Q11:** What is the difference between `Document.objects` and `Document.global_objects` in this codebase?

Strong answer: `Document.objects` is a soft-delete-aware manager that excludes documents with `deleted_at` set (documents in trash). `Document.global_objects` returns all documents regardless of soft-delete state. Use `global_objects` in admin or cleanup code that must see trashed documents. Using `objects` in trash-management code silently excludes the items you're trying to manage. Reference: Module 04 (pattern #14).

---

**Q12:** What is `defer()` and `only()` in ORM queries? When would you use each?

Strong answer: `only("field_a", "field_b")` loads only the specified fields; all others are deferred (require a second query if accessed). `defer("field_a")` is the inverse — load everything except the listed fields. Use `only()` for known read patterns where you need a small subset of fields (metadata cache validation). Use `defer("content")` on the document model to avoid loading multi-KB OCR text for list views. Reference: Module 05.

---

## Django REST Framework

**Q13:** What are the three phases of DRF serializer validation?

Strong answer: (1) Field-level `to_internal_value()` — type coercion and basic validation. (2) Field-level `validate_<name>()` — field-specific custom rules. (3) Serializer-level `validate()` — cross-field validation. After all phases pass, `validated_data` contains only valid, coerced values. Reference: Module 03.

---

**Q14:** What is the difference between `is_valid()` and `is_valid(raise_exception=True)`?

Strong answer: `is_valid()` returns `False` on failure and populates `serializer.errors`. Without `raise_exception=True`, execution continues after a failed validation — you must check the return value. `raise_exception=True` raises `ValidationError` immediately. In ViewSets, always use `raise_exception=True` to ensure failures result in a 400 response. Reference: Module 04.

---

**Q15:** How does DRF handle PATCH vs POST serializers? What is `partial=True`?

Strong answer: PATCH maps to `partial=True` on the serializer. With `partial=True`, required fields are not validated if absent from the request — only provided fields are validated and saved. POST maps to `partial=False` (default). `partial=True` on a POST request would allow required fields to be omitted — a common bug. Reference: Module 03.

---

**Q16:** What is `SerializerMethodField` and when would you use it?

Strong answer: `SerializerMethodField` is a read-only field that calls a method on the serializer to compute its value. The method name is `get_<field_name>` by convention, or can be specified explicitly. Use for computed values (file size, document count, derived permissions) that aren't direct model fields. The method receives the object being serialized. Reference: Module 03.

---

## Permissions and Security

**Q17:** What is IDOR and how does this codebase prevent it?

Strong answer: Insecure Direct Object Reference — an attacker accesses resources by guessing or incrementing IDs. The defense is filtering at `get_queryset()`: `Document.objects.filter(owner=request.user)` or guardian's `get_objects_for_user(...)`. `get_object()` in DRF chains through `get_queryset()` before doing the PK lookup. Using `Document.objects.get(pk=pk)` directly bypasses the filter and is the vulnerability. Reference: Module 03.

---

**Q18:** What is the difference between model-level and object-level permissions in Django?

Strong answer: Model-level: `user.has_perm("documents.view_document")` — can this user view any document? Granted via Django's `Permission` model to users or groups. Object-level: `user.has_perm("documents.view_document", document)` — can this user view this specific document? Granted via django-guardian's `UserObjectPermission` or `GroupObjectPermission` rows. This codebase uses both: model permissions for global admin operations, object permissions for per-document access. Reference: Module 03.

---

**Q19:** What is the ownership bypass in this codebase's permission system?

Strong answer: `PaperlessObjectPermissions.has_object_permission()` checks `obj.owner == request.user` before checking guardian rows. If the user is the owner, they have full permissions without needing explicit guardian rows. This avoids creating N guardian rows for N documents a user creates. Reference: Module 03, Module 04.

---

**Q20:** How does HMAC signing of Celery tasks prevent malicious task execution?

Strong answer: Celery task payloads are serialized with pickle. Pickle deserialization executes arbitrary Python — a tampered payload is code execution. The codebase prepends an HMAC-SHA256 signature to the payload. On deserialization, the signature is verified against `settings.SECRET_KEY` before unpickling. If the signature doesn't match, the task is rejected. Uses `hmac.compare_digest` (constant-time) to prevent timing attacks. Reference: Module 01, Module 04.

---

## Celery and Async

**Q21:** What is `bind=True` on a Celery task? What does it enable?

Strong answer: `bind=True` makes the task a bound method — the first argument is `self` (the task instance). This enables accessing `self.request` (task metadata, retry count), calling `self.retry()`, and accessing `self.app`. The `consume_file` task uses `bind=True` to access the task context for progress reporting via `ProgressManager`. Reference: Module 01.

---

**Q22:** What is the `before_task_publish` Celery signal and why does this codebase use it?

Strong answer: `before_task_publish` fires in the publishing process (the Django web process) just before the task is sent to the broker. This codebase creates a `PaperlessTask` record here, while the task ID and kwargs are available. Creating the record in `task_prerun` (which fires in the worker) would miss the input data (what file was being consumed) and would leave a window where the task exists in the queue but has no DB record. Reference: Module 06.

---

**Q23:** Why does the Celery worker call `close_pool()` on DB connections at startup?

Strong answer: The Django process that spawns Celery workers may have open DB connections from before the fork. Child processes inherit the parent's file descriptors, including DB connections. If multiple children share a connection, concurrent queries corrupt each other. Closing the pool after fork ensures each child process creates its own fresh connections. Reference: Module 06 (Kata 10).

---

## Angular and TypeScript

**Q24:** What is the difference between `Default` and `OnPush` change detection in Angular?

Strong answer: `Default`: Angular checks the entire component tree after any event, timer, or async operation. `OnPush`: Angular only checks the component when its inputs change (by reference) or when it explicitly marks itself as dirty. `OnPush` prevents unnecessary re-renders of components whose data hasn't changed. Most list row components should use `OnPush`. Reference: Module 02.

---

**Q25:** What is the `takeUntil` pattern in RxJS? Why is it important?

Strong answer: `takeUntil(destroy$)` unsubscribes from an observable when `destroy$` emits. `destroy$` is a `Subject` that emits in `ngOnDestroy`. Without `takeUntil`, subscriptions persist after the component is destroyed, causing memory leaks and "ExpressionChangedAfterItHasBeenCheckedError" errors. The pattern is: declare `destroy$ = new Subject<void>()`, subscribe with `.pipe(takeUntil(this.destroy$))`, and call `this.destroy$.next(); this.destroy$.complete()` in `ngOnDestroy`. Reference: Module 02.

---

**Q26:** What is `shareReplay(1)` and why does the service cache use it?

Strong answer: `shareReplay(1)` multicasts an observable and caches the last emission. Subsequent subscribers receive the cached value immediately, without re-executing the HTTP call. Without `shareReplay`, two components subscribing to `tagService.listAll()` would make two HTTP requests. With it, the second subscriber gets the cached result. The cache is cleared by calling `clearCache()` which replaces the observable with a new one (the cached observable is abandoned). Reference: Module 02.

---

**Q27:** What is a `BehaviorSubject` and how does it differ from a `Subject`?

Strong answer: `Subject` emits values only to subscribers that are subscribed when the emission occurs. `BehaviorSubject` stores the last emitted value and immediately emits it to any new subscriber. Use `BehaviorSubject` for state that has a current value (the current list of documents, the current filter). Use `Subject` for events (user clicked, task completed). Reference: Module 02.

---

**Q28:** What is structural typing in TypeScript?

Strong answer: TypeScript uses structural typing — compatibility is determined by the shape of the type (its fields and their types), not the nominal type name. A class or interface is compatible with another if it has at least the required fields. This differs from Java/C# nominal typing where you must explicitly declare `implements`. The implication: a function that expects `ObjectWithPermissions` accepts any object that has the `permissions` field, regardless of its declared type. Reference: Module 01.

---

## Architecture

**Q29:** Explain the consumption pipeline architecture. What happens between a file being dropped in the consume folder and the document appearing in the UI?

Strong answer: File watcher detects the file → dispatches `consume_file` Celery task with `ConsumableDocument` → task runs plugin chain: preflight checks, ASN check, barcode scanning, workflow triggers → `ConsumerPlugin` runs MIME detection, OCR/parsing, creates DB record in `transaction.atomic()` → post-save signal fires: `add_inbox_tags`, `set_correspondent`, `set_document_type`, `set_tags` → `WorkflowTrigger.DOCUMENT_ADDED` workflows run → WebSocket message sent to frontend → Angular refreshes document list. Reference: Module 03, Module 04.

---

**Q30:** What is the difference between the `default` cache and the `read-cache` in this codebase?

Strong answer: Both use Redis but with different key prefixes and (optionally) different Redis instances. `default` is for application-level caching: suggestion cache, metadata cache, thumbnail timestamps. `read-cache` is for the cachalot ORM query cache (when enabled) and the `StoredLRUCache` stem cache. Separating them means flushing the application cache doesn't affect the query cache, and vice versa. Reference: Module 04.

---

**Q31:** What is the "fail-closed" design principle? Give two examples from this codebase.

Strong answer: Fail-closed means the default on unexpected input is rejection, not acceptance. Examples: (1) unknown MIME type → `UNSUPPORTED_TYPE` error (don't process unknown files); (2) duplicate checksum → `DOCUMENT_ALREADY_EXISTS` rejection, but only when `PAPERLESS_CONSUMER_DELETE_DUPLICATES` is enabled. The default is off, which makes this a good counter-example of a fail-*open* default, so a top answer points that out; (3) workflow template error → log and skip, use original value (don't crash the pipeline for one bad template). Reference: Module 04.

---

**Q32:** What is the sanity checker and why does it exist?

Strong answer: The sanity checker detects inconsistencies between the database and the file system. It exists because the filesystem is not transactional. The consumer copies files *inside* its `transaction.atomic()` block, so a rollback can leave orphan files with no row. Later renames by `update_filename_and_move_files` only log on failure, which can leave a row pointing at the wrong path. The sanity checker is the compensating mechanism: it periodically checks that every DB record has a corresponding file and every file has a DB record. Reference: Module 04.

---

## Testing

**Q33:** Why don't `transaction.on_commit()` callbacks run in Django unit tests?

Strong answer: Django's test runner wraps each test in a transaction that is rolled back after the test. `on_commit` callbacks are queued to run after the transaction commits. Since the test transaction never commits (it rolls back), the callbacks never run. To test `on_commit` behavior, use `@pytest.mark.django_db(transaction=True)` which creates a real transaction that commits. Reference: Module 05.

---

**Q34:** Why should you patch the name where it's used, not where it's defined?

Strong answer: `mock.patch("documents.consumer.magic.from_file")` replaces the `magic.from_file` name in the `documents.consumer` module's namespace. `mock.patch("magic.magic.from_file")` replaces it in the `magic` library's namespace. The `documents.consumer` module's local reference is unchanged. When `consumer.py` calls `magic.from_file(...)`, it uses its own reference to `magic`, not the original `magic.magic.from_file`. Reference: Module 05.

---

**Q35:** What is Factory Boy and why use it instead of `Model.objects.create()`?

Strong answer: Factory Boy creates model instances with sensible defaults. Instead of specifying every required field in every test (`Document.objects.create(title="test", checksum="abc123", content="...", created=datetime.now(), ...)`), you call `DocumentFactory()` and override only the fields relevant to the test. This reduces test noise and makes tests resilient to new required fields (you add the default to the factory once, not to every test). Reference: Module 05.

---

## Open-Ended / Behavioral

**Q36:** Tell me about a time you found and fixed a performance bug. What was the process?

Strong answer structure: identified symptom (slow endpoint), measured (query count, response time), found root cause (N+1, unbounded query, CPU work in request path), proposed fix, verified with a query-count test, deployed. The answer should be specific and demonstrate systematic reasoning, not luck.

---

**Q37:** How would you approach reviewing a 500-line PR from a junior engineer?

Strong answer: Start with the PR description to understand the problem and solution. Read the tests first (they tell you what the code is supposed to do). Read the core change (the interesting logic). Use the comment taxonomy (blocking/suggestion/nit). Check the security checklist items relevant to the change. Give one round of complete feedback, not incremental drips. Write specific, actionable comments. Reference: Module 07.

---

**Q38:** Describe a technical decision you made that you later regretted. What did you learn?

Strong answer: Concrete example. Shows self-awareness about trade-offs. Demonstrates learning (the engineer approaches similar decisions differently now). The strongest answers describe a situation where they understood the trade-off at the time but underestimated one side.

---

**Q39:** How do you decide whether to use a database index?

Strong answer: Indexes speed reads and slow writes. Add an index when: (1) the column appears in a `WHERE`, `ORDER BY`, or `JOIN ON` clause, (2) the table has more than 10,000 rows, (3) the query is on a hot path (runs frequently). Don't index: low-cardinality columns (boolean fields), write-heavy tables where the write overhead exceeds the read benefit, or small tables where a full table scan is faster than an index lookup.

---

**Q40:** What is the difference between a soft delete and a hard delete? When would you use each?

Strong answer: Hard delete removes the row. Soft delete sets a `deleted_at` timestamp; the row remains. Use soft delete when: data recovery is important (user accidentally deletes), there are audit requirements (who deleted it and when), or dependent records (audit logs, comments) would become orphaned. Use hard delete when: storage cost matters, there's no recovery path, and dependent records should also be deleted. The `django-soft-delete` pattern in this codebase: `Document.objects` excludes soft-deleted rows; `Document.global_objects` includes them. Reference: Module 03.

---

**Q41-50: Stack-Specific Questions**

**Q41:** What is Granian and why does this codebase use it instead of Gunicorn?

Granian is an ASGI server written in Rust with uvloop. It handles both WSGI and ASGI (via `ProtocolTypeRouter`). The codebase uses Django Channels for WebSockets, which requires ASGI. Gunicorn supports ASGI with Uvicorn workers but is less performant. Granian's Rust implementation has lower per-request overhead.

**Q42:** What is `ProtocolTypeRouter` in Django Channels?

Routes requests to different ASGI handlers based on the connection protocol. HTTP requests go to Django's standard WSGI application (wrapped as ASGI). WebSocket connections go to the `StatusConsumer`. Other protocols can be added.

**Q43:** What is Tantivy?

A full-text search library written in Rust with Python bindings. Maintains an inverted index on disk. Used instead of PostgreSQL's `tsvector` full-text search for better performance and more control over the search algorithm.

**Q44:** What is `django-cachalot`?

An ORM query caching library. Intercepts Django ORM queries, caches results in Redis, and invalidates the cache when the relevant tables change. Disabled by default in this codebase (`PAPERLESS_DB_READ_CACHE_ENABLED=no`) because it's only beneficial for read-heavy, low-write workloads.

**Q45:** What is `django-guardian`?

Object-level permissions for Django. The standard Django permission system is model-level (can this user view any document?). Guardian adds per-object permissions (can this user view this specific document?) via `UserObjectPermission` and `GroupObjectPermission` tables.

**Q46:** What is `django-allauth`?

Authentication library with support for MFA (TOTP), social login, email verification, and password reset. Paperless-ngx uses it for user authentication. The MFA feature guards admin access.

**Q47:** What is `django-soft-delete`?

Adds a `deleted_at` field and a filtered manager to models. `SoftDeleteModel` provides `delete()` (soft), `hard_delete()` (actual removal), and `restore()`. The default manager filters out soft-deleted rows.

**Q48:** What is `drf-spectacular`?

Generates OpenAPI 3 documentation from DRF serializers and views. The schema is generated at `/api/schema/` and served by `drf-spectacular-sidecar`. Serializer fields and viewset actions map to OpenAPI operations automatically.

**Q49:** What is `ruff` and what does it replace?

A fast Python linter written in Rust. In this codebase, it replaces `flake8`, `isort`, and `pyupgrade`. It runs in a fraction of the time of the tools it replaces. Configuration in `pyproject.toml` under `[tool.ruff]`.

**Q50:** What is `uv` and how does it differ from `pip`?

`uv` is a fast Python package manager written in Rust. It resolves dependencies from `pyproject.toml` and writes a `uv.lock` file for reproducible installs. `uv sync --dev` installs all dev dependencies. It supports `uv.sources` for platform-specific packages (e.g., `torch` wheels for CPU vs. GPU). Much faster than `pip` for large dependency graphs.
