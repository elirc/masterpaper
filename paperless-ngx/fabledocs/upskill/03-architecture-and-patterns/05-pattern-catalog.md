# Pattern Catalog

16 cards. The goal is **recognition** — seeing the shape in any codebase — not name-dropping. Each drill takes ≤15 minutes.

---

## Pattern 1: Accept-then-queue (async job handoff)

Problem it solves: slow work (OCR can take minutes) must not hold an HTTP connection or a web worker.
General shape: validate fast → persist input somewhere durable → enqueue → return a *ticket* → report progress out-of-band.
Real example: [views.py#L3098-L3160](../../../src/documents/views.py#L3098-L3160) (scratch file + `apply_async` + task id)
Second example: share bundle build ([views.py → tasks.py#L657](../../../src/documents/tasks.py#L656-L745))
Why this implementation works: input is durable (scratch dir) before the 200; progress flows over WebSocket; the ticket (task id) maps to a queryable `PaperlessTask` row.
Failure modes: client assumes the resource exists after 200; scratch dir fills; task lost if broker dies post-ack (rare).
Use it when: work > ~1s, or requires resources the web tier lacks. Avoid when: the client needs the result synchronously and work is fast — just do it inline.
Interview angle: "design a video/photo/document upload service" — this card is the skeleton.
Drill: find the third place this pattern appears (hint: [paperless_mail](../../../src/paperless_mail/mail.py#L334-L360) queues consumption).

## Pattern 2: Pipeline of plugins with shared context

Problem it solves: consumption has independent stages (dedupe, barcodes, workflows, parsing) that need ordering and shared metadata.
General shape: ordered list of plugin classes, uniform constructor, `able_to_run`/`setup`/`run`/`cleanup` lifecycle, mutable context threaded through.
Real example: [tasks.py#L140-L216](../../../src/documents/tasks.py#L140-L216); base classes at [plugins/base.py](../../../src/documents/plugins/base.py)
Second example: mail preprocessors ([mail.py#L463-L478](../../../src/paperless_mail/mail.py#L458-L478))
Why it works: stages are testable alone; a stage can stop the whole pipeline with a typed exception (`StopConsumeTaskError`).
Failure modes: order coupling (ASN must re-check after barcodes — L148-L151); mutable shared `overrides` makes stage contracts implicit.
Use when: multi-stage processing with optional stages. Avoid when: two stages — just call two functions.
Interview angle: "how would you structure a data-processing pipeline?"
Drill: write the one-sentence contract of each of the 7 plugins from their class names + `run` bodies.

## Pattern 3: Registry + protocol (pluggable strategies)

Problem it solves: many file types, one consumer.
General shape: implementations self-describe what they handle; a registry picks by key (MIME); callers depend only on a protocol.
Real example: [paperless/parsers/registry.py](../../../src/paperless/parsers/registry.py), used at [consumer.py#L463-L470](../../../src/documents/consumer.py#L463-L475)
Second example: bulk-download strategies ([bulk_download.py](../../../src/documents/bulk_download.py), chosen at [tasks.py#L690-L694](../../../src/documents/tasks.py#L689-L698))
Failure modes: two parsers claim the same MIME (precedence rules needed); protocol grows until only one class can implement it.
Interview angle: strategy pattern with a real reason, not a textbook example.
Drill: list what `ParserProtocol` requires by reading [paperless/parsers/__init__.py](../../../src/paperless/parsers/__init__.py).

## Pattern 4: Authorization as queryset filtering

Problem it solves: per-row `can_see?` checks on lists are O(n) queries and leak via pagination counts.
General shape: compile the permission rule into the query itself; unauthorized rows never leave the DB.
Real example: filter backend chain [views.py#L956-L961](../../../src/documents/views.py#L956-L961); count subquery [permissions.py#L166-L255](../../../src/documents/permissions.py#L166-L255)
Second example: permission filter inside the search index query ([_query.py#L413-L456](../../../src/documents/search/_query.py#L413-L456))
Failure modes: any *new* read path (aggregate, export, suggestion) must re-apply the filter — nothing forces you; denormalized permission data (search index) can go stale.
Interview angle: "how do you do multi-tenant/multi-user data isolation at scale?"
Drill: find one read path and verify its filter is applied (try `StatisticsView`, [views.py#L3602](../../../src/documents/views.py#L3602-L3605)).

## Pattern 5: Soft delete via managers

Problem it solves: humans delete the wrong thing.
General shape: `deleted_at` column; default manager hides deleted; extra managers (`global_objects`, `deleted_objects`) opt in; scheduled hard purge.
Real example: [models.py#L157](../../../src/documents/models.py#L157) + [tasks.py#L399-L432](../../../src/documents/tasks.py#L399-L432)
Second example: `Note`, `ShareLink`, `CustomFieldInstance`, `WorkflowRun` all inherit `SoftDeleteModel` ([models.py](../../../src/documents/models.py#L828))
Failure modes: uniqueness vs trashed rows (ASN check must use `global_objects` — [consumer.py#L1087](../../../src/documents/consumer.py#L1087-L1096)); JOINs to soft-deleted rows; forgetting which manager a helper uses.
Interview angle: "implement undo/trash" and its query-visibility tax.
Drill: grep `global_objects` in `src/documents` and justify each of the first five uses.

## Pattern 6: Derived store + reconciler

Problem it solves: search index and files can drift from DB truth.
General shape: one source of truth; derived stores updated by events; a scheduled auditor detects drift; a rebuild path exists.
Real example: Tantivy updates ([tasks.py#L253-L275](../../../src/documents/tasks.py#L253-L275)) + [sanity_checker.py](../../../src/documents/sanity_checker.py) + rebuild command
Second example: LLM/vector index ([tasks.py#L627-L653](../../../src/documents/tasks.py#L627-L653))
Failure modes: reconciler that only *reports* (this one) still needs a human to act; rebuild cost grows with corpus.
Interview angle: caches/indexes/read-models in system design — "how do you know it's still correct?"
Drill: list the three checks you'd expect sanity_checker to make, then read it and score yourself.

## Pattern 7: Cross-process locks chosen per resource

Problem it solves: multiple worker processes mutate shared files/rows.
General shape: filesystem mutex for file trees; DB row locks for rows; single-writer lock for the index.
Real example: `FileLock(settings.MEDIA_LOCK)` ([consumer.py#L670](../../../src/documents/consumer.py#L670)); `select_for_update` ([consumer.py#L265](../../../src/documents/consumer.py#L256-L273)); `SearchIndexLockError` ([_backend.py#L151](../../../src/documents/search/_backend.py#L151))
Failure modes: lock scope too wide (throughput) or too narrow (races); lock file on non-shared storage in multi-host deploys.
Interview angle: "how do you prevent race conditions?" — answer with *which* lock for *which* resource, not "use a mutex."
Drill: for each of the three locks, name the exact resource protected and the disaster if removed.

## Pattern 8: Status-machine rows for background work

Problem it solves: users can't see Celery; failures vanish.
General shape: DB row per job with status enum, timestamps, last_error; UI polls/subscribes; user can acknowledge.
Real example: `PaperlessTask` ([models.py#L664](../../../src/documents/models.py#L664)) maintained by Celery signal handlers ([handlers.py#L1103-L1313](../../../src/documents/signals/handlers.py#L1103-L1313))
Second example: `ShareLinkBundle.status` ([tasks.py#L657-L745](../../../src/documents/tasks.py#L656-L745))
Failure modes: status row and actual work updated non-atomically (mirror can lie); unbounded task-history growth.
Interview angle: "how do users see background job progress/failures?"
Drill: map each Celery signal (prerun/postrun/failure/revoked) to the PaperlessTask field it writes.

## Pattern 9: Capability URLs (secret-in-link sharing)

Problem it solves: share with people who have no account.
General shape: unguessable slug = bearer credential; optional expiry; revocation by row delete; no auth classes on the route.
Real example: [views.py#L4408-L4470](../../../src/documents/views.py#L4408-L4470)
Second example: No second example found (single implementation, reused for bundles in the same view).
Failure modes: slugs in logs/referrers; weak slug entropy; missing rate limit on lookup (*investigate*).
Interview angle: "design 'anyone with the link can view'" — say *capability URL* and expiry/revocation.
Drill: find where slugs are generated and estimate entropy ([models.py#L868-L927](../../../src/documents/models.py#L868-L927)).

## Pattern 10: SSRF-hardened egress (validate, resolve, pin)

Problem it solves: user-supplied URLs fetched by your server can reach internal networks.
General shape: allowlist schemes/ports → resolve DNS once → reject private IPs → connect to the vetted IP with Host/SNI preserved → no redirects.
Real example: [webhooks.py#L15-L138](../../../src/documents/workflows/webhooks.py#L15-L138) with helpers in [paperless/network.py](../../../src/paperless/network.py). Note the private-IP step is gated by `WEBHOOKS_ALLOW_INTERNAL_REQUESTS`, which defaults to true — see the Flow 6 caveat.
Second example: *investigate* — check whether mail preprocessors or the remote parser ([paperless/parsers/remote.py](../../../src/paperless/parsers/remote.py)) apply equivalent guards to their outbound calls.
Failure modes: checking DNS but connecting by hostname again (rebinding); following redirects post-validation; IPv6 literal formats.
Interview angle: the single best security story in the repo — see Flow 6 drill.
Drill: explain to a duck why deleting `new_headers["Host"]` then re-adding it (L54-L56) matters.

## Pattern 11: Generic typed REST client (frontend)

Problem it solves: 20 resources × CRUD = boilerplate.
General shape: abstract class generic over `T extends ObjectWithId`; URL construction from `resourceName`; shared list/caching logic; subclasses override where the resource is special.
Real example: [abstract-paperless-service.ts](../../../src-ui/src/app/services/rest/abstract-paperless-service.ts)
Second example: [abstract-name-filter-service.ts](../../../src-ui/src/app/services/rest/abstract-name-filter-service.ts) narrowing it further
Failure modes: cache invalidation lives in the base (`clearCache` on writes) — bypassing the service (raw HttpClient) leaves stale caches; `listAll` page_size 100000 assumption.
Interview angle: generics with constraints, inheritance vs composition in service design.
Drill: sketch the same abstraction as a React hook factory; compare testability.

## Pattern 12: Client-side reference-data cache with explicit busting

Problem it solves: tags/correspondents are read constantly, change rarely.
General shape: memoized observable (`shareReplay`), `clearCache()` on every mutation through the same service.
Real example: [abstract-paperless-service.ts#L79-L134](../../../src-ui/src/app/services/rest/abstract-paperless-service.ts#L79-L134)
Second example: suggestion/metadata caches server-side ([caching.py#L125-L246](../../../src/documents/caching.py#L125-L246)) — same idea, Redis-backed, invalidated by `clear_document_caches` (L336).
Failure modes: second browser tab / another user mutates → stale until reload (no push invalidation for reference data); `refCount: true` subtlety (see [02-.../01-language-runtime-model.md](../02-stack-and-language-mastery/01-language-runtime-model.md)).
Interview angle: "cache invalidation strategies" with two real implementations, client and server.
Drill: trace `set_suggestions_cache` → who invalidates it and when ([caching.py#L163-L246](../../../src/documents/caching.py#L163-L246), [handlers.py#L740-L747](../../../src/documents/signals/handlers.py#L740-L747)).

## Pattern 13: Dynamic serializer fields (response shaping)

Problem it solves: list views don't need 50KB of OCR content per row.
General shape: serializer accepts `fields=`/`truncate_content` kwargs from query params; one serializer serves many payload sizes.
Real example: [serialisers.py#L103-L122](../../../src/documents/serialisers.py#L103-L122) (`DynamicFieldsModelSerializer`), wired at [views.py#L1068-L1085](../../../src/documents/views.py#L1068-L1085)
Second example: `full_perms` toggling permission detail (same wiring)
Failure modes: clients depending on optional fields; cache keys ignoring the fields param.
Interview angle: REST payload shaping vs GraphQL — argue when each wins.
Drill: which fields does the document *list* UI actually request? (Check the network call built in [document.service.ts](../../../src-ui/src/app/services/rest/document.service.ts#L160-L260).)

## Pattern 14: Event hooks with user extension points

Problem it solves: every user's archive workflow differs.
General shape: well-defined lifecycle moments exposed to user config — env-var scripts (pre/post consume), declarative workflows (triggers/actions), webhooks.
Real example: [consumer.py#L297-L406](../../../src/documents/consumer.py#L297-L406) (scripts with documented env contract); [handlers.py#L854-L973](../../../src/documents/signals/handlers.py#L854-L973) (workflow engine)
Failure modes: hooks running with app privileges; hook failures failing the pipeline (scripts do — deliberate); contract drift in env var names (public contract!).
Interview angle: "how would you make a system extensible without forking?"
Drill: compare the guarantees given to a pre-consume script vs a webhook (sync/async, failure impact, data provided).

## Pattern 15: Compatibility rewriting at input boundaries

Problem it solves: an engine swap (Whoosh→Tantivy) must not break saved user queries.
General shape: translate legacy syntax to the new engine's at parse time, forever, in one place.
Real example: [_query.py#L266-L296](../../../src/documents/search/_query.py#L266-L296) (`_rewrite_whoosh_relative_range`) plus natural-date rewrites (L339-L410)
Second example: deprecated tag colors mapped in [serialisers.py#L519-L554](../../../src/documents/serialisers.py#L519-L554)
Failure modes: rewrite layer becomes a second parser nobody dares delete; ambiguous inputs silently change meaning.
Interview angle: "how do you migrate a dependency users can observe?" — *keep the old contract, translate at the boundary.*
Drill: find one more compatibility shim anywhere in the repo (serializer version switches count).

## Pattern 16: Startup self-checks

Problem it solves: misconfiguration should fail loudly at boot, not at 2am.
General shape: framework check hooks validating dirs, binaries, settings coherence.
Real example: [paperless/checks.py](../../../src/paperless/checks.py) and [documents/checks.py](../../../src/documents/checks.py) (Django system checks)
Second example: preflight plugin re-verifying directories per task ([consumer.py#L1032-L1039](../../../src/documents/consumer.py#L1032-L1039))
Failure modes: checks that warn instead of fail get ignored; checks drifting from real requirements.
Interview angle: operability — "how does your service fail on bad config?"
Drill: run `manage.py check` mentally: which check would catch `PAPERLESS_CONSUMPTION_DIR` unwritable?

---

**Meta-drill (do this once):** pick any *other* repo you know and find 5 of these 16 patterns in it. Patterns you can find twice are yours forever — and every card's "Interview angle" line is a question you can now answer with two concrete examples.
