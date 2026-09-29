# Runtime And Tooling Map

## Languages And Package Managers

| Surface | Tooling | Evidence |
| --- | --- | --- |
| Backend | Python 3.11-3.14, `uv`, Django 5.2, DRF, Celery, Channels | [`pyproject.toml`](../../../pyproject.toml#L1-L90), CI matrix in [`ci-backend.yml`](../../../.github/workflows/ci-backend.yml#L80-L87) |
| Frontend | Angular 21, TypeScript 5.9, pnpm 10, Jest, Playwright | [`src-ui/package.json`](../../../src-ui/package.json#L4-L83), [`ci-frontend.yml`](../../../.github/workflows/ci-frontend.yml#L83-L174) |
| Formatting/lint | Ruff/prek for Python, Angular ESLint for UI | [`pyproject.toml`](../../../pyproject.toml#L180-L250), [`ci-lint.yml`](../../../.github/workflows/ci-lint.yml#L1-L23) |
| Tests | pytest with xdist and coverage, Jest frontend tests, Playwright e2e | [`pyproject.toml`](../../../pyproject.toml#L279-L318), [`ci-frontend.yml`](../../../.github/workflows/ci-frontend.yml#L136-L204) |
| Runtime services | database, Redis broker/cache/channel layer, media filesystem, optional Tika/Gotenberg/Greenmail | [`docker-compose.postgres.yml`](../../../docker/compose/docker-compose.postgres.yml#L27-L60), [`docker-compose.ci-test.yml`](../../../docker/compose/docker-compose.ci-test.yml#L5-L46) |

## Runtime Boundaries

| Boundary | Runs Where | What Crosses It | Example |
| --- | --- | --- | --- |
| Browser to API | Angular to Django/DRF | JSON, multipart uploads, cookies/tokens | Upload call in [`DocumentService.uploadDocument`](../../../src-ui/src/app/services/rest/document.service.ts#L315-L320). |
| API to worker | Django to Celery | Signed-pickle task payloads, headers | Upload dispatch in [`PostDocumentView`](../../../src/documents/views.py#L3149-L3158). |
| Worker to browser | Celery/Django Channels to Angular | Websocket JSON status messages | Payload in [`ProgressManager.send_progress`](../../../src/documents/plugins/helpers.py#L125-L150), client handling in [`websocket-status.service.ts`](../../../src-ui/src/app/services/websocket-status.service.ts#L228-L270). |
| App to database | Django ORM | model rows, migrations, transactions | `Document` fields in [`models.py`](../../../src/documents/models.py#L157-L230). |
| App to filesystem | API/workers | original/archive/thumbnail/share zip files | directory settings in [`settings/__init__.py`](../../../src/paperless/settings/__init__.py#L67-L112). |
| App to search index | workers/API search | Tantivy index documents and queries | [`TantivyBackend.search_ids`](../../../src/documents/search/_backend.py#L650-L705). |
| App to external services | workers | IMAP, OAuth, OCR conversion, webhooks | mail login in [`mail.py`](../../../src/paperless_mail/mail.py#L540-L575), webhook validation in [`serialisers.py`](../../../src/documents/serialisers.py#L3023-L3030). |

## Environment Variables And Secrets

Settings are read from `PAPERLESS_*` environment variables. Directory settings include media, data, index, consume, and scratch paths in [`settings/__init__.py`](../../../src/paperless/settings/__init__.py#L67-L112). Auth/security settings include authentication backends in [`settings/__init__.py`](../../../src/paperless/settings/__init__.py#L306-L340), CSRF/CORS/allowed hosts in `src/paperless/settings/__init__.py:413-448`, and secret key validation in `src/paperless/settings/__init__.py:466-469`.

Do not log or commit secrets. Mail and OAuth settings include tokens/passwords on `MailAccount` at [`paperless_mail/models.py`](../../../src/paperless_mail/models.py#L43-L80), and provider settings are read in `src/paperless/settings/__init__.py:1129-1140`.

## Tooling Drills

1. Find the backend test command in CI and the pytest configuration. Explain why both matter.
2. Find one frontend service test and explain what endpoint contract it protects.
3. Find a Docker compose file and identify which services are stateful.

Self-grade:

- Basic: runs a command from the table.
- Solid: can explain which runtime surface the command exercises.
- Strong: names one dependency or service that must exist for the command to be meaningful.
