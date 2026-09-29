# Data Model And Persistence

## Key Entities

| Entity | Role | Anchors |
| --- | --- | --- |
| `Document` | Core file/text/metadata record. | [`models.py`](../../../src/documents/models.py#L157-L230) |
| `Correspondent`, `Tag`, `DocumentType`, `StoragePath` | Classification and matching metadata. | [`models.py`](../../../src/documents/models.py#L96-L155) |
| `CustomField`, `CustomFieldInstance` | User-defined typed metadata. | [`models.py`](../../../src/documents/models.py#L1036-L1125) |
| `WorkflowTrigger`, `WorkflowAction`, `Workflow`, `WorkflowRun` | Automation configuration and execution records. | [`models.py`](../../../src/documents/models.py#L1243-L1325), [`models.py`](../../../src/documents/models.py#L1556-L1625), [`models.py`](../../../src/documents/models.py#L1828-L1886) |
| `ShareLink`, `ShareLinkBundle` | Public share access and generated zip state. | [`models.py`](../../../src/documents/models.py#L868-L960) |
| `MailAccount`, `MailRule`, `ProcessedMail` | Mail ingestion configuration and history. | [`paperless_mail/models.py`](../../../src/paperless_mail/models.py#L8-L80), [`paperless_mail/models.py`](../../../src/paperless_mail/models.py#L87-L155), [`paperless_mail/models.py`](../../../src/paperless_mail/models.py#L316-L350) |

## Relationships And Consistency

Documents point to correspondent, document type, storage path, owner, tags, notes, versions, and custom field instances. Many of these fields are nullable for flexibility and backward compatibility. The API queryset intentionally prefetches related data in [`DocumentViewSet.get_queryset`](../../../src/documents/views.py#L1035-L1066).

Custom fields split schema (`CustomField`) from value (`CustomFieldInstance`). The mapping from field type to value column is explicit in [`CustomFieldInstance.TYPE_TO_DATA_STORE_NAME_MAP`](../../../src/documents/models.py#L1099-L1110). This is a production pattern: avoid one untyped JSON blob when filtering, validation, and display depend on type.

Search index state is derived from database state. `bulk_update_documents` clears caches, emits update signals, sends `post_save`, batch-updates search, and optionally updates AI index in [`tasks.py`](../../../src/documents/tasks.py#L252-L275).

## Transaction Boundaries

Archive regeneration uses `transaction.atomic()` around DB state changes before file movement logic continues in [`tasks.py`](../../../src/documents/tasks.py#L318-L335). The important lesson: when database and filesystem must agree, there is no perfect single transaction, so code must choose an order and handle rollback/failure visibility.

## How To Safely Change Schema

1. Find model, serializer, API view, frontend data type, forms, filters, and tests.
2. Add a migration under the owning app.
3. Decide default/null/backfill strategy.
4. Update querysets to prevent N+1.
5. Update API serializers and compatibility behavior.
6. Add tests for migration behavior, API shape, permissions, and UI if exposed.
7. Consider search indexing and cache invalidation.

## Drill

Design a new `Document.retention_until` date:

- Where is the model field?
- Which serializer exposes it?
- Which filters/search fields need it?
- Does it affect permissions, workflows, trash, or bulk edit?
- What migration default avoids breaking existing data?

Self-grade: strong answers include a rollback plan and fixture updates.
