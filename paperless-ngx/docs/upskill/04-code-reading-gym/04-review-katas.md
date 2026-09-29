# Review Katas

## Kata 1: Add Document Export Endpoint

**Author intent:** export selected document metadata as JSON.
**Fake diff summary:** adds `/api/documents/export_metadata/`, queries `Document.objects.filter(id__in=ids)`.
**Files this resembles:** [`DocumentViewSet`](../../../src/documents/views.py#L943-L962)
**Your task:** Review this PR.
**Expected findings:**
Blocking:
- Missing `ObjectOwnedOrGrantedPermissionsFilter` or owner-aware id scoping.
Important:
- Needs tests for forbidden document id.
Optional:
- Response naming could match existing bulk endpoints.
**Good review comment example:**
> This needs server-side object visibility filtering before export. UI selection is not an authorization boundary; please scope ids through the same queryset/filter path used by document list.

## Kata 2: Upload Does OCR In API

Blocking: synchronous OCR in request path; skips Celery progress model.  
Important: no temp cleanup strategy.  
Optional: endpoint name is unclear.  
Resembles: [`PostDocumentView`](../../../src/documents/views.py#L3098-L3160).

## Kata 3: New Serializer Field Causes N+1

Blocking: none if correct but may be severe at scale.  
Important: `DocumentSerializer` adds related field without queryset prefetch.  
Optional: field name could be clearer.  
Resembles: [`DocumentViewSet.get_queryset`](../../../src/documents/views.py#L1035-L1066).

## Kata 4: Webhook Action Accepts Any URL

Blocking: SSRF risk; must use repo URL validator/settings.  
Important: timeout and failure visibility missing.  
Optional: docs should note allowed schemes.  
Resembles: [`WorkflowActionWebhookSerializer`](../../../src/documents/serialisers.py#L3023-L3030).

## Kata 5: Search Ignores Permissions

Blocking: IDOR in search results.  
Important: add tests for owner, shared, unowned, forbidden documents.  
Optional: comment explaining denormalized permission fields.  
Resembles: [`_query.py`](../../../src/documents/search/_query.py#L416-L442).

## Kata 6: Mail Processed Record Removed

Blocking: duplicate processing possible.  
Important: behavior should be backed by tests and maybe DB constraint discussion.  
Optional: log message wording.  
Resembles: [`mail.py`](../../../src/paperless_mail/mail.py#L689-L697).

## Kata 7: Public Share Link Omits Expiration Check

Blocking: expired links still work.  
Important: tests for missing/expired/pending/failed bundles.  
Optional: redirect query param consistency.  
Resembles: [`SharedLinkView`](../../../src/documents/views.py#L4412-L4431).

## Kata 8: Frontend Hardcodes Endpoint

Blocking: usually no, unless wrong endpoint.  
Important: should use `DocumentService` so URL contract stays centralized.  
Optional: component test can assert interaction.  
Resembles: [`DocumentService`](../../../src-ui/src/app/services/rest/document.service.ts#L80-L120).

## Kata 9: Task Summary For All Users

Blocking: non-staff can see other users' task counts.  
Important: align with [`TasksViewSet.summary`](../../../src/documents/views.py#L4163-L4203).  
Optional: field label cleanup.  

## Kata 10: Bulk Edit Uses Raw Custom Field IDs

Blocking: document-link targets may not be visible to user.  
Important: reuse validation from [`BulkEditSerializer`](../../../src/documents/serialisers.py#L1746-L1784).  
Optional: error text could be more specific.

## Kata 11: Websocket Sends To Everyone

Blocking: private document status leak.  
Important: payload must include permission data and consumer must filter.  
Optional: frontend fallback parity test.  
Resembles: [`StatusConsumer`](../../../src/paperless/consumers.py#L46-L62).

## Kata 12: Compatibility Cleanup Removes v9 Task Mapping

Blocking: if API v9 still supported.  
Important: requires deprecation decision and tests.  
Optional: remove comments only with code.  
Resembles: [`TasksViewSet`](../../../src/documents/views.py#L4076-L4141).
