# Data Fetching and Cache

**Reference:** [Angular HttpClient](https://angular.dev/guide/http)

The Angular frontend fetches all data through the `AbstractPaperlessService<T>` base class and its concrete subclasses. Understanding the cache model — what it guarantees, what it doesn't, and when it breaks — is essential for debugging "stale data" bugs.

---

## The Abstract Service Pattern

[src-ui/src/app/services/rest/abstract-paperless-service.ts](../../src-ui/src/app/services/rest/abstract-paperless-service.ts) defines:
- `list(page, pageSize, sortField, sortReverse, extraParams)` — paginated list
- `listAll(sortField, sortReverse, extraParams)` — fetch all (1 request, up to 100,000)
- `get(id)` — single item
- `create(o)`, `update(o)`, `patch(o)`, `delete(o)` — mutations

All return `Observable<T>` or `Observable<Results<T>>`. The mutation methods call `clearCache()` before the HTTP request — this sets `_listAll = null`, forcing the next `listAll()` call to make a fresh HTTP request.

---

## The `listAll` Cache: What It Does

```typescript
listAll(...): Observable<Results<T>> {
  if (!this._listAll) {
    this._listAll = this.list(1, 100000, ...).pipe(
      shareReplay({ bufferSize: 1, refCount: true })
    )
  }
  return this._listAll
}
```

**`shareReplay({ bufferSize: 1, refCount: true })`:**
- `bufferSize: 1` — keep the last emitted value in a replay buffer
- `refCount: true` — dispose the Observable (and replay buffer) when the last subscriber unsubscribes

This means: the first subscriber triggers one HTTP request. All subsequent subscribers receive the cached value immediately. When all subscribers unsubscribe, the cache is cleared and the next subscriber triggers a new request.

**What this cache is good for:**
- Multiple components needing the same list simultaneously (e.g., tag dropdown in the filter editor AND in the document detail form — one HTTP request, not two)
- Preventing duplicate requests during the same navigation

**What this cache is NOT:**
- Time-based (no TTL — data doesn't expire after N minutes)
- Invalidation-aware (doesn't know the server data changed)
- Cross-tab (each tab has its own cache)

---

## Cache Invalidation: The `clearCache()` Contract

Every mutation (`create`, `update`, `patch`, `delete`) calls `clearCache()`. This is correct for mutations initiated by the current user in the current tab.

What it doesn't handle:
1. **Server-side changes:** A Celery task modifies a document's correspondent — the Angular cache doesn't know.
2. **Other-tab changes:** The user has two tabs open; modifying a tag in Tab A doesn't invalidate Tab B's cache.
3. **WebSocket-driven changes:** The codebase does invalidate some caches on WebSocket events (document updates), but not all.

The practical consequence: correspondent, tag, and document type lists are fetched at startup and cached for the session. If a new tag is created in Tab B, Tab A's tag dropdown won't show it. This is acceptable for a single-user document management system (most deployments are single-user) but is a known limitation for multi-user setups.

> **Senior aside:** *The right solution is event-based cache invalidation: when a tag is created, a WebSocket message notifies all clients to invalidate their tag cache. This codebase sends `document_updated` WebSocket events, but not `tag_created` or `correspondent_updated` events. Adding this would require backend changes (Django signals → channel layer) and frontend changes (subscribe to new event types and call `clearCache()` on the relevant service).*

---

## Document Data Fetching

Documents are different from correspondents and tags: there can be tens of thousands of them, so `listAll()` would be unusable. Instead, `DocumentService` extends `AbstractPaperlessService<Document>` with:
- `list()` for paginated lists (the document list view)
- `get(id)` for individual documents (the document detail view)

The `list()` call passes filter rules as query parameters — converted from `FilterRule[]` objects by [src-ui/src/app/utils/query-params.ts](../../src-ui/src/app/utils/query-params.ts). This is the link between the filter editor UI and the server-side filtering in Django's `DocumentFilterSet`.

---

## WebSocket Updates: Real-Time Document Status

[src-ui/src/app/services/websocket-status.service.ts](../../src-ui/src/app/services/websocket-status.service.ts) manages the WebSocket connection and parses incoming messages.

Three message types:
- `STATUS_UPDATE` — document consumption progress
- `DOCUMENT_UPDATED` — a document was modified (trigger: consumption finished, bulk edit, etc.)
- `DOCUMENTS_DELETED` — one or more documents were deleted

The document list component subscribes to these events and reloads the list when relevant messages arrive. The document detail component watches for `DOCUMENT_UPDATED` events for the currently open document and prompts the user if the document was modified externally.

---

## Optimistic Updates

Some mutations use optimistic updates: the UI updates immediately without waiting for the server response, then rolls back if the request fails.

Search the codebase for `DocumentService.update()` calls — the document detail component likely updates local state before the API call resolves, giving the impression of instant saving.

True optimistic updates are complex to implement correctly (rollback on failure, conflict resolution). The simpler pattern used here is just fast feedback: the form is reset to "clean" after submitting, and any server error is shown as a toast notification.

---

## The `HttpClient` Interceptors

Before HTTP requests reach the network, Angular interceptors can modify them. Relevant interceptors in [src-ui/src/app/interceptors/](../../src-ui/src/app/interceptors/):

1. **CSRF interceptor** — adds `X-CSRFToken` header to mutating requests
2. **Auth interceptor** (if any) — adds token-based auth header

Interceptors also handle responses: a global error interceptor can catch 401 responses and redirect to the login page, preventing every component from handling auth errors individually.

---

## Pitfall Checklist

- **`listAll()` makes a request for 100,000 items:** The `list(1, 100000, ...)` call is intentional — it fetches everything in one request. For resources with many items (tags at scale, correspondents), this can be a large response. The system is designed for personal/small-team use where hundreds of tags are typical, not millions.
- **`clearCache()` only clears the current instance's cache:** If two services have the same `resourceName`, they have separate caches and `clearCache()` on one doesn't affect the other. (In practice, resource names are unique per service type.)
- **`shareReplay` with `refCount: true` and timing:** If all subscribers unsubscribe simultaneously (e.g., when navigating away from a page), the cache is cleared. The next subscriber, even if it arrives milliseconds later, triggers a new HTTP request.
- **Mutation return values:** `update(o)` returns `Observable<T>` — the updated object from the server. Always subscribe to and use this response, not the locally modified object. The server may normalize or add fields.
- **Race condition with `clearCache()`:** If two mutations execute in rapid succession, the second `clearCache()` might be called before the first mutation's response arrives, causing the first list fetch to return stale data. This is a rare race condition but real.
- **HTTP errors and `catchError`:** If an HTTP request fails, the Observable errors. Without `catchError`, the error propagates and can break the component's subscription chain. Always handle errors in `subscribe({ error: ... })` or with `catchError` in the pipe.
- **WebSocket reconnection:** If the WebSocket disconnects (server restart, network drop), the `websocket-status.service` must reconnect. Check whether automatic reconnection is implemented.
- **CORS in development:** The Angular dev server uses a proxy to avoid CORS. In production, they're on the same origin. If you add a new endpoint that doesn't match the proxy configuration, you'll get CORS errors in development but not in production — confusing.

---

## Drills

1. Open [src-ui/src/app/services/rest/abstract-paperless-service.ts:79-96](../../src-ui/src/app/services/rest/abstract-paperless-service.ts#L79-L96). The `_listAll` cache uses `shareReplay({ refCount: true })`. What is the sequence of events if: (a) Component A subscribes to `listAll()`, (b) Component B subscribes to `listAll()`, (c) Component A is destroyed, (d) Component B is destroyed, (e) Component C subscribes to `listAll()`? How many HTTP requests are made?

2. Find the tag service (`tag.service.ts`). Add a hypothetical `renameTag(id: number, newName: string)` method. Does calling it require `clearCache()`? Which other services' caches might need to be cleared?

3. The `DocumentListViewService` triggers a document list reload in response to `DOCUMENT_UPDATED` WebSocket messages. Find this subscription. Does it reload immediately or debounce? Why might debouncing be important here?

4. Open the WebSocket service ([src-ui/src/app/services/websocket-status.service.ts](../../src-ui/src/app/services/websocket-status.service.ts)). What happens if the WebSocket connection is refused at startup (e.g., the server doesn't support WebSockets)? Is there a graceful fallback?

5. The `DocumentService.list()` passes filter rules as query params. Open [src-ui/src/app/utils/query-params.ts](../../src-ui/src/app/utils/query-params.ts) and find `queryParamsFromFilterRules`. What does the output look like for filtering by `tag_id = 5` AND `correspondent_id = 3`? Verify by looking at an actual API request in browser developer tools.
