# Refactor and Design Katas

Paper exercises (some optionally coded). Each has self-grading criteria; do them after the corresponding architecture files.

## K1: Boundary leak — the signal that moves files
Rework the design so document saves don't implicitly rename files ([handlers.py#L431-L434](../../../src/documents/signals/handlers.py#L431-L434), bug comment L963-L973). Produce: (1) options table — explicit service call vs collecting rename intents vs keep-signal-but-lock; (2) the compatibility problem (every existing `save()` caller relies on the behavior); (3) chosen migration path.
Self-grade: Solid = options with tradeoffs. Strong = your plan survives the question "how do you find every caller that depends on the implicit behavior?" (answer shape: instrument the signal, log call stacks in staging, then migrate call sites).

## K2: Outbox/eventing change
Design P2 (outbox) as a one-page RFC using the template in [07-.../02](../../07-career-and-collaboration/02-writing-prs-and-rfcs.md). Strong = includes shadow-mode rollout and a dead-letter UX, and states what you *lose* (latency, a table to operate).

## K3: Split a module
Do P3's plan for [serialisers.py](../../../src/documents/serialisers.py) (3440 lines) instead of views. Strong = your grouping follows *consumer* boundaries (document core / bulk ops / tasks / sharing / settings) rather than alphabet, and you write the import-stability test first.

## K4: Remove duplication
`_get_selection_data_for_queryset` ([views.py#L980-L1033](../../../src/documents/views.py#L980-L1033)) builds five near-identical annotated count blocks. Design the generic helper; compare against [permissions.py#L223-L255](../../../src/documents/permissions.py#L223-L255) which already generalizes a cousin of this. Strong = you articulate when NOT to DRY (if the five diverge in future permission behavior, premature abstraction hurts) and still ship the helper because the divergence is speculative.

## K5: Improve type safety
`overrides = plugin.metadata` threads untyped mutation through the pipeline ([tasks.py#L192](../../../src/documents/tasks.py#L166-L216)). Propose: immutable `DocumentMetadataOverrides` with an explicit `merge()` (one exists — check [data_models.py](../../../src/documents/data_models.py) for `update`), plugins returning deltas. Strong = you handle the "last writer wins vs merge" semantics that mutation currently hides.

## K6: Design a migration
`created` is a `DateField` but workflow scheduling and UIs increasingly want datetimes ([models.py#L244-L248](../../../src/documents/models.py#L244-L248)). Design the Date→DateTime migration: column add, backfill policy (midnight in whose timezone?), API compatibility (serializers must keep emitting dates for old clients — versioning!), index swap, rollout. Strong = the timezone decision is explicit and justified, and you enumerate every consumer of `created` first (filters, ordering, scheduled workflows [tasks.py#L473-L477](../../../src/documents/tasks.py#L466-L478), filename templates).

## K7: Reduce N+1
Audit `GlobalSearchView` ([views.py#L3386-L3601](../../../src/documents/views.py#L3386-L3390)) — it queries many object types. Predict N+1s from the code, then (if running locally) count queries with `assertNumQueries`-style probes. Strong = a fix list ordered by measured cost, not by code smell.

## K8: Write an RFC
Full RFC for M11 (OpenAPI-generated TS types) aimed at real maintainers: motivation with drift examples, alternatives (manual discipline, runtime validation, codegen), incremental adoption, CI cost. Strong = a "what would make us reject this" section written by you, honestly.

## K9: Review a flawed PR under time pressure
Take review kata 9 (authorization sampling) and write the *full* review — summary verdict, line comments, suggested test — in 20 minutes on the clock. Strong = your top comment leads with the security impact in one sentence and proposes the concrete fix (use the existing bulk perm check), not just the objection.
