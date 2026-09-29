# Writing PRs And RFCs

## PR Description Template

```md
## What changed
- ...

## Why
- ...

## How tested
- `uv run pytest ...`
- `cd src-ui && pnpm run test -- ...`

## Risk
- Permissions:
- Data migration:
- Async/side effects:
- Compatibility:

## Screenshots/logs
- ...

## Follow-ups
- ...
```

For this repo, mention whether the change touches API contracts, migrations, search index, Celery tasks, frontend routes/services, or Docker/runtime behavior.

## Commit Messages

Good:

- `Fix document search permission filtering for shared documents`
- `Add API test for processed mail bulk delete permissions`
- `Document upload: preserve task id response compatibility`

Weak:

- `fix stuff`
- `cleanup`
- `AI changes`

## When To Write An RFC

Write an RFC before work that changes public API behavior, migrations with user data risk, workflow side effects, auth/permission semantics, async architecture, search backend behavior, or major UI workflows.

## RFC Template

```md
# RFC: [Title]

## Problem
What user or maintainer pain exists?

## Current Behavior
Anchor real files and tests.

## Proposal
What changes? What stays compatible?

## Alternatives
At least two.

## Migration Plan
Schema, data, rollout, rollback.

## Security And Privacy
Permissions, IDOR, SSRF, secrets, public links.

## Performance
Queries, workers, cache, index, UI.

## Test Plan
Unit, API, worker, UI, e2e, migration.

## Open Questions
What needs maintainer input?
```

Drill: write a one-page RFC for processed mail uniqueness using [`ProcessedMail`](../../../src/paperless_mail/models.py#L316-L350) and [`mail.py`](../../../src/paperless_mail/mail.py#L689-L697).
