# Pattern Catalog

## Pattern: Owner-Aware Object Permissions

**Problem it solves:** users need private/shared/unowned objects without duplicating permission code.
**General shape:** combine model permissions, object grants, owner checks, and queryset filtering.
**Real example:** [`PaperlessObjectPermissions`](../../../src/documents/permissions.py#L28-L52)
**Second example:** [`ObjectOwnedOrGrantedPermissionsFilter`](../../../src/documents/filters.py#L950-L961)
**Why this implementation works:** detail checks and list filters both know about owners and grants.
**Failure modes:** new endpoints skip the filter; search/websocket uses different visibility semantics.
**Use it when:** exposing owned resources.
**Avoid it when:** the object is deliberately public, such as share links.
**Drill:** add permission notes for a fake `DocumentExportViewSet`.

## Pattern: Serializer As API Contract

**Problem it solves:** keep request validation and response shape explicit.
**General shape:** view delegates payload validation to serializer.
**Real example:** [`PostDocumentSerializer`](../../../src/documents/serialisers.py#L2088-L2178)
**Second example:** [`WorkflowTriggerSerializer`](../../../src/documents/serialisers.py#L2899-L2988)
**Why this implementation works:** validation is close to field definitions and reusable in schema generation.
**Failure modes:** putting file/network side effects in serializers; accepting raw ids without visibility checks.
**Use it when:** defining API input/output.
**Avoid it when:** enforcing cross-system side effects.
**Drill:** mark every validation error in `PostDocumentSerializer`.

## Pattern: Queryset Shape Matches Serializer Shape

**Problem it solves:** prevent N+1 queries.
**General shape:** annotate/select/prefetch fields consumed by serializers.
**Real example:** [`DocumentViewSet.get_queryset`](../../../src/documents/views.py#L1035-L1066)
**Second example:** workflow prefetch in [`WorkflowViewSet`](../../../src/documents/views.py#L4698-L4715)
**Why this implementation works:** data dependencies are fetched before serialization.
**Failure modes:** adding serializer fields without updating queryset; over-prefetching huge relationships.
**Use it when:** list/retrieve endpoints serialize related data.
**Avoid it when:** relation is rarely needed and can be explicitly requested.
**Drill:** connect each prefetch to a serializer field.

## Pattern: Thin Request, Heavy Worker

**Problem it solves:** keep HTTP responsive while expensive work runs async.
**General shape:** validate, store minimal input, enqueue task, return task id.
**Real example:** [`PostDocumentView`](../../../src/documents/views.py#L3098-L3160)
**Second example:** mail process action queues [`process_mail_accounts`](../../../src/paperless_mail/views.py#L157-L165)
**Why this implementation works:** upload and processing have different latency budgets.
**Failure modes:** queue unavailable; temp file orphan; user confuses upload with completion.
**Use it when:** OCR, indexing, network IO, or bulk edits may be slow.
**Avoid it when:** caller needs immediate transactional confirmation.
**Drill:** design status messages for a new async export.

## Pattern: Plugin Pipeline

**Problem it solves:** split document consumption into ordered stages.
**General shape:** choose plugin classes, instantiate with shared metadata/status/temp dir, run setup/run/cleanup.
**Real example:** [`consume_file`](../../../src/documents/tasks.py#L140-L216)
**Second example:** `ConsumerPlugin` class entry in `src/documents/consumer.py:246`.
**Why this implementation works:** each stage can stop, reject duplicates, or update metadata.
**Failure modes:** hidden ordering dependency; cleanup failure; plugin mutates metadata unexpectedly.
**Use it when:** ordered processing steps share a context.
**Avoid it when:** steps are independent and parallelizable.
**Drill:** explain why `AsnCheckPlugin` appears twice in the normal pipeline.

## Pattern: Derived Search Read Model

**Problem it solves:** database is not optimized for full-text ranking/highlighting.
**General shape:** write source truth to DB, index derived document for search, apply permission filter in index.
**Real example:** [`TantivyBackend`](../../../src/documents/search/_backend.py#L238-L249)
**Second example:** permission query in [`_query.py`](../../../src/documents/search/_query.py#L416-L442)
**Why this implementation works:** search can rank and filter quickly while DB remains canonical.
**Failure modes:** stale index; permission denormalization drift; sort mismatch.
**Use it when:** search needs ranking/highlighting.
**Avoid it when:** exact DB filters are enough.
**Drill:** list events that must update/remove an index document.

## Pattern: Batch Update Context

**Problem it solves:** avoid repeated locking/commits for many index writes.
**General shape:** open batch, apply many operations, commit once.
**Real example:** [`TantivyBackend.batch_update`](../../../src/documents/search/_backend.py#L814-L831)
**Second example:** [`bulk_update_documents`](../../../src/documents/tasks.py#L267-L270)
**Why this implementation works:** reduces contention and improves performance.
**Failure modes:** one bad document aborts batch; lock timeout.
**Use it when:** updating many derived records.
**Avoid it when:** one small update is sufficient.
**Drill:** explain the difference between `add_or_update` and `batch_update`.

## Pattern: Bearer Slug Public Access

**Problem it solves:** share documents without accounts.
**General shape:** unprotected route, hard-to-guess slug, expiration, controlled file response.
**Real example:** [`SharedLinkView`](../../../src/documents/views.py#L4410-L4465)
**Second example:** [`ShareLink`](../../../src/documents/models.py#L868-L925)
**Why this implementation works:** auth is the possession of the slug plus expiration validity.
**Failure modes:** weak slug, logs leaking URL, missing expiration.
**Use it when:** user explicitly creates public sharing.
**Avoid it when:** access must be revocable per-user with audit guarantees.
**Drill:** write tests for expired, missing, pending, failed, and ready bundle states.

## Pattern: Backward-Compatible API Versioning

**Problem it solves:** keep older clients working while evolving endpoints.
**General shape:** branch serializer/pagination/query params based on request version.
**Real example:** [`TasksViewSet`](../../../src/documents/views.py#L4076-L4141)
**Second example:** moved bulk action endpoint map in [`BulkEditSerializer`](../../../src/documents/serialisers.py#L1696-L1715)
**Why this implementation works:** compatibility is explicit and locally documented.
**Failure modes:** old behavior becomes untested; branches accumulate.
**Use it when:** external clients depend on existing API.
**Avoid it when:** private internals can change atomically.
**Drill:** design a deprecation test for a v9 task query param.

## Pattern: Durable Processed Record

**Problem it solves:** avoid reprocessing the same mail.
**General shape:** record rule/folder/UID processing result and skip if present.
**Real example:** duplicate check in [`mail.py`](../../../src/paperless_mail/mail.py#L689-L697)
**Second example:** success/failure `ProcessedMail` creation in [`apply_mail_action`](../../../src/paperless_mail/mail.py#L283-L304)
**Why this implementation works:** external mail state can be reconciled with local history.
**Failure modes:** no DB unique constraint; folder/rule scope mistakes; failure record semantics.
**Use it when:** external source has stable ids.
**Avoid it when:** source ids are not stable or not scoped.
**Drill:** propose a uniqueness constraint and migration risk.

## Pattern: Permission-Aware Realtime Payload

**Problem it solves:** background status should be visible only to authorized users.
**General shape:** payload includes owner/granted users/groups; consumer filters per socket.
**Real example:** [`ProgressUpdateData`](../../../src/documents/plugins/helpers.py#L30-L45)
**Second example:** [`StatusConsumer._can_view`](../../../src/paperless/consumers.py#L23-L34)
**Why this implementation works:** group broadcast is narrowed before send.
**Failure modes:** missing permission fields; frontend/backed drift.
**Use it when:** broadcasting resource-specific events.
**Avoid it when:** event is global and non-sensitive.
**Drill:** add a fake event type and define its permission fields.

## Pattern: Settings-Driven Runtime Configuration

**Problem it solves:** self-hosted deployments need environment-driven behavior.
**General shape:** parse `PAPERLESS_*` env vars into settings.
**Real example:** directory settings in [`settings/__init__.py`](../../../src/paperless/settings/__init__.py#L67-L112)
**Second example:** Channels Redis config in [`settings/__init__.py`](../../../src/paperless/settings/__init__.py#L266-L282)
**Why this implementation works:** Docker/local/prod can vary without code changes.
**Failure modes:** unsafe defaults; env parsing surprises; secrets in logs.
**Use it when:** deployment-specific value changes.
**Avoid it when:** behavior should be part of source-controlled product logic.
**Drill:** classify five env vars as secret, path, feature flag, or performance knob.

## Pattern: Explicit External-Service Test Containers

**Problem it solves:** integration tests need real-ish dependencies.
**General shape:** compose brings up service containers for CI tests.
**Real example:** [`docker-compose.ci-test.yml`](../../../docker/compose/docker-compose.ci-test.yml#L5-L46)
**Second example:** backend CI starts containers before pytest in [`ci-backend.yml`](../../../.github/workflows/ci-backend.yml#L93-L140)
**Why this implementation works:** tests cover Tika/Gotenberg/Greenmail/nginx paths.
**Failure modes:** local environment mismatch; slow/flaky tests.
**Use it when:** mocks cannot catch protocol behavior.
**Avoid it when:** pure unit logic is enough.
**Drill:** decide whether a new OAuth refresh test needs container, mock, or both.

## Pattern: URL Contract Tests

**Problem it solves:** frontend services must call exact backend endpoints.
**General shape:** service test subscribes and asserts expected URL/body.
**Real example:** upload URL test in `src-ui/src/app/services/rest/document.service.spec.ts:152-155`
**Second example:** filter id listing test in `src-ui/src/app/services/rest/document.service.spec.ts:137-147`
**Why this implementation works:** catches accidental route or query-param changes.
**Failure modes:** tests pass while user interaction fails; mocks too shallow.
**Use it when:** service constructs URLs or payloads.
**Avoid it when:** component behavior is the actual risk.
**Drill:** add a fake test for `bulkDownload` URL and response type.

## Pattern: Compatibility Comments Near Code

**Problem it solves:** future maintainers need to know why old behavior remains.
**General shape:** comment explains version/compatibility reason next to branch.
**Real example:** v9 task comments in [`TasksViewSet`](../../../src/documents/views.py#L4076-L4084)
**Second example:** deprecated filter comments in [`DocumentFilterSet`](../../../src/documents/filters.py#L798-L809)
**Why this implementation works:** prevents "cleanup" that breaks users.
**Failure modes:** stale comments; compatibility branch never retired.
**Use it when:** behavior exists for external users, not internal preference.
**Avoid it when:** comment merely repeats code.
**Drill:** write a retirement checklist for one deprecated filter.
