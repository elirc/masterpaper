# Framework Mental Models

## Django

Concept: Django models define durable state and relationships. Querysets are lazy contracts that can be filtered, annotated, prefetched, and evaluated later.

Real code: `Document` owns core fields and relationships in [`models.py`](../../../src/documents/models.py#L157-L230). `DocumentViewSet.get_queryset` constructs a lazy queryset with annotations and prefetches in [`views.py`](../../../src/documents/views.py#L1035-L1066).

Failure modes:

- Calling `.all()` too early and filtering in Python.
- Adding serializer fields that cause N+1 queries because the queryset was not updated.
- Confusing model validation with API serializer validation.

Drill: identify every `select_related` and `prefetch_related` in `DocumentViewSet.get_queryset`; explain which serializer field each protects.

## Django REST Framework

Concept: DRF separates transport, validation, authorization, serialization, filtering, and response rendering. A viewset is not the domain model; it is the HTTP boundary.

Real code: `DocumentViewSet` declares permission and filter backends in [`views.py`](../../../src/documents/views.py#L943-L962). `PostDocumentSerializer` validates upload fields in [`serialisers.py`](../../../src/documents/serialisers.py#L2088-L2178).

Failure modes:

- Putting permission checks only in the UI.
- Trusting primary keys in serializers without checking visibility.
- Adding endpoints without considering list vs detail permission behavior.

Drill: for `PostDocumentView`, mark transport parsing, permission check, validation, side effect, and response.

## Celery

Concept: Celery runs work outside the request/response lifecycle. Arguments cross a serialization boundary; results and progress need explicit persistence or messages.

Real code: Celery uses signed-pickle serialization in [`paperless/celery.py`](../../../src/paperless/celery.py#L13-L55), is configured from Django settings in [`paperless/celery.py`](../../../src/paperless/celery.py#L57-L66), and tasks are defined with `@shared_task` in [`documents/tasks.py`](../../../src/documents/tasks.py#L80-L91).

Failure modes:

- Passing unserializable or unsafe objects.
- Assuming task dispatch means task completion.
- Forgetting idempotency for retries or duplicate dispatch.

Drill: compare `train_classifier` and `consume_file`; which one is safer to retry and why?

## Django Channels

Concept: Channels provides long-lived websocket connections and group broadcasts. Because a group can contain many users, payload filtering matters.

Real code: `StatusConsumer.connect` adds authenticated sockets to `status_updates` in [`consumers.py`](../../../src/paperless/consumers.py#L36-L41). Each status/update message is filtered through `_can_view` in [`consumers.py`](../../../src/paperless/consumers.py#L23-L62).

Failure modes:

- Broadcasting private document state to every connected user.
- Duplicating permission logic differently in frontend and backend.
- Treating websocket messages as durable events.

Drill: explain why `documents_deleted` is sent to all authenticated users while `status_update` is filtered.

## Angular

Concept: Angular components own presentation and interaction; services own API communication and shared state. Guards improve UX but the backend remains authoritative.

Real code: document routes require `PermissionsGuard` in [`app-routing.module.ts`](../../../src-ui/src/app/app-routing.module.ts#L43-L78). `DocumentService` owns document API URLs in [`document.service.ts`](../../../src-ui/src/app/services/rest/document.service.ts#L80-L120). Upload UI state lives in [`UploadDocumentsService`](../../../src-ui/src/app/services/upload-documents.service.ts#L19-L60).

Failure modes:

- Duplicating API URL strings in components.
- Treating route guards as security.
- Coupling component state directly to backend database details.

Drill: pick a component that calls `DocumentService`; explain what belongs in the component vs service.

## Tantivy Search

Concept: The database is the source of truth, but Tantivy is an optimized read model for full-text search. It must be kept consistent enough and permission-aware.

Real code: `UnifiedSearchViewSet` switches to Tantivy when search params are present in [`views.py`](../../../src/documents/views.py#L2233-L2259). Permission filtering is encoded into the query in [`_query.py`](../../../src/documents/search/_query.py#L416-L442). Bulk indexing uses [`batch_update`](../../../src/documents/search/_backend.py#L814-L831).

Failure modes:

- Search results showing documents a user cannot view.
- Index drift after bulk edit or delete.
- Expecting database collation and Tantivy text sorting to match.

Drill: explain why `bulk_update_documents` updates caches, signals, DB-derived search, and AI index in [`tasks.py`](../../../src/documents/tasks.py#L252-L275).
