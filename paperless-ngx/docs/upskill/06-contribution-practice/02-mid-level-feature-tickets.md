# Mid-Level Feature Tickets

Each ticket crosses layers and requires design notes before implementation.

## Ticket 1: Add A Document Retention Date

Scope: model field, migration, serializer, filters, UI display, tests. Anchors: [`Document`](../../../src/documents/models.py#L157-L230), [`DocumentSerializer`](../../../src/documents/serialisers.py#L989-L1075), [`DocumentFilterSet`](../../../src/documents/filters.py#L776-L850). Risk: migration defaults and trash/workflow interactions. Rollback: field nullable, UI hidden behind serializer field until stable.

## Ticket 2: Add Task Owner Filter In UI

Scope: task API filter use, Angular tasks component, tests. Anchors: [`TasksViewSet`](../../../src/documents/views.py#L4055-L4240), `src-ui/src/app/components/admin/tasks/tasks.component.ts:149`. Risk: exposing owner filter to users who cannot view all tasks. Rollback: UI-only revert.

## Ticket 3: Improve Upload Size Feedback

Scope: serializer validation, frontend upload error mapping, docs/tests. Anchors: [`validate_document`](../../../src/documents/serialisers.py#L2160-L2178), [`UploadDocumentsService`](../../../src-ui/src/app/services/upload-documents.service.ts#L44-L59). Risk: breaking large-file users. Rollback: keep warning-only first.

## Ticket 4: Add Share Bundle Expiration UI Hint

Scope: share bundle model/API/UI dialog/tests. Anchors: [`ShareLinkBundle`](../../../src/documents/models.py#L928-L960), [`SharedLinkView`](../../../src/documents/views.py#L4426-L4454). Risk: timezone display. Rollback: frontend only if API already has field.

## Ticket 5: Workflow Webhook Delivery Status

Scope: model/status table or logs, worker action path, UI display, tests. Anchors: workflow action serializer [`serialisers.py`](../../../src/documents/serialisers.py#L3023-L3045). Risk: schema and privacy of error bodies. Rollback: log-only MVP.

## Ticket 6: Search Permission Consistency Test Suite

Scope: backend search tests across owner/grant/unowned/forbidden. Anchors: [`_query.py`](../../../src/documents/search/_query.py#L416-L442), [`permissions.py`](../../../src/documents/permissions.py#L166-L204). Risk: flaky index isolation. Rollback: tests only.

## Ticket 7: Add Processed Mail Unique Constraint Investigation

Scope: design note, migration plan, tests, maybe constraint. Anchors: [`ProcessedMail`](../../../src/paperless_mail/models.py#L316-L350), [`mail.py`](../../../src/paperless_mail/mail.py#L689-L697). Risk: existing duplicate rows in user databases. Rollback: start with management check before migration.

## Ticket 8: Type Bulk Edit Arguments In Frontend

Scope: TypeScript types, service tests, callers. Anchors: [`DocumentService.bulkEdit`](../../../src-ui/src/app/services/rest/document.service.ts#L334-L343), [`BulkEditSerializer`](../../../src/documents/serialisers.py#L1696-L1784). Risk: too narrow for existing methods. Rollback: type one method at a time.

## Ticket 9: Add Websocket Reconnect Strategy

Scope: `WebsocketStatusService`, tests, UX behavior. Anchors: [`connect`](../../../src-ui/src/app/services/websocket-status.service.ts#L163-L204). Risk: duplicate events and reconnect storms. Rollback: feature flag or conservative retry.

## Ticket 10: Add Targeted Query Count Test For Document List

Scope: backend tests around `DocumentViewSet.get_queryset`. Anchors: [`views.py`](../../../src/documents/views.py#L1035-L1066). Risk: brittle counts across DBs. Rollback: assert upper bound or use explanatory test.

## Ticket 11: Safer Mail Account Test Timeout UX

Scope: backend timeout config, API error, frontend display. Anchors: [`MailAccountViewSet.test`](../../../src/paperless_mail/views.py#L86-L155), [`mail.py`](../../../src/paperless_mail/mail.py#L540-L575). Risk: provider-specific behavior. Rollback: log-only improvement.

## Ticket 12: Compatibility Deprecation Inventory

Scope: tests/docs/design note for v9 tasks and deprecated filters. Anchors: [`TasksViewSet`](../../../src/documents/views.py#L4076-L4141), [`DocumentFilterSet`](../../../src/documents/filters.py#L798-L809). Risk: maintainer policy. Rollback: inventory only.
