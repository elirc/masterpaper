# Type System And Contracts

## Contracts In This Repo

| Contract | Where Defined | What It Protects |
| --- | --- | --- |
| REST routes | [`src/paperless/urls.py`](../../../src/paperless/urls.py#L70-L90) | API path stability for UI and integrations. |
| Serializer fields | [`DocumentSerializer`](../../../src/documents/serialisers.py#L989-L1075), [`PostDocumentSerializer`](../../../src/documents/serialisers.py#L2088-L2178) | Request/response shapes. |
| Filter names | [`DocumentFilterSet`](../../../src/documents/filters.py#L776-L850) | Saved views, API clients, query URLs. |
| Permission semantics | [`PaperlessObjectPermissions`](../../../src/documents/permissions.py#L28-L52), [`ObjectOwnedOrGrantedPermissionsFilter`](../../../src/documents/filters.py#L950-L961) | Data isolation. |
| Websocket messages | [`ProgressUpdateData`](../../../src/documents/plugins/helpers.py#L30-L45), [`WebsocketStatusService`](../../../src-ui/src/app/services/websocket-status.service.ts#L178-L204) | Realtime UI state. |
| Frontend service methods | [`DocumentService`](../../../src-ui/src/app/services/rest/document.service.ts#L80-L120) | UI-to-API coupling point. |

## Python Typing

The backend uses Python typing but still relies heavily on Django dynamic behavior. Pytest config is strict, while mypy/pyrefly are configured in [`pyproject.toml`](../../../pyproject.toml#L258-L277) and CI runs them as `continue-on-error` in [`ci-backend.yml`](../../../.github/workflows/ci-backend.yml#L197-L202).

Pitfalls:

- A typed serializer method can still emit malformed JSON if context is wrong.
- Querysets are hard to type precisely.
- `Any` in serializer/view generics means tests remain essential.

Drill: find one `Any` in a view or serializer and write the runtime assertion or test that compensates for it.

## TypeScript Types

The Angular side gets stronger editor feedback, but many service methods still use flexible shapes. Example: `DocumentService.bulkEdit` accepts `args: any` in [`document.service.ts`](../../../src-ui/src/app/services/rest/document.service.ts#L334-L343).

Pitfalls:

- `any` can hide invalid bulk-edit parameters.
- Union websocket payloads need runtime discrimination.
- Backend version compatibility can make a strict frontend type too narrow.

Drill: sketch a safer TypeScript type for one bulk-edit method. Keep it illustrative and do not change product code.

```ts
// Illustrative fake code: not from this repo.
type BulkEditArgs =
  | { method: 'add_tag'; parameters: { tags: number[] } }
  | { method: 'set_correspondent'; parameters: { correspondent: number | null } }
```

## Public Contract Change Checklist

Before changing a serializer field, route, filter, websocket payload, or frontend service:

- Is this public API or private helper?
- Is there an existing test asserting the shape?
- Is backward compatibility needed?
- Does old UI or old API version still work?
- Does the OpenAPI/schema output change?
- Does a saved view or external automation depend on the old name?

Self-grade:

- Basic: can point to the serializer.
- Solid: identifies consumers.
- Strong: designs compatibility and migration tests.
