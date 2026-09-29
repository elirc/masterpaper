# API & Data Modeling Questions — 14 Cards

---

## Q1: "Where should validation live?"
Repo anchor: the layer table in [03-.../03](../03-architecture-and-patterns/03-validation-auth-and-permissions.md); serializer gate [views.py#L3101-L3102](../../../src/documents/views.py#L3098-L3102); DB constraints [models.py#L341-L350](../../../src/documents/models.py#L341-L350).
Junior: "in the API." Mid: every layer with a different job — UX / shape / business / race-proof. Senior: the rule *"if it matters under concurrency it must live in the DB,"* with the ASN-unique vs checksum-not-unique contrast as evidence.

## Q2: "Design pagination. Offset or cursor?"
Repo anchor: DRF page-number pagination (`StandardPagination`, [views.py#L954](../../../src/documents/views.py#L951-L962)); `listAll` cap ([abstract-paperless-service.ts#L86-L93](../../../src-ui/src/app/services/rest/abstract-paperless-service.ts#L81-L96)).
Mid: offset is fine with indexed sorts + modest depth; cursor for infinite feeds/mutating lists. Senior: page+count queries cost two scans; the deep-offset cliff; and the honest observation that a DMS with stable sorts and human page depths chose offset *correctly*.

## Q3: "How do you return errors from an API?"
Repo anchor: DRF's 400-with-field-map consumed by the upload UI ([upload-documents.service.ts#L45-L49](../../../src-ui/src/app/services/upload-documents.service.ts#L44-L58)); typed duplicate results ([tasks.py#L198-L203](../../../src/documents/tasks.py#L198-L203)).
Mid: status semantics + machine-readable structure + human message. Senior: error shape is versioned contract; async-task errors need their own channel (task status), not HTTP.

## Q4: "REST resource design: when do you break the CRUD mold?"
Repo anchor: `@action` routes — `/documents/{id}/download/`, `/suggestions/`, bulk ops as POST endpoints ([urls.py#L136-L202](../../../src/paperless/urls.py#L136-L202)).
Mid: verbs-as-subresources for operations that aren't state transfer. Senior: bulk endpoints as *commands* with their own serializers/permissions; idempotency expectations documented per command.

## Q5: "Model documents-with-versions. Go."
Repo anchor: self-FK `root_document` + `version_index` + conditional unique constraint ([models.py#L312-L350](../../../src/documents/models.py#L312-L350)); list filter `root_document__isnull=True` ([views.py#L1042](../../../src/documents/views.py#L1035-L1045)); `effective_content` annotation.
Junior: version column on the row. Mid: separate rows w/ parent pointer, uniqueness per family, lists show roots. Senior: read-path consequences (every list surface must repeat the root filter — invariant by convention), locking on version creation ([consumer.py#L265](../../../src/documents/consumer.py#L256-L295)), and the alternative (separate versions table) tradeoff.

## Q6: "How do you prevent IDOR?"
Repo anchor: [permissions.py#L28-L51](../../../src/documents/permissions.py#L28-L51) + filter backends + count subqueries + WS filtering — the 5-channel answer from [03-.../03](../03-architecture-and-patterns/03-validation-auth-and-permissions.md).
Mid: object-level checks + list filtering, 404 vs 403 choice. Senior: enumerates the *non-obvious* channels — aggregates, search index, push events, suggestions — one anchor each. This card wins loops; over-practice it.

## Q7: "Multi-tenancy vs multi-user permissions?"
Repo anchor: this repo is multi-user single-tenant (owner + object grants); contrast is conceptual.
Mid: row-scoping vs schema/db-per-tenant. Senior: object-permission granularity (guardian) costs joins — cite the deliberately index-friendly subquery ([permissions.py#L166-L204](../../../src/documents/permissions.py#L166-L204)); tenancy would add a coarser, cheaper scope column *first*.

## Q8: "Design 'share with anyone with the link'."
Repo anchor: Flow 5 — capability slugs, expiry, `authentication_classes=[]` ([views.py#L4408-L4470](../../../src/documents/views.py#L4408-L4470)).
Mid: unguessable token, expiry, revocation. Senior: rate limiting the anonymous surface, logging hygiene (slugs are credentials), async bundle building with status-machine HTTP semantics (202/503).

## Q9: "How do you evolve an API without breaking clients?"
Repo anchor: header versioning + `TaskSerializerV10/V9` ([serialisers.py#L2442-L2487](../../../src/documents/serialisers.py#L2442-L2487)); compat shims like deprecated tag colors (L519-L554).
Mid: additive changes, deprecation windows, versioning. Senior: version at the *serializer* level (cheap, per-resource) vs URL-level (coarse); translation layers at boundaries (whoosh→tantivy query rewrites as precedent, [_query.py#L266-L296](../../../src/documents/search/_query.py#L266-L296)).

## Q10: "When do you use DB transactions, and what do you put inside?"
Repo anchor: consumption transaction wrapping DB + file copy ([consumer.py#L587-L729](../../../src/documents/consumer.py#L586-L729)); `.update()` to dodge signals ([tasks.py#L318-L358](../../../src/documents/tasks.py#L316-L358)).
Mid: atomic units + rollback story. Senior: what must NOT go inside (external HTTP, long work — lock duration), and cross-store honesty: files can't roll back, so order operations + reconcile.

## Q11: "Pessimistic vs optimistic concurrency?"
Repo anchor: `select_for_update` for version index ([consumer.py#L265](../../../src/documents/consumer.py#L256-L273)); checksum pre-check as the optimistic-and-imperfect example.
Mid: definitions + when each. Senior: choose by contention *and* by consequence-of-being-wrong; a duplicate document is recoverable, a duplicated version index corrupts the family → lock the second, tolerate-and-reconcile the first. That asymmetry is a genuinely senior observation.

## Q12: "Zero-downtime schema migration for a big table?"
Repo anchor: generated column `content_length` ([models.py#L198-L205](../../../src/documents/models.py#L198-L205)) as an end-state; kata K6 (Date→DateTime) as your worked example.
Mid: additive column → backfill → constraint → swap reads → drop old. Senior: lock behavior per operation on Postgres, API-version interplay, and "rollback = roll forward" honesty ([05-.../06](../05-quality-engineering/06-observability-and-operations.md)).

## Q13: "Design a background-jobs status API."
Repo anchor: `PaperlessTask` + `TasksViewSet` + acknowledge ([views.py#L4055-L4152](../../../src/documents/views.py#L4055-L4152), [models.py#L664](../../../src/documents/models.py#L664)).
Mid: status enum, result/error fields, list+detail+ack. Senior: the mirror-consistency problem (Celery state vs DB row, updated via signals [handlers.py#L1103+](../../../src/documents/signals/handlers.py#L1103-L1313)), retention, and per-user visibility of tasks (owner on task rows).

## Q14: "Full-text search: LIKE, DB FTS, or a search engine?"
Repo anchor: Tantivy module ([documents/search/](../../../src/documents/search/_backend.py)); `search_fields` fallback on the ORM path ([views.py#L963](../../../src/documents/views.py#L956-L963)).
Mid: ladder by scale + features (ranking, highlights, fuzziness). Senior: the operational tax of a second store — permission denormalization, index rebuilds, drift ([Flow 3](../01-codebase-cartography/05-key-flows.md)) — and that this repo keeps *both* paths, which is the real-world answer.
