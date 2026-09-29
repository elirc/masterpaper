# Framework Mental Models

Angular and Django answer the same five questions every web framework answers: where do requests enter, where does state live, how is data validated, how do cross-cutting concerns hook in, and how is code organized for reuse. Learn the *questions* and you can navigate any framework.

## Angular (src-ui)

**Components render, services own state.** Look at the split: [document-list.component.ts](../../../src-ui/src/app/components/document-list/document-list.component.ts) (579 lines) renders and delegates; [document-list-view.service.ts](../../../src-ui/src/app/services/document-list-view.service.ts) (722 lines) owns filter rules, sort, pagination, and selection. React translation: services ≈ a store (Zustand/Redux slice); components ≈ your JSX + hooks. The dependency-injection idiom is the modern `inject()` function ([abstract-paperless-service.ts#L21-L23](../../../src-ui/src/app/services/rest/abstract-paperless-service.ts#L21-L23)) rather than constructor parameters.

**The service inheritance ladder** is this codebase's signature frontend pattern: `AbstractPaperlessService<T>` (generic CRUD, caching) → `AbstractNameFilterService` (name filtering) → 20+ concrete services, with [document.service.ts](../../../src-ui/src/app/services/rest/document.service.ts#L80-L160) overriding heavily because documents aren't a simple resource. React translation: this is what you'd build with a generic `useCrud<T>(resource)` hook. Watch where the abstraction *leaks*: DocumentService needs permission-aware sort fields, custom endpoints (`uploadDocument`, bulk ops), and opts out of `listAll` caching.

**Cross-cutting concerns = interceptors + guards.** CSRF token header injection ([interceptors/csrf.interceptor.ts](../../../src-ui/src/app/interceptors/csrf.interceptor.ts)), API-version header ([api-version.interceptor.ts](../../../src-ui/src/app/interceptors/api-version.interceptor.ts)), session-expiry handling ([auth-expiry.interceptor.ts](../../../src-ui/src/app/interceptors/auth-expiry.interceptor.ts)); route protection via [guards/permissions.guard.ts](../../../src-ui/src/app/guards/permissions.guard.ts) and unsaved-changes protection via the dirty-doc guards. Express translation: interceptors ≈ axios interceptors; guards ≈ route middleware.

**Reactive data flow:** the WebSocket status service ([websocket-status.service.ts](../../../src-ui/src/app/services/websocket-status.service.ts)) turns server pushes into observables the toasts and dashboard subscribe to — a push-based store updating multiple consumers.

## Django + DRF (src)

**URLconf → ViewSet → Serializer → Model** is Express's `router → controller → validator → ORM`, but with much more convention:

- [urls.py#L70-L90](../../../src/paperless/urls.py#L70-L90): `api_router.register(r"tags", TagViewSet)` generates list/retrieve/create/update/delete routes. One line = six endpoints.
- ViewSets compose behavior by mixin: [views.py#L943-L950](../../../src/documents/views.py#L943-L950) — `DocumentViewSet` includes Retrieve/Update/Destroy/List but **not** Create (creation only happens through consumption — the framework wiring encodes a domain rule; that's a senior observation).
- Serializers do both validation *and* shaping: [serialisers.py#L989](../../../src/documents/serialisers.py#L989-L1260). DRF's `is_valid(raise_exception=True)` ≈ zod's `parse`.
- `@action(detail=True)` adds custom routes to a resource: `download`, `thumb`, `suggestions`, `history` ([views.py#L1544-L1814](../../../src/documents/views.py#L1544-L1599)) — the escape hatch when REST verbs aren't enough.

**Signals are the event bus.** `post_save`, `post_delete`, plus custom signals like `document_consumption_finished` ([signals/__init__.py](../../../src/documents/signals/__init__.py)) with receivers in [handlers.py](../../../src/documents/signals/handlers.py). Node translation: `EventEmitter`, with the same failure mode — *invisible control flow*. When you save a `Document`, [handlers.py#L431-L434](../../../src/documents/signals/handlers.py#L431-L434) may rename files on disk. Nothing at the call site tells you that. Rule for reading Django: **grep for `@receiver(... sender=Model)` before assuming what `save()` does.**

**The ORM in one paragraph for a Prisma/Knex user:** QuerySets are lazy (like a query builder), chainable, and executed on iteration. `select_related` = SQL JOIN for FKs; `prefetch_related` = second query for many-to-many ([views.py#L1041-L1066](../../../src/documents/views.py#L1035-L1066) uses both, deliberately). `transaction.atomic()` ≈ `prisma.$transaction`. Managers (`objects`, `deleted_objects`, `global_objects`) are named entry points that pre-filter — the soft-delete pattern rides on them.

**Celery tasks** are the background half of the framework: `@shared_task` + `apply_async` with headers used for metadata like trigger source ([tasks.py#L621-L624](../../../src/documents/tasks.py#L620-L624)).

## Drills

1. Find where `TagViewSet` gets its document counts permission-filtered ([views.py#L482-L523](../../../src/documents/views.py#L482-L523) → [permissions.py#L223-L255](../../../src/documents/permissions.py#L223-L255)). Explain the chain in Express terms (route → middleware-injected user → query scoping).
2. In the frontend, list every step between clicking a tag filter and rows changing, naming the owning file per step. Solid = 5+ steps; Strong = you note where a debounce or distinct-until-changed guard prevents request storms (check [document-list-view.service.ts](../../../src-ui/src/app/services/document-list-view.service.ts)).

## Interview angle

- "How does your framework handle validation / where should it live?" → serializers as the single write gate ([08-.../03-api-and-data-modeling-questions.md](../08-interview-prep/03-api-and-data-modeling-questions.md) Q1–Q3).
- "Tell me about hidden coupling you've seen" → Django signals renaming files on save ([08-.../06-behavioral-star-stories.md](../08-interview-prep/06-behavioral-star-stories.md) story 4).
- "State management in a large SPA?" → services-as-stores, `shareReplay` caching, WS push ([08-.../02-frontend-framework-questions.md](../08-interview-prep/02-frontend-framework-questions.md) Q4–Q7).
- "REST resource vs action endpoints?" → `@action` routes like `/documents/{id}/download/` (API questions Q5).
