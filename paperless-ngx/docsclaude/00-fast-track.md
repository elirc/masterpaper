# Fast Track: One-Weekend Orientation

This is a compressed version for someone who needs to get oriented quickly — a new team member's first weekend, or a senior from a different stack doing due diligence. It is not a substitute for the full curriculum. It is a map. The full modules are the territory.

Total time: ~8 hours across two days.

---

## Block 1 — Understand the Product (45 minutes)

**Goal:** Know what this software does and why the architecture is shaped the way it is.

1. Read the root [README.md](../README.md) (the repo's README, not this curriculum's). Note what problems it solves.
2. Read [src/documents/models.py:32-160](../src/documents/models.py#L32-L160). It holds `ModelWithOwner` and `MatchingModel`, then `Correspondent` (~96), `Tag` (~102), `DocumentType` (~141), `StoragePath` (~147), and the start of `Document` (~157). `CustomField` is much further down (~1036). Map the domain model: `Document`, `Correspondent`, `Tag`, `DocumentType`, `StoragePath`, `CustomField`. These are the nouns. Everything else is verbs.
3. Read [src/documents/data_models.py](../src/documents/data_models.py) to see the pipeline's data contracts (`ConsumableDocument`, `DocumentMetadataOverrides`, `ConsumeFileSuccessResult`). These are not Django models — they are dataclasses for passing state between processing stages.
4. Answer for yourself: What happens to a scanned invoice from the moment a file lands in the consume directory to the moment it appears in the UI with a correspondent and tags assigned?

---

## Block 2 — Trace the Primary Feature Thread (2.5 hours)

**Goal:** Follow one document from file drop to database record, touching every layer.

This is the most important block. Do not skip it.

**Step 1: The Celery task entry point**

Open [src/documents/tasks.py:124-200](../src/documents/tasks.py#L124-L200). The `consume_file` task is the entry point for all document consumption. Read the plugin list:
```
ConsumerPreflightPlugin → AsnCheckPlugin → CollatePlugin → BarcodePlugin
→ AsnCheckPlugin (again) → WorkflowTriggerPlugin → ConsumerPlugin
```
That is the list for a *new* document (lines ~146-154). When `input_doc.root_document_id` is set (uploading a new **version** of an existing document), the list is only `ConsumerPreflightPlugin → ConsumerPlugin`.

Each plugin is an instance of `ConsumeTaskPlugin`. Read the base class at [src/documents/plugins/base.py](../src/documents/plugins/base.py). Note the `able_to_run` / `setup` / `run` / `cleanup` lifecycle — this is a Strategy pattern with a twist.

**Step 2: The consumer (the heavy plugin)**

Open [src/documents/consumer.py:408-700](../src/documents/consumer.py#L408-L700). The `ConsumerPlugin.run()` method does:
- MIME detection with `python-magic`
- Parser selection via registry
- Text extraction / OCR
- Thumbnail generation
- `transaction.atomic()` block (lines ~586-767) that contains the DB save, the `document_consumption_finished` signal, **and** the file copies into the media dirs. Read the comment at ~668: a failed file write rolls back the DB work.

Note lines ~571-576: the classifier is loaded inside the consumer rather than injected. The comment acknowledges this is a design compromise. This is what real code looks like.

**Step 3: Signal handlers**

Open [src/documents/signals/handlers.py:80-200](../src/documents/signals/handlers.py#L80-L200). `add_inbox_tags`, `set_correspondent`, `set_document_type`, `set_tags` all run as signal receivers connected to `document_consumption_finished`. They run synchronously in the Celery worker, after `_store()` has inserted the row but still inside the consumer's open transaction, before the files are copied into place.

**Step 4: The API that the frontend calls**

Open [src/documents/views.py:1-50](../src/documents/views.py#L1-L50) and [src/paperless/urls.py:70-120](../src/paperless/urls.py#L70-L120). Documents are served by `UnifiedSearchViewSet`. Find its class definition in views.py. Look at `get_queryset` — notice how it filters based on the current user's permissions.

**Step 5: The Angular service**

Open [src-ui/src/app/services/rest/document.service.ts](../src-ui/src/app/services/rest/document.service.ts) and [src-ui/src/app/services/rest/abstract-paperless-service.ts](../src-ui/src/app/services/rest/abstract-paperless-service.ts). The `AbstractPaperlessService` base provides `list`, `get`, `create`, `update`, `delete`, and a naive in-memory cache (`listAll` with `shareReplay`). Notice the cache is invalidated only by `clearCache()`, which the base class calls at the start of `create`/`update`/`patch`/`delete` (lines ~145-162). Nothing invalidates it on time or on changes made in another tab or by another user, a fragility noted in module 02.

**Step 6: WebSocket progress**

While a document is being consumed, the frontend shows a progress indicator. Find [src/documents/plugins/helpers.py](../src/documents/plugins/helpers.py) to see how `ProgressManager` sends messages. Then look at [src/paperless/consumers.py](../src/paperless/consumers.py) — this is the Django Channels WebSocket consumer that forwards those messages. On the Angular side, [src-ui/src/app/services/websocket-status.service.ts](../src-ui/src/app/services/websocket-status.service.ts) handles incoming events.

---

## Block 3 — Read the Test Suite Strategically (1 hour)

**Goal:** Understand what is tested, how, and what test infrastructure the team uses.

1. Read [src/documents/tests/conftest.py](../src/documents/tests/conftest.py). Note the `paperless_dirs` fixture — tests run against real temporary directories, not mocked file I/O. This is deliberate: the file-handling code is non-trivial and mocking it would obscure real bugs.
2. Read [src/documents/tests/factories.py](../src/documents/tests/factories.py) (first 60 lines). Factory Boy is used for test data. Look at `DocumentFactory` — it generates complete, valid document objects for tests without needing a real file consumed.
3. Open [src/documents/tests/test_api_documents.py](../src/documents/tests/test_api_documents.py) and scan the first 100 lines. Notice the pattern: create user → create document via factory → make API call → assert response. The test hits the real Django ORM and real SQLite — no mocks for the database layer.
4. Look at the `@pytest.mark.live` markers in the test files. These tests require running Gotenberg, Tika, or Greenmail (a mail server). They are excluded from normal CI and run separately.

---

## Block 4 — Make One Real Change (1.5 hours)

**Goal:** Modify something small but real, understand where to look for breakage.

Pick one of these, difficulty increasing:

**Easy:** In [src/documents/models.py](../src/documents/models.py), find `Tag.MAX_NESTING_DEPTH` (set to 5). Change it to 3. Then find the test that validates nesting depth (search for `MAX_NESTING_DEPTH` or `nesting` in the test files). Run that test. Understand why the constraint is enforced in `clean()` rather than as a database constraint.

**Medium:** In [src-ui/src/app/services/rest/abstract-paperless-service.ts:79-96](../src-ui/src/app/services/rest/abstract-paperless-service.ts#L79-L96), find `listAll`. It uses `shareReplay({ bufferSize: 1, refCount: true })` to cache results in-memory. This means if two components call `listAll()` simultaneously, the HTTP request fires once. But if you call `clearCache()` and then `listAll()` again before the first response arrives, you get two HTTP requests. Trace whether this is a problem in practice by finding all `clearCache()` call sites.

**Hard:** Read [src/documents/workflows/actions.py:27-100](../src/documents/workflows/actions.py#L27-L100). The `build_workflow_action_context` function returns different dicts depending on whether `overrides` is None. Add a new placeholder key `"content_length"` that returns the character count of the document content. Handle both the override-present and override-absent paths correctly. Find the corresponding test file and add a test.

---

## Block 5 — Study the Architecture Critically (1.5 hours)

**Goal:** Develop opinions about what is well-designed and what isn't.

1. Read [04-architecture-and-patterns/05-patterns-catalog.md](04-architecture-and-patterns/05-patterns-catalog.md). You don't need to understand every pattern — pick 3 that you see in the code you've already read and verify you can find them.

2. Answer these questions honestly. If you can't answer one, that is your learning agenda for the full curriculum.
   - The `ConsumerPlugin` wraps the DB save *and* the file copies into `ORIGINALS_DIR`/`ARCHIVE_DIR` in one `transaction.atomic()` block. Since the filesystem can't roll back, what is left behind when the archive write fails after the original was already copied? Why is that failure mode preferable to the alternative?
   - `PaperlessObjectPermissions` returns `True` (no owner → all users can access). What is the implicit security assumption? What breaks if that assumption is violated?
   - The `listAll()` cache in `AbstractPaperlessService` is per-service-instance. Since Angular services are singletons, this means the cache lives for the browser session. What happens when another tab modifies data?

3. Read [CRITIQUE.md](CRITIQUE.md). A curriculum's self-critique is where its author is most honest.

---

## Block 6 — Orient to the Full Curriculum (30 minutes)

Read the README for each module (the `README.md` inside each `0N-*/` directory). Note which topics you already know and which are genuinely new. Prioritize the new ones.

If you have a specific skill gap (e.g., weak on async Python, or never used DRF before), go directly to the relevant module rather than reading linearly.

---

## What You Should Know After This Weekend

- The shape of the data model and the six core domain entities
- The document consumption pipeline: file → Celery task → plugin chain → DB → signals → WebSocket → Angular
- The permission model: global model-level permissions + object-level permissions via django-guardian
- Where tests live, how they're structured, and how to run a subset
- At least one genuine opinion about a design decision in the codebase
