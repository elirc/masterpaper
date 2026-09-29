# Architecture Critique

An honest assessment, written as if you owned this system for the next quarter. This file doubles as system-design interview material — [08-.../04-system-design-from-this-repo.md](../08-interview-prep/04-system-design-from-this-repo.md) walks the same ground as a whiteboard exercise.

## Strongest design choices (defend these if asked)

1. **The web tier never does heavy work.** Every slow path is a Celery task with progress reporting ([tasks.py](../../../src/documents/tasks.py)); the upload endpoint is durable-then-async ([views.py#L3098-L3160](../../../src/documents/views.py#L3098-L3160)). This is the difference between "works in demo" and "works with a 200-page scan."
2. **Authorization is structural, not sprinkled.** Owner-or-object-perms lives in permission classes, filter backends, count subqueries, and even the search query ([03-validation-auth-and-permissions.md](03-validation-auth-and-permissions.md)). New endpoints inherit safety by using the standard mixins.
3. **Security engineering where it counts:** SSRF-pinned webhook transport ([webhooks.py](../../../src/documents/workflows/webhooks.py)), MIME sniffing over extension trust ([consumer.py#L427](../../../src/documents/consumer.py#L425-L470)), capability share links with expiry, CSRF-aware SPA session auth.
4. **Crash-safety of user data:** originals deleted only after commit ([consumer.py#L737-L743](../../../src/documents/consumer.py#L737-L743)); trash with retention; sanity checker as reconciler. The system's core promise — *never lose a document* — is visible in code structure.
5. **Extensibility without forking:** parser registry, workflows, scripts, webhooks (Pattern cards 3 and 14).
6. **Incremental strictness:** typed Python behind mypy/pyrefly baselines; strict pytest markers; per-path ruff exemptions — a codebase that ratchets quality instead of declaring bankruptcy.

## Risks and tradeoffs (ranked; each = a mid-ticket or kata)

| # | Risk | Evidence | Impact | Confidence |
| --- | --- | --- | --- | --- |
| 1 | **Duplicate-consumption race**: checksum dedupe is procedural pre-check, not a DB constraint | [consumer.py#L979-L1030](../../../src/documents/consumer.py#L979-L1030); [models.py#L216-L221](../../../src/documents/models.py#L216-L221) | duplicate documents under concurrent identical uploads; cleanup burden | High that the race exists; Low severity (self-heals via sanity/duplicate UI) |
| 2 | **Signal-driven file renaming** couples persistence to filesystem side effects invisibly | [handlers.py#L431-L434](../../../src/documents/signals/handlers.py#L431-L434); bug comment L963-L973 | already caused issue #12386-class bugs; every new `save()` caller is a hazard | High (documented in-code) |
| 3 | **views.py / serialisers.py size** (5145 / 3440 lines) | file sizes | slows navigation and review; merge conflicts | High (cost), Medium (urgency) |
| 4 | **Dual list() paths** (ORM vs search) must agree on permissions/pagination/ordering | [views.py#L2233-L2455](../../../src/documents/views.py#L2233-L2455) | behavioral drift between filtered list and search results | Medium |
| 5 | **Frontend type drift** — hand-mirrored interfaces vs serializers | [src-ui/src/app/data/](../../../src-ui/src/app/data) | silent runtime undefineds after backend changes | High (mechanism), Medium (frequency) |
| 6 | **`listAll()` page_size 100000** as reference-data assumption | [abstract-paperless-service.ts#L86-L93](../../../src-ui/src/app/services/rest/abstract-paperless-service.ts#L81-L96) | degradation for power users with 10k+ tags | Medium |
| 7 | **No outbox** for workflow side effects | [04-side-effects...](04-side-effects-async-and-reliability.md) | lost webhooks/emails on crash between commit and publish | Medium; Low severity for the domain |
| 8 | Mailbox mutation not transactional with ingestion | [mail.py#L241-L360](../../../src/paperless_mail/mail.py#L241-L360) | mail marked processed though consume failed (or vice versa) — *investigate exact ordering* | Medium |

## "What I'd change owning this for 3 months" (prioritized)

1. **Make dedupe race-safe** — add a partial unique index on `checksum` for root, non-deleted docs *if* product semantics allow (versions share content!), else a advisory-locked check. Migration path: audit query for existing dupes → feature-flagged constraint → keep procedural path as UX. Test: concurrent consume of identical bytes (two workers), assert one Document. This is deliberately hard — do it as the capstone kata ([06-.../04](../06-contribution-practice/04-refactor-and-design-katas.md) K1).
2. **Extract views.py into a package** (`views/documents.py`, `views/bulk.py`, `views/sharing.py`, `views/system.py`) with re-exports so `urls.py` imports don't change. Zero behavior change, mechanical, giant readability win. Test strategy: import-surface snapshot + existing suite.
3. **Generate the TS API client** from the OpenAPI schema in CI; diff against `data/` interfaces to start, swap imports gradually.
4. **Unify the two list paths** behind one "resolve ids + permissions" component; property-test that search-filtered and ORM-filtered results agree on visibility.
5. **Introduce an outbox table** for workflow email/webhook actions (design first as an RFC — [07-.../02](../07-career-and-collaboration/02-writing-prs-and-rfcs.md)).

Each recommendation names its migration path and test strategy above — that pairing (change + how to land it safely) is precisely what separates a mid-level answer ("split the big file") from a senior one ("split it with re-exports so the public import surface is stable, verified by the existing suite").

## Confirmed vs hypothesis

Confirmed by code/comments: #2 (in-code bug reference), #3, #5, #6 (mechanisms visible). Hypotheses needing a repro or maintainer input: #1 (race window size), #4 (actual drift examples), #7/#8 (crash-timing losses). Never present the second group as bugs — present them as questions with evidence. That habit is also how you survive technical deep-dive interviews.
