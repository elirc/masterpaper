# Review Katas

Nine fake PRs. For each: read the intent and diff summary, review as if on the team, then check against expected findings. Findings are graded **Blocking** (must fix), **Important** (should fix or justify), **Optional** (style/foresight). All diffs are invented; the *files they resemble* are real.

Scoring per kata: all blockers found = pass; blockers + importants = strong; inventing false blockers = −1 (over-flagging erodes trust — a real review failure mode).

---

## Kata 1: "Add `favorite` flag to documents"

Author intent: users can star documents.
Fake diff summary: adds `favorite = BooleanField(default=False)` to `Document`, adds it to `DocumentSerializer` fields, adds a checkbox in document-detail component. No migration file. Filter not added.
Files this resembles: [models.py#L157](../../../src/documents/models.py#L157-L350), [serialisers.py#L989](../../../src/documents/serialisers.py#L989-L1260)
Expected findings — Blocking: missing migration; favorite is per-*user* data modeled as per-*document* (whose favorite? — data-model error). Important: no filter/ordering support (the feature is unusable at scale); TS `Document` interface not updated. Optional: consider SavedView integration instead.
Good review comment example:
> Modeling: `favorite` on Document makes one user's star global. A `M2M(User)` through-table (or a UiSettings-style per-user store) matches how ownership works elsewhere in this codebase — see `ModelWithOwner` (models.py#L32). Happy to pair on the migration.

## Kata 2: "Speed up document list"

Fake diff summary: removes `prefetch_related("tags", ...)` from `DocumentViewSet.get_queryset` "because the query was slow in dev", adds `@cache_page(60)` to `list()`.
Files this resembles: [views.py#L1035-L1066](../../../src/documents/views.py#L1035-L1066)
Expected findings — Blocking: `cache_page` caches *across users* → permission leak (cached page built for user A served to user B); removing prefetch trades one slow query for N+1s that are worse at page size 100. Important: no measurement attached; "slow in dev" isn't evidence. Optional: propose `fields=` param usage or DB indexes with an EXPLAIN.

## Kata 3: "Retry failed consumes automatically"

Fake diff summary: adds `autoretry_for=(Exception,), max_retries=5` to `consume_file`.
Files this resembles: [tasks.py#L123-L220](../../../src/documents/tasks.py#L123-L220)
Expected findings — Blocking: consumption is not idempotent end-to-end — duplicates rejected by checksum would make retries fail differently, and partial failures (post-commit) would *re-consume and duplicate*; original file may already be deleted (L737-L743) so retry input is gone. Important: retrying `Exception` includes permanent errors (unsupported type) — wasted work, confusing task history. Optional: retry only preflight-stage IO errors.
This kata's lesson is the sentence from [03-.../04](../03-architecture-and-patterns/04-side-effects-async-and-reliability.md): *retry policy must follow idempotency.*

## Kata 4: "Let workflows call internal services"

Fake diff summary: removes the `is_public_ip` loop in `WebhookTransport` "since it broke my homelab setup".
Files this resembles: [webhooks.py#L43-L49](../../../src/documents/workflows/webhooks.py#L43-L49)
Expected findings — Blocking: deletes the private-IP defense for every operator who set `PAPERLESS_WEBHOOKS_ALLOW_INTERNAL_REQUESTS=false`, to fix one user's config problem that the setting already solves. Important: the loop is the *only* runtime private-IP check on the webhook path (`send_webhook` calls `validate_outbound_http_url` with `allow_internal=True`, [webhooks.py#L86-L92](../../../src/documents/workflows/webhooks.py#L86-L92)). Optional: docs pointer for homelab users.

> Status 2026-10-06: the shipped default is already permissive — `WEBHOOKS_ALLOW_INTERNAL_REQUESTS` defaults to `"true"` ([settings/__init__.py#L1158-L1161](../../../src/paperless/settings/__init__.py#L1158-L1161); `docs/configuration.md` says "Defaults to true, which allows internal requests"). So internal/metadata targets are reachable out of the box; the block is opt-in. A stronger version of this kata: review a PR that flips the default to `false` — weigh the security gain against breaking every homelab webhook on upgrade.

## Kata 5: "Show upload errors nicer"

Fake diff summary: in `uploadFile`, replaces the error callback with `catchError(() => EMPTY)` plus a generic toast "Upload failed".
Files this resembles: [upload-documents.service.ts#L44-L59](../../../src-ui/src/app/services/upload-documents.service.ts#L44-L59)
Expected findings — Blocking: swallows the 400 branch that surfaces *serializer validation messages* (`error.error.document`) — users lose the reason ("duplicate", "unsupported type"). Important: `EMPTY` completes silently; the status entry stays stuck in UPLOADING phase forever. Optional: i18n via `$localize` (repo convention) for the new string.

## Kata 6: "Cleanup: merge preflight into ConsumerPlugin"

Fake diff summary: deletes `ConsumerPreflightPlugin` and `AsnCheckPlugin`, inlines their checks at the top of `ConsumerPlugin.run`, drops the second ASN check "because it's redundant".
Files this resembles: [tasks.py#L140-L155](../../../src/documents/tasks.py#L140-L155), [consumer.py#L954-L1105](../../../src/documents/consumer.py#L954-L1105)
Expected findings — Blocking: the second ASN check is not redundant — `BarcodePlugin` runs between them and can *set* the ASN from a barcode; removing the re-check readmits duplicate ASNs. Important: preflight runs before Collate/Barcode by design (fail fast before expensive work); inlining changes failure ordering and progress messages (user-visible contract). Optional: if simplification is the goal, propose documenting plugin order instead.

## Kata 7: "Add CSV export endpoint"

Fake diff summary: new `@action(detail=False) def export_csv(self, request)` that iterates `Document.objects.all()`, builds a CSV string in memory, returns it.
Files this resembles: [views.py#L943+](../../../src/documents/views.py#L943-L1066), [bulk_download.py](../../../src/documents/bulk_download.py)
Expected findings — Blocking: `objects.all()` skips permission filtering (kata 2's leak, write-path variant). Important: unbounded memory (build 100k rows in RAM) — stream or paginate; long request in web tier violates the accept-then-queue norm for potentially-huge work (compare bulk_download running as a task). Optional: content-disposition/encoding details (see `serve_file`'s RFC 5987 handling, [views.py#L4502-L4522](../../../src/documents/views.py#L4473-L4522)).

## Kata 8: "Fix flaky test"

Fake diff summary: adds `@pytest.mark.flaky(reruns=5)` to a failing consumer test and `time.sleep(2)` before an assertion.
Files this resembles: [src/documents/tests/test_consumer.py](../../../src/documents/tests/test_consumer.py); note the repo *does* ship pytest-rerunfailures ([pyproject.toml#L122](../../../pyproject.toml#L110-L126))
Expected findings — Blocking: none technically — which is the trap. Important: sleeps + blanket reruns hide a real ordering bug (probable cause: xdist parallelism + shared scratch dir — investigate `--dist=loadscope` implications); flake tools are for *known-external* nondeterminism, not undiagnosed races. Ask for the root cause or a tracking issue. Optional: time-machine for time-based assertions (already a dependency).

## Kata 9: "Bulk edit: skip permission check for owners"

Fake diff summary: in the bulk-edit view, replaces the per-id permission verification with `if all(doc.owner_id == request.user.id for doc in docs[:10]): proceed` "as an optimization" (checks only the first 10).
Files this resembles: [views.py#L2645-L2733](../../../src/documents/views.py#L2645-L2733)
Expected findings — Blocking: authorization sampling — ids 11+ are unchecked (trivial IDOR: put one owned doc first, 999 unowned after). Important: even the intent is wrong — object perms allow non-owners with `change_document`; the optimization breaks legitimate sharing. Optional: if perf is the concern, the existing `_has_document_permissions` set-based check is already bulk — ask for profiling data.

---

**Language coaching:** notice the comment style in the examples — name the risk, cite the in-repo precedent, offer a path, stay kind. "This is wrong" teaches nothing; "this breaks X because Y, here's the pattern at Z" upgrades the author *and* survives being wrong gracefully. Interview tie-in: code-review rounds ([08-.../05](../08-interview-prep/05-debugging-and-code-review-rounds.md)) reuse katas 2, 3, and 9 under time pressure.
