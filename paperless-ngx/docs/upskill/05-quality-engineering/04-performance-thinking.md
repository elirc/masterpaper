# Performance Thinking

Principle: measure first, then optimize the narrowest proven bottleneck.

## Domains

| Domain | Likely Hotspots | Anchors |
| --- | --- | --- |
| Render/UI | document list, large cards, search highlights | `src-ui/src/app/components/document-list/` |
| Network | large uploads/downloads, bulk actions | [`uploadDocument`](../../../src-ui/src/app/services/rest/document.service.ts#L315-L320), [`bulkDownload`](../../../src-ui/src/app/services/rest/document.service.ts#L417-L430) |
| Server query | document list serialization | [`DocumentViewSet.get_queryset`](../../../src/documents/views.py#L1035-L1066) |
| DB | filters, counts, permissions | [`DocumentFilterSet`](../../../src/documents/filters.py#L776-L850), [`permissions.py`](../../../src/documents/permissions.py#L166-L255) |
| Worker | OCR/parsing, archive generation, workflow scans | [`consume_file`](../../../src/documents/tasks.py#L123-L220), [`check_scheduled_workflows`](../../../src/documents/tasks.py#L435-L470) |
| Search | index rebuild/update, fuzzy search | [`TantivyBackend.search_ids`](../../../src/documents/search/_backend.py#L650-L705) |
| Cache | Redis/Django cache/Cachalot | `src/paperless/settings/__init__.py:689-744` |

## How To Find Problems

- N+1: inspect serializer fields and queryset prefetches; use query count tests.
- Serial async work: inspect loops that call external services or tasks one at a time.
- Expensive renders: use browser profiler on document list and PDF viewer.
- Oversized bundles: inspect Angular build output.
- Missing indexes: inspect slow filters and model `db_index` usage.
- Unbounded queries: watch `listAllFilteredIds` requesting `page_size=100000` in [`document.service.ts`](../../../src-ui/src/app/services/rest/document.service.ts#L190-L193).
- Cache misuse: verify cache invalidation around [`clear_document_caches`](../../../src/documents/tasks.py#L258-L259).

## Drills

1. Add a hypothetical serializer field and decide whether `select_related`, `prefetch_related`, annotation, or no queryset change is needed.
2. Measure how many queries a document list request makes before and after adding custom field display.
3. Explain when Tantivy sort is used vs ORM sort based on [`UnifiedSearchViewSet`](../../../src/documents/views.py#L2271-L2281).
