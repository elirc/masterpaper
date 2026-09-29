# Senior Build Projects (6)

2 days–4 weeks each. Full design ceremony: problem, value, architecture decisions, files, migration, tests, security, performance, rollout/rollback, open questions, stretch. These are the kind of thing maintainers accept **only** with prior discussion — for upstream, an RFC/issue first is mandatory.

---

## P1: Race-safe duplicate handling (1–2 weeks)

Problem: checksum dedupe is a procedural pre-check ([consumer.py#L979-L1030](../../../src/documents/consumer.py#L979-L1030)); concurrent identical uploads can both pass. Product value: guarantees the core promise (no silent duplicates) under batch/mail ingestion bursts.
Design checklist: can `checksum` be unique? **No, unconditionally** — versions may share content, trash exists. Decide between: (a) partial unique index on `(checksum) WHERE root_document_id IS NULL AND deleted_at IS NULL`, (b) advisory lock keyed on checksum around check+insert, (c) idempotent upsert returning the existing doc.
Likely files: models + migration, consumer preflight, tasks result types ([data_models.py](../../../src/documents/data_models.py)), tests (true concurrency test via threads + transactions).
Migration plan: audit query for violating rows → data decision for legacy dupes (tag them?) → constraint behind a setting for one release → default on.
Security/perf: none / index write cost trivial.
Rollout/rollback: reversible migration for the index; procedural path kept as UX layer.
Open questions: does `CONSUMER_DELETE_DUPLICATES=False` intend to *allow* duplicates as a feature? (Read the setting's docs — if yes, constraint must be conditional on config, which weakens it. This question alone is RFC-worthy.)
Stretch: dedupe by perceptual hash for rescans (imagehash is already a test dep).
Interview story potential: race conditions, partial indexes, migrating constraints onto dirty data — a complete senior narrative.

## P2: Outbox for workflow side effects (1–2 weeks)

Problem: emails/webhooks enqueue outside the DB transaction — crash between commit and publish loses actions ([03-.../04](../../03-architecture-and-patterns/04-side-effects-async-and-reliability.md)).
Design: `OutboxAction` table written inside the mutating transaction; beat-driven relay publishes to Celery with attempt counts and dead-letter status; webhook/email actions become consumers of outbox rows. Files: new model+migration, [workflows/actions.py](../../../src/documents/workflows/actions.py), relay task in tasks.py, admin/UI surface for dead letters.
Tests: kill-between-commit-and-publish simulation (transaction hooks), duplicate-delivery tolerance, relay idempotency.
Rollout: shadow mode first (write outbox rows AND direct-enqueue; compare) → cut over → cleanup job. Rollback: revert to direct enqueue; outbox table remains harmless.
Open questions: ordering guarantees per document? retention?
Interview story: the outbox pattern implemented, not just recited.

## P3: views.py decomposition with import-stability guarantee (3–5 days)

Problem: 5145-line views.py ([critique #3](../../03-architecture-and-patterns/06-architecture-critique.md)). Split into `documents/views/` package (documents, search, bulk, sharing, tasks, system) with `__init__.py` re-exporting everything so [urls.py](../../../src/paperless/urls.py) and tests don't change.
Method: mechanical moves only, zero behavior diffs; enforce with an import-surface snapshot test written *first*, plus the full suite.
Rollout: one PR per section to keep review tractable. Rollback: trivial (moves).
Open question for maintainers: is churn worth it near release windows? (Timing, not correctness.)
Interview story: refactoring at scale with safety rails — reviewers' favorite competence signal.

## P4: Metrics + tracing skeleton (1–2 weeks)

Problem: no RED metrics or trace propagation ([05-.../06](../../05-quality-engineering/06-observability-and-operations.md)). Add optional OTel: Django + Celery auto-instrumentation, task-id → trace-id bridging (contextvar already exists, [tasks.py#L134](../../../src/documents/tasks.py#L134)), consumption-duration histogram, queue-age gauge; all behind `PAPERLESS_ENABLE_OTEL`.
Constraint that makes it senior: self-hosted users must pay **zero** cost when disabled — lazy imports, no-op providers. Tests: instrumentation on/off parity.
Rollout: docs + example compose with an OTLP collector. Rollback: env off.
Interview story: observability design under a "free when off" constraint.

## P5: Unify ORM-list and search-list into one authorization/pagination core (2–4 weeks)

Problem: critique #4 — [views.py#L2233-L2455](../../../src/documents/views.py#L2233-L2455) maintains two list behaviors. Extract a `DocumentResolver` that owns: permission filtering, root-only rule, ordering whitelist, pagination; both paths consume it. Property-based test: for random corpora + users, ORM path and search path agree on the *visible id set*.
Risk: subtle behavior differences are load-bearing for existing clients — start with the property test to *document* current divergence before changing anything.
Interview story: convergence refactor guided by property testing — rare and impressive.

## P6: End-to-end consumption benchmark + regression harness (3–5 days)

Problem: performance claims here are folklore; CI has no perf signal. Build a benchmark suite (pytest-benchmark or a script) over sample docs ([tests/samples/](../../../src/documents/tests/samples)): consume N PDFs, measure stage timings via the progress hooks, emit JSON; a CI job (manual trigger) compares against a checked-in baseline with tolerance.
Open questions: hardware variance in CI → relative-regression thresholds only.
Interview story: "I built the measurement before optimizing" — the correct perf origin story, and it feeds P4.
