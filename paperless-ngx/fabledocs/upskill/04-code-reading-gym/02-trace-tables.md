# Trace Tables

Complete each table by reading the anchors. Columns: Step, File/Line, Value shape, Owner, Transformation, Risk. First rows are filled to set the altitude; you fill the rest (aim for 6–10 rows each). Answers are the code — verify, don't guess.

## Trace 1 (UI → API): clicking a saved view until rows render

| Step | File/Line | Value shape | Owner | Transformation | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | [saved-view.service.ts](../../../src-ui/src/app/services/rest/saved-view.service.ts) | `SavedView{filter_rules[]}` | Angular svc | cached list → selected view | stale cache after edit elsewhere |
| 2 | [document-list-view.service.ts](../../../src-ui/src/app/services/document-list-view.service.ts) | `FilterRule[]` | list-view svc | rules become internal state | singleton state leaks across views |
| … | *(continue: query-params util → HttpParams → DRF filter backends → FilterSet → queryset → serializer page → component)* | | | | |

Target end state: you can say which exact line turns `{rule_type: TAG, value: "3"}` into SQL. (Route: [utils/query-params.ts](../../../src-ui/src/app/utils/query-params.ts) → [filters.py](../../../src/documents/filters.py) `DocumentFilterSet`.)

## Trace 2 (persistence): `bulk_edit.set_correspondent` for 3 docs

Start: [views.py#L2797-L2932](../../../src/documents/views.py#L2797-L2932) (permission gate) → [bulk_edit.py#L111-L133](../../../src/documents/bulk_edit.py#L111-L133). Trace through: id resolution (`_resolve_root_and_source_doc`), the `.update()` call, then **who updates the search index and caches afterwards** ([bulk_edit.py](../../../src/documents/bulk_edit.py) calls `bulk_update_documents.delay` — find it) → [tasks.py#L253-L275](../../../src/documents/tasks.py#L253-L275) (cache clear, `document_updated` signal, index batch). Risk column must include: workflow triggers firing per-doc, and what happens if the Celery enqueue is lost after the DB update.

## Trace 3 (auth): anonymous GET `/share/<slug>` for an expired link

Start at [urls.py#L292](../../../src/paperless/urls.py#L292) → [views.py#L4408-L4431](../../../src/documents/views.py#L4408-L4431). Rows must cover: slug lookup (ShareLink then bundle fallback), expiry comparison (`timezone.now()` — timezone-aware, L4416-L4419), the redirect-with-reason contract, and the happy path into `serve_file` (L4473-L4522) including the RFC 5987 filename encoding. Risk rows: slug in access logs; distinct expired-vs-notfound responses (information disclosure tradeoff, deliberate).

## Trace 4 (error path): OCR parser raises mid-consume

Start: `document_parser.parse(...)` at [consumer.py#L520-L524](../../../src/documents/consumer.py#L505-L568) raising `ParseError` → `_fail` ([consumer.py#L234-L243](../../../src/documents/consumer.py#L234-L243)) → `ConsumerError` propagates to [tasks.py#L205-L216](../../../src/documents/tasks.py#L205-L216) → progress FAILED → Celery `task_failure` signal → [handlers.py#L1226+](../../../src/documents/signals/handlers.py#L1226-L1280) writes `PaperlessTask` → UI toast via WS + tasks view. Your rows: state of the original file (untouched — key!), the temp dir (cleaned by context manager), DB (nothing written), and what the user sees at each hop.

## Trace 5 (async fan-out): `document_updated` after an edit

Start: `DocumentViewSet.update` ([views.py#L1135-L1184](../../../src/documents/views.py#L1135-L1184)) → serializer save → signals. Enumerate every receiver that fires on a document save/update: filename mover ([handlers.py#L431-L434](../../../src/documents/signals/handlers.py#L431-L434)), llm-suggestion cache invalidation (L740-L747), index add ([handlers.py#L794-L800](../../../src/documents/signals/handlers.py#L794-L800)), workflow `updated` trigger (L819-L830), websocket update (L832-L852), LLM index (L1331-L1340). Risk column: which of these run synchronously in the request (latency!) vs enqueue async — that distinction is the whole point of this trace.

**Self-grade (all traces):** Basic = right files in order. Solid = value shapes at each hop (id vs object vs dataclass vs JSON). Strong = every risk cell filled with something that could actually page you, and you can present any one trace aloud in 2 minutes — that *is* the interview debugging round.
