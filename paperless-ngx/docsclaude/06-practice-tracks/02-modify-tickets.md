# Modify Tickets

Each ticket describes a realistic change to the codebase. Implement the change, write tests, run the existing test suite, and verify nothing broke.

Difficulty: Easy → Medium → Hard → Expert

---

## Ticket 1 — Easy: Add `file_size` to Document API Response

**Background:** Users want to see the file size of a document in the document list. The file size is not currently stored in the database. It is computed on demand only by the per-document metadata endpoint (`get_filesize` → `original_size` in `src/documents/views.py`, ~lines 1324/1367), which is a useful reference implementation.

**Requirement:** Add a `file_size` field to `DocumentSerializer` that returns the size of the original file in bytes. Return `null` if the file does not exist on disk.

**Constraints:**
- The field must not require a database schema migration (compute it at read time)
- The list endpoint must not make additional database queries (no N+1)
- The field must be read-only

**Hints:**
- `document.source_path` is a `Path` object pointing to the original file
- `Path.stat().st_size` returns file size in bytes
- `Path.is_file()` checks if the file exists
- Use `SerializerMethodField`

**Tests to write:**
1. `GET /api/documents/{id}/` returns `file_size` as an integer when the file exists
2. `GET /api/documents/{id}/` returns `file_size: null` when the file does not exist
3. The document list endpoint (`GET /api/documents/`) does not increase query count due to the new field

---

## Ticket 2 — Easy: Add `is_starred` Filter to Document List

**Background:** Users want to filter documents by a "starred" state. The `Document` model has no `starred` field yet.

**Requirement:** Add a boolean `starred` field to the `Document` model and a `is_starred` filter to `DocumentFilterSet`.

**Constraints:**
- The field defaults to `False`
- `GET /api/documents/?is_starred=true` returns only starred documents
- The field must appear in the document serializer (readable and writable)
- Write a migration

**Tests to write:**
1. `PATCH /api/documents/{id}/` with `{"starred": true}` sets the field
2. `GET /api/documents/?is_starred=true` returns only starred documents
3. `GET /api/documents/?is_starred=false` returns only non-starred documents
4. Existing documents created without the field have `starred=False`

---

## Ticket 3 — Medium: Limit API Requests by Rate

**Background:** The document API has no general rate limiting. The only throttle configured is the `"login"` scope in `REST_FRAMEWORK["DEFAULT_THROTTLE_RATES"]` (`PAPERLESS_TOKEN_THROTTLE_RATE`, default `5/min`, `src/paperless/settings/__init__.py` ~line 164), so reuse that pattern. A user with valid credentials can make unlimited requests, creating a potential for abuse.

**Requirement:** Apply DRF's built-in throttling to the `DocumentViewSet`. Non-admin users should be limited to 100 requests per minute.

**Constraints:**
- Admin users (superusers) are exempt from rate limiting
- The throttle must apply only to the document API, not all endpoints
- Return HTTP 429 with a `Retry-After` header when throttled

**Hints:**
- DRF has `UserRateThrottle` and `AnonRateThrottle` built-in
- `throttle_classes` on a ViewSet controls which throttles apply
- The `DEFAULT_THROTTLE_RATES` setting configures rates

**Tests to write:**
1. A regular user making 101 requests receives 429 on the 101st
2. An admin user making 200 requests never receives 429
3. The 429 response includes a `Retry-After` header

---

## Ticket 4 — Medium: Add Document Tag Summary to Correspondent Detail

**Background:** The correspondent detail endpoint (`GET /api/correspondents/{id}/`) currently shows name, match, and document count. Users want to see the top 5 most common tags on documents from this correspondent.

**Requirement:** Add a `top_tags` field to `CorrespondentSerializer` that returns up to 5 tag names, ordered by frequency of appearance on documents from this correspondent.

**Constraints:**
- The computation must be done in the database (not Python-side counting)
- The field must not cause N+1 queries
- Return an empty list if there are no tags

**Hints:**
- The ORM's `annotate(count=Count("...")).order_by("-count")[:5]` pattern
- `Tag.objects.filter(documents__correspondent=correspondent)...`

**Tests to write:**
1. Correspondent with 10 documents and 3 tags — verify the correct 3 tags are returned, ordered by count
2. Correspondent with no documents — verify `top_tags` is `[]`
3. The detail endpoint does not increase query count beyond a small constant

---

## Ticket 5 — Medium: Validate Document ASN is Unique Within Owner

**Background:** Archive serial numbers (ASN) are currently unique across all users. This causes problems in multi-user setups where each user wants to maintain their own ASN numbering.

**Requirement:** Change the uniqueness constraint on `archive_serial_number` so that the combination of `(owner, archive_serial_number)` is unique (instead of just `archive_serial_number`).

