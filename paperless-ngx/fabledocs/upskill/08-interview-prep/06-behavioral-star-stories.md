# Behavioral STAR Stories — 9 Worksheets

Sourced from work you actually do in this curriculum (tickets/projects/study). Fill each worksheet **after** doing the source work — invented stories collapse under follow-up questions; real ones deepen. Rehearsal check for every story: under 2 minutes? concrete numbers/files? ends with impact + what you'd do differently?

---

## Story 1: Learning a large unfamiliar codebase fast
Prompts: "Tell me about ramping up on a complex system" / "How do you approach unfamiliar code?"
Source: tracks 01–03 of this curriculum.
S/T: 26k-line Django+Angular DMS, needed working mental model in days. A: entry-points-first method (urls → schema → one full flow), traced upload-to-searchable end to end, wrote flow docs with file anchors. R: could locate the enforcement point for any behavior (permissions, dedupe, renaming) in minutes; produced a reading guide others could follow.
Senior-signal details: method over heroics; the invariant-first framing ("never lose a document" organizes the design).
Resume bullet: *Reverse-engineered a 26k-line production document-management system into a documented architecture map and risk register.*

## Story 2: Finding a race condition by reading, not reproducing
Prompts: "A subtle bug you found" / "Attention to detail."
Source: duplicate-detection TOCTOU analysis ([Flow 1](../01-codebase-cartography/05-key-flows.md), [critique #1](../03-architecture-and-patterns/06-architecture-critique.md)).
S/T: dedupe was a procedural pre-check; asked "what enforces this under concurrency?" A: verified checksum column non-unique, mapped the race window, designed the partial-unique-index fix incl. legacy-data migration (project P1). R: a concrete, evidence-backed risk writeup distinguishing confirmed mechanism from unproven frequency.
Senior-signal: honest uncertainty labeling; constraint-vs-check vocabulary.
Resume bullet: *Identified and designed the fix for a concurrency gap in a dedupe pipeline (partial unique index + staged migration).*

## Story 3: Cross-layer feature delivery
Prompts: "Walk me through a feature you shipped end to end."
Source: whichever mid ticket you complete (M5 bulk set-created-date recommended).
Worksheet: S/T = the user problem; A = design note first (API shape, authz, migration), then serializer → bulk method → UI → two-user permission tests; R = the PR + what review taught you.
Senior-signal: the design-note-before-code habit; deny-path tests.

## Story 4: Hidden coupling / production-bug class
Prompts: "A time something broke in a way nobody expected."
Source: the save-triggers-file-renaming signal and its documented race ([handlers.py#L963-L973](../../../src/documents/signals/handlers.py#L963-L973), kata K1).
S/T: document saves implicitly rename files on disk; a workflow save once reverted a concurrent rename (upstream issue referenced in code). A: studied the fix (restricted `update_fields`), designed the longer-term decoupling options. R: articulate why implicit cross-layer effects are a bug *class*, with remediation ladder.
Senior-signal: reasoning about a bug you didn't cause; class-not-instance thinking.

## Story 5: Performance investigation done right
Prompts: "Tell me about a performance problem."
Source: [05-.../04](../05-quality-engineering/04-performance-thinking.md) drill + kata K7, or ticket M9 with real measurements.
Must include: a number ("query count went from N+2·rows to 3"), the measure-first step, and where you stopped optimizing.

## Story 6: Technical disagreement
Prompts: "Disagreed with a teammate/reviewer?"
Source: any review kata where you'd push back (kata 3's "retries are best practice" is ideal), or a real review exchange from your past reframed with this vocabulary.
Structure: restate their view → shared goal (reliability) → evidence (non-idempotent task, deleted originals) → cheap experiment → committed to outcome.
Senior-signal: you were *specific about the evidence that would change your mind*.

## Story 7: Security thinking beyond the ticket
Prompts: "A time you caught a security issue" / "How do you think about security?"
Source: the SSRF webhook study (Flow 6) + applying the [security checklist](../05-quality-engineering/05-security-checklist.md) to katas 4/7/9.
R: can explain DNS rebinding and why "block private IPs" alone is insufficient — this story doubles as a technical deep-dive answer.

## Story 8: Operating/debugging under ambiguity
Prompts: "Production is broken, no obvious cause — what do you do?"
Source: the runbook drill ([05-.../06](../05-quality-engineering/06-observability-and-operations.md)) + debugging scenarios.
Structure: cheapest-probe ordering, three meanings of "success," when you escalate vs dig.

## Story 9: A mistake
Prompts: "Tell me about a mistake" — they're asking whether you have a *learning loop*, not a confession.
Source: your honest miss from this curriculum — e.g., an annotation drill where you missed the hidden input, or grading yourself Basic on a kata you expected to ace.
Structure: the miss → why your process allowed it → the process change (e.g., "I now list hidden inputs — settings, DB state, signals — before reading any function body") → evidence it stuck.
Senior-signal: process fix, not "I'll be more careful."

---

Mapping table (prompt → story): complex codebase→1 · detail/bug→2 · delivery→3 · unexpected failure→4 · performance→5 · conflict→6 · security→7 · ambiguity→8 · mistake→9. Nine stories cover ~95% of behavioral prompts; rehearse the 2-minute and 30-second versions of each.
