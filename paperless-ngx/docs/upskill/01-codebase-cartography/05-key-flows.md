# Key Flows

## Flow: Web UI Document Upload To Consumption

**Why this flow matters:** It crosses browser, API validation, permissions, filesystem scratch space, Celery, parser plugins, database, search, and websocket status.

**Open these files first:**

- [`src-ui/src/app/services/upload-documents.service.ts`](../../../src-ui/src/app/services/upload-documents.service.ts#L19-L60) - frontend upload state and progress.
- [`src-ui/src/app/services/rest/document.service.ts`](../../../src-ui/src/app/services/rest/document.service.ts#L315-L320) - `post_document` API call.
- [`src/documents/serialisers.py`](../../../src/documents/serialisers.py#L2088-L2178) - multipart payload and MIME validation.
- [`src/documents/views.py`](../../../src/documents/views.py#L3093-L3160) - permission check, temp file write, Celery dispatch.
- [`src/documents/tasks.py`](../../../src/documents/tasks.py#L123-L220) - consumption plugin pipeline.

**Trace:**

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | UI | `upload-documents.service.ts:19-23` | Builds `FormData` with `document` and `from_webui`. | `File -> multipart/form-data` | Large file and duplicate filename status collisions. |
| 2 | UI service | `document.service.ts:315-320` | Posts with upload progress events. | `HttpEvent` stream | UI may think upload means processing finished. |
| 3 | Serializer | `serialisers.py:2160-2178` | Reads bytes, detects MIME, rejects unsupported types. | uploaded file -> `(name, bytes)` | Full file read into memory. |
| 4 | API | `views.py:3098-3104` | Checks `documents.add_document` then validates. | request -> validated data | Permission check must happen before side effects. |
| 5 | API | `views.py:3117-3125` | Writes sanitized file into scratch dir. | bytes -> temp path | Scratch cleanup depends on later task behavior. |
| 6 | API/worker | `views.py:3149-3158` | Enqueues `consume_file` with trigger header. | Celery task payload | Queue outage leaves temp file risk. |
| 7 | Worker | `tasks.py:140-155` | Chooses plugins. | `ConsumableDocument + overrides` | Plugin ordering is an implicit contract. |
| 8 | Worker/UI | `plugins/helpers.py:125-150` | Sends progress over Channels. | websocket payload | Must not leak private document status. |

**Validation and authorization:** `PostDocumentView` requires authentication and explicit add permission before reading serializer output for processing in [`views.py`](../../../src/documents/views.py#L3093-L3102). MIME validation lives in [`PostDocumentSerializer.validate_document`](../../../src/documents/serialisers.py#L2160-L2178).

**Persistence and side effects:** The API writes a temp file in [`views.py`](../../../src/documents/views.py#L3117-L3125), then workers eventually persist document records and files through the consumer pipeline. Progress side effects are sent by [`ProgressManager`](../../../src/documents/plugins/helpers.py#L125-L150).

**Tests that cover it:** Backend consumer tests live in `src/documents/tests/test_consumer.py`; frontend upload service tests assert `post_document` in `src-ui/src/app/services/upload-documents.service.spec.ts:43-50`.

**What juniors usually miss:**

- Upload completion is not consumption completion.
- The filename is sanitized before filesystem write.
- Permission checks and MIME validation happen before queue dispatch.

**What seniors notice:**

- Full-byte validation can become a memory pressure point.
- Scratch file lifecycle is a reliability boundary.
- Celery serialization is signed pickle, which is safer than raw pickle but still depends on broker isolation and secret key integrity.

**Drill:** Draw the exact data shape at each step from `File` to `DocumentMetadataOverrides`.

**Self-grade:**

- Basic: names the upload endpoint.
- Solid: explains validation and queue boundary.
- Strong: identifies scratch cleanup, memory, and status-leak risks.

## Flow: Document List, Filters, And Search

**Why this flow matters:** It teaches query-param contracts, permission-aware querysets, search indexes, and UI data loading.

**Open these files first:**

- [`src-ui/src/app/app-routing.module.ts`](../../../src-ui/src/app/app-routing.module.ts#L43-L78) - document list/detail routes and guards.
- [`src-ui/src/app/services/rest/document.service.ts`](../../../src-ui/src/app/services/rest/document.service.ts#L173-L188) - filter rules become params.
- [`src/documents/views.py`](../../../src/documents/views.py#L943-L1066) - document queryset and DRF filters.
- [`src/documents/filters.py`](../../../src/documents/filters.py#L776-L850) - supported filters.
- [`src/documents/views.py`](../../../src/documents/views.py#L2233-L2295) - search path detection.
- [`src/documents/search/_query.py`](../../../src/documents/search/_query.py#L416-L442) - search permission filter.

**Trace:**

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | Router | `app-routing.module.ts:43-52` | `/documents` requires document view permission. | URL route | UI guard is not security by itself. |
| 2 | UI service | `document.service.ts:173-188` | Filter rules merge into query params. | `FilterRule[] -> object` | Stale/incorrect filter keys break saved views. |
| 3 | API | `views.py:956-962` | Filter/search/order/permission backends are applied. | queryset | Backend must remain authoritative. |
| 4 | FilterSet | `filters.py:776-850` | Declares supported document filters. | query params -> ORM filters | Backward compatible names accumulate. |
| 5 | Search view | `views.py:2239-2248` | Detects active Tantivy search params. | request query params | Multiple search modes are rejected later. |
| 6 | Search query | `_query.py:433-442` | Adds owner/shared/no-owner filter to index query. | Tantivy query | Index must carry permission fields. |
| 7 | Search backend | `_backend.py:650-705` | Returns matching ids, optionally sorted/scored. | ids/scores | Search index and DB can drift. |

**Validation and authorization:** UI route guards are ergonomic hints; server authorization comes from `IsAuthenticated`, `PaperlessObjectPermissions`, and `ObjectOwnedOrGrantedPermissionsFilter` in [`DocumentViewSet`](../../../src/documents/views.py#L943-L962).

**Persistence and side effects:** Normal filters query the database. Full-text search queries Tantivy and intersects results back with the document API path.

**Tests that cover it:** Backend search tests live under `src/documents/tests/search/`; frontend URL contract tests include `src-ui/src/app/services/rest/document.service.spec.ts:137-147`.

**What juniors usually miss:**

- Search has a second permission filter.
- `fields` and `truncate_content` are API performance knobs.
- UI routes do not replace backend permission checks.

**What seniors notice:**

- Search index permission denormalization creates consistency obligations.
- Backward-compatible filters are user contracts.
- Sorting behavior differs between Tantivy and ORM for some fields.

**Drill:** Add a trace table row for `title_search=apple` from Angular service test to backend search detection.

**Self-grade:**

- Basic: finds `DocumentViewSet`.
- Solid: explains filterset plus permission filter.
- Strong: explains index/DB consistency risk.

## Flow: Object Permissions And Visibility

**Why this flow matters:** Paperless stores sensitive documents, so IDOR prevention and object visibility are core engineering responsibilities.

**Open these files first:**

- [`src/documents/permissions.py`](../../../src/documents/permissions.py#L28-L52) - object permission rule.
- [`src/documents/filters.py`](../../../src/documents/filters.py#L950-L975) - list filtering.
- [`src/documents/permissions.py`](../../../src/documents/permissions.py#L166-L204) - permitted document ids subquery.
- [`src/documents/serialisers.py`](../../../src/documents/serialisers.py#L262-L360) - serialized permissions.
- [`src/paperless/consumers.py`](../../../src/paperless/consumers.py#L23-L62) - websocket visibility.

**Trace:**

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | Permission class | `permissions.py:34-41` | Maps HTTP verbs to model perms. | method -> codename | Wrong codename weakens access. |
| 2 | Object check | `permissions.py:44-51` | Owner can access; unowned is allowed. | user + obj | Unowned compatibility is broad visibility. |
| 3 | List filter | `filters.py:957-961` | Unions granted, owned, and unowned objects. | queryset union | Queryset unions can affect ordering/perf. |
| 4 | Count helper | `permissions.py:166-204` | Computes viewable document ids. | subquery | Must stay aligned with list visibility. |
| 5 | Serializer | `serialisers.py:342-360` | Emits permissions and `user_can_change`. | object -> JSON | N+1 risk if context caches absent. |
| 6 | Websocket | `consumers.py:46-62` | Sends only visible status/update messages. | event -> JSON | Realtime channel is another auth surface. |

**Validation and authorization:** Authorization is layered: model permissions, ownership, guardian object permissions, queryset filters, and websocket `_can_view`.

**Persistence and side effects:** Permission grants persist through `django-guardian`. `set_permissions_for_object` assigns/removes user/group object permissions in [`permissions.py`](../../../src/documents/permissions.py#L93-L164).

**Tests that cover it:** `src/documents/tests/test_api_permissions.py`, `src/paperless/tests/test_websockets.py`, and mail processed visibility tests in `src/paperless_mail/tests/test_api.py:638-751`.

**What juniors usually miss:**

- List endpoints need filtering; detail endpoints need object checks.
- Websocket messages can leak information if not filtered.
- Unowned objects are intentionally visible for backward compatibility.

**What seniors notice:**

- There are multiple representations of visibility: DB rows, search index fields, websocket payload fields, UI fallback logic.
- Any new public endpoint must choose its permission filter deliberately.

**Drill:** For a hypothetical `export_document_metadata` endpoint, write the exact permission check and queryset filter you would reuse.

**Self-grade:**

- Basic: points to `PaperlessObjectPermissions`.
- Solid: distinguishes list vs detail permissions.
- Strong: covers search and websocket visibility too.

## Flow: Workflow Creation And Execution

**Why this flow matters:** Workflows encode user automation and can trigger emails, webhooks, metadata edits, trash moves, and password removal.

**Open these files first:**

- [`src/documents/models.py`](../../../src/documents/models.py#L1243-L1325) - trigger fields.
- [`src/documents/models.py`](../../../src/documents/models.py#L1556-L1625) - action fields.
- [`src/documents/serialisers.py`](../../../src/documents/serialisers.py#L2899-L3165) - validation.
- [`src/documents/views.py`](../../../src/documents/views.py#L4647-L4715) - workflow APIs.
- [`src/documents/tasks.py`](../../../src/documents/tasks.py#L435-L470) - scheduled workflow scan.

**Trace:**

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | API | `views.py:4647-4693` | Exposes trigger/action/workflow viewsets. | JSON CRUD | Nested config changes can be hard to review. |
| 2 | Serializer | `serialisers.py:2948-2988` | Validates trigger filters and custom field query. | trigger attrs | Empty strings normalized to null. |
| 3 | Serializer | `serialisers.py:3028-3030` | Validates webhook URL syntax (`url_validator`: http/https only). | URL string | Save-time check only; no IP/host policy here. |
| 3b | Worker | `workflows/actions.py:190-275` -> `workflows/webhooks.py:71-138` | `execute_webhook_action` enqueues `send_webhook`, which applies scheme/port allowlists, resolves DNS once, pins the IP, disables redirects, 5s timeout. | URL + payload | Private-IP block only when `PAPERLESS_WEBHOOKS_ALLOW_INTERNAL_REQUESTS=false`; default is `true` (`settings/__init__.py:1158-1161`). |
| 4 | Serializer | `serialisers.py:3094-3165` | Validates action-specific required fields. | action attrs | Side-effect actions need stricter review. |
| 5 | Scheduler | `tasks.py:435-470` | Finds scheduled workflows and candidate documents. | workflow + documents | Recurrence/idempotency must be checked. |

**Validation and authorization:** API viewsets use `IsAuthenticated` and `PaperlessObjectPermissions` in [`views.py`](../../../src/documents/views.py#L4647-L4693). Serializer validation rejects missing consumption filters and malformed action configuration.

**Persistence and side effects:** Workflow configuration persists in models. Execution can modify documents, email users, call webhooks, remove passwords, or move documents to trash depending on actions.

**Tests that cover it:** `src/documents/tests/test_workflows.py` is extensive and includes update workflows and scheduled workflow cases.

**What juniors usually miss:**

- A saved workflow is inert configuration until triggered.
- Webhook URL validation is security-sensitive.
- Scheduled workflows must avoid repeated unwanted actions.

**What seniors notice:**

- Actions mix metadata writes and external side effects.
- A durable outbox pattern would reduce partial-failure ambiguity for webhooks/emails.

**Drill:** Pick one action type and write the failure mode if the database save succeeds but the external side effect fails.

**Self-grade:**

- Basic: names trigger/action/workflow.
- Solid: explains serializer validation.
- Strong: designs idempotency and rollback checks.

## Flow: Mail Account Processing

**Why this flow matters:** It ingests external data through IMAP/OAuth, prevents duplicate processing, and queues document consumption.

**Open these files first:**

- [`src/paperless_mail/models.py`](../../../src/paperless_mail/models.py#L8-L80) - account credentials and token fields.
- [`src/paperless_mail/models.py`](../../../src/paperless_mail/models.py#L87-L155) - rules.
- [`src/paperless_mail/views.py`](../../../src/paperless_mail/views.py#L71-L165) - test and manual process endpoints.
- [`src/paperless_mail/tasks.py`](../../../src/paperless_mail/tasks.py#L13-L33) - task entry point.
- [`src/paperless_mail/mail.py`](../../../src/paperless_mail/mail.py#L540-L575) - mailbox login and token refresh.
- [`src/paperless_mail/mail.py`](../../../src/paperless_mail/mail.py#L689-L697) - processed-mail duplicate check.

**Trace:**

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | Model | `models.py:43-80` | Stores password/token/expiration. | secrets in DB | Secret handling and logs matter. |
| 2 | API | `views.py:86-155` | Tests connection with add/change permission. | account config | External network call in request path. |
| 3 | API | `views.py:157-165` | Manually queues processing. | account id -> Celery | Trigger source must be recorded. |
| 4 | Task | `tasks.py:16-27` | Iterates accounts with enabled rules. | account queryset | One account failure should not stop all. |
| 5 | Runtime | `mail.py:557-566` | Refreshes expired OAuth token. | account token | Refresh failure silently skips account count. |
| 6 | Runtime | `mail.py:689-697` | Skips already processed UID/folder/rule. | processed-mail row | Duplicate key is logical, not necessarily DB constraint. |

**Validation and authorization:** Mail account testing has special action-level permission handling in [`views.py`](../../../src/paperless_mail/views.py#L80-L113). Processing an existing account uses `self.get_object()`, so object permissions apply.

**Persistence and side effects:** Mail rules and processed mail are persisted. External side effects include IMAP login, flag/move/delete/tag actions, OAuth token refresh, and document consumption task enqueueing.

**Tests that cover it:** `src/paperless_mail/tests/test_api.py`, `src/paperless_mail/tests/test_mail.py`, and `src/paperless_mail/tests/test_mail_oauth.py`.

**What juniors usually miss:**

- Mail UID uniqueness is scoped by rule and folder.
- Testing a mail account can call an external server.
- Processed mail visibility uses the same owner-aware permission ideas.

**What seniors notice:**

- Network work in API actions needs timeout and user feedback.
- OAuth token refresh is both a secret-management and reliability boundary.

**Drill:** Write a duplicate-processing test case for the same UID in two folders.

**Self-grade:**

- Basic: identifies mail account and rule models.
- Solid: traces manual process to task.
- Strong: explains duplicate and OAuth failure modes.

## Flow: Public Share Link Download

**Why this flow matters:** It intentionally bypasses normal login for a slug, so expiration, slug entropy, and file serving behavior are security boundaries.

**Open these files first:**

- [`src/documents/models.py`](../../../src/documents/models.py#L868-L925) - `ShareLink`.
- [`src/documents/models.py`](../../../src/documents/models.py#L928-L960) - `ShareLinkBundle`.
- [`src/paperless/urls.py`](../../../src/paperless/urls.py#L292-L292) - public route.
- [`src/documents/views.py`](../../../src/documents/views.py#L4410-L4465) - slug lookup and response.
- [`src/documents/tasks.py`](../../../src/documents/tasks.py#L656-L670) - bundle build task.

**Trace:**

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | URL | `urls.py:292` | `/share/<slug>` reaches unauthenticated view. | slug | Route must not reveal existence too freely. |
| 2 | View | `views.py:4412-4424` | Finds document share link and expiration. | slug -> ShareLink | Slug is bearer auth. |
| 3 | View | `views.py:4426-4454` | Finds bundle, handles pending/failed/ready. | slug -> zip path | File path must be controlled. |
| 4 | Task | `tasks.py:657-670` | Rebuilds bundle file state. | bundle id -> zip | Async failure visible through status. |

**Validation and authorization:** `permission_classes = []` makes the slug the access control in [`views.py`](../../../src/documents/views.py#L4410-L4418). Expiration checks are mandatory.

**Persistence and side effects:** Share links persist in the database. Bundles also write zip files under the configured media share-link bundle directory.

**Tests that cover it:** `src/documents/tests/test_share_link_bundles.py` and `src/documents/tests/test_api_documents.py` contain share-link behavior.

**What juniors usually miss:**

- Public route is deliberate, not missing auth by accident.
- Expiration is checked at access time.

**What seniors notice:**

- Bearer links need careful logging, URL sharing, and slug-generation review.
- Bundle files need cleanup strategy and failure states.

**Drill:** Propose a test for expired bundle access and explain expected status/redirect.

**Self-grade:**

- Basic: finds the route.
- Solid: explains expiration behavior.
- Strong: treats slug as a credential.

## Flow: Websocket Status Updates

**Why this flow matters:** Background processing must be observable without leaking private document activity.

**Open these files first:**

- [`src/documents/plugins/helpers.py`](../../../src/documents/plugins/helpers.py#L22-L45) - payload type fields.
- [`src/documents/plugins/helpers.py`](../../../src/documents/plugins/helpers.py#L119-L180) - status/update senders.
- [`src/paperless/consumers.py`](../../../src/paperless/consumers.py#L18-L62) - Channels consumer authorization.
- [`src-ui/src/app/services/websocket-status.service.ts`](../../../src-ui/src/app/services/websocket-status.service.ts#L163-L270) - client handling.
- [`src/paperless/urls.py`](../../../src/paperless/urls.py#L420-L422) - websocket route.

**Trace:**

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | Backend sender | `helpers.py:125-150` | Sends progress payload to group. | `StatusUpdatePayload` | Payload must include permission fields. |
| 2 | Channels | `consumers.py:36-41` | Authenticated socket joins group. | websocket scope user | Anonymous connections close. |
| 3 | Channels | `consumers.py:46-62` | Filters status/update messages with `_can_view`. | event data | Group broadcast needs per-user filtering. |
| 4 | UI | `websocket-status.service.ts:163-188` | Opens websocket and parses messages. | JSON -> union type | Bad JSON or reconnect handling. |
| 5 | UI | `websocket-status.service.ts:208-231` | Client-side fallback visibility check. | owner/users/groups | Fallback must mirror server semantics. |

**Validation and authorization:** Backend `_can_view` is authoritative. Client `canViewMessage` is a fallback and UX guard, not a security control.

**Persistence and side effects:** No direct persistence; this is operational visibility over background work.

**Tests that cover it:** `src/paperless/tests/test_websockets.py` and `src-ui/src/app/services/websocket-status.service.spec.ts`.

**What juniors usually miss:**

- A group broadcast still needs per-recipient filtering.
- Client filtering is not enough.

**What seniors notice:**

- Permission semantics are duplicated between Python and TypeScript.
- Message volume and reconnect behavior affect perceived reliability.

**Drill:** Compare `_can_view` in Python with `canViewMessage` in TypeScript. List any semantic differences you find.

**Self-grade:**

- Basic: names websocket route.
- Solid: explains group send and per-user filter.
- Strong: notices duplicated auth semantics.

## Flow: Backend And Frontend CI

**Why this flow matters:** Trusted maintainers use CI as a contract for change safety, but they also know what CI does not prove.

**Open these files first:**

- [`pyproject.toml`](../../../pyproject.toml#L279-L318) - pytest paths, xdist, markers.
- [`.github/workflows/ci-backend.yml`](../../../.github/workflows/ci-backend.yml#L77-L158) - backend matrix and system deps.
- [`src-ui/package.json`](../../../src-ui/package.json#L4-L10) - frontend scripts.
- [`.github/workflows/ci-frontend.yml`](../../../.github/workflows/ci-frontend.yml#L136-L204) - Jest and Playwright shards.
- [`.github/workflows/ci-lint.yml`](../../../.github/workflows/ci-lint.yml#L1-L23) - lint gate.

**Trace:**

| Step | Owner | File | What happens | Data shape | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | CI | `ci-backend.yml:70-76` | Backend change paths trigger backend jobs. | changed files | Docs-only changes may skip tests. |
| 2 | CI | `ci-backend.yml:93-140` | Starts services, installs deps, runs pytest. | test suite | External tools can differ locally. |
| 3 | Pytest | `pyproject.toml:286-318` | Selects test paths and markers. | test collection | Parallel tests need isolation. |
| 4 | UI CI | `ci-frontend.yml:136-174` | Runs sharded Jest tests. | unit tests | URL contracts can pass while UX breaks. |
| 5 | UI CI | `ci-frontend.yml:187-204` | Runs Playwright e2e shards. | browser flows | HAR-based tests may not cover new backend behavior. |

**Validation and authorization:** CI validates regressions, not runtime authorization. Permission logic still needs targeted tests.

**Persistence and side effects:** CI starts Gotenberg/Tika/Greenmail/nginx for integration-like tests in [`docker-compose.ci-test.yml`](../../../docker/compose/docker-compose.ci-test.yml#L5-L46).

**Tests that cover it:** CI itself is the test runner. The docs did not execute the suite.

**What juniors usually miss:**

- Passing unit tests do not prove integration safety.
- Path filters can skip unrelated jobs.

**What seniors notice:**

- Backend tests run across four Python versions.
- Typing jobs are `continue-on-error` in inspected CI, so type checks inform but may not block.

**Drill:** For a change to `DocumentSerializer`, list the smallest local tests and CI jobs that should run.

**Self-grade:**

- Basic: names backend/frontend commands.
- Solid: maps a code change to relevant tests.
- Strong: names residual risk after CI passes.
