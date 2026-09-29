# Domain Glossary

| Term | Meaning In This Repo | Code Anchors | Confusing Near-Terms |
| --- | --- | --- | --- |
| Document | The central record for an ingested file, its text content, archive/original metadata, tags, owner, versions, and custom fields. | [`Document`](../../../src/documents/models.py#L157-L230), [`DocumentSerializer`](../../../src/documents/serialisers.py#L989-L1075) | Original file vs archive file; root document vs version. |
| Correspondent | A person or organization associated with a document. It is a matching model, so it can be assigned automatically. | [`Correspondent`](../../../src/documents/models.py#L96-L100), serializer at [`serialisers.py`](../../../src/documents/serialisers.py#L480-L501) | Sender in mail may become correspondent, but they are not the same object. |
| Tag | Hierarchical label with a color and optional inbox behavior. | [`Tag`](../../../src/documents/models.py#L102-L138) | Inbox tag is a tag with special consumption behavior, not a separate entity. |
| Document Type | Classification label such as invoice, statement, receipt. | [`DocumentType`](../../../src/documents/models.py#L141-L145) | Type is metadata, not MIME type. |
| Storage Path | Template-driven destination for document files. | [`StoragePath`](../../../src/documents/models.py#L147-L155), edit UI references `path` in `src-ui/src/app/components/common/edit-dialog/storage-path-edit-dialog/storage-path-edit-dialog.component.ts:59-92` | Filesystem path vs API route path. |
| Custom Field | User-defined metadata schema; each document gets instances with typed value columns. | [`CustomField`](../../../src/documents/models.py#L1036-L1090), [`CustomFieldInstance`](../../../src/documents/models.py#L1093-L1125) | Field definition vs field instance. |
| Workflow | Ordered triggers and actions that react to consumption, document changes, or schedules. | [`WorkflowTrigger`](../../../src/documents/models.py#L1243-L1325), [`WorkflowAction`](../../../src/documents/models.py#L1556-L1625), [`Workflow`](../../../src/documents/models.py#L1828-L1850) | Workflow run is historical execution, not configuration. |
| Share Link | Public slug that serves one document file without normal auth after slug validation and expiration checks. | [`ShareLink`](../../../src/documents/models.py#L868-L925), [`SharedLinkView`](../../../src/documents/views.py#L4410-L4465) | Share link bundle is a zip of multiple documents. |
| Share Link Bundle | Public slug for a generated zip; creation can be async and have pending/processing/ready/failed status. | [`ShareLinkBundle`](../../../src/documents/models.py#L928-L960), [`build_share_link_bundle`](../../../src/documents/tasks.py#L656-L670) | Bundle status is operational state, not permission state. |
| Paperless Task | A persisted task status exposed to users and admins. | [`TasksViewSet`](../../../src/documents/views.py#L4055-L4240), task serializers in `src/documents/serialisers.py:2442-2633` | Celery task id vs `PaperlessTask` database row. |
| Consume | The async pipeline that validates, parses, OCRs, classifies, stores, and indexes a file. | [`consume_file`](../../../src/documents/tasks.py#L123-L220), [`ConsumerPlugin`](../../../src/documents/consumer.py#L246-L246) | Upload is not consume; upload only queues consumption. |
| Processed Mail | Record that a mail message/rule/folder/UID combination has already been handled. | [`ProcessedMail`](../../../src/paperless_mail/models.py#L316-L350), duplicate checks in [`mail.py`](../../../src/paperless_mail/mail.py#L689-L697) | Processed without consumption means mail was recorded but no document was created. |
| Matching Model | Base model for correspondent/tag/type/storage path matching rules. | [`MatchingModel`](../../../src/documents/models.py#L46-L70) | Automatic matching is classifier-backed; literal/fuzzy/regex matching is rule-based. |
| Search Hit | Tantivy search result metadata attached to document results. | [`SearchResultSerializer`](../../../src/documents/serialisers.py#L1275-L1315), search cards in `src-ui/src/app/components/document-list/document-card-large/document-card-large.component.ts:118-177` | Search hit score is not a database field. |

## Drill

Pick five terms and find one model, one serializer/API reference, and one UI reference for each. Strong answers identify a near-synonym that could cause a bad variable name or wrong data model.
