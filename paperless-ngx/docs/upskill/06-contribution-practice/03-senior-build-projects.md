# Senior Build Projects

## Project 1: Permission Consistency Harness

Problem: visibility logic exists in DB querysets, search, serializers, and websockets. Product value: reduce private-document leak risk. Design checklist: matrix owner/granted/group/unowned/forbidden. Architecture decisions: shared fixtures vs helper abstractions. Likely files: [`permissions.py`](../../../src/documents/permissions.py#L28-L52), [`filters.py`](../../../src/documents/filters.py#L950-L961), [`_query.py`](../../../src/documents/search/_query.py#L416-L442), [`consumers.py`](../../../src/paperless/consumers.py#L23-L62). Migration: tests first, refactor second. Test/security/perf plan: API/search/websocket tests; measure query counts. Rollout: test-only PRs first. Open questions: should unowned remain visible everywhere? Stretch: property-based visibility tests.

## Project 2: Workflow Side-Effect Outbox RFC

Problem: workflow emails/webhooks can partially fail. Product value: reliable automation. Design checklist: durable outbox schema, retry policy, idempotency key, error visibility. Files: workflow models [`models.py`](../../../src/documents/models.py#L1556-L1886), serializers [`serialisers.py`](../../../src/documents/serialisers.py#L3009-L3165), tasks. Migration: add table without changing behavior, then route one action type. Test plan: worker retry and failure rows. Security: redact payloads. Performance: batch delivery. Rollback: disable dispatcher.

## Project 3: Upload Resource Limits And Cleanup

Problem: upload validation reads full file and scratch cleanup paths need confidence. Value: stability under large uploads. Files: [`PostDocumentSerializer`](../../../src/documents/serialisers.py#L2160-L2178), [`PostDocumentView`](../../../src/documents/views.py#L3117-L3158), consumer tests. Migration: measure, add tests, add settings if needed. Security: reject dangerous files clearly. Rollout: warning/log first if behavior change is risky.

## Project 4: Search Index Consistency Improvements

Problem: DB/search divergence can confuse users or leak visibility. Value: trustworthy search. Files: [`bulk_update_documents`](../../../src/documents/tasks.py#L252-L275), [`TantivyBackend`](../../../src/documents/search/_backend.py#L238-L249). Plan: audit update/remove events, add consistency tests, add repair command if missing. Rollback: test-only and management-command-first PRs.

## Project 5: Mail Ingestion Idempotency Hardening

Problem: processed mail duplicate check is code-level. Value: reduce duplicate documents from external mail. Files: [`ProcessedMail`](../../../src/paperless_mail/models.py#L316-L350), [`mail.py`](../../../src/paperless_mail/mail.py#L689-L697). Migration: detect duplicates, clean data, add constraint if accepted. Security: avoid logging message contents. Rollback: keep code check if constraint rejected.

## Project 6: Frontend API Contract Typing

Problem: some frontend API methods rely on flexible `any`. Value: safer cross-layer changes. Files: [`DocumentService`](../../../src-ui/src/app/services/rest/document.service.ts#L334-L456), data interfaces. Plan: type one endpoint family at a time; keep compatibility. Tests: existing URL contract specs. Rollback: types-only revert.

## Project 7: Compatibility Retirement Plan

Problem: v9/deprecated behavior adds cognitive and test load. Value: simpler API evolution. Files: [`TasksViewSet`](../../../src/documents/views.py#L4076-L4141), [`BulkEditSerializer`](../../../src/documents/serialisers.py#L1696-L1715), [`DocumentFilterSet`](../../../src/documents/filters.py#L798-L809). Plan: RFC, telemetry/support check, tests, release note, staged removal. Rollback: keep compatibility shims.
