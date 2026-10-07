# Performance Thinking

Performance problems in web applications cluster into a small number of categories. Knowing the categories lets you diagnose a slow endpoint without profiling — you can often reason to the answer from the code.

---

## The Categories

**Category 1: N+1 queries** — the most common. One query for the list, N queries for related data. Symptom: response time scales linearly with result count.

**Category 2: Unbounded queries** — a query that returns all rows from a table. `Model.objects.all()` on a 100,000-row table returns 100,000 objects into memory. Symptom: constant high memory, slow response for any request.

**Category 3: Serialization overhead** — calling methods or properties on each object during serialization. If `Document.to_representation()` calls `document.get_effective_content()` (which computes a large string), it's expensive for every document in a list.

**Category 4: Repeated cache misses** — a cache that should be warm isn't. Either the TTL is too short, the invalidation is too aggressive, or the cache key is wrong.

**Category 5: CPU-bound work on the web worker** — OCR, image processing, ML inference. These block the web worker process and should be in Celery. Any endpoint that takes >100ms of CPU time should be async.

---

## Counting Queries Without a Profiler

The standard Django pattern for query counting in code:

```python
from django.test.utils import CaptureQueriesContext
from django.db import connection

with CaptureQueriesContext(connection) as ctx:
    response = client.get("/api/documents/")
    
print(f"{len(ctx)} queries")
for q in ctx.captured_queries:
    print(q["sql"][:200])
```

In pytest, the `django_assert_num_queries` fixture (from `pytest-django`) is cleaner:

```python
def test_document_list_query_count(admin_client, django_assert_num_queries):
    DocumentFactory.create_batch(25)
    with django_assert_num_queries(3):
        admin_client.get("/api/documents/")
```

This test fails if the endpoint makes more or fewer than 3 queries. Use it to prevent N+1 regressions: once you've fixed an N+1, write a query-count test to prevent it returning.

---

## The BulkPermissionMixin Query Math

[src/documents/views.py](../../src/documents/views.py) — `BulkPermissionMixin` collapses guardian permission queries from N*2 to 2.

Without `BulkPermissionMixin`:
- For each of 25 documents: 1 query for `UserObjectPermission` + 1 query for `GroupObjectPermission` = 50 queries
- Plus 1 query for the list = 51 queries total

With `BulkPermissionMixin`:
- 1 query for all `UserObjectPermission` rows for the user across all PKs in the page
- 1 query for all `GroupObjectPermission` rows for the user's groups across all PKs
- Plus 1 query for the list = 3 queries total

This only works because the permission resolution is moved from per-object to per-page. If a serializer field calls `get_perms(user, obj)` for each object, it bypasses the bulk fetch and reintroduces N queries.

---

## `select_related` vs `prefetch_related`

**`select_related`:** For FK and OneToOne fields. Produces a SQL JOIN. The related object is fetched in the same query. Use for single related objects.

**`prefetch_related`:** For M2M and reverse FK fields. Makes a second query and joins in Python. Use for sets of related objects.

**Common mistake:** Using `select_related` for an M2M field. Django ignores it silently and the M2M query is still deferred.

In the document API:
```python
queryset = Document.objects.select_related(
    "correspondent",
    "document_type",
    "storage_path",
    "owner",
).prefetch_related(
    "tags",
    "custom_fields",
)
```

`correspondent`, `document_type`, `storage_path`, `owner` are FK fields → `select_related`.
`tags` and `custom_fields` are M2M/reverse FK → `prefetch_related`.

---

## The `content` Field Performance Risk

`Document.content` stores the full OCR text. For a large document, this can be hundreds of kilobytes. If your API endpoint or query touches `content`, it transfers that data from the database for every document.

**Pattern: `only()` to exclude `content` by default:**

When listing documents, the content field is not shown in the list view. The queryset should use `.defer("content")` or specify the fields explicitly with `.only(...)` to avoid loading the full text.

Verify this by checking `DocumentViewSet.get_queryset()` — look for `defer("content")` or equivalent.

---

## Tantivy Search vs. Database Query

The full-text search goes through Tantivy (a Rust library), not PostgreSQL `LIKE` or `ILIKE`. Tantivy maintains an inverted index and returns document PKs.

The threshold constant:

[src/documents/views.py](../../src/documents/views.py) — `TANTIVY_INTERSECT_THRESHOLD` controls when a Tantivy result set is intersected with the database queryset vs. returned directly. Above the threshold, intersecting is cheaper (fewer DB round-trips). Below it, returning directly is cheaper.

The performance implication: for very large result sets, the search is fast (Tantivy) but the subsequent queryset filtering is a database IN clause with many PKs, which can be slow if the index isn't optimal.

