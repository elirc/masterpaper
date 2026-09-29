# Weekend Fast Track

This path gives you a useful first win without pretending you understand the whole system.

## Install, Run, Test

Commands are marked **verified** if this pass ran or inspected the exact source of the command, and **inferred** if they come from repository configuration but were not executed.

| Goal | Command | Status | Evidence |
| --- | --- | --- | --- |
| Inspect files | `rg --files` | verified | Ran during this documentation pass. |
| Check worktree | `git status --short` | verified | Ran during this documentation pass; initially clean before new docs. |
| Install backend deps | `uv sync --group testing --frozen` | inferred | CI uses `uv sync --group testing --frozen` in [ci-backend.yml](../../.github/workflows/ci-backend.yml#L116-L123). |
| Run backend tests | `cd src && uv run pytest` or from repo root `uv run pytest` | inferred | Pytest paths and settings are in [pyproject.toml](../../pyproject.toml#L279-L318); contributing says run `pytest` in `src/` in [CONTRIBUTING.md](../../CONTRIBUTING.md#L26-L35). |
| Install frontend deps | `cd src-ui && pnpm install` | inferred | CI uses pnpm install in [ci-frontend.yml](../../.github/workflows/ci-frontend.yml#L83-L102). |
| Run frontend tests | `cd src-ui && pnpm run test` | inferred | Script is defined in [package.json](../../src-ui/package.json#L4-L10). |
| Run frontend dev server | `cd src-ui && pnpm start` | inferred | Script maps to `ng serve` in [package.json](../../src-ui/package.json#L4-L10). |
| Run Docker app | `docker compose -f docker/compose/docker-compose.postgres.yml up -d` | inferred | Compose file documents copy/pull/up flow in [docker-compose.postgres.yml](../../docker/compose/docker-compose.postgres.yml#L18-L23). |

## Trace These Two Flows

### Flow 1: Browser Upload To Background Consumption

Open these files first:

- [`src-ui/src/app/services/upload-documents.service.ts`](../../src-ui/src/app/services/upload-documents.service.ts#L19-L60) - form data creation, progress events, task id capture.
- [`src-ui/src/app/services/rest/document.service.ts`](../../src-ui/src/app/services/rest/document.service.ts#L315-L320) - API endpoint used by the frontend.
- [`src/documents/views.py`](../../src/documents/views.py#L3093-L3160) - DRF upload endpoint, permission check, temp file write, Celery dispatch.
- [`src/documents/serialisers.py`](../../src/documents/serialisers.py#L2088-L2178) - upload payload and MIME validation.
- [`src/documents/tasks.py`](../../src/documents/tasks.py#L123-L220) - consume task plugin pipeline.
- [`src/documents/plugins/helpers.py`](../../src/documents/plugins/helpers.py#L119-L150) - websocket progress payload.

Pause and predict: where does the system switch from synchronous HTTP request to asynchronous work? What data crosses that boundary?

### Flow 2: Document List And Search

Open these files first:

- [`src-ui/src/app/app-routing.module.ts`](../../src-ui/src/app/app-routing.module.ts#L43-L78) - routes for list and detail views.
- [`src-ui/src/app/services/rest/document.service.ts`](../../src-ui/src/app/services/rest/document.service.ts#L173-L188) - filter rules become query params.
- [`src/documents/views.py`](../../src/documents/views.py#L943-L1066) - base document queryset and permission-aware filters.
- [`src/documents/views.py`](../../src/documents/views.py#L2233-L2295) - search requests switch to the Tantivy path.
- [`src/documents/search/_query.py`](../../src/documents/search/_query.py#L416-L442) - search permission filter.
- [`src/documents/search/_backend.py`](../../src/documents/search/_backend.py#L650-L705) - search ids and scoring.

Pause and predict: why does search still need permission filtering even if the API queryset is permission-aware?

## First 10 Files To Open

1. [`README.md`](../../README.md#L25-L28) - product identity.
2. [`CONTRIBUTING.md`](../../CONTRIBUTING.md#L1-L37) - contribution norms and branch expectations.
3. [`pyproject.toml`](../../pyproject.toml#L1-L90) - Python runtime and dependency shape.
4. [`src-ui/package.json`](../../src-ui/package.json#L4-L10) - frontend commands.
5. [`src/paperless/urls.py`](../../src/paperless/urls.py#L70-L90) - API router map.
6. [`src/documents/models.py`](../../src/documents/models.py#L157-L230) - central `Document` entity.
7. [`src/documents/views.py`](../../src/documents/views.py#L943-L1066) - document API boundary.
8. [`src/documents/serialisers.py`](../../src/documents/serialisers.py#L989-L1075) - document API contract.
9. [`src/documents/tasks.py`](../../src/documents/tasks.py#L123-L220) - async consumption.
10. [`src-ui/src/app/services/rest/document.service.ts`](../../src-ui/src/app/services/rest/document.service.ts#L80-L120) - frontend API service.

## Small Safe Change To Attempt

Improve one frontend unit test name or add a missing assertion in `src-ui/src/app/services/rest/document.service.spec.ts` around URL generation. This is low-risk because service tests already assert exact endpoints such as upload and download URLs in `src-ui/src/app/services/rest/document.service.spec.ts:152-155` and `src-ui/src/app/services/rest/document.service.spec.ts:378-390`.

Acceptance criteria:

- No product behavior changes.
- Test remains narrow and explains one contract.
- `cd src-ui && pnpm run test -- document.service.spec.ts` passes if the local frontend environment is installed.

## Teach-Back Exercise

In five minutes, explain:

- The route or endpoint involved.
- The validation boundary.
- The authorization boundary.
- The persistence or side effect.
- One failure mode and the test that would catch it.

Self-grade:

- Basic: names files.
- Solid: traces the data shape through files.
- Strong: explains why the async boundary, permission filter, and test contract exist.

## What This Does Not Cover

This path does not cover migrations, full mail ingestion, AI indexing, deployment hardening, Docker image internals, or the full workflow engine. Use the later modules for those.

## Verification Notes

Commands inspected or run: `rg --files`, `git status --short`, root metadata, CI workflows, package manifests, upload/search/task files. Test commands were not executed because dependency installation was outside this documentation pass.
