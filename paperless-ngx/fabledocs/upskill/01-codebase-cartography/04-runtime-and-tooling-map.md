# Runtime and Tooling Map

## Package managers and why they're strict

- **Backend: uv** (not pip/poetry). `required-version = ">=0.9.0"` and `environments` limited to darwin/linux ([pyproject.toml#L150-L156](../../../pyproject.toml#L150-L156)). Lockfile: [uv.lock](../../../uv.lock). Torch is pinned to the CPU wheel index (L157-L169) so installs don't pull CUDA.
- **Frontend: pnpm, enforced** — `"preinstall": "npx only-allow pnpm"` ([src-ui/package.json#L5](../../../src-ui/package.json#L5)), `packageManager: pnpm@10.17.1` (L73). Transferable: teams pin the package manager because mixed lockfiles are a supply-chain and "works on my machine" hazard — a nice small interview point.

## Commands (all __inferred__ from manifests/CI — see [command cheatsheet](../09-reference/command-cheatsheet.md))

| Task | Backend | Frontend (cd src-ui) |
| --- | --- | --- |
| Install | `uv sync --group dev` | `pnpm install` |
| Dev server | `uv run python src/manage.py runserver` | `pnpm start` (ng serve) |
| Worker | `uv run celery -A paperless worker` | — |
| Test | `uv run pytest` (config in [pyproject.toml#L279-L318](../../../pyproject.toml#L279-L318): parallel via xdist, coverage on by default) | `pnpm test` (Jest, `--no-watch --coverage`) |
| One test file | `uv run pytest src/documents/tests/test_api_documents.py` | `pnpm test -- --testPathPattern=document.service` |
| Lint | `uv run ruff check` / `ruff format` | `pnpm lint` (eslint) |
| Types | mypy + pyrefly with **baselines** ([pyproject.toml#L258-L274](../../../pyproject.toml#L258-L274), `.mypy-baseline.txt`) | `tsc` via ng build |
| E2E | live-marker pytest tests (`-m live` markers L308-L318) | Playwright ([src-ui/playwright.config.ts](../../../src-ui/playwright.config.ts)) |
| Docs | zensical ([zensical.toml](../../../zensical.toml)) | — |

The **type baseline** pattern is worth naming in interviews: this codebase adopted strict typing *incrementally* — existing errors are frozen in a baseline file and CI only fails on *new* ones. That's how you retrofit strictness onto a large legacy codebase without a big-bang rewrite.

## Runtime boundaries

| Boundary | Constraint that matters |
| --- | --- |
| Browser (Angular SPA) | No secrets; everything it "knows" about permissions is advisory UX — the server re-checks ([permissions.service.ts](../../../src-ui/src/app/services/permissions.service.ts) mirrors, never replaces, [permissions.py](../../../src/documents/permissions.py)) |
| Django web (ASGI) | Must stay fast: uploads write to scratch + enqueue and return ([views.py#L3098-L3160](../../../src/documents/views.py#L3098-L3160)). WebSocket consumers are async (`aexists` in [consumers.py#L34](../../../src/paperless/consumers.py#L23-L34)) |
| Celery worker | No request context: everything it needs travels in the task message (`ConsumableDocument`, `DocumentMetadataOverrides` — [data_models.py](../../../src/documents/data_models.py)). This is why those are dataclasses, not ORM objects |
| Beat (cron) | Idempotency matters: scheduled workflow runs are deduped via `WorkflowRun` history ([tasks.py#L536-L563](../../../src/documents/tasks.py#L536-L563)) |

## Environment variables

All config is env-driven with the `PAPERLESS_` prefix, parsed in [paperless/settings/](../../../src/paperless/settings/__init__.py) (1185 lines) — DB choice, Redis URL, consumer behavior, OCR options, feature flags like `AUDIT_LOG_ENABLED`, security toggles like `WEBHOOKS_ALLOW_INTERNAL_REQUESTS` ([webhooks.py#L103](../../../src/documents/workflows/webhooks.py#L101-L104)). Tests pin a safe env in [pyproject.toml#L320-L326](../../../pyproject.toml#L320-L326). See [paperless.conf.example](../../../paperless.conf.example) for the catalog. No secrets are committed; don't add any.

## CI (what green actually means)

Each workflow starts with a **paths-filter change detector** so docs-only PRs don't run the backend matrix ([ci-backend.yml](../../../.github/workflows/ci-backend.yml) — `backend_changed` gates on `src/**`, `pyproject.toml`, `uv.lock`). Backend tests run a Python-version matrix; frontend runs Jest; separate workflows for lint, static analysis, CodeQL, and Docker builds. Transferable: CI cost scales with monorepo size, and path-based gating is the standard first fix — know this for "how would you speed up CI?" interview questions.

## Drill

Predict, then verify in the files: (1) Which process invalidates the document cache when content is re-OCRed? ([tasks.py#L279-L395](../../../src/documents/tasks.py#L279-L395) — the worker, at the end of `update_document_content_maybe_archive_file`.) (2) Why do tests replace the channels backend with in-memory? (So `pytest` needs no Redis; [pyproject.toml#L324](../../../pyproject.toml#L320-L326).) Solid = both right without peeking. Strong = you can explain what would flake if tests shared a real Redis with xdist parallelism.
