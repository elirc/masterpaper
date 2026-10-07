# Boundaries And Layers

## Layer Map

| Layer | Owns | Must Not Own | Repo Example |
| --- | --- | --- | --- |
| UI component | presentation, interaction, form state | backend authorization, raw SQL, Celery details | routes/components under `src-ui/src/app`, guarded route in [`app-routing.module.ts`](../../../src-ui/src/app/app-routing.module.ts#L43-L78) |
| UI service | API URL construction, shared client state | component-specific layout | [`DocumentService`](../../../src-ui/src/app/services/rest/document.service.ts#L80-L120) |
| API view | HTTP parsing, permission gate, response | heavy OCR, business rules hidden from tests | [`PostDocumentView`](../../../src/documents/views.py#L3093-L3160) |
| Serializer | request/response shape, validation | filesystem writes, network calls | [`PostDocumentSerializer`](../../../src/documents/serialisers.py#L2088-L2178) |
| Domain/model | durable state, relationships, invariants | HTTP status codes, Angular concerns | [`Document`](../../../src/documents/models.py#L157-L230), [`Workflow`](../../../src/documents/models.py#L1828-L1850) |
| Worker/task | expensive side effects, retries, progress | user-facing routing | [`consume_file`](../../../src/documents/tasks.py#L123-L220) |
| Persistence/search | source-of-truth rows and derived index | deciding business permissions alone | [`TantivyBackend`](../../../src/documents/search/_backend.py#L238-L249) |
| Tests | behavior contracts and regression safety | implementation lock-in where behavior is irrelevant | pytest config in [`pyproject.toml`](../../../pyproject.toml#L279-L318) |

## Good Boundaries

- Upload endpoint validates and queues; consumption happens in Celery. See [`views.py`](../../../src/documents/views.py#L3098-L3160) and [`tasks.py`](../../../src/documents/tasks.py#L123-L220).
- Search permission filtering exists inside the search query, not only in the API queryset. See [`_query.py`](../../../src/documents/search/_query.py#L416-L442).
- Frontend `DocumentService` centralizes API URL construction instead of duplicating endpoints across components. See [`document.service.ts`](../../../src-ui/src/app/services/rest/document.service.ts#L315-L343).

## Boundary Leaks Or Watch Areas

- UI and backend duplicate websocket visibility logic: [`StatusConsumer._can_view`](../../../src/paperless/consumers.py#L23-L34) and [`WebsocketStatusService.canViewMessage`](../../../src-ui/src/app/services/websocket-status.service.ts#L208-L226). This is understandable fallback behavior, but duplicated auth semantics can drift.
- `PostDocumentSerializer.validate_document` reads the uploaded file bytes in full in [`serialisers.py`](../../../src/documents/serialisers.py#L2160-L2178). That is a validation/transport concern with memory implications.
- Workflow serializers validate webhook URLs in [`serialisers.py`](../../../src/documents/serialisers.py#L3023-L3030), but that check is syntax-only (http/https); the real egress policy runs at send time in [`webhooks.py`](../../../src/documents/workflows/webhooks.py#L71-L138) using `src/paperless/network.py` and settings at `src/paperless/settings/__init__.py:1148-1161`. Policy is split across three places, a good argument for keeping it centralized.

## Drill

Pick a proposed feature: "add a document retention policy." Assign each responsibility to UI, API, serializer, model, task, tests, and docs. Strong answers name rollback and migration concerns.
