# Good First Tickets

Each ticket is intentionally small. A maintainer might still reject it if it adds churn without clear value.

## Ticket 1: Add Upload Service Test For Duplicate Filenames

**Difficulty:** Easy  
**Estimated time:** 2-4 hours  
**Skills practiced:** Angular service tests, async state  
**Story:** As a maintainer, I want upload status behavior around duplicate filenames documented by tests so regressions are visible.  
**Why this is a good contribution:** It targets a small risk in [`UploadDocumentsService`](../../../src-ui/src/app/services/upload-documents.service.ts#L17-L60).  
**Acceptance criteria:** test covers two same-name files; no product changes.  
**Read these anchors first:** [`upload-documents.service.ts`](../../../src-ui/src/app/services/upload-documents.service.ts#L17-L60), `src-ui/src/app/services/upload-documents.service.spec.ts:43-121`.  
**Files likely touched:** `src-ui/src/app/services/upload-documents.service.spec.ts`.  
**Implementation plan:** create two `File` objects with same name, call `uploadFile`, assert current observed behavior.  
**Illustrative fake-code shape:**
```ts
// Illustrative fake code: adapt to the repo.
service.uploadFile(fileA); service.uploadFile(fileB)
```
**What could go wrong:** asserting desired behavior instead of current behavior.  
**Suggested checks:** `cd src-ui && pnpm run test -- upload-documents.service.spec.ts`.  
**Review questions:** Did this clarify a contract or just duplicate existing coverage?

## Ticket 2: Document Service Test For `fields` Parameter

Difficulty: Easy. Time: 1-2 hours. Skills: URL contract testing. Story: protect `DocumentService.get` query construction. Good contribution: small API contract near [`document.service.ts`](../../../src-ui/src/app/services/rest/document.service.ts#L196-L205). Acceptance: test asserts `full_perms`, `version`, and `fields`. Read: `src-ui/src/app/services/rest/document.service.spec.ts:397-399`. Files: service spec only. Plan: add/adjust one test. Fake code: `service.get(id, version, 'content')`. Risks: brittle test if existing coverage already sufficient. Checks: targeted Jest. Review: does it add new signal?

## Ticket 3: Add Serializer Validation Test For Invalid Custom Field Id

Difficulty: Easy. Time: 3-5 hours. Skills: DRF serializer tests. Story: invalid custom field ids should return clear validation errors. Good contribution: anchors [`validate_custom_fields`](../../../src/documents/serialisers.py#L2204-L2236). Acceptance: invalid non-integer and missing id cases covered. Read: upload serializer tests in `src/documents/tests/test_api_documents.py`. Files: backend test only. Plan: create request payload with bad `custom_fields`. Fake code: `{"custom_fields": {"abc": "x"}}`. Risks: test setup for upload file. Checks: targeted pytest. Review: is error useful to API users?

## Ticket 4: Add Websocket Permission Parity Test Note

Difficulty: Easy. Time: 2-4 hours. Skills: Channels tests. Story: backend websocket visibility should remain aligned with permission payloads. Good contribution: protects [`StatusConsumer._can_view`](../../../src/paperless/consumers.py#L23-L34). Acceptance: one additional group permission case if missing. Read: `src/paperless/tests/test_websockets.py:103-138`. Files: websocket test. Plan: create user in group, send `groups_can_view`. Risks: async test flake. Checks: targeted pytest. Review: does it prove server-side filtering?

## Ticket 5: Add Comment To A Compatibility Test

Difficulty: Easy. Time: 1 hour. Skills: maintainability. Story: clarify why v9 task behavior is tested. Good contribution: reduces accidental cleanup around [`TasksViewSet`](../../../src/documents/views.py#L4076-L4141). Acceptance: comment in test, not product code. Read: task API tests. Files: test file only. Plan: add concise comment above v9 assertion. Risks: useless comment. Checks: targeted pytest. Review: does comment explain user contract?

## Ticket 6: Add Mail Duplicate Processing Test

Difficulty: Medium. Time: 4-8 hours. Skills: mail tests, idempotency. Story: same UID/folder/rule should not process twice. Good contribution: anchors [`mail.py`](../../../src/paperless_mail/mail.py#L689-L697). Acceptance: duplicate record skips processing. Read: `src/paperless_mail/tests/test_mail.py`. Files: mail test. Plan: seed `ProcessedMail`, run handler, assert no consume call. Risks: mock setup complexity. Checks: targeted pytest. Review: is idempotency key explicit?

## Ticket 7: Add Share Bundle Failed-State View Test

Difficulty: Easy. Time: 3-5 hours. Skills: API/view tests. Story: failed bundles should return unavailable status. Good contribution: protects [`SharedLinkView`](../../../src/documents/views.py#L4444-L4454). Acceptance: failed bundle returns 503. Read: `src/documents/tests/test_share_link_bundles.py`. Files: share link bundle test. Plan: create bundle with `FAILED`, request slug. Risks: filesystem assumptions. Checks: targeted pytest. Review: covers public route safely?

## Ticket 8: Add Workflow Webhook URL Negative Test

Difficulty: Easy/Medium. Time: 3-6 hours. Skills: serializer security tests. Story: unsafe webhook URLs should be rejected. Good contribution: protects [`validate_url`](../../../src/documents/serialisers.py#L3028-L3030). Acceptance: invalid scheme/internal URL case based on current policy. Read: `src/documents/tests/test_workflows.py`. Files: workflow tests. Plan: instantiate serializer/API payload. Risks: policy may be settings-dependent. Checks: targeted pytest. Review: does test match documented policy?

## Ticket 9: Add Document Filter URL Test For Custom Field Query

Difficulty: Easy. Time: 2-4 hours. Skills: frontend URL contracts. Story: filter editor should send stable query params. Good contribution: anchors [`DocumentFilterSet`](../../../src/documents/filters.py#L830-L830) and [`listFiltered`](../../../src-ui/src/app/services/rest/document.service.ts#L173-L188). Acceptance: service test asserts param. Files: frontend service/filter spec. Risks: duplicating utility tests. Checks: Jest. Review: is this the right layer?

## Ticket 10: Improve Test Name Around Search Scores

Difficulty: Easy. Time: 1 hour. Skills: readability. Story: search score UI tests should describe thresholds. Good contribution: small clarity in `document-card-large.component.spec.ts`, related to score logic `document-card-large.component.ts:118-177`. Acceptance: rename or split test only. Risks: churn. Checks: targeted Jest. Review: did readability improve?

## Ticket 11: Add Permission Failure Test For Processed Mail Bulk Delete

Difficulty: Medium. Time: 4-6 hours. Skills: object permissions. Story: bulk delete must not delete forbidden mail records. Good contribution: anchors [`ProcessedMailViewSet.bulk_delete`](../../../src/paperless_mail/views.py#L206-L218). Acceptance: owned/granted deleted, forbidden preserved. Read: `src/paperless_mail/tests/test_api.py:638-751`. Files: mail API test. Risks: existing coverage may already cover; improve only if gap exists. Checks: targeted pytest. Review: does it prove partial behavior?

## Ticket 12: Add Task Summary Bad Days Param Test

Difficulty: Easy. Time: 2 hours. Skills: API validation. Story: invalid `days` returns 400. Good contribution: protects [`TasksViewSet.summary`](../../../src/documents/views.py#L4163-L4203). Acceptance: non-integer, zero/negative behavior tested. Files: task API tests. Risks: route/version setup. Checks: targeted pytest. Review: clear error?

## Ticket 13: Add Settings Parser Test For A New Env Edge

Difficulty: Easy/Medium. Time: 3-5 hours. Skills: config tests. Story: environment parsing should be explicit. Good contribution: settings are heavily env-driven, e.g. directories in [`settings/__init__.py`](../../../src/paperless/settings/__init__.py#L67-L112). Acceptance: one edge case in `src/paperless/tests/settings/`. Risks: global env pollution. Checks: targeted pytest. Review: test isolation?

## Ticket 14: Add Frontend Route Guard Regression Test

Difficulty: Medium. Time: 4-8 hours. Skills: Angular router tests. Story: document routes require view permission. Good contribution: anchors [`app-routing.module.ts`](../../../src-ui/src/app/app-routing.module.ts#L43-L78). Acceptance: route data includes expected permission. Files: routing/component spec. Risks: brittle route tests. Checks: Jest. Review: protects real behavior?

## Ticket 15: Add Search Rebuild Failure Documentation Test Or Note

Difficulty: Medium. Time: 4-8 hours. Skills: search backend. Story: index rebuild restores old backend on failure. Good contribution: anchors [`TantivyBackend.rebuild`](../../../src/documents/search/_backend.py#L833-L877). Acceptance: test or clear existing test improvement. Files: search tests. Risks: hard to force failure cleanly. Checks: targeted search pytest. Review: does it improve confidence without fragility?
