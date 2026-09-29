# Writing PRs and RFCs

A PR description is not documentation of what the code does — the code does that. A PR description explains why the change exists and what the reviewer needs to know to evaluate it.

An RFC (Request for Comments) is a design document for changes too large or consequential to review as code. It proposes an approach before implementation, collecting feedback when the cost to change direction is still low.

---

## The PR Description Template

```
## Problem

One paragraph. What is broken, missing, or wrong? Include user-facing symptoms,
not internal technical state. "Users cannot filter documents by date range" is
better than "the DateFilter is not implemented."

## Solution

One paragraph. What does this PR do? Focus on the approach, not the implementation
details. "Adds a DateRangeFilter to DocumentFilterSet that maps to a
BetweenDates ORM query" is better than "I added the filter in filters.py."

## What to look at in the diff

3-5 bullet points. Direct the reviewer's attention to the interesting parts.
Skip the obvious (generated migrations, package.json changes).

- `src/documents/filters.py` — the new DateRangeFilter implementation
- `src/documents/serialisers.py:L230` — the workaround for DRF issue #7173
  that I needed to apply to the new filter as well
- `src/documents/tests/test_filters.py` — edge cases: invalid dates, reversed
  date ranges, timezone handling

## Testing

How to manually verify the change. Not a substitute for automated tests,
but useful for reviewers who want to try it.

## Linked issues

Fixes #1234
Related: #456
```

---

## The Section That Most PRs Skip: "What to look at"

This section is the highest-value thing you can add. Reviewers have limited time. Without guidance, they review the diff top-to-bottom, spending equal time on the migration (boring) and the permission check (important). With guidance, reviewers spend their time on the parts that need scrutiny.

Think of it as: "If I were reviewing this, where would I look for bugs?" Put that answer in the PR description.

---

## What Not to Put in a PR Description

- A restatement of what the code does ("In `filters.py`, I added a `DateRangeFilter` class that...")
- "As per the issue" with a link and no further context — the reviewer shouldn't have to read the issue to understand the PR
- A list of all files changed — the diff shows that
- Defensive justifications for every decision — if you made a non-obvious choice, one sentence in the description or an inline code comment is enough

---

## Writing an RFC

Use an RFC when:
- The change requires modifying multiple subsystems
- You're proposing to add a new dependency
- The change has trade-offs where a wrong choice is hard to reverse
- You want technical consensus before writing code

**RFC Structure:**

```
# Title: Concise description of the proposal

## Status
Draft / In Review / Accepted / Rejected / Implemented

## Problem
What problem does this solve? Why now?

## Proposal
The proposed approach. Enough detail to evaluate trade-offs.

## Alternatives Considered
At least 2 other approaches. Why they were rejected.

## Trade-offs
What does this approach make easier? What does it make harder?
What would need to change to reverse this decision in 12 months?

## Open Questions
Things you don't know yet. "How does this interact with X?"

## Implementation Plan
High-level steps. Not a full task breakdown, but enough to
estimate effort.
```

---

## Example: RFC for Service Layer Refactor

**Problem:** Business logic is distributed across serializers, signal handlers, and tasks. Testing business logic requires setting up HTTP requests or Celery task execution. Reusing logic between the API and non-API contexts (management commands, tasks) requires duplication or indirect imports.

**Proposal:** Introduce a `DocumentService` class in `src/documents/services.py` that encapsulates document business logic. Initial methods: `consume(consumable, overrides) -> Document`, `classify(document, classifier) -> DocumentMetadataOverrides`. Existing callers (consumer task, serializer `create()`) delegate to `DocumentService`.

**Alternatives:**
1. Standalone functions (not a class) — avoids class instantiation overhead, but loses cohesion. Rejected: the methods share state (the classifier) that benefits from class-level initialization.
2. Keep current architecture — acceptable for current scale. Rejected: the testing cost compounds as the codebase grows.

**Trade-offs:**
- Easier: unit testing business logic without HTTP context; reusing logic in management commands
- Harder: the refactor touches multiple files and signal handlers; the first version will be incomplete

**Open questions:** How do Django signals interact with service methods? Do we route through signals or call service methods directly?

---

## Communicating Technical Decisions in Code

When you make a non-obvious decision in code, a one-line comment explaining the why is better than an RFC:

```python
# Use `Document.global_objects` instead of `Document.objects` here —
# trash tasks must see soft-deleted documents.
Document.global_objects.filter(deleted_at__isnull=False).delete()
```

The rule: if a future developer might read this code, not understand why, and "fix" it to the wrong thing, add a comment. The comment prevents the regression.

---

## Pitfall Checklist

- **PR description written after the code:** Write the problem statement before the code. If you can't explain the problem in one paragraph, you don't understand the problem well enough to solve it yet.
- **RFC for a small change:** An RFC for adding a field to a model is overhead. RFCs are for architectural decisions, not implementation details.
- **No alternative considered:** An RFC that proposes one approach without considering alternatives is a plan looking for approval, not a genuine request for feedback. Include at least one real alternative with a real reason it was rejected.
- **"As the team agrees, we will..."** in an RFC — RFC writing often uses the future tense. Don't pre-decide consensus. Write "I propose..." and let reviewers respond.
- **PR description as test plan:** "Test: manual testing confirmed it works" is not a test plan. The test plan should be the automated tests you wrote. Manual testing supplements; it doesn't replace.
