# Validation, Auth, And Permissions

## Validation Layers

| Layer | Example | What It Validates |
| --- | --- | --- |
| Frontend form/service | upload service builds `FormData` in [`upload-documents.service.ts`](../../../src-ui/src/app/services/upload-documents.service.ts#L19-L23) | UX shape, not trust. |
| Serializer | [`PostDocumentSerializer`](../../../src/documents/serialisers.py#L2088-L2178) | file type, field ids, custom field values. |
| View/action | [`PostDocumentView`](../../../src/documents/views.py#L3098-L3102) | permission before side effects. |
| Model | tag nesting validation in [`Tag.clean`](../../../src/documents/models.py#L120-L138) | durable invariants. |
| Settings/helper | webhook URL policy in `src/paperless/settings/__init__.py:1148-1161` (enforced at send time by `WebhookTransport` in `src/documents/workflows/webhooks.py`) plus serializer URL validation in [`serialisers.py`](../../../src/documents/serialisers.py#L3023-L3030) | external request safety. |

## Authentication

Authentication uses Django/allauth/DRF token infrastructure. Auth backends include guardian object permissions, Django model permissions, and allauth in [`settings/__init__.py`](../../../src/paperless/settings/__init__.py#L306-L310). API auth/login routes are wired under `^api/auth/` in [`urls.py`](../../../src/paperless/urls.py#L93-L118).

## Authorization

Core authorization combines:

- model permission maps in [`PaperlessObjectPermissions`](../../../src/documents/permissions.py#L28-L52);
- owner-aware list filtering in [`ObjectOwnedOrGrantedPermissionsFilter`](../../../src/documents/filters.py#L950-L961);
- object permission assignment in [`set_permissions_for_object`](../../../src/documents/permissions.py#L93-L164);
- search permission query in [`_query.py`](../../../src/documents/search/_query.py#L416-L442);
- websocket `_can_view` in [`consumers.py`](../../../src/paperless/consumers.py#L23-L62).

## IDOR Checks

Any endpoint taking a document id, mail id, task id, share bundle id, or custom field id needs an ownership/permission story. Example: processed mail bulk delete filters ids, then checks `has_perms_owner_aware` before deleting each mail in [`paperless_mail/views.py`](../../../src/paperless_mail/views.py#L206-L218).

What a junior might miss:

- Checking model permission but forgetting object visibility.
- Filtering list endpoints but not detail/action endpoints.
- Using UI guards as proof of security.
- Returning counts or websocket messages for hidden documents.

What a senior checks:

- Is every id scoped to the requesting user?
- Does search have the same visibility semantics as database queries?
- Are unowned objects intentionally public/backward-compatible?
- Are permission changes auditable and tested?

## Drill

Review a fake endpoint: `POST /api/documents/{id}/send_to_service/`. Write checks for authentication, model permission, object visibility, external URL safety, task ownership, and audit logging.
