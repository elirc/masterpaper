# Fast Track — One Weekend

Goal: by Sunday night you can run paperless-ngx, trace a document from upload to searchable record, make one safe change, run one test, and explain the consumption pipeline out loud as if an interviewer asked.

## 1. Run it (Saturday morning)

All commands __inferred__ from manifests and CI unless marked otherwise. The repo targets Linux/macOS ([pyproject.toml#L152-L155](../../pyproject.toml#L152-L155) restricts uv environments to darwin/linux) — use WSL2 or Docker on Windows.

**Easiest: Docker.** The compose files live in [docker/compose/](../../docker/compose/). Pick the Postgres variant and follow the top-of-file comments. This gets you web server + Celery worker + Redis + Postgres in one shot.

**Bare-metal dev (what maintainers do):**

```bash
# Backend — uv is the package manager (pyproject.toml requires uv >= 0.9)
uv sync --group dev            # install deps               [inferred]
uv run python src/manage.py migrate                       # [inferred]
uv run python src/manage.py createsuperuser              # [inferred]
uv run python src/manage.py runserver                     # [inferred]
# Celery worker (processing happens here, not in the web process):
uv run celery -A paperless worker -l INFO                 # [inferred]

# Frontend — pnpm only (preinstall enforces it, src-ui/package.json#L5)
cd src-ui
pnpm install                                              # [inferred]
pnpm start                     # ng serve, proxies to Django [inferred]
```

You also need Redis running — Celery and the WebSocket channel layer both use it. Tests don't ([pyproject.toml#L320-L326](../../pyproject.toml#L320-L326) swaps in in-memory backends).

**Run tests:**

```bash
uv run pytest src/documents/tests/test_api_documents.py   # [inferred]
cd src-ui && pnpm test                                     # jest [inferred]
```

## 2. The two flows to trace (Saturday afternoon)

**Flow A — upload to searchable document.** This is the heart of the product. Read in this order:

1. [upload-documents.service.ts#L19-L61](../../src-ui/src/app/services/upload-documents.service.ts#L19-L61) — UI builds `FormData`, tracks progress, gets back a Celery task id.
2. [views.py#L3093-L3160](../../src/documents/views.py#L3093-L3160) — `PostDocumentView`: permission check, serializer validation, write to scratch dir, `consume_file.apply_async(...)`, return task id. Note: the HTTP request ends *before any parsing happens*.
3. [tasks.py#L124-L220](../../src/documents/tasks.py#L124-L220) — `consume_file`: an ordered plugin pipeline (preflight → ASN check → collate → barcodes → ASN again → workflows → consumer).
4. [consumer.py#L979-L1030](../../src/documents/consumer.py#L979-L1030) — duplicate detection by SHA256 checksum, including trash-aware messaging.
5. [consumer.py#L408-L784](../../src/documents/consumer.py#L408-L784) — `ConsumerPlugin.run`: parse → thumbnail → date → classifier → `transaction.atomic()` → write files under a `FileLock` → delete originals.
6. [consumers.py#L18-L62](../../src/paperless/consumers.py#L18-L62) — progress reaches the browser over a WebSocket, permission-filtered per event.

**Flow B — list and filter documents.** [document.service.ts#L80-L119](../../src-ui/src/app/services/rest/document.service.ts#L80-L119) → [views.py#L943-L1066](../../src/documents/views.py#L943-L1066) (`DocumentViewSet` with its filter backends and the `effective_content` annotation) → [permissions.py#L28-L51](../../src/documents/permissions.py#L28-L51) (owner-or-object-permission check).

Pause-and-predict while reading: *What happens if two identical files are uploaded simultaneously? Where would that race live?* (Answer path: `pre_check_duplicate` runs per-task before the transaction — two in-flight tasks can both pass the check. The checksum column is not unique — [models.py#L216-L221](../../src/documents/models.py#L216-L221). Investigate what actually happens; the sanity checker exists partly for this class of drift.)

## 3. First 10 files to open, in order

1. [README.md](../../README.md) — product identity.
2. [pyproject.toml](../../pyproject.toml) — every backend capability is visible in the dependency list.
3. [src/paperless/urls.py](../../src/paperless/urls.py) — the entire API surface in one file.
4. [src/documents/models.py](../../src/documents/models.py) — start at `Document` (L157); the schema is the domain.
5. [src/documents/tasks.py](../../src/documents/tasks.py) — what happens in the background.
6. [src/documents/consumer.py](../../src/documents/consumer.py) — the pipeline.
7. [src/documents/permissions.py](../../src/documents/permissions.py) — the authorization model.
8. [src-ui/src/app/services/rest/abstract-paperless-service.ts](../../src-ui/src/app/services/rest/abstract-paperless-service.ts) — how the whole UI talks to the API.
9. [src-ui/src/app/services/rest/document.service.ts](../../src-ui/src/app/services/rest/document.service.ts) — the exception to the abstraction.
10. [src/documents/tests/test_api_documents.py](../../src/documents/tests/test_api_documents.py) — how behavior is specified here.

## 4. One small safe change

Add a log line or extend an existing test. Suggestion: in [test_api_documents.py](../../src/documents/tests/test_api_documents.py), find a list-endpoint test and add an assertion about a field you traced (e.g. `page_count` present in the response). Run just that test module. You are practicing the edit→test loop, not shipping.

## 5. Teach-back (Sunday evening)

Explain aloud, 3 minutes, no notes: *"When I drop a PDF on the paperless-ngx UI, what happens, in order, until it shows up in search?"* A mid-level answer names: the multipart POST, the permission check, the scratch-dir write, the async handoff (task id, not document id!), the plugin pipeline order, the atomic DB transaction *before* file copy under a file lock, and the WebSocket progress channel. Bonus: why returning a task id instead of a document id is the right contract for slow work.

## What the fast track skips

Mail ingestion ([src/paperless_mail/](../../src/paperless_mail/)), workflows/automation, the Tantivy search internals, the AI/LLM layer ([src/paperless_ai/](../../src/paperless_ai/)), soft-delete/trash semantics, document versioning, share links, and all of the interview-prep material. The full curriculum covers each.
