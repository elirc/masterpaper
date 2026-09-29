# Command Cheatsheet

**Every command below is __inferred__** from [pyproject.toml](../../../pyproject.toml), [src-ui/package.json](../../../src-ui/package.json), CI workflows, and standard Django/Angular practice — none were executed while authoring (Windows host; repo targets Linux/macOS). Verify against [CONTRIBUTING.md](../../../CONTRIBUTING.md) and adjust.

## Backend (repo root; needs Redis for runtime, not for tests)

| Task | Command |
| --- | --- |
| Install (dev) | `uv sync --group dev` |
| Migrate / superuser | `uv run python src/manage.py migrate` · `… createsuperuser` |
| Dev server | `uv run python src/manage.py runserver` |
| Celery worker / beat | `uv run celery -A paperless worker -l INFO` · `… beat -l INFO` |
| Consume-dir watcher | `uv run python src/manage.py document_consumer` |
| All tests | `uv run pytest` (parallel + coverage by default) |
| One file / one test | `uv run pytest src/documents/tests/test_api_documents.py` · append `-k name` |
| By marker | `uv run pytest -m api` (markers: live, nginx, gotenberg, tika, greenmail, date_parsing, management, search, api) |
| Serial, no coverage (debugging) | `uv run pytest -p xdist -n 0 --no-cov <path>` (check exact xdist disable syntax) |
| Lint / format | `uv run ruff check src` · `uv run ruff format src` |
| Types | `uv run mypy src` (respects `.mypy-baseline.txt` via mypy-baseline tooling) |
| Search index rebuild | `uv run python src/manage.py document_index reindex` |
| Export / import archive | `… document_exporter <dir>` · `… document_importer <dir>` |
| Retag existing docs | `… document_retagger` (see `--help` for -T/-c/-t style flags) |
| Sanity check | `… document_sanity_checker` |
| OpenAPI schema dump | `uv run python src/manage.py spectacular --file schema.yml` |

Management commands live in [src/documents/management/commands/](../../../src/documents/management/commands) — `ls` that directory for the authoritative list.

## Frontend (cd src-ui; pnpm enforced)

| Task | Command |
| --- | --- |
| Install | `pnpm install` |
| Dev server | `pnpm start` |
| Tests (all / pattern) | `pnpm test` · `pnpm test -- --testPathPattern=document.service` |
| Lint | `pnpm lint` |
| Build | `pnpm build` |
| E2E | `pnpm exec playwright test` |

## Docker

Compose variants in [docker/compose/](../../../docker/compose) (sqlite/postgres/mariadb, with/without tika-gotenberg). Typical: copy a compose file + `.env`, `docker compose up -d`. CI builds via [ci-docker.yml](../../../.github/workflows/ci-docker.yml).

## Docs

`uv sync --group docs` then zensical serve/build per [zensical.toml](../../../zensical.toml) (__inferred__ — check zensical's CLI).
