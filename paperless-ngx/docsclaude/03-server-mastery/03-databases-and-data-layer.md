# Databases and the Data Layer

**Reference:** [Django ORM: QuerySets](https://docs.djangoproject.com/en/5.2/ref/models/querysets/), [Django: select_related and prefetch_related](https://docs.djangoproject.com/en/5.2/ref/models/querysets/#select-related)

---

## The Data Model

The core Django models in [src/documents/models.py](../../src/documents/models.py):

```
Document
├── correspondent (FK → Correspondent)
├── document_type (FK → DocumentType)
├── storage_path (FK → StoragePath)
├── tags (M2M → Tag)
├── custom_fields (reverse relation via CustomFieldInstance)
├── root_document (self-FK → Document, for versioning)
└── notes (reverse relation via Note)

Correspondent, DocumentType, StoragePath
└── inherits from MatchingModel
    └── inherits from ModelWithOwner

Tag
└── inherits from MatchingModel, TreeNodeModel (hierarchical tags)
```

`MatchingModel` adds `name`, `match`, `matching_algorithm`, and `is_insensitive` — the fields that control auto-assignment during consumption.

`ModelWithOwner` adds `owner: ForeignKey(User, null=True)`. Objects without an owner are accessible to all users; objects with an owner are subject to per-user permission checks.

---

## The N+1 Problem and How the Codebase Avoids It

The N+1 query problem: you fetch a list of N objects, then make one query per object to fetch a related field. Result: N+1 database queries for what should be 2.

Example without prefetching:
```python
# N+1 — each doc.correspondent triggers a new SELECT
docs = Document.objects.all()[:25]
for doc in docs:
    print(doc.correspondent.name)  # one query per doc
```

The fix is `select_related` (for FK/OneToOne) or `prefetch_related` (for M2M or reverse FK):

```python
# 2 queries total
docs = Document.objects.select_related(
    "correspondent", "document_type", "storage_path"
).prefetch_related("tags")[:25]
for doc in docs:
    print(doc.correspondent.name)  # no extra query
```

Search for `select_related` and `prefetch_related` in [src/documents/views.py](../../src/documents/views.py) — the `get_queryset()` methods use them heavily.

---

## The `BulkPermissionMixin` Is Also N+1 Defense

Object-level permissions (via django-guardian) are stored in separate join tables. Without prefetching, each document serialization fetches permissions separately. The `BulkPermissionMixin` solves this with one bulk query — covered in the HTTP handlers module.

---

## Transactions and Atomicity

The `consumer.py` wraps the document save in `transaction.atomic()`:
```python
with transaction.atomic():
    document = self._store(text=text, date=date, ...)
```

`transaction.atomic()` creates a savepoint (or starts a new transaction if none is active). If any exception is raised inside the block, the entire block's changes are rolled back. The document save and all related writes (tags, custom fields, permissions) either all succeed or all fail.

**What atomicity does NOT protect:**
- File system operations: the file is already copied before the transaction. If the DB save fails, the file is left on disk. The sanity checker (`sanity_checker.py`) detects and cleans up orphaned files.
- Side effects in Django signals: if a signal handler is connected to `post_save` and runs inside the transaction, and it makes an external HTTP call, that call is not rolled back. This is a known architectural limitation.

---

## The `SoftDeleteModel` and Trash

`Document` inherits from `SoftDeleteModel` (django-soft-delete). Deleting a document sets `deleted_at` rather than removing the row. The default queryset manager filters out deleted documents.

To query all documents including deleted ones:
```python
Document.all_objects.filter(...)  # custom manager including soft-deleted
```

The trash feature exposes deleted documents at `/api/trash/`. The restore and permanent-delete operations are in [src/documents/views.py](../../src/documents/views.py) under `TrashView`.

This is a deliberate design: accidental deletions are recoverable. The trade-off is that queries must always filter by `deleted_at IS NULL`, and the database row count grows without periodic permanent-delete.

---

## GeneratedField: Database-Computed Columns

[src/documents/models.py:198-205](../../src/documents/models.py#L198-L205):
```python
content_length = models.GeneratedField(
    expression=Length("content"),
    output_field=PositiveIntegerField(default=0),
    db_persist=True,
    null=False,
    serialize=False,
)
```

`GeneratedField` (Django 5.0+) is a column whose value is always computed by the database from other columns. `db_persist=True` stores the value, allowing it to be indexed. This is faster than running `LENGTH(content)` in every query because the database computes it once on insert/update.

The comment explains the use case: "faster statistics computation." When the admin dashboard shows "total characters stored," it sums `content_length` without scanning the `content` text field.

---

## Django-Filter and the DocumentFilterSet

[src/documents/filters.py](../../src/documents/filters.py) defines `DocumentFilterSet`. This translates query parameters like `?tags__id__all=5,7` into Django ORM filters.

The `CHAR_KWARGS`, `ID_KWARGS`, `INT_KWARGS` lists at the top of `filters.py` define which filter operations are supported for each field type. For example, `correspondent__id__in=1,2,3` is allowed (in the `ID_KWARGS` list) but `correspondent__id__exact=1` is also supported.

The custom field filtering is complex: custom fields are stored as `CustomFieldInstance` objects linked to documents, and filtering by custom field value requires subqueries. Look for `CustomFieldQueryParser` in [src/documents/filters.py](../../src/documents/filters.py) to see how this is implemented.

---

## Tantivy Full-Text Search

The standard Django ORM doesn't support full-text search efficiently. Paperless-ngx uses Tantivy (a Rust-based full-text search library) via Python bindings.

When a document is created or updated, its content is indexed in Tantivy (at `DATA_DIR/index`). When a search query arrives at `UnifiedSearchViewSet`, it:
1. Queries Tantivy for matching document IDs and scores
2. Fetches those documents from the database (using the IDs)
3. Annotates each document with the Tantivy score and highlights

The `_TANTIVY_INTERSECT_THRESHOLD` constant (5,000) in views.py shows the N+1-avoidance logic: for small Tantivy result sets, use an `IN` clause; for large ones (thousands of IDs), fetch all matching documents and filter in Python. SQLite degrades with large `IN` clauses; PostgreSQL handles them efficiently.

---

## Indexes

The `Document` model has `db_index=True` on:
- `title` (text search)
- `archive_serial_number` (unique lookup)
- `version_index` (version queries)

The `content_length` generated field is indexed via `db_persist=True` (which creates an implicit index in PostgreSQL and SQLite WAL mode).

For tag filtering, the many-to-many table has compound indexes that Django creates automatically.

**Advice:** When you add a new query that filters by a non-indexed field, check `EXPLAIN ANALYZE` (PostgreSQL) or `EXPLAIN QUERY PLAN` (SQLite). Slow queries on tables with millions of rows almost always need an index.

---

## Pitfall Checklist

- **N+1 in serializers:** A serializer `SerializerMethodField` that calls `obj.tags.all()` makes one query per object. Always prefetch in `get_queryset()`, not in the serializer method.
- **`select_related` on M2M fields:** `select_related` only works for FK and OneToOne. For M2M (like `tags`), use `prefetch_related`. Using `select_related` on M2M raises an error or is silently ignored.
- **`prefetch_related` with additional filtering:** `Prefetch("tags", queryset=Tag.objects.filter(...))` — the filter applies to the prefetched set. Don't call `.filter()` on the result of a prefetch after the fact; it makes a new query.
- **Lazy evaluation of QuerySets:** `qs = Document.objects.filter(...)` does not hit the database. The query runs when you iterate `qs`, call `len(qs)`, or call `.count()`. Calling `.count()` on an already-evaluated queryset runs a second query.
- **`update_fields` in `save()`:** `document.save(update_fields=("correspondent",))` only updates the `correspondent` column. If `document.title` was also changed, the title change is silently ignored. Always pass the full list of changed fields or omit `update_fields` for full saves.
- **SoftDelete and `objects.all()`:** `Document.objects.all()` does NOT include soft-deleted documents. If you're debugging missing documents, check if they were soft-deleted. Use `Document.all_objects.all()` (or the equivalent manager) to see everything.
- **Transaction atomicity and file I/O:** Files written to disk during `transaction.atomic()` are not rolled back if the transaction fails. Always write to a temp file first, then move into the final location after a successful commit.
- **GeneratedField and Django admin:** `db_persist=True` generated fields appear as read-only in Django admin. You can't set them manually. If you add a `GeneratedField` to an existing table, Django needs a migration that adds the column.
- **`distinct()` with `order_by()`:** Filtering on M2M relations can return duplicate rows. `Document.objects.filter(tags__id__in=[1,2])` may return the same document twice (once per tag). Use `.distinct()`, but note that `distinct()` with `order_by()` on a different column requires the order-by column to be in the SELECT (PostgreSQL requirement).

---

## Drills

1. Open `get_queryset` in `UnifiedSearchViewSet` (or the base `CorrespondentViewSet` for simplicity). Find all `select_related` and `prefetch_related` calls. For each one, explain what N+1 it's preventing. How many queries would the non-prefetched version make for a page of 25 documents?

2. Find a `@property` method on `Document` that accesses a related field (like `correspondent` or `tags`). If this property is called inside a serializer for each document in a list, does it cause N+1? How would you fix it?

3. The `content_length` `GeneratedField` uses `db_persist=True`. Find where `content_length` is used in queries (search for `content_length` in `views.py` and `filters.py`). Could these queries be replaced by using `annotate(cl=Length("content"))` instead? What are the trade-offs?

4. Open the `CustomFieldQueryParser` in [src/documents/filters.py](../../src/documents/filters.py). A user filters for "custom field 5 has value greater than 100." Sketch the SQL that would be generated. Is it a JOIN, a subquery, or a different approach?

5. Look at the `SoftDeleteModel` usage. When `Document.objects.delete()` (queryset delete) is called, does it hard-delete or soft-delete? (Check django-soft-delete's QuerySet behavior.) What about `instance.delete()` (model instance delete)?
