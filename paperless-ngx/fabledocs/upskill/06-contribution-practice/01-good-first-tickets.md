# Good First Tickets (16)

Format per ticket: Difficulty/time · Skills · Story · Why good · Acceptance criteria · Read first · Files touched · Plan · What could go wrong · Checks · Interview story potential. Ticket 1 is written in full ceremony as the model; the rest are compact but complete. All are practice tickets against this clone — validate against the upstream issue tracker before proposing any for real.

---

## Ticket 1: Surface `duplicate_in_trash` distinctly in the upload toast

Difficulty: Easy — Estimated time: 3–5 h
Skills practiced: Angular service/component flow, WS message handling, i18n, backend reading.
Story: As a user whose upload was rejected because the duplicate sits in the trash, I want the toast to say so and link to the trash, so I don't hunt for a document that's hidden.
Why this is a good contribution: pure UX add on an existing, typed backend signal; zero schema or API change; blast radius = one toast path.
Acceptance criteria:
- [ ] Upload of a checksum-duplicate whose original is trashed shows a distinct message (localized) with a link/route to trash.
- [ ] Regular duplicate message unchanged; jest spec covers both branches.
Read these anchors first: [consumer.py#L995-L1030](../../../src/documents/consumer.py#L995-L1030) (backend emits `DOCUMENT_ALREADY_EXISTS_IN_TRASH`); [tasks.py#L198-L203](../../../src/documents/tasks.py#L198-L203) (`ConsumeFileDuplicateResult.duplicate_in_trash`); [websocket-status.service.ts](../../../src-ui/src/app/services/websocket-status.service.ts) (where failure messages land); [upload-documents.service.ts#L44-L58](../../../src-ui/src/app/services/upload-documents.service.ts#L44-L58).
Files likely touched: websocket-status.service.ts (message mapping), a toast/consumer-status component, spec files.
Implementation plan: 1. Trace how the status short-message reaches the UI. 2. Map the `_in_trash` variants to new localized strings. 3. Add routerLink to `/trash`. 4. Specs for both duplicate variants.
What could go wrong: hardcoding English (must use `$localize`); breaking the generic failure branch.
Suggested checks: `pnpm test`, manual upload of a trashed duplicate.
Review questions to expect: "Why not change the backend message?" (Because the short-message enum is a contract; UI owns presentation.)
Interview story potential: "Traced a websocket status contract across four layers to fix a misleading error message."

## Ticket 2: Add `page_count` to the document-card large view
Easy, 2–4 h. Angular templates + data plumbing. Story: users comparing scans want page counts at a glance. Read: [document-card-large](../../../src-ui/src/app/components/document-list/document-card-large), `Document` interface ([document.ts](../../../src-ui/src/app/data/document.ts) — field already exists, [models.py#L232-L242](../../../src/documents/models.py#L232-L242)). Criteria: shown when non-null, hidden when null, spec updated, localized label. Risk: card layout overflow in small widths. Rejection risk: maintainers may consider cards intentionally minimal — check display settings pattern first (cards have configurable fields — *investigate* `displayFields`). Interview story: "Shipped a UI change end to end incl. null-state and i18n."

## Ticket 3: `--dry-run` summary line for `document_retagger`
Easy–Medium, 4 h. Django management commands. Read: [management/commands/document_retagger.py](../../../src/documents/management/commands/document_retagger.py). Story: admins want "would change N documents" at the end of a dry run. Criteria: count printed once, covered by a management-marker test ([pyproject.toml#L315](../../../pyproject.toml#L308-L318)). Risk: double-counting docs matched by multiple rules. Interview story: "Extended an ops CLI safely with tests."

## Ticket 4: Reject zero-byte uploads with a clear error
Easy–Medium, 4–6 h. DRF serializers, tests. Story: a 0-byte file currently travels to the worker before failing obscurely (*verify first* — write the failing test to confirm current behavior). Read: `PostDocumentSerializer` ([serialisers.py#L2088](../../../src/documents/serialisers.py#L2088-L2260)), [views.py#L3098-L3123](../../../src/documents/views.py#L3098-L3123). Criteria: 400 with field error `document`; API test for empty + 1-byte files. Why good: converts a worker-side failure into a request-time validation — the correct layer. Rejection risk: if some legitimate flow sends empty placeholder files (check mail attachments). Interview story: "Moved validation to the right boundary."

## Ticket 5: Tooltip with absolute datetime on relative dates
Easy, 2–3 h. Angular pipes. Read: [pipes/](../../../src-ui/src/app/pipes) (custom date pipe exists — find it). Criteria: hovering "3 days ago" shows localized absolute datetime; spec. Interview story: small, but pairs with i18n/timezone talking points (created is a DateField! — [models.py#L244-L248](../../../src/documents/models.py#L244-L248)).

## Ticket 6: Add `mime_type` filter to the documents API
Medium-Easy, 4–6 h. django-filter. Read: [filters.py](../../../src/documents/filters.py) `DocumentFilterSet`, an existing exact/in filter as a model. Criteria: `?mime_type=application/pdf` and `mime_type__in=` work, tests in [test_api_documents.py](../../../src/documents/tests/test_api_documents.py) style, OpenAPI schema updated automatically (verify in `/api/schema/`). Risk: none structural — the pattern is cookie-cutter; that's the point: learn the FilterSet seam. Interview story: "Extended a filtered list API following existing conventions."

## Ticket 7: Show bundle build errors in share-bundle dialog
Easy–Medium, 4 h. Read: [tasks.py#L722-L739](../../../src/documents/tasks.py#L722-L745) (`last_error` JSON), [share-link-bundle-dialog](../../../src-ui/src/app/components/common/share-link-bundle-dialog). Criteria: FAILED bundles show exception message + retry affordance if endpoint exists (*investigate* ShareLinkBundleViewSet actions, [views.py#L4284](../../../src/documents/views.py#L4284)). Interview story: "Exposed a backend failure state machine in UI."

## Ticket 8: Test gap — `set_permissions_for_object` merge semantics
Easy, 3 h. Pure test contribution. Read: [permissions.py#L93-L163](../../../src/documents/permissions.py#L93-L163), existing tests in [test_api_permissions.py](../../../src/documents/tests/test_api_permissions.py). Write table-driven tests for merge=True vs False including the change-implies-view rule and removal behavior. Why good: tests-only PRs are low-risk, high-trust builders. Interview story: "Characterized an under-tested authorization function before touching it."

## Ticket 9: Keyboard shortcut for "open trash"
Easy, 3 h. Read: [hot-key.service.ts](../../../src-ui/src/app/services/hot-key.service.ts), an existing registration. Criteria: shortcut listed in the hotkey dialog, spec. Rejection risk: shortcut collisions — check the dialog's inventory first. Interview story: minor; UX-convention fluency.

## Ticket 10: `verbosity` respect in `sanity_check` task output
Easy–Medium, 4 h. Read: [sanity_checker.py](../../../src/documents/sanity_checker.py), [tasks.py#L223-L249](../../../src/documents/tasks.py#L223-L249). Story: summary counts exist; per-document detail should be log-level gated. Criteria: INFO vs DEBUG behavior tested. Interview story: "Made an ops audit tool quieter without losing signal."

## Ticket 11: Document the pre/post-consume script env contract in code
Easy, 2 h. Read: [consumer.py#L297-L406](../../../src/documents/consumer.py#L297-L406). Add a docstring table of every env var passed (it's a public contract with no single source of truth in code). Why good: docs-adjacent code change; forces you to verify each var. Rejection risk: duplication with user docs — link, don't copy. Interview story: "Treated env vars as a versioned contract."

## Ticket 12: Frontend: disable bulk-edit apply button while request in flight
Easy–Medium, 4 h. Read: [bulk-editor](../../../src-ui/src/app/components/document-list/bulk-editor) component + service call. Criteria: double-click can't double-submit; spinner state; spec with delayed flush. Transferable lesson: client-side idempotency guards. Interview story: "Fixed a double-submit class bug."

## Ticket 13: Add `content_length` to document detail "metadata" panel
Easy, 3 h. The DB already maintains it ([models.py#L198-L205](../../../src/documents/models.py#L198-L205)); check whether the metadata endpoint exposes it ([views.py#L1302-L1394](../../../src/documents/views.py#L1302-L1332)) and surface in [metadata-collapse](../../../src-ui/src/app/components/document-detail/metadata-collapse). Interview story: generated-column awareness.

## Ticket 14: Consistent ordering for workflow actions in UI
Easy–Medium, 4 h. Backend orders by `order, pk` ([handlers.py#L918](../../../src/documents/signals/handlers.py#L916-L918)); verify the workflow edit UI preserves/exposes `order` correctly on save ([workflow edit components](../../../src-ui/src/app/components/manage)). Write the spec that drags/reorders and asserts payload. Interview story: "Found where UI ordering and execution ordering could diverge."

## Ticket 15: Empty-state for the trash view
Easy, 2–3 h. Read: trash component under [src-ui/src/app/components](../../../src-ui/src/app/components). Criteria: friendly localized empty state instead of bare table. Interview story: minor; completes a flow you can now narrate (Flow 7).

## Ticket 16: Add API test asserting task-id contract of `post_document`
Easy, 2 h. Assert response is a Celery id string (not an object) and that `apply_async` got `trigger_source` headers ([views.py#L3149-L3160](../../../src/documents/views.py#L3149-L3160)). Guards the async contract the mobile apps rely on. Interview story: "Pinned an implicit API contract with a test."

---

**Choosing:** do 2–3 max, from different areas (one frontend, one backend, one tests/ops). Write the PR description *first* (what/why/risk/test) — it forces the design thinking the ticket is really for.
