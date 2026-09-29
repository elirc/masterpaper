# Command Cheatsheet

| Task | Command | Status | Evidence |
| --- | --- | --- | --- |
| File inventory | `rg --files` | verified | Run during docs pass. |
| Git state | `git status --short` | verified | Run during docs pass. |
| Backend install | `uv sync --group testing --frozen` | inferred | [`ci-backend.yml`](../../../.github/workflows/ci-backend.yml#L116-L123) |
| Backend tests | `uv run pytest` | inferred | [`ci-backend.yml`](../../../.github/workflows/ci-backend.yml#L130-L140), [`pyproject.toml`](../../../pyproject.toml#L279-L318) |
| Backend targeted | `uv run pytest src/documents/tests/test_api_documents.py -k permissions` | inferred | pytest paths in config |
| Backend lint | `uv run ruff check src` | inferred | Ruff config in [`pyproject.toml`](../../../pyproject.toml#L180-L250) |
| Backend format | `uv run ruff format src` | inferred | Ruff formatter config |
| Typing | `uv run pyrefly check src/`; `uv run mypy --show-error-codes --warn-unused-configs src/` | inferred | [`ci-backend.yml`](../../../.github/workflows/ci-backend.yml#L197-L213) |
| Frontend install | `cd src-ui && pnpm install` | inferred | [`ci-frontend.yml`](../../../.github/workflows/ci-frontend.yml#L83-L102) |
| Frontend dev | `cd src-ui && pnpm start` | inferred | [`package.json`](../../../src-ui/package.json#L4-L10) |
| Frontend build | `cd src-ui && pnpm run build` | inferred | [`package.json`](../../../src-ui/package.json#L4-L10) |
| Frontend test | `cd src-ui && pnpm run test` | inferred | [`package.json`](../../../src-ui/package.json#L4-L10) |
| Frontend lint | `cd src-ui && pnpm run lint` | inferred | [`package.json`](../../../src-ui/package.json#L4-L10) |
| E2E | `cd src-ui && pnpm exec playwright test` | inferred | [`ci-frontend.yml`](../../../.github/workflows/ci-frontend.yml#L187-L204) |
| Docker postgres | `docker compose -f docker/compose/docker-compose.postgres.yml up -d` | inferred | [`docker-compose.postgres.yml`](../../../docker/compose/docker-compose.postgres.yml#L18-L23) |
| CI test services | `docker compose --file docker/compose/docker-compose.ci-test.yml up --detach` | inferred | [`ci-backend.yml`](../../../.github/workflows/ci-backend.yml#L93-L96) |
| Docs build | inspect `zensical.toml`; likely `uv run zensical` | inferred | Docs dependency in [`pyproject.toml`](../../../pyproject.toml#L112-L118) |
