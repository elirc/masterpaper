# File Reading Order

28 files. For each: why it matters, what to look for, what to skip. Read actively — predict before you scroll.

## Junior path (files 1–12): locate and explain

| # | File | Why / look for | Ignore |
| --- | --- | --- | --- |
| 1 | [README.md](../../../README.md) | Product identity, feature list | badges, marketing |
| 2 | [pyproject.toml](../../../pyproject.toml) | Deps = capability list (celery, guardian, ocrmypdf, tantivy…); pytest config L279-L318 | ruff rule codes |
| 3 | [src-ui/package.json](../../../src-ui/package.json) | Angular 21, pnpm-only preinstall hook, Jest + Playwright | pnpm.onlyBuiltDependencies |
| 4 | [src/paperless/urls.py](../../../src/paperless/urls.py) | The whole API surface. Note the router registrations L70-L90 vs hand-wired action routes L136-L202 | allauth account routes |
| 5 | [src/documents/models.py#L157-L376](../../../src/documents/models.py#L157-L376) | `Document`: checksum, filename fields, soft delete, versioning (`root_document`/`version_index`), the unique constraint L341-L350 | translation wrappers |
| 6 | [src/documents/models.py#L32-L155](../../../src/documents/models.py#L32-L95) | `ModelWithOwner` and `MatchingModel` — the two base classes almost everything inherits | — |
| 7 | [src/documents/tasks.py](../../../src/documents/tasks.py) | Every `@shared_task`. Find who *calls* each one | audit-log branches |
| 8 | [src/documents/consumer.py](../../../src/documents/consumer.py) | The pipeline. Read `ConsumerPreflightPlugin` first (L954), then `ConsumerPlugin.run` (L408) | qpdf recovery branch |
| 9 | [src-ui/src/app/services/rest/abstract-paperless-service.ts](../../../src-ui/src/app/services/rest/abstract-paperless-service.ts) | Generic REST client: `list`, `listAll` caching, `clearCache` on write | — |
| 10 | [src-ui/src/app/app-routing.module.ts](../../../src-ui/src/app/app-routing.module.ts) | UI routes + guards | lazy-load ceremony |
| 11 | [src-ui/src/app/services/upload-documents.service.ts](../../../src-ui/src/app/services/upload-documents.service.ts) | Upload → progress → task id handoff | — |
| 12 | [src/documents/tests/test_api_documents.py](../../../src/documents/tests/test_api_documents.py) | How this repo writes API tests (DRF APITestCase style, factories in [factories.py](../../../src/documents/tests/factories.py)) | sample fixtures |

## Mid path (13–22): modify safely across layers

| # | File | Look for |
| --- | --- | --- |
| 13 | [src/documents/permissions.py](../../../src/documents/permissions.py) | Owner-or-object-perms rule L44-L51; the `_permitted_document_ids` subquery pattern L166-L204 |
| 14 | [src/documents/serialisers.py#L989-L1260](../../../src/documents/serialisers.py#L989-L1260) | `DocumentSerializer`: dynamic fields, `full_perms`, how write side effects are kept out |
| 15 | [src/documents/views.py#L943-L1135](../../../src/documents/views.py#L943-L1135) | `DocumentViewSet.get_queryset`: annotations, `select_related`/`prefetch_related` — the N+1 defense |
| 16 | [src/documents/filters.py](../../../src/documents/filters.py) | django-filter FilterSet — where every UI filter chip becomes SQL |
| 17 | [src/documents/signals/handlers.py](../../../src/documents/signals/handlers.py) | Signal receivers: post-consume matching L93-L341, file renaming L434, workflow engine L854 |
| 18 | [src/documents/matching.py](../../../src/documents/matching.py) | The 6 matching algorithms L169-L263; workflow prefilters |
| 19 | [src/documents/search/_backend.py](../../../src/documents/search/_backend.py) | Tantivy wrapper, `WriteBatch`, lock error class |
| 20 | [src-ui/src/app/services/document-list-view.service.ts](../../../src-ui/src/app/services/document-list-view.service.ts) | The stateful list: filter rules, sort, selection — UI state management under pressure |
| 21 | [src-ui/src/app/services/websocket-status.service.ts](../../../src-ui/src/app/services/websocket-status.service.ts) | Consuming `/ws/status/`; reconnect handling |
| 22 | [src/paperless_mail/mail.py](../../../src/paperless_mail/mail.py) | `MailAccountHandler` + action classes L79-L208 — a second, very different ingestion entry |
| 22b | [src/paperless/parsers/registry.py](../../../src/paperless/parsers/registry.py) | How parser plugins register and are chosen by MIME type |

## Senior path (23–28): critique and de-risk

| # | File | Look for |
| --- | --- | --- |
| 23 | [src/documents/bulk_edit.py](../../../src/documents/bulk_edit.py) | Multi-document mutations: merge/split/rotate; ASN release/restore dance L56-L89 |
| 24 | [src/documents/workflows/webhooks.py](../../../src/documents/workflows/webhooks.py) | SSRF defense: DNS pinning transport, Host/SNI preservation — read every line |
| 25 | [src/documents/caching.py](../../../src/documents/caching.py) | Suggestion/metadata caches + invalidation (`clear_document_caches` L336) |
| 26 | [src/documents/sanity_checker.py](../../../src/documents/sanity_checker.py) | The consistency auditor for DB↔filesystem drift |
| 27 | [src/paperless/settings/__init__.py](../../../src/paperless/settings/__init__.py) | 1185 lines of env-driven config; find `PAPERLESS_` parsing helpers |
| 28 | [.github/workflows/ci-backend.yml](../../../.github/workflows/ci-backend.yml) | Change-detection gating; the actual test matrix — what "green" means here |

## How to read each file

For every file, answer in writing: (1) inputs/outputs, (2) who calls this / what does it call, (3) one invariant it maintains, (4) one way it could fail at 2am. That last question is the difference between reading and *auditing* — and it generates interview stories.
