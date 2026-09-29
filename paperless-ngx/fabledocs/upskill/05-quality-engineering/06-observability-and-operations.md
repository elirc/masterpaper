# Observability and Operations

The operating question for every flow: **"How would I know this broke, before a user tells me?"**

## What exists

| Signal | Implementation | Notes |
| --- | --- | --- |
| Structured-ish logs | per-subsystem loggers (`paperless.consumer`, `paperless.tasks`, `paperless.workflows.webhooks`…), task-id correlation via contextvar ([tasks.py#L134](../../../src/documents/tasks.py#L134), [paperless/logging.py](../../../src/paperless/logging.py)), `LoggingMixin` groups per consume ([loggers.py](../../../src/documents/loggers.py)) | grep-able by 8-char task id — use it in every debugging session |
| Task history as product | `PaperlessTask` rows w/ status+result+acknowledge ([models.py#L664](../../../src/documents/models.py#L664), Celery signal handlers [handlers.py#L1103-L1313](../../../src/documents/signals/handlers.py#L1103-L1313)) | failures are user-visible, not ops-only — unusually good |
| Live progress | WebSocket status channel ([consumers.py](../../../src/paperless/consumers.py)) | advisory; loss is tolerated |
| Health | `SystemStatusView` ([views.py#L4845](../../../src/documents/views.py#L4845)) — DB/redis/celery/index status for admins; Django system checks at boot ([paperless/checks.py](../../../src/paperless/checks.py)) | your first stop on "everything is weird" |
| Consistency audit | scheduled sanity checker ([sanity_checker.py](../../../src/documents/sanity_checker.py), task at [tasks.py#L223-L249](../../../src/documents/tasks.py#L223-L249)) | detects DB↔file drift; reports, doesn't fix |
| Worker introspection | Flower ([pyproject.toml#L47](../../../pyproject.toml#L47)) | queue depths, task runtimes |
| Audit trail | django-auditlog behind `AUDIT_LOG_ENABLED` (e.g. [consumer.py#L604-L641](../../../src/documents/consumer.py#L604-L641), [tasks.py#L336-L370](../../../src/documents/tasks.py#L336-L370)) | who-changed-what for compliance; purged with hard deletes |
| Frontend errors | toasts ([toast.service.ts](../../../src-ui/src/app/services/toast.service.ts)), auth-expiry interceptor forcing re-login | no crash reporter (self-hosted product — deliberate) |

Gaps to know (and to name as "what I'd add"): no metrics/tracing (no Prometheus/OTel) — fine for self-hosted, the answer to "how would you productionize this as SaaS" is *add RED metrics per flow + queue-depth alarms + trace ids across web→broker→worker*.

## "How would I know?" per major flow

| Flow | Broke silently? | Detection today | The alarm you'd add |
| --- | --- | --- | --- |
| Consumption | worker down → files pile up in consume dir | tasks stuck QUEUED in UI; status endpoint | queue-age alarm (oldest pending task) |
| Mail ingestion | rule misconfig → mail silently unprocessed | ProcessedMail records + mail task history | per-account "last successful poll" age |
| Search index | drift | user reports; sanity check | index-vs-DB count diff in status |
| Webhooks | receiver down > 3 retries → dropped | task failure rows | dead-letter count metric |
| Share links | bundle build failed | status=FAILED + `last_error` on row ([tasks.py#L722-L739](../../../src/documents/tasks.py#L722-L745)) | none needed — good example of failure captured *on the domain object* |
| Trash purge | beat down → trash grows forever | nothing direct | beat heartbeat check |

## Deploy / rollback reality

Docker images ([docker/](../../../docker), ci-release.yml); migrations run forward on upgrade; **rollback = previous image + restored DB backup** — schema down-migrations are not the supported path. Operational corollary you should repeat in interviews: *backup before upgrade is part of the deploy contract when your rollback story is restore.* The export/import management commands (document_exporter/importer — [management/commands/](../../../src/documents/management/commands)) are the application-level backup.

## Drill

Write the runbook (10 lines max) for "consumption stopped working" using only signals that exist today: status endpoint → worker process check → Redis check → task history → consume-dir backlog → worker logs by task id. Strong = ordered by cheapest-first probe and each line says what result sends you where. Interview angle: "how do you debug production issues?" — having *written a runbook* is a story in itself ([08-.../06](../08-interview-prep/06-behavioral-star-stories.md) story 8).
