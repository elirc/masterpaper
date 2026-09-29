# Writing PRs and RFCs

## PR description template (use for every practice ticket)

```
## What
One paragraph: the user-visible change.

## Why
The problem/ticket, and why THIS approach (one alternative named and declined).

## How tested
Exact commands + what they prove. New tests listed. Manual steps if UI.

## Risks
Blast radius, migration notes, API-version impact, rollback plan.

## Follow-ups
What you deliberately did NOT do.
```

The "Risks" section is where mid-level candidates distinguish themselves: *"Adds a nullable column — no lock risk on Postgres; UI behind existing permission check; rollback = revert, migration is reversible"* tells a reviewer you thought past your editor.

## Commits

Small, single-purpose, imperative subject ("Add mime_type filter to documents API"), body says *why* when non-obvious. Mechanical refactors (moves/renames) in separate commits from behavior changes — reviewers can then skim the big diff and study the small one. This matters double in a repo with 5k-line files (see P3).

## When to RFC (vs just PR)

RFC first when any of: new table/major schema change; new external dependency; public API shape; cross-cutting pattern (outbox, metrics); anything whose *reversal* would be expensive. In OSS terms: open an issue/discussion before investing — maintainers reject surprise architecture ([CONTRIBUTING.md](../../../CONTRIBUTING.md) describes the process for this repo).

## RFC template (tailored)

```
# RFC: <title>
Status: draft | Motivation: the problem, with anchors into src/ and (if possible) issue links
Non-goals: what this deliberately excludes
Design: data model, API, flows — diagrams over prose
Alternatives considered: ≥2, each with the reason declined
Migration & rollout: phases, flags, rollback per phase
Testing & observability: how we'll know it works / broke
What would make us reject this: honest section — cost, maintenance, timing
Open questions: for maintainers
```

Drill: write the M11 (OpenAPI typegen) RFC with this template — kata K8 grades it. Interview angle: bring a real RFC (even a practice one) to "tell me about a technical decision you drove"; documents beat anecdotes.