**Constraints:**
- `null` ASNs must still be allowed (multiple documents can have `null`)
- The API must return a 400 error with a specific message when a user tries to create/update a document with an ASN already used by one of their documents
- Do not break existing functionality for documents with `owner=None`
- Write a migration

**Hints:**
- `UniqueConstraint(fields=["owner", "archive_serial_number"], condition=Q(archive_serial_number__isnull=False))`
- The serializer's `validate_archive_serial_number` method
- The soft-delete interaction: what happens when a document with ASN 5 is soft-deleted?

---

## Ticket 6 — Hard: Add Pagination to the Tag Autocomplete Endpoint

**Background:** The `GET /api/tags/` endpoint returns all tags in a single response. For installations with thousands of tags, this is slow and transfers too much data.

**Requirement:** Paginate `GET /api/tags/` with a default page size of 50. Add an `autocomplete` query parameter (`?autocomplete=invoice`) that filters tags by name prefix and returns all matching tags without pagination (for use in autocomplete UI components that need all results).

**Constraints:**
- The default behavior (without `?autocomplete=`) must be paginated
- With `?autocomplete=invoice`, all matching tags are returned (no pagination)
- The Angular `TagService` must be updated to handle the paginated response format
- Write both Django and Angular tests

**Angular hint:**
- `AbstractPaperlessService.list()` handles paginated responses
- `listAll()` handles unpaginated responses — update the autocomplete call to use `listAll({ name__startswith: term })`

---

## Ticket 7 — Hard: Add a `last_viewed_at` Timestamp to Documents

**Background:** Users want to see which documents they haven't looked at recently. The system currently has no concept of "last viewed."

**Requirement:** Add a `last_viewed_at` datetime field to `Document`. Update this field whenever `GET /api/documents/{id}/` is called. Expose `last_viewed_at` in the serializer. Add a `viewed_before` / `viewed_after` filter.

**Constraints:**
- `last_viewed_at` must not be updated on list requests — only on detail requests
- Only update when the requesting user is the document owner
- The update must not fail if the document DB write fails (i.e., the viewing record is best-effort)
- `last_viewed_at` is read-only in the API (not settable via PATCH)
- Write a migration

**Hints:**
- Override `retrieve()` in `DocumentViewSet`
- Use `Document.objects.filter(pk=...).update(last_viewed_at=timezone.now())` inside a `try/except` to make it best-effort
- Add `viewed_before` / `viewed_after` to `DocumentFilterSet` using `DateTimeFilter`

---

## Ticket 8 — Hard: Workflow Action: Notify via Slack

**Background:** The workflow engine supports email and webhook actions. Add a Slack notification action.

**Requirement:** Add a new `WorkflowAction.WorkflowActionType.SLACK` type that sends a message to a configured Slack webhook URL when triggered.

**Constraints:**
- The Slack URL is stored per workflow action (not a global setting)
- The message must include the document title and a link to the document in the UI
- Use `httpx` (already a transitive dependency) for the HTTP call
- The action must fail gracefully — a Slack error must not fail the workflow
- Write a migration for the new action type
- Write tests that mock the HTTP call

---

## Ticket 9 — Expert: Add Document Collections (Saved Groups)

**Background:** Users want to group documents into named collections (separate from tags, which are label-based). A collection is a user-owned set of documents with a name.

**Requirement:** Implement `DocumentCollection`:
- Model: `name`, `owner`, M2M to `Document`, `created`, `modified`
- API: full CRUD at `/api/document_collections/`
- Object-level permissions: same guardian pattern as documents
- Filtering: `GET /api/documents/?collection=5` returns documents in collection 5
- Bulk edit action: `add_to_collection` / `remove_from_collection`

**Constraints:**
- Follow the exact same permission pattern as `TagViewSet`
- The M2M relationship must appear in `DocumentSerializer` as read-only
- Adding a document to a collection must check that the user has `view_document` on the document
- Write a migration, serializer, viewset, and tests

---

## Ticket 10 — Expert: Implement Document Export API

**Background:** Users want to export all their documents as a ZIP file containing the original files and a JSON manifest.

**Requirement:** Add `POST /api/documents/export/` that:
1. Accepts a list of document IDs
2. Creates a Celery task that:
   - Verifies the user has `view_document` on each document
   - Creates a ZIP file in a temp directory containing the original files
   - Stores the ZIP file path in the `PaperlessTask` result data
3. Returns `{"task_id": "..."}` with HTTP 202
4. Add `GET /api/tasks/{task_id}/download/` that streams the ZIP file when the task is complete

**Constraints:**
- The ZIP must be cleaned up after download (or after 24 hours if not downloaded)
- Documents not owned by the requesting user must be silently excluded (not errored)
- The endpoint must limit export to 500 documents per request
- Use `zipfile.ZipFile` from the standard library
- Write tests for the happy path and for the permission exclusion
