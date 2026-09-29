# Annotation Drills

For each excerpt, annotate: inputs, outputs, dependencies, invariants, side effects, failure modes, and tests to inspect.

## Drill 1: Upload Dispatch

Excerpt: [`PostDocumentView.post`](../../../src/documents/views.py#L3098-L3160)

Questions:

- Which lines happen before filesystem side effects?
- What object crosses into Celery?
- What happens if `apply_async` fails?

Self-grade: strong answers mention permission, serializer validation, scratch file, `DocumentMetadataOverrides`, trigger headers, and temp cleanup uncertainty.

## Drill 2: Upload MIME Validation

Excerpt: [`PostDocumentSerializer.validate_document`](../../../src/documents/serialisers.py#L2160-L2178)

Questions: why is `application/octet-stream` recoverable only for `.pdf`? What is the memory cost?

Self-grade: strong answers distinguish user-facing validation from parser recovery.

## Drill 3: Consumption Plugin Loop

Excerpt: [`consume_file`](../../../src/documents/tasks.py#L140-L216)

Questions: what does each exception type mean? Why is cleanup in `finally`?

Self-grade: strong answers map stop, duplicate, unexpected failure, progress failure message, and metadata mutation.

## Drill 4: Document Queryset Shape

Excerpt: [`DocumentViewSet.get_queryset`](../../../src/documents/views.py#L1035-L1066)

Questions: which serializer fields require prefetching? What invariant does `root_document__isnull=True` express?

Self-grade: strong answers mention versions, tags, custom fields, notes, owner, latest version content, and root/version distinction.

## Drill 5: Permission Filter

Excerpt: [`ObjectOwnedOrGrantedPermissionsFilter`](../../../src/documents/filters.py#L950-L961)

Questions: why include unowned objects? How could this affect a new private-by-default feature?

Self-grade: strong answers mention backward compatibility and list endpoint security.

## Drill 6: Search Permission Query

Excerpt: [`_permission_filter`](../../../src/documents/search/_query.py#L416-L442)

Questions: what fields must exist in the Tantivy index? What happens if grants change but index is stale?

Self-grade: strong answers identify owner/shared/no-owner, derived-index drift, and reindex tests.

## Drill 7: Websocket Filtering

Excerpt: [`StatusConsumer`](../../../src/paperless/consumers.py#L18-L62)

Questions: why does `documents_deleted` skip `_can_view`? Is that acceptable?

Self-grade: strong answers discuss event sensitivity and whether payload ids could reveal information.

## Drill 8: Mail Duplicate Check

Excerpt: [`mail.py`](../../../src/paperless_mail/mail.py#L689-L697)

Questions: what is the idempotency key? Should it be enforced in the DB?

Self-grade: strong answers scope by rule/folder/uid and label DB constraint as an investigation.

## Drill 9: Workflow Validation

Excerpt: [`WorkflowActionSerializer.validate`](../../../src/documents/serialisers.py#L3094-L3165)

Questions: which action types require extra payload? Which validations are security-sensitive?

Self-grade: strong answers mention email/webhook/password requirements and webhook URL policy.

## Drill 10: Task Visibility

Excerpt: [`TasksViewSet.get_queryset`](../../../src/documents/views.py#L4116-L4141)

Questions: why can non-staff see unowned tasks? What compatibility behavior exists?

Self-grade: strong answers include v9 mapping, owner/unowned visibility, and staff/superuser distinctions.

## Drill 11: Share Link Access

Excerpt: [`SharedLinkView.get`](../../../src/documents/views.py#L4410-L4465)

Questions: what makes this safe enough? What should be logged carefully?

Self-grade: strong answers treat slug as credential, mention expiration, pending/failed bundle states, and file path control.

## Drill 12: Frontend Upload Status

Excerpt: [`UploadDocumentsService.uploadFile`](../../../src-ui/src/app/services/upload-documents.service.ts#L19-L60)

Questions: what states can a file be in? What happens on HTTP 400?

Self-grade: strong answers mention upload progress vs task status, task id capture, and same-filename collision risk.
