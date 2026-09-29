# Observability And Operations

## Signals You Can Observe

| Surface | How You Know It Broke | Anchors |
| --- | --- | --- |
| Upload/consume | task failure, websocket failed status, worker logs | [`consume_file`](../../../src/documents/tasks.py#L205-L213), [`ProgressManager`](../../../src/documents/plugins/helpers.py#L125-L150) |
| Search | missing results, stale results, rebuild failures | [`TantivyBackend.rebuild`](../../../src/documents/search/_backend.py#L833-L877) |
| Mail | processed mail failure rows, mail logs | [`apply_mail_action`](../../../src/paperless_mail/mail.py#L283-L304), [`process_mail_accounts`](../../../src/paperless_mail/tasks.py#L13-L33) |
| Workflows | workflow run records, document update signals, task logs | [`WorkflowRun`](../../../src/documents/models.py#L1853-L1886), [`check_scheduled_workflows`](../../../src/documents/tasks.py#L435-L470) |
| Share bundles | `PENDING/PROCESSING/READY/FAILED`, `last_error`, HTTP 202/503 | [`SharedLinkView`](../../../src/documents/views.py#L4433-L4454) |
| CI | failing pytest/Jest/Playwright/lint jobs | [`ci-backend.yml`](../../../.github/workflows/ci-backend.yml#L130-L158), [`ci-frontend.yml`](../../../.github/workflows/ci-frontend.yml#L173-L204) |

## Local Vs Production Differences

Local tests may use in-memory cache/channel backends configured by [`pyproject.toml`](../../../pyproject.toml#L320-L326). Production-like Docker compose uses Redis and a database in [`docker-compose.postgres.yml`](../../../docker/compose/docker-compose.postgres.yml#L27-L60). This matters for concurrency, websockets, cache invalidation, and task behavior.

## Logging And Health

Settings define logging directory and log rotation in `src/paperless/settings/__init__.py:101-102` and `src/paperless/settings/__init__.py:586-587`. CI uploads coverage and test results in [backend CI](../../../.github/workflows/ci-backend.yml#L141-L153) and frontend CI [`.github/workflows/ci-frontend.yml`](../../../.github/workflows/ci-frontend.yml#L175-L186).

## Drill

For each major flow, answer "how would I know this broke?"

- Upload: task status, websocket event, document row, files.
- Search: query result, index update task, search test.
- Mail: processed mail status, account logs, new document count.
- Workflow: run row, side effect log, document updated event.
- Share link: HTTP status, bundle status, file exists.
