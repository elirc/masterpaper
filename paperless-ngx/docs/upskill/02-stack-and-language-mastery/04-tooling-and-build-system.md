# Tooling And Build System

## Backend Tooling

`pyproject.toml` defines Python version support, dependencies, dev groups, lint, type, and pytest settings. Python versions are declared at [`pyproject.toml`](../../../pyproject.toml#L1-L14). Test paths and pytest options are declared at [`pyproject.toml`](../../../pyproject.toml#L279-L318). Backend CI installs system OCR dependencies and runs pytest across Python 3.11-3.14 in [`.github/workflows/ci-backend.yml`](../../../.github/workflows/ci-backend.yml#L80-L140).

Useful commands:

- `uv sync --group testing --frozen`
- `uv run pytest`
- `uv run pytest src/documents/tests/test_api_documents.py -k permissions`
- `uv run ruff check src`
- `uv run ruff format src`

## Frontend Tooling

Frontend scripts are in [`src-ui/package.json`](../../../src-ui/package.json#L4-L10). CI uses Node 24 and pnpm 10 in [`.github/workflows/ci-frontend.yml`](../../../.github/workflows/ci-frontend.yml#L83-L102).

Useful commands:

- `cd src-ui && pnpm install`
- `cd src-ui && pnpm start`
- `cd src-ui && pnpm run test`
- `cd src-ui && pnpm run lint`
- `cd src-ui && pnpm exec playwright test`

## Build Mental Model

The backend serves API and static/frontend assets in deployment, but frontend development can run separately with Angular. Docker compose runs Redis, database, and webserver services in [`docker-compose.postgres.yml`](../../../docker/compose/docker-compose.postgres.yml#L27-L60). CI uses separate service containers for Gotenberg, Tika, Greenmail, and nginx in [`docker-compose.ci-test.yml`](../../../docker/compose/docker-compose.ci-test.yml#L5-L46).

## Pitfall Checklist

- Do not run only frontend tests after changing a serializer used by Angular.
- Do not run only backend unit tests after changing route guards or service URL construction.
- Do not assume SQLite behavior matches PostgreSQL/MariaDB for migrations or generated fields.
- Do not ignore system dependencies for OCR/parsing tests.
- Do not change lockfiles casually.

## Drill

For each hypothetical change, list commands:

| Change | Minimum Checks |
| --- | --- |
| Add filter query param | backend API test, frontend service/component test if UI uses it |
| Change upload payload | serializer test, upload service test, consumer test |
| Change workflow webhook validation | serializer tests, security checklist, possibly integration test |
| Change Angular route guard | targeted component/router tests plus backend permission tests if behavior overlaps |

Strong answers explain what each command proves and what it does not prove.
