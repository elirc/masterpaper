# System Map

## Shape: two apps, one repo (not a monorepo in the JS sense)

```
paperless-ngx/
├── src/                     # Django backend (Python) — 4 Django "apps"
│   ├── paperless/           # project core: settings, urls, auth, middleware, parser registry, websockets
│   ├── documents/           # THE domain app: models, consumer pipeline, API views, search, workflows
│   ├── paperless_mail/      # IMAP/Gmail/Outlook ingestion (background flow)
│   └── paperless_ai/        # optional LLM layer: embeddings, chat, AI classification
├── src-ui/                  # Angular 21 SPA (TypeScript, pnpm, Jest, Playwright)
├── docker/                  # images + compose files (the deployment story)
├── docs/                    # user documentation (zensical/mkdocs) — not this curriculum
└── .github/workflows/       # CI: backend, frontend, docker, lint, static analysis, CodeQL
```

There is no shared code between `src/` and `src-ui/` — the REST API (plus a generated OpenAPI schema at `/api/schema/`, [urls.py#L266-L282](../../../src/paperless/urls.py#L266-L282)) is the only contract between them. That is a **boundary**: the frontend can be rebuilt without touching Python, and the API is consumed by third-party mobile apps, so response shapes are a *public contract* with versioning ([documents/versioning.py](../../../src/documents/versioning.py)).

## Runtime processes (what's actually running in production)

| Process | Entry | Owns |
| --- | --- | --- |
| Web server (granian/ASGI) | [paperless/asgi.py](../../../src/paperless/asgi.py) | HTTP API, WebSocket `/ws/status/` ([urls.py#L420-L422](../../../src/paperless/urls.py#L420-L422)) |
| Celery worker | [paperless/celery.py](../../../src/paperless/celery.py) | consumption, OCR, classification, mail fetch, webhooks — every slow thing ([documents/tasks.py](../../../src/documents/tasks.py)) |
| Celery beat | same | scheduled workflows, trash emptying, classifier retraining |
| Consumer dir watcher | [documents/management/commands/](../../../src/documents/management/commands/) (`document_consumer`) | watches a folder, enqueues `consume_file` |
| Redis | — | Celery broker + channels layer (WebSocket fan-out) |
| Postgres/MariaDB/SQLite | — | all state except files and search index |
| Filesystem | `ORIGINALS_DIR`, `ARCHIVE_DIR`, `THUMBNAIL_DIR` ([consumer.py#L1032-L1039](../../../src/documents/consumer.py#L1032-L1039)) | the actual documents — DB rows point at paths |
| Tantivy index | [documents/search/_backend.py](../../../src/documents/search/_backend.py) | full-text search, rebuilt from DB on demand |

Senior noticing: state lives in **three places** (DB, filesystem, search index) that must be kept consistent without distributed transactions. Most of the interesting engineering in this repo — `FileLock` around file writes ([consumer.py#L670](../../../src/documents/consumer.py#L670)), the sanity checker ([documents/sanity_checker.py](../../../src/documents/sanity_checker.py)), index rebuild commands — exists because of that. "How do you keep derived stores consistent with the source of truth?" is a classic system-design interview thread; this repo is your concrete example.

## Ownership map

| Concern | Lives in | Must NOT leak into |
| --- | --- | --- |
| HTTP/serialization | [documents/views.py](../../../src/documents/views.py), [documents/serialisers.py](../../../src/documents/serialisers.py) | tasks, consumer |
| Domain rules (matching, filename templates) | [documents/matching.py](../../../src/documents/matching.py), [documents/file_handling.py](../../../src/documents/file_handling.py), [documents/templating/](../../../src/documents/templating/) | views |
| Persistence schema | [documents/models.py](../../../src/documents/models.py) + [documents/migrations/](../../../src/documents/migrations/) | — |
| Background execution | [documents/tasks.py](../../../src/documents/tasks.py) + [documents/signals/handlers.py](../../../src/documents/signals/handlers.py) | views (views only *enqueue*) |
| Authorization | [documents/permissions.py](../../../src/documents/permissions.py) + django-guardian object perms | scattered checks (mostly respected; see [03-.../03-validation-auth-and-permissions.md](../03-architecture-and-patterns/03-validation-auth-and-permissions.md)) |
| Parser plugins (OCR, Tika, text…) | [paperless/parsers/](../../../src/paperless/parsers/) with a registry | consumer knows only the protocol |
| UI state | Angular services ([src-ui/src/app/services/](../../../src-ui/src/app/services)) | components (components mostly delegate) |

## Public interfaces vs private internals

**Public (changing these breaks users):** every route in [urls.py](../../../src/paperless/urls.py); serializer output shapes; the `/share/<slug>` anonymous endpoint ([views.py#L4408-L4470](../../../src/documents/views.py#L4408-L4470)); env-var configuration names (`PAPERLESS_*`, [paperless/settings/](../../../src/paperless/settings/__init__.py)); the filename template syntax; pre/post-consume script env contract ([consumer.py#L339-L406](../../../src/documents/consumer.py#L339-L406)).

**Private:** plugin classes in consumer.py, search schema internals, Angular component internals, Celery task signatures (mostly — but note tasks are invoked by name through Celery, so renames still hurt in-flight queues during deploys; that's a **migration/rollback** concern worth saying in an interview).

## Drill

Draw the runtime map from memory (boxes: browser, web, worker, beat, redis, db, files, index; arrows labeled with what crosses). Self-grade — Basic: all boxes present. Solid: arrows say *what* crosses (task message, SQL, file write, WS frame). Strong: you can point at the two places consistency between DB and filesystem is enforced, and name what happens if the worker dies mid-consume (answer: the atomic transaction rolls back DB state; the temp dir is cleaned by the context manager; the original file survives because it is deleted only inside the success path, [consumer.py#L737-L743](../../../src/documents/consumer.py#L737-L743)).
