# Architecture Critique

## Strong Design Choices

- Clear separation between synchronous upload and asynchronous consumption. [`PostDocumentView`](../../../src/documents/views.py#L3098-L3160) queues [`consume_file`](../../../src/documents/tasks.py#L123-L220).
- Permission checks are not only UI-level; backend list/detail/search/websocket surfaces all have visibility logic. See [`permissions.py`](../../../src/documents/permissions.py#L28-L52), [`filters.py`](../../../src/documents/filters.py#L950-L961), and [`_query.py`](../../../src/documents/search/_query.py#L416-L442).
- The document API queryset is shaped for serializer needs with annotations, `select_related`, and prefetches in [`views.py`](../../../src/documents/views.py#L1035-L1066).
- CI covers multiple Python versions and frontend shards. See [`ci-backend.yml`](../../../.github/workflows/ci-backend.yml#L80-L140) and [`ci-frontend.yml`](../../../.github/workflows/ci-frontend.yml#L136-L204).
- Celery signed-pickle adds integrity protection compared with raw pickle in [`paperless/celery.py`](../../../src/paperless/celery.py#L13-L55).

## Confirmed Risks And Tradeoffs

| Risk | Evidence | Impact | Priority |
| --- | --- | --- | --- |
| Compatibility branches add maintenance cost | v9 task behavior in [`TasksViewSet`](../../../src/documents/views.py#L4076-L4141), deprecated filters in [`DocumentFilterSet`](../../../src/documents/filters.py#L798-L809) | old behavior can become under-tested | Medium |
| Search permission denormalization can drift | query filter uses index fields in [`_query.py`](../../../src/documents/search/_query.py#L433-L442) | hidden docs could appear in search if index fields stale | High |
| Upload validation reads whole file | [`validate_document`](../../../src/documents/serialisers.py#L2160-L2178) | memory pressure for large uploads | Medium |
| Websocket permission semantics duplicated | backend [`consumers.py`](../../../src/paperless/consumers.py#L23-L34), frontend [`websocket-status.service.ts`](../../../src-ui/src/app/services/websocket-status.service.ts#L208-L226) | drift risk | Medium |
| Public share links are bearer credentials | unauthenticated view in [`views.py`](../../../src/documents/views.py#L4410-L4465) | URL leak grants access until revoked/expired | High by sensitivity, accepted by feature design |

## Hypotheses To Investigate

- Whether `ProcessedMail` should have a DB uniqueness constraint on `(rule, folder, uid)`; code checks existence in [`mail.py`](../../../src/paperless_mail/mail.py#L689-L697), but this pass did not verify constraints in migrations.
- Whether workflow webhook/email execution would benefit from an outbox table; docs inspected serializers and task hooks, not every action execution path.
- Whether upload scratch files are cleaned for every dispatch-failure path; this pass inspected creation and task pipeline but did not run failure injection.

## Three-Month Ownership Plan

1. **Harden permission consistency.** Add targeted tests proving DB list, search results, websocket status, and duplicate summaries agree for owner/granted/unowned/forbidden documents. Migration path: tests first, then refactor shared visibility helpers if duplication is confirmed harmful.
2. **Improve async side-effect observability.** For workflows and share bundles, make side-effect status explicit and user-visible. Migration path: add status fields/log rows only if maintainers agree; start with tests around current failure states.
3. **Review upload memory and scratch cleanup.** Measure large upload behavior, then consider streaming validation or size limits. Migration path: add instrumentation/tests before changing file handling.
4. **Retire or isolate compatibility paths.** Create deprecation inventory for v9 task behavior and old filters. Migration path: document supported versions, add tests, then remove only with maintainer agreement.
5. **Document contribution playbooks.** Turn recurring review comments into docs and ticket templates.

## Recommendation Test Strategy

| Recommendation | Tests First |
| --- | --- |
| Permission consistency | API list/detail/search tests, websocket tests, frontend fallback tests |
| Outbox/workflow side effects | serializer validation tests, worker retry tests, fake webhook/email failure tests |
| Upload cleanup | temp-dir failure injection, queue-dispatch exception test |
| Compatibility retirement | current v9/v10 behavior tests before deletion |

Senior lesson: critique is not "rewrite it." Good architecture review separates confirmed evidence, hypotheses, migration cost, and user risk.
