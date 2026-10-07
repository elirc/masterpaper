# Module 03 Exercises

---

## Exercise 3.1 — Round-Trip Query Count

Write down how many database queries `GET /api/correspondents/` makes for a page of 25 correspondents, assuming:
- The correspondents have document counts annotated
- Permissions are fully loaded (`full_perms=true`)
- No prefetch optimization is applied

Then look at the actual `get_queryset()` and `get_serializer_context()` in the correspondent viewset. How many queries does the optimized version make?

**Rubric:** Unoptimized: 1 (list) + 25 (document count per correspondent) + 25*2 (user perms per correspondent + group perms per correspondent) = 76+ queries. Optimized: 1 (list with `document_count` annotation) + 2 (bulk user perms query + bulk group perms query) = 3 queries. A strong answer explains the annotate-and-bulk-fetch approach.

---

## Exercise 3.2 — N+1 Hunt

Open [src/documents/views.py](../../src/documents/views.py) and find the `UnifiedSearchViewSet.get_queryset()`. Is there a `select_related` for `correspondent`? What if a user has 50 documents each with a different correspondent — how many queries does the list endpoint make?

Then check whether there's a `correspondent` in `select_related`. If it's there, explain why. If it's not, propose the fix.

**Rubric:** A strong answer reads the actual `get_queryset()` code, counts the `select_related` fields, and correctly identifies whether `correspondent` is included. A strong answer also identifies that `correspondent` in the serializer output means it MUST be in `select_related` or the serializer will query for each document.

---

## Exercise 3.3 — Auth Attack Trace

A junior engineer writes this code in a new custom action:

```python
@action(methods=["get"], detail=True)
def download_archive(self, request, pk=None):
    doc = Document.objects.get(pk=pk)
    if doc.archive_filename:
        return FileResponse(open(settings.ARCHIVE_DIR / doc.archive_filename, "rb"))
    raise NotFound()
```

Identify the vulnerability and fix it. Explain which line causes it and what the correct call would be.

**Strong answer (grade 3):** `Document.objects.get(pk=pk)` bypasses the viewset's `get_queryset()` permission filter. The fix is `doc = self.get_object()`, which calls `get_queryset()` to get the filtered queryset and then fetches by PK, raising `Http404` if not found (not `PermissionDenied`, which avoids leaking that the document exists).

---

## Exercise 3.4 — Transaction Scope

The `consumer.py` runs `transaction.atomic()` around the document save. Django signals (`document_consumption_finished`) fire inside the transaction via `post_save`.

Scenario: A workflow action registered via `document_consumption_finished` sends an email. The email is sent. Then the transaction is rolled back (the outer `with transaction.atomic()` block raises an exception).

1. Is the email sent?
2. Is the document saved in the database?
3. Was the email a mistake to send?

**Strong answer (grade 3):** (1) Yes — the email was sent before the rollback. Network I/O is not transactional. (2) No — the rollback removes the row. (3) Yes, if the email refers to a document that doesn't exist in the DB, it's a mistake. Correct design: use Django's `transaction.on_commit()` to defer side effects until after the transaction commits. The workflow email action should use `transaction.on_commit(lambda: send_email(...))`.

---

## Exercise 3.5 — Serializer PATCH Behavior

Given this serializer:

```python
class TagSerializer(MatchingModelSerializer):
    class Meta:
        model = Tag
        fields = ["id", "name", "color", "is_inbox_tag", "owner", "matching_algorithm", "match"]
```

A `PATCH /api/tags/5/` request with body `{"color": "#ff0000"}` is received.

1. Which fields does `validated_data` contain after `is_valid()`?
2. What does `serializer.save()` call — `create()` or `update()`?
3. Is the `name` field validated against the uniqueness constraint? (Hint: the `MatchingModelSerializer.validate()` workaround.)
4. What field values are set in the database row after the update?

**Strong answer (grade 3):** (1) Only `{"color": "#ff0000"}` — PATCH only validates provided fields. (2) `update()` — instance is set, so DRF knows it's an update. (3) Name uniqueness IS checked — the workaround reads `self.instance.name` when `name` is not in the request body, so the existing name is validated against itself (which always passes). (4) Only `color` is updated — `partial=True` means `update()` only modifies provided fields.

---

## Exercise 3.6 — Open-Ended: Design a New Endpoint

Design (no need to implement) an endpoint `POST /api/documents/merge/` that merges multiple documents into one. Consider:
1. Which documents can the user merge? (Permission check)
2. What happens to the original documents?
3. What response status and body should the endpoint return?
4. Should this be synchronous (return the merged document) or async (return a task ID)?
5. What transactions are needed?

**Rubric:** A strong answer: (1) User must have `change_document` on all documents being merged. (2) Originals are soft-deleted or preserved as versions. (3) `202 Accepted` with task ID if async, or `201 Created` with the new document if sync. (4) Async — merging is CPU-bound (OCR, file manipulation). (5) Atomic: create new document + soft-delete originals in one transaction; file operations happen in Celery outside the transaction.
