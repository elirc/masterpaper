# Mid-Level Feature Tickets (12)

Cross-layer work. **Rule: write a half-page design note (data model, API shape, authz, test plan, rollback) and self-review it before any code.** Each ticket lists Risk and Rollback explicitly — practicing that habit is most of the value.

---

## M1: Per-user "pinned documents"
3–5 days. Schema (M2M user↔document or owner-scoped model) + API (list param or endpoint) + UI (pin toggle, dashboard widget) + tests. Design decision to defend: why per-user data must NOT be a Document column (kata 1 in the review gym). Authz: pins must be invisible cross-user; counts too. Risk: dashboard query cost — needs prefetch. Rollback: drop table; feature-flag the UI. Interview story: "Designed per-user state onto a shared-entity model."

## M2: Rate-limit share-link lookups
2–3 days. Backend middleware/throttle on the `/share/<slug>` route + tests + docs. Read [views.py#L4408-L4431](../../../src/documents/views.py#L4408-L4431), DRF throttling, and the existing token throttle env ([pyproject.toml#L326](../../../pyproject.toml#L320-L326)) for the config convention. Design tension: throttling anonymous traffic by IP behind reverse proxies (`python-ipware` is already a dep, [pyproject.toml#L68](../../../pyproject.toml#L68)). Risk: locking out legit users behind CGNAT; make limits env-tunable. Rollback: env-disable. Interview story: capability-URL hardening — pairs beautifully with the SSRF story.

## M3: "Retry failed webhook" button
3–4 days. Surface failed `send_webhook` tasks in task UI with a retry action. Requires: task args retention decision (privacy! payload may contain document content), new endpoint + perms (`change_paperlesstask` precedent at [permissions.py#L330-L345](../../../src/documents/permissions.py#L330-L345)), UI. Risk: replaying stale payloads; document that receivers must be idempotent ([03-.../04](../../03-architecture-and-patterns/04-side-effects-async-and-reliability.md)). Rollback: remove action; no schema. Interview story: at-least-once semantics made user-facing.

## M4: Saved-view sharing between users
4–6 days. SavedView already inherits owner + object perms ([models.py#L517](../../../src/documents/models.py#L517-L576), viewset at [views.py#L2548](../../../src/documents/views.py#L2548-L2563)) — wire `permissions-dialog` UI (exists for documents) to saved views, verify list filtering, tests incl. cross-user. Mostly authz plumbing — the point is touching guardian end to end. Risk: filter rules referencing objects the grantee can't see (degrade gracefully). Interview story: object-level permission model applied to a second resource.

## M5: Bulk "set created date"
3 days. New bulk_edit method following `set_correspondent` ([bulk_edit.py#L111-L133](../../../src/documents/bulk_edit.py#L111-L133)): serializer registration in `BulkEditSerializer` ([serialisers.py#L1696](../../../src/documents/serialisers.py#L1696-L2086)), method whitelist, UI dropdown, tests incl. permission denial and index refresh. Learn: the full bulk-edit seam. Risk: `created` is a DateField — timezone traps; audit log entries. Rollback: remove method (additive API). Interview story: cross-layer feature through a well-defined seam.

## M6: Progressive upload cancellation
3–4 days. UI cancel button → unsubscribe (HTTP abort, [upload-documents.service.ts#L27](../../../src-ui/src/app/services/upload-documents.service.ts#L17-L43)) + best-effort task revoke endpoint if already queued (Celery revoke; task may be mid-flight — semantics!). Design note must define: what "cancelled" means at each phase (uploading/queued/consuming). Risk: revoking mid-consume must not orphan files — study cleanup paths first ([tasks.py#L1281+ revoked handler](../../../src/documents/signals/handlers.py#L1281-L1313)). Interview story: cancellation semantics across async boundaries — a genuinely hard topic done small.

## M7: Custom-field "URL" type with validation + clickable UI
3–4 days. Follow an existing data type through: model choices ([models.py#L1036-L1240](../../../src/documents/models.py#L1036-L1240)), instance value fields, serializer validation, [custom-field-display](../../../src-ui/src/app/components/common/custom-field-display), filters ([test_api_filter_by_custom_fields.py](../../../src/documents/tests/test_api_filter_by_custom_fields.py)). Risk: migration adds enum value — backward compatible; XSS via javascript: URLs (validate scheme — reuse `validate_outbound_http_url`? No — different purpose; simple allowlist http/https). Interview story: typed EAV modeling + input sanitization.

## M8: Consumption failure notifications via workflow email
4–6 days. New workflow trigger type "consumption failed" firing email actions. Touches: trigger enum + migration ([models.py#L1243](../../../src/documents/models.py#L1243-L1467)), dispatch from the failure path ([tasks.py#L205-L216](../../../src/documents/tasks.py#L205-L216) / task_failure handler), matching semantics without a Document (overrides-only context — precedent: consumption trigger, [handlers.py#L854-L973](../../../src/documents/signals/handlers.py#L854-L973)). Risk: email storms on systemic failure — needs debounce/cap in design note. Interview story: extending an automation engine's trigger taxonomy.

## M9: Document list virtual scrolling (or infinite scroll) behind a setting
4–6 days. CDK virtual scroll on [document-list](../../../src-ui/src/app/components/document-list/document-list.component.ts) preserving selection semantics in [document-list-view.service.ts](../../../src-ui/src/app/services/document-list-view.service.ts) ("select all N matching" vs "select visible"). Risk: keyboard nav, a11y, and the select-all contract — write the state table first. Measure before/after (profiler). Interview story: real frontend perf work with measurements.

## M10: `GET /api/documents/{id}/versions/` dedicated endpoint
3 days. Versions currently ride the document serializer (prefetched at [views.py#L1048-L1058](../../../src/documents/views.py#L1035-L1066); actions at L1891-L2133). A paginated sub-resource endpoint with the version fields + tests + OpenAPI. Design note: relation of root perms to version visibility (versions have no separate owner — inherit root check, see `_get_root_doc_for_version_action` [views.py#L1952](../../../src/documents/views.py#L1952-L1998)). Interview story: REST sub-resource design against an existing versioning model.

## M11: Generate TS types from OpenAPI in CI (drift alarm only)
3–5 days. Pipeline: `manage.py spectacular` → openapi-typescript → diff against hand-written [data/](../../../src-ui/src/app/data) shapes via a compatibility test; CI job warns (not fails) initially. This is critique risk #5 ([03-.../06](../../03-architecture-and-patterns/06-architecture-critique.md)) made incremental. Risk: schema fidelity of dynamic-fields serializers — expect exceptions list. Interview story: contract-drift automation — extremely strong mid-level system-thinking story.

## M12: Mail rule "test against last N messages" dry-run endpoint
5–6 days. Endpoint that runs a rule's criteria ([mail.py#L383-L412](../../../src/paperless_mail/mail.py#L383-L412)) against the mailbox without consuming or mutating (no post_consume actions!), returning matches. UI button in mail-rule editor. Risk: IMAP calls from a web request violate accept-then-queue — design as short task + poll, reusing the task-status machinery. Rollback: additive. Interview story: making a config system testable — product-minded engineering.

---

**Grading your design notes:** Solid = data model + API + authz + tests all addressed before coding. Strong = the note names the ticket's *sharpest* risk (each listed above) unprompted, and states what you'd measure or which invariant you'd test to call it done.
