# File Reading Order

Use this as a guided tour, not a checklist to memorize.

## Junior Path

| Order | File | Why It Matters | Look For | Do Not Get Distracted By |
| --- | --- | --- | --- | --- |
| 1 | [`README.md`](../../../README.md#L25-L28) | Product identity. | What problem the app solves. | Badges and project history. |
| 2 | [`CONTRIBUTING.md`](../../../CONTRIBUTING.md#L1-L37) | Contribution norms. | Branch, testing, feature-request expectations. | Org governance details at first. |
| 3 | [`src/paperless/urls.py`](../../../src/paperless/urls.py#L70-L90) | API map. | Router registrations. | Every nested auth URL. |
| 4 | [`src-ui/src/app/app-routing.module.ts`](../../../src-ui/src/app/app-routing.module.ts#L28-L90) | UI map. | Route to component and permission guard. | Long admin route list. |
| 5 | [`src/documents/models.py`](../../../src/documents/models.py#L157-L230) | Central entity. | `Document` relations and searchable content. | Every model method. |
| 6 | [`src/documents/views.py`](../../../src/documents/views.py#L943-L1066) | Document API boundary. | Queryset shaping and filter backends. | Schema decorators. |
| 7 | [`src/documents/serialisers.py`](../../../src/documents/serialisers.py#L989-L1075) | API shape. | Fields exposed to UI. | Serializer inheritance at first. |
| 8 | [`src-ui/src/app/services/rest/document.service.ts`](../../../src-ui/src/app/services/rest/document.service.ts#L80-L120) | Frontend API client. | Resource name, list/get/upload methods. | All bulk helpers initially. |
| 9 | [`src/documents/permissions.py`](../../../src/documents/permissions.py#L28-L52) | Auth boundary. | Owner-aware object permission rule. | Count annotation helpers. |
| 10 | [`src/documents/tasks.py`](../../../src/documents/tasks.py#L123-L220) | Async work. | Plugin pipeline and progress handling. | Every task in the file. |

## Mid-Level Path

| File | Why It Matters | Look For | Do Not Get Distracted By |
| --- | --- | --- | --- |
| [`src/documents/filters.py`](../../../src/documents/filters.py#L776-L850) | Query-param API contract. | Filter names and backward compatibility. | Every custom filter implementation. |
| [`src/documents/search/_query.py`](../../../src/documents/search/_query.py#L497-L545) | Search parser. | Normalization, date rewrite, fuzzy blending. | Tantivy internals until needed. |
| [`src/documents/search/_backend.py`](../../../src/documents/search/_backend.py#L650-L705) | Search execution. | Permission filtering and score normalization. | Rebuild code at first. |
| [`src/documents/bulk_edit.py`](../../../src/documents/bulk_edit.py#L384-L384) | Bulk side effects. | Deletes and websocket messages. | Every action class. |
| [`src/paperless/consumers.py`](../../../src/paperless/consumers.py#L18-L62) | Websocket authorization. | `_can_view` mirrors UI fallback. | Channels setup details. |
| [`src/paperless_mail/views.py`](../../../src/paperless_mail/views.py#L71-L165) | Mail API. | Test/process actions and permission checks. | OAuth callback until mail basics are clear. |
| [`src/paperless_mail/mail.py`](../../../src/paperless_mail/mail.py#L540-L575) | IMAP runtime. | Token refresh, login, provider capabilities. | Low-level message parsing at first. |
| [`src-ui/src/app/services/websocket-status.service.ts`](../../../src-ui/src/app/services/websocket-status.service.ts#L163-L270) | Client realtime state. | Message dispatch and permission fallback. | All subscribers. |
| [`src/documents/tests/test_api_documents.py`](../../../src/documents/tests/test_api_documents.py) | API regression style. | Test setup patterns and permission assertions. | Long fixture setup. |
| [`src-ui/src/app/services/rest/document.service.spec.ts`](../../../src-ui/src/app/services/rest/document.service.spec.ts) | Frontend contract tests. | Exact URL assertions. | Mock boilerplate. |

## Senior Path

| File | Why It Matters | Senior Questions |
| --- | --- | --- |
| [`src/paperless/settings/__init__.py`](../../../src/paperless/settings/__init__.py#L120-L150) | App composition. | Which features are core vs optional? |
| [`src/paperless/settings/__init__.py`](../../../src/paperless/settings/__init__.py#L652-L681) | Celery config. | What reliability and serialization risks exist? |
| [`src/paperless/celery.py`](../../../src/paperless/celery.py#L13-L55) | Signed pickle. | What assumptions make this safe enough? |
| [`src/documents/models.py`](../../../src/documents/models.py#L1036-L1125) | Custom fields. | Where are typed values enforced? |
| [`src/documents/models.py`](../../../src/documents/models.py#L1243-L1325) | Workflow trigger model. | Which invariants belong in model vs serializer? |
| [`src/documents/serialisers.py`](../../../src/documents/serialisers.py#L2899-L3165) | Workflow validation. | What inputs can create external side effects? |
| [`src/documents/tasks.py`](../../../src/documents/tasks.py#L435-L470) | Scheduled workflows. | How are idempotency and recurrence enforced? |
| [`src/documents/search/_backend.py`](../../../src/documents/search/_backend.py#L814-L877) | Index rebuild. | What rollback behavior is guaranteed? |
| [`docker/compose/docker-compose.postgres.yml`](../../../docker/compose/docker-compose.postgres.yml#L27-L60) | Deployment topology. | What is self-hosted by default? |
| [`.github/workflows/ci-backend.yml`](../../../.github/workflows/ci-backend.yml#L77-L158) | Backend CI. | Which risks CI catches and which it does not. |

## Drill

Pick one path and write a five-column map: `file`, `owner`, `inputs`, `outputs`, `risk`. A strong map names at least one invariant and one test file per row.
