# Learning Rubrics

Observable behaviors, not vibes. Self-assess honestly; "interview-ready" is what you must be able to *do aloud under pressure*, which lags what you can do quietly at a desk by about a week of rehearsal.

## Codebase navigation

| Junior | Mid | Senior | Interview-ready when… |
| --- | --- | --- | --- |
| Finds a named file; follows one function | Locates the enforcement point for a behavior (perm check, validation, side effect) within minutes, cross-layer | Predicts where something *should* live before looking; spots what's missing (no rate limit here?) | you can answer "where would X be checked?" for 5 random behaviors, citing files from memory |

## API & data modeling

| Junior | Mid | Senior | Interview-ready when… |
| --- | --- | --- | --- |
| CRUD endpoints, basic FK schema | Designs pagination/filtering/versioned errors; models soft delete and M2M correctly; writes the migration | Designs for concurrency (constraints vs checks), plans zero-downtime migrations, reasons about contract evolution | Q5 (versioning) and Q12 (migration) from [03-api cards](../08-interview-prep/03-api-and-data-modeling-questions.md) flow in <2 min each |

## Authorization & security

| Junior | Mid | Senior | Interview-ready when… |
| --- | --- | --- | --- |
| Adds a login check | Object-level checks + list filtering; writes deny-path tests | Enumerates leak channels (counts, search, sockets, aggregates); threat-models features; knows SSRF/IDOR/XSS mechanics with mitigations | the IDOR drill ([03-.../03](../03-architecture-and-patterns/03-validation-auth-and-permissions.md)) yields 5+ channels unprompted |

## Async & reliability

| Junior | Mid | Senior | Interview-ready when… |
| --- | --- | --- | --- |
| "Put it in a queue" | Designs the ticket contract, progress channel, task-status store; knows retry basics | Analyzes idempotency before retries; names at-least-once consequences; knows outbox/reconciler patterns and when they're overkill | you can tell the "why consume_file must NOT retry" story with anchors, unrehearsed |

## Frontend engineering

| Junior | Mid | Senior | Interview-ready when… |
| --- | --- | --- | --- |
| Components + fetch | Service-owned state, typed API layer, cache with invalidation, spec-per-service | Rendering-cost model, bundle strategy, real-time channels incl. their authz, i18n/a11y as constraints | frontend cards Q4/Q6 land with the `shareReplay`/WS-permission specifics |

## Debugging

| Junior | Mid | Senior | Interview-ready when… |
| --- | --- | --- | --- |
| Reads the error, tries fixes | Reproduce→narrow→hypothesize loop; cheapest probe first; adds regression test | Disambiguates vocabulary ("success" ×3), reasons across stores (DB/disk/index), fixes the class + adds detection | D1 sim scores ≥16/20 on the rubric |

## Code review

| Junior | Mid | Senior | Interview-ready when… |
| --- | --- | --- | --- |
| Style comments | Finds correctness/authz blockers; severity-tags; kind specific language | Catches contract/idempotency/migration risks; distinguishes taste from defects; teaches through comments | R1–R3 katas: all blockers, zero false blockers |

## Communication

| Junior | Mid | Senior | Interview-ready when… |
| --- | --- | --- | --- |
| Describes what code does | PR descriptions with risk/rollback; asks evidence-backed questions | RFCs with alternatives + rejection criteria; disagreement script; runbooks | 3 STAR stories under 2:00 with concrete anchors |

## Self-assessment checklist (tick when true)

- [ ] I can draw the runtime map (web/worker/beat/redis/db/files/index) and narrate a crash at any point.
- [ ] I can walk upload→searchable citing ≥6 files.
- [ ] I can name the exact line class that stops user A reading user B's document on 4 different routes.
- [ ] I can explain the SSRF transport line by line.
- [ ] I have completed ≥2 tickets with PR-form writeups.
- [ ] I have recorded myself doing the system-design walkthrough and listened back.
- [ ] My 9 STAR worksheets are filled with real sourced details.