---

## LLM and Classifier Performance

The `train_classifier` and `llmindex_index` tasks are long-running and CPU/memory-intensive. They run in Celery workers.

`OMP_THREAD_LIMIT=1` in settings — prevents OpenMP (used by scikit-learn) from spawning threads. Without this, each Celery worker running the classifier might spawn multiple threads, consuming all CPU. The `OMP_THREAD_LIMIT=1` limit forces scikit-learn to use one thread per worker, making parallelism explicit (through Celery workers) rather than implicit (through OpenMP threads).

For the LLM features (LlamaIndex): LLM inference can take seconds per document. The `update_document_in_llm_index` task is dispatched asynchronously. Web requests that trigger LLM processing should not wait for it.

---

## Redis Cache Performance

The suggestion cache and metadata cache add one Redis round-trip per request (for a cache hit). Redis round-trip latency is typically 0.1–1ms for localhost, 1–10ms over a LAN. For an endpoint that makes 3 cache calls, this adds 3–30ms.

For the `StoredLRUCache` (stem cache): `load()` and `save()` transfer the entire serialized cache as a Redis GET/SET. If the stem cache has grown to 10,000 entries (estimated 200-500KB), each `load()`/`save()` pair transfers 400KB-1MB. This is called once per worker startup (load) and once per document (save). For high-throughput scenarios, this serialization cost matters.

---

## The `only()` Pattern and Deferred Fields

[src/documents/caching.py:265-271](../../src/documents/caching.py#L265-L271) — `Document.objects.only("pk", "checksum", "archive_checksum", "archive_filename")` loads a document with only four fields. All other fields are deferred — accessing them triggers a second SQL query.

If you write code that accesses a deferred field inside a loop, you'll have N+1 queries:

```python
# Anti-pattern: deferred field access in a loop
docs = Document.objects.only("pk", "title")
for doc in docs:
    print(doc.content)  # deferred — one SQL query per document
```

`select_related` and `prefetch_related` do not help with deferred fields — they only help with related objects. To fix deferred field access, either add the field to `only()` or use `.values("pk", "title", "content")`.

---

## Pitfall Checklist

- **Annotating `document_count` without `GROUP BY` awareness:** `queryset.annotate(document_count=Count("documents"))` produces one SQL query with a JOIN and GROUP BY. But if you also add `.filter()` conditions that reference the M2M table, Django may produce unexpected SQL. Test with query logging enabled.
- **`prefetch_related` invalidated by `filter()`:** If you call `queryset.prefetch_related("tags").filter(tags__name="inbox")`, the filter on `tags` forces a JOIN, and the `prefetch_related` becomes redundant (or harmful — it runs the prefetch query in addition to the JOIN query). Prefetch after all filters are applied.
- **Paginating before filtering:** Applying pagination before permission filtering means page 1 might have 25 results, but only 3 are visible to the user. The visible result count varies per user. Always filter before paginating.
- **`cache.get_many` not batching:** `cache.get_many` sends one Redis command. `cache.get` in a loop sends N commands. The difference is one network round-trip vs. N. For 25 cache lookups, this is 25x the latency. Use `get_many` whenever you need multiple keys simultaneously.
- **Celery task spawn rate:** Spawning one Celery task per document in a bulk operation creates N tasks in the Redis queue. Each task adds broker overhead. Use `celery.chord` or `celery.group` to batch tasks and collect results.
- **Django ORM lazy evaluation:** `queryset = Document.objects.filter(...)` does not hit the database. It creates a lazy `QuerySet` object. The database is queried when the queryset is iterated, sliced, or evaluated with `list()`, `count()`, `exists()`, etc. This means you can accidentally evaluate the same queryset twice in a loop, doubling the queries.

---

## Drills

1. The document list endpoint makes a query for each document to fetch its tags. Write the `select_related` / `prefetch_related` change to fix this. Then use `CaptureQueriesContext` to verify the query count dropped.

2. `BulkPermissionMixin` makes 2 queries for guardian permissions for a page of 25 documents. What query does it make? (Hint: it should be a single `WHERE pk IN (...)` query.) Write the SQL you'd expect to see.

3. The `StoredLRUCache` serializes 10,000 entries as a pickle blob on every `save()`. Propose a design change that reduces the serialization cost. What are the trade-offs?

4. The suggestion cache uses `cache.get_many` to fetch three keys in one round-trip. Rewrite `get_suggestion_cache` to use three separate `cache.get` calls. How many extra Redis round-trips does this add per suggestion cache check? At 5ms per round-trip, what is the latency increase for 100 concurrent users each requesting suggestions?
