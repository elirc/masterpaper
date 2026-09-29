# Writing Tests Here

## Recipe 1: API Happy Path

Use an existing API test class near the endpoint. For document endpoints, start in `src/documents/tests/test_api_documents.py`. Assert status code, response shape, and database side effect.

Command: `uv run pytest src/documents/tests/test_api_documents.py -k <name>` (inferred).

## Recipe 2: Validation Failure

For upload MIME validation, target [`PostDocumentSerializer.validate_document`](../../../src/documents/serialisers.py#L2160-L2178). Use a small fake file and assert `400` with useful error.

## Recipe 3: Permission Failure

Create owner, other user, and unowned resource. Assert list excludes forbidden and detail/action returns forbidden. Anchor behavior to [`PaperlessObjectPermissions`](../../../src/documents/permissions.py#L28-L52) and [`ObjectOwnedOrGrantedPermissionsFilter`](../../../src/documents/filters.py#L950-L961).

## Recipe 4: Cross-Resource Rejection

For custom field document links, test `validate_documentlink_targets` through [`BulkEditSerializer`](../../../src/documents/serialisers.py#L1746-L1784) or upload custom field validation in [`serialisers.py`](../../../src/documents/serialisers.py#L2204-L2236).

## Recipe 5: Async Side Effect

Patch Celery `.apply_async` for API dispatch tests, or run task code directly for worker logic. Upload dispatch is in [`views.py`](../../../src/documents/views.py#L3149-L3158).

## Recipe 6: Search Index Behavior

Use tests under `src/documents/tests/search/`. Assert permission-filtered ids, not only matching text. Search permission lives in [`_query.py`](../../../src/documents/search/_query.py#L416-L442).

## Recipe 7: Migration/Schema Behavior

Add migration tests when default/backfill behavior matters. For generated or denormalized fields like `content_length` in [`Document`](../../../src/documents/models.py#L198-L205), include database-specific expectations where practical.

## Recipe 8: UI State

For upload state, use `HttpTestingController` patterns in `src-ui/src/app/services/upload-documents.service.spec.ts`. Assert progress, task id, and HTTP 400 failure mapping against [`UploadDocumentsService`](../../../src-ui/src/app/services/upload-documents.service.ts#L19-L60).

## Commands

- Backend targeted: `uv run pytest src/documents/tests/test_api_documents.py -k permissions`
- Backend search: `uv run pytest src/documents/tests/search/`
- Mail: `uv run pytest src/paperless_mail/tests/test_mail.py`
- Frontend targeted: `cd src-ui && pnpm run test -- document.service.spec.ts`
- E2E: `cd src-ui && pnpm exec playwright test e2e/document-list`

Commands are inferred from repo config; this documentation pass did not install dependencies or run tests.
