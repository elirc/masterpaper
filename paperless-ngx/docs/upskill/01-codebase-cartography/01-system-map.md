# System Map

## Repo Shape

Paperless-ngx is a single product repository with a Django backend and Angular frontend, not a package monorepo. The backend is under [`src/`](../../../src), the frontend under [`src-ui/`](../../../src-ui), deployment helpers under [`docker/`](../../../docker), and existing product docs under [`docs/`](../../../docs). API routing is centralized in [`src/paperless/urls.py`](../../../src/paperless/urls.py#L70-L90), while frontend routing is in [`src-ui/src/app/app-routing.module.ts`](../../../src-ui/src/app/app-routing.module.ts#L28-L90).

```text
paperless-ngx
|-- src/
|   |-- paperless/          Django settings, URLs, auth, websockets, Celery app
|   |-- documents/          document domain, API, serializers, tasks, search, tests
|   |-- paperless_mail/     mail accounts/rules, IMAP/OAuth ingestion, tests
|   |-- paperless_ai/       AI matching/indexing/chat helpers and tests
|-- src-ui/                 Angular app, services, components, Jest and Playwright
|-- docker/                 compose files, image runtime scripts, s6 services
|-- .github/workflows/      backend, frontend, lint, static analysis, docs CI
|-- docs/upskill/           this training suite
```

## Ownership Map

| Surface | Owns | Public Interfaces | Private Internals |
| --- | --- | --- | --- |
| UI | routes, components, forms, upload state | Angular routes in [`app-routing.module.ts`](../../../src-ui/src/app/app-routing.module.ts#L28-L90), services in `src-ui/src/app/services` | component state, templates, helper utilities |
| API transport | DRF routes and viewsets | Router registrations in [`src/paperless/urls.py`](../../../src/paperless/urls.py#L70-L90) | viewset helper methods, schema decorators |
| Domain/data | documents, tags, custom fields, workflows, share links | models in [`src/documents/models.py`](../../../src/documents/models.py#L96-L230) | model helpers, file naming, matching details |
| Permissions | object ownership and guardian grants | [`PaperlessObjectPermissions`](../../../src/documents/permissions.py#L28-L52), filter backends in [`filters.py`](../../../src/documents/filters.py#L950-L975) | permission-count annotations and subqueries |
| Async workers | consumption, OCR/archive, classifier, scheduled workflows | Celery tasks in [`src/documents/tasks.py`](../../../src/documents/tasks.py#L80-L220), [`src/paperless_mail/tasks.py`](../../../src/paperless_mail/tasks.py#L13-L33) | plugin pipeline, scratch dirs, progress messages |
| Search | Tantivy index and query parsing | `UnifiedSearchViewSet` in [`views.py`](../../../src/documents/views.py#L2233-L2295), backend singleton in [`_backend.py`](../../../src/documents/search/_backend.py#L886-L890) | tokenizers, date rewriting, locks, score normalization |
| Mail | IMAP accounts/rules, OAuth, processed mail history | mail API viewsets in [`paperless_mail/views.py`](../../../src/paperless_mail/views.py#L71-L165) | mailbox actions, duplicate prevention, processed records |
| Tests/CI | regression safety | pytest config in [`pyproject.toml`](../../../pyproject.toml#L279-L318), frontend scripts in [`package.json`](../../../src-ui/package.json#L4-L10) | factories, samples, HAR fixtures, mocks |

## Runtime Diagram

```mermaid
flowchart LR
  Browser[Angular browser app] -->|HTTP /api| DRF[Django REST Framework]
  Browser -->|WebSocket /ws/status| Channels[Django Channels]
  DRF --> DB[(Database)]
  DRF --> Redis[(Redis)]
  DRF --> Media[(Media files)]
  DRF -->|apply_async| Celery[Celery workers]
  Celery --> OCR[OCR/Tika/Gotenberg/parsers]
  Celery --> Search[Tantivy index]
  Celery --> DB
  Celery --> Channels
  Mail[IMAP providers] --> MailTask[mail tasks]
  MailTask --> Celery
```

## Public Contracts And Private Internals

Public contracts include API paths registered in [`src/paperless/urls.py`](../../../src/paperless/urls.py#L70-L90), request/response serializers such as [`PostDocumentSerializer`](../../../src/documents/serialisers.py#L2088-L2178), Angular service methods such as [`DocumentService.uploadDocument`](../../../src-ui/src/app/services/rest/document.service.ts#L315-L320), and database migrations under `src/documents/migrations/`.

Private internals include plugin ordering inside [`consume_file`](../../../src/documents/tasks.py#L140-L155), Tantivy implementation details in [`src/documents/search/_backend.py`](../../../src/documents/search/_backend.py#L238-L249), and websocket payload construction in [`src/documents/plugins/helpers.py`](../../../src/documents/plugins/helpers.py#L119-L180). A senior treats private internals as changeable but still tests the behavior they imply.

## Senior Noticing

- The API has both versioned/backward-compatible behavior and new v10 task fields in [`TasksViewSet`](../../../src/documents/views.py#L4076-L4141). Compatibility is an architectural cost.
- Search has a second permission filter in Tantivy query construction, not just in DRF querysets, at [`_query.py`](../../../src/documents/search/_query.py#L416-L442).
- The upload endpoint writes to scratch storage before dispatching Celery in [`views.py`](../../../src/documents/views.py#L3117-L3158). That boundary needs cleanup and failure visibility.

## Verification Notes

Inspected `rg --files`, `src/paperless/urls.py`, `src/documents/models.py`, `src/documents/views.py`, `src/documents/tasks.py`, `src/documents/search`, `src-ui/src/app`, Docker compose, and CI workflows.
