# Performance Thinking

Rule zero: **measure first.** Tools here: Django `django.db.backends` SQL logging or django-extensions' `runserver_plus`/shell_plus ([pyproject.toml#L33](../../../pyproject.toml#L33)), `EXPLAIN ANALYZE` in the DB, browser DevTools performance tab, Angular DevTools profiler, `pytest --durations` (already on, [pyproject.toml#L300-L301](../../../pyproject.toml#L292-L305)), Celery Flower dashboard ([pyproject.toml#L47](../../../pyproject.toml#L47)).

## Performance domains and their likely hotspots

| Domain | Hotspot | Anchor | How to find |
| --- | --- | --- | --- |
| DB / N+1 | Document list serialization walking relations | defense already in place: [views.py#L1041-L1066](../../../src/documents/views.py#L1035-L1066) | SQL log while hitting `/api/documents/` — query count must be O(1) in page size |
| DB / aggregate | permission-filtered counts on every tag list | [permissions.py#L166-L255](../../../src/documents/permissions.py#L166-L255) — deliberately subquery-shaped ("small and index-friendly", their words) | EXPLAIN the tags query for a non-superuser with many object perms |
| DB / unbounded | `check_scheduled_workflows` scanning docs per trigger | capped for custom fields ([tasks.py#L485-L499](../../../src/documents/tasks.py#L485-L524)) but `added/created/modified` branches filter only by threshold — table scan risk on huge archives (*investigate* indexes: created/added/modified are indexed, [models.py#L244-L262](../../../src/documents/models.py#L244-L262)) | count matched docs in beat logs |
| Server CPU | OCR/parsing | whole consumer — already isolated in workers | Flower task runtimes |
| Server memory | `listAll` page_size 100000 backend-side; bulk zip building in scratch ([tasks.py#L686-L705](../../../src/documents/tasks.py#L686-L720)) | worker RSS during bundle build |
| Network | full OCR `content` in list payloads | `truncate_content` + `fields=` ([views.py#L1068-L1085](../../../src/documents/views.py#L1068-L1085)) | response sizes in DevTools |
| Frontend render | 100-row list with heavy cells (tags, custom fields) | [document-list.component](../../../src-ui/src/app/components/document-list/document-list.component.ts) + card components | Angular profiler; check `trackBy` usage in the row `@for`/`ngFor` (*investigate*) |
| Frontend bundle | pdfjs-dist is huge ([package.json#L35](../../../src-ui/package.json#L35)) | check whether the PDF viewer is lazy-loaded (*investigate* [angular.json](../../../src-ui/angular.json) + route-level code splitting) |
| Search | index writes during bulk ops | batched via `WriteBatch` ([tasks.py#L267-L269](../../../src/documents/tasks.py#L253-L275)) | time a 1k-doc bulk tag change |
| Cache | suggestions/metadata per doc | [caching.py](../../../src/documents/caching.py) — check TTLs and hit behavior | Redis MONITOR in dev |

## The three questions for any perf complaint

1. **Which resource?** (CPU, DB time, network bytes, memory, lock wait.) "Slow" is not a resource.
2. **Linear in what?** Most real regressions are an accidental O(n) — per-row queries, per-item index commits, per-file locks. This repo's countermeasures (prefetch, WriteBatch, batch task fan-out in `bulk_update_documents`) are all "find the loop, hoist the cost."
3. **Who pays?** Web-tier latency hits every user; worker throughput delays consumption; DB load hits everyone at once. Same fix, different priority.

## Drill

Take review kata 7's CSV export (unbounded, in-memory) and produce a measured plan: what you'd profile, expected bottleneck order (DB rows → serialization CPU → response memory), and the fix ladder (permission-filtered queryset → `values_list` → streaming response → offload to task + download link, i.e. converge on the bulk_download pattern). Strong = you name the point where you'd *stop* optimizing (when it matches bulk_download's envelope) — knowing when to stop is the senior half of performance work.

Interview angle: "the page got slow — walk me through it" wants exactly: reproduce → measure → name the resource → find the linearity → fix at the right layer → verify. Practice narrating the tag-counts subquery story: it's a real example of shaping SQL for the *index*, not the reader.
