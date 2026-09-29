# Tooling and Build System

Tooling choices are engineering decisions with reasons; being able to read them is a mid-level skill. (Commands: see [command cheatsheet](../09-reference/command-cheatsheet.md); everything __inferred__.)

## Backend toolchain

| Tool | Config | The decision it encodes |
| --- | --- | --- |
| **uv** | [pyproject.toml#L150-L169](../../../pyproject.toml#L150-L169) | Speed + lockfile determinism; pinned CPU-only torch index so a doc manager doesn't download CUDA |
| **ruff** (lint+format) | L171-L245 | One fast tool replaces flake8/isort/black; per-path ignores for migrations/tests — strictness varies by blast radius |
| **pytest** | L279-L318 | Parallel by default (`--numprocesses=auto`, `--dist=loadscope`), coverage always on, **strict markers** so typo'd markers fail, custom markers (`live`, `search`, `api`…) separate unit CI from service-dependent tests |
| **pytest_env** | L320-L326 | Tests get in-memory cache + channels: no Redis dependency, no cross-test bleed under xdist |
| mypy + pyrefly + baselines | L258-L274, L345-L348 | Incremental strictness (see [03-type-system-and-contracts.md](03-type-system-and-contracts.md)) |
| factory-boy/faker/time-machine | L110-L126 | Deterministic test data + frozen time — the flake-prevention kit |

`--dist=loadscope` groups tests by module onto the same worker — that matters when module-scoped fixtures (DBs, indexes) aren't safe to share across processes. If you ever see a test pass alone and fail in CI, parallelism strategy is suspect #1.

## Frontend toolchain

- **Angular CLI + custom webpack** ([angular.json](../../../src-ui/angular.json), [extra-webpack.config.ts](../../../src-ui/extra-webpack.config.ts)) — the escape hatch pattern: stay on the framework's build until you need one hook, then extend rather than eject.
- **Jest via jest-preset-angular** ([jest.config.js](../../../src-ui/jest.config.js), [setup-jest.ts](../../../src-ui/setup-jest.ts)); `jest-websocket-mock` for the status socket — every external channel has a test double.
- **Playwright** ([playwright.config.ts](../../../src-ui/playwright.config.ts)) for E2E in [src-ui/e2e/](../../../src-ui/e2e).
- **i18n**: `@angular/localize`, `$localize` tagged templates ([upload-documents.service.ts#L25](../../../src-ui/src/app/services/upload-documents.service.ts#L25-L37)), giant [messages.xlf](../../../src-ui/messages.xlf), Crowdin workflow. Every user-facing string must be localized — reviewers will flag bare strings.

## CI as the source of truth

[.github/workflows/](../../../.github/workflows) — the granular workflows (backend/frontend/docs/lint/static-analysis/docker) each gate on a paths filter so unrelated changes skip expensive jobs. Read [ci-backend.yml](../../../.github/workflows/ci-backend.yml) once end-to-end: change detection → Python matrix → tests with coverage upload. "What does CI run?" is the first question to answer in any new repo, because it defines *done*.

Pre-commit style hooks: `prek` in the lint group ([pyproject.toml#L106-L109](../../../pyproject.toml#L106-L109)); codespell configured at L247-L253.

## Drills

1. From [pyproject.toml#L279-L318](../../../pyproject.toml#L279-L318) alone, write the exact command to run only API tests for documents, serially, without coverage. (Shape: `uv run pytest -m api src/documents/tests -p no:cacheprovider --no-cov -numprocesses=0` — verify flag spellings against pytest-xdist docs; marker filter is `-m api`.) Solid = you know why serial matters when debugging (interleaved xdist output hides failures).
2. Explain to a rubber duck why tests replace the channels layer but *not* the database. Strong = you connect it to the test pyramid: DB behavior is what's under test; Redis is infrastructure noise.

## Interview angle

- "How do you keep a test suite fast and non-flaky?" → xdist + loadscope, in-memory backends, time-machine ([08-.../05-debugging-and-code-review-rounds.md](../08-interview-prep/05-debugging-and-code-review-rounds.md) includes a flake scenario).
- "Monorepo CI getting slow — what do you do?" → paths-filter gating with the force-run escape hatch.
- "Why pnpm / why lock the package manager?" → determinism + supply chain ([01-js-ts-node-deep-dive.md](../08-interview-prep/01-js-ts-node-deep-dive.md) Q12).
