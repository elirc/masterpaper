# Code Review Mindset

Review in layers, cheapest concern last:

1. **Does it work?** — happy path, stated behavior.
2. **Is it correct?** — edge cases, races, permissions, error paths. (Most review value lives here.)
3. **Will it stay correct?** — tests pinning the behavior; invariants enforced by code/DB, not comments.
4. **Does it fit?** — follows this repo's patterns (below) instead of inventing parallel ones.
5. **Is it kind to future maintainers?** — names, size, docs for contracts.

## Repo-specific checklist ("does it fit" for paperless-ngx)

- New endpoint: registered on the router or wired in [urls.py](../../../src/paperless/urls.py); uses the standard permission classes/mixins ([views.py#L955-L961](../../../src/documents/views.py#L943-L961)); appears correctly in the OpenAPI schema; API-version impact stated.
- New read path: permission filtering applied and *shown* in the PR description (the [05-.../05 checklist](../../05-quality-engineering/05-security-checklist.md)).
- Slow work: in a task, never a view; user-visible via PaperlessTask; progress if long.
- New queryset in a list: prefetch/select_related audit (compare [views.py#L1041-L1066](../../../src/documents/views.py#L1035-L1066)).
- Soft-delete awareness: correct manager chosen and justified (`objects` vs `global_objects` vs `deleted_objects`).
- Frontend: strings via `$localize`; HTTP through the service layer (cache busting!); spec colocated; typed shapes in [data/](../../../src-ui/src/app/data) updated.
- Python: typed defs (mypy baseline must not grow); ruff clean; tests use factories + frozen time where relevant.
- Migrations: present, reversible or explicitly one-way, backfill separated from schema.

## Comment style

Formula: **impact → evidence → path forward**, phrased about the code, not the author. Severity-tag your comments (blocking / important / nit) so the author can triage — exactly like the katas grade findings.

> **blocking:** This queryset skips `ObjectOwnedOrGrantedPermissionsFilter`, so user B's documents appear in user A's export (repro: two-user test like test_api_permissions.py). Routing through `self.filter_queryset(self.get_queryset())` keeps the standard chain.

> **nit:** `getDocs2()` — naming it `getVisibleDocuments()` would save the next reader a hop.

Anti-patterns: style comments on a correctness PR (batch them or automate them — ruff/eslint exist for a reason); "why didn't you just…" (ask what constraint you're missing first — half the time the answer is in a signal handler you haven't read); approving with unresolved blocking comments.

Drill: review one of your own old PRs (any project) with the five layers, writing at least one finding per layer. Strong = your layer-2 finding is something you genuinely missed at the time.
