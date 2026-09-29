# Boundaries and Layers

A **boundary** is where data changes representation, ownership, or trust level. Layers are how a codebase stacks its boundaries. Good boundaries let you change one side without the other noticing; leaks are where that promise fails.

## The layer stack (backend)

| Layer | Owns | Must not own | Real example |
| --- | --- | --- | --- |
| URL/routing | route → handler mapping | logic | [urls.py](../../../src/paperless/urls.py) |
| View/ViewSet | HTTP semantics, authz *decisions*, queryset shaping | parsing files, business rules | [views.py#L943-L1066](../../../src/documents/views.py#L943-L1066) |
| Serializer | validation, shaping, API versioning | side effects (mostly holds) | [serialisers.py#L989](../../../src/documents/serialisers.py#L989-L1260) |
| Domain modules | matching, filename templates, bulk ops | HTTP objects | [matching.py](../../../src/documents/matching.py), [bulk_edit.py](../../../src/documents/bulk_edit.py) |
| Tasks/signals | orchestration of slow/derived work | request/response types | [tasks.py](../../../src/documents/tasks.py), [handlers.py](../../../src/documents/signals/handlers.py) |
| Models/managers | schema, invariants, visibility (soft delete) | HTTP or Celery awareness | [models.py](../../../src/documents/models.py) |
| Parsers (plugin) | file-type → text/thumbnail | anything about Documents | [paperless/parsers/](../../../src/paperless/parsers/registry.py) |

## Boundaries that hold well (learn these shapes)

1. **Web ↔ worker.** `PostDocumentView` hands over only dataclasses ([views.py#L3127-L3158](../../../src/documents/views.py#L3127-L3160)); the consumer never sees a request. You can (and the mail app does) enqueue the same pipeline from a totally different entry point ([mail.py#L334-L360](../../../src/paperless_mail/mail.py#L334-L360)). That's the test of a good boundary: a second caller fits without surgery.
2. **Parser plugins.** The consumer asks a registry for "a parser for this MIME type" ([consumer.py#L463-L470](../../../src/documents/consumer.py#L463-L475)) and speaks only `ParserProtocol`. Adding Azure Document Intelligence ([paperless/parsers/remote.py](../../../src/paperless/parsers/remote.py)) required no consumer changes. This is dependency inversion doing real work.
3. **Search backend module.** Everything Tantivy hides behind [documents/search/](../../../src/documents/search/__init__.py) exporting `get_backend()`; the codebase migrated from Whoosh and the query layer even keeps compatibility rewrites for old saved queries ([_query.py#L266-L296](../../../src/documents/search/_query.py#L266-L296)) — a boundary strong enough to swap engines behind.
4. **Frontend ↔ backend.** REST + OpenAPI + explicit versioning; no shared code. The UI is one client among several (mobile apps exist), which keeps the API honest.

## Leaks and tensions (equally instructive)

- **Signals blur layering.** Saving a `Document` can rename files on disk via `post_save` ([handlers.py#L431-L434](../../../src/documents/signals/handlers.py#L431-L434)). The comment at [handlers.py#L966-L972](../../../src/documents/signals/handlers.py#L963-L973) documents an actual bug where a workflow save raced the renamer and reverted its DB write — the cost of invisible cross-layer control flow, preserved in the code as a warning.
- **views.py is 5145 lines.** The view layer accumulated selection logic, permission mixins, and streaming — grep-ability suffers; `DocumentSelectionMixin`/`DocumentOperationPermissionMixin` ([views.py#L2564-L2796](../../../src/documents/views.py#L2564-L2796)) are the load-bearing but crowded middle.
- **`AbstractPaperlessService.listAll()`** pages at size 100000 ([abstract-paperless-service.ts#L86-L93](../../../src-ui/src/app/services/rest/abstract-paperless-service.ts#L81-L96)) — the frontend assumes "reference data is small." True for tags; the boundary contract is implicit and would fail silently at scale.
- **Consumer plugin "pipeline"** passes mutable `overrides` between plugins ([tasks.py#L192](../../../src/documents/tasks.py#L166-L216)) — order-dependent shared state across pipeline stages; correct, but the double ASN check (L148-L151) shows the fragility being managed by hand.

## Drill

Pick the boundary between DRF views and `bulk_edit.py`. Answer in writing: what crosses it (doc ids + parameters, never request objects — verify at [views.py#L2797-L2932](../../../src/documents/views.py#L2797-L2932))? Who validates on each side? What would a leak look like? Self-grade — Basic: identifies the function-call interface. Solid: notes permission checks stay on the view side ([views.py#L2658](../../../src/documents/views.py#L2645-L2733)) while bulk_edit assumes pre-authorized ids. Strong: articulates the risk of that assumption (any new caller of `bulk_edit.*` must re-implement authorization — an invariant enforced by convention, not code) and how you'd harden it.

Interview angle: "Describe a well-layered backend" and "tell me about a leaky abstraction you've dealt with" both come straight from this page — cite the signal/file-renaming coupling as the leak, the parser registry as the win.
