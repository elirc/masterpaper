# State Architecture

**Reference:** [Angular Router: reading params](https://angular.dev/guide/routing/read-route-state)

This file is about the senior judgment call of where state belongs. The document list view is the most complex state management case in the codebase.

---

## The Document List: Five Types of State

Open [src-ui/src/app/services/document-list-view.service.ts](../../src-ui/src/app/services/document-list-view.service.ts). The service manages:

1. **Filter rules** — which documents to show (e.g., `has:tag:1, correspondent:5`)
2. **Sort field and direction** — how to order them
3. **Current page and page size** — pagination
4. **Selection** — which documents are selected for bulk operations
5. **Display mode and fields** — how to render the list (table vs. cards, which columns to show)

Each type of state has different persistence requirements:

| State | Survives navigation? | Survives refresh? | Notes |
|---|---|---|---|
| Filter rules | Yes (service) | Yes (localStorage) | Also reflected in URL |
| Sort | Yes | Yes (localStorage) | Per-view |
| Page | Yes | No | Reset on filter change |
| Selection | No | No | Lost on navigation; intentional |
| Display mode/fields | Yes | Yes (localStorage) | User preference |

---

## URL as State: Filter Rules in Query Params

Filter rules are encoded in URL query parameters so that users can bookmark and share filtered views:

```
/documents?correspondent_id__id__in=1,2&tags__id__all=5
```

[src-ui/src/app/utils/query-params.ts](../../src-ui/src/app/utils/query-params.ts) converts `FilterRule[]` objects to/from these query parameters. The document list component subscribes to `ActivatedRoute.queryParamMap` to detect URL changes and update the service state accordingly.

This creates a two-way binding between the URL and the service state — changing filters updates the URL, and navigating to a URL sets the filters. Implementing this correctly requires breaking the feedback loop: when the URL changes due to a programmatic `router.navigate()` (triggered by a filter change), you must not re-react to that URL change as if it were a new user navigation.

The pattern used here is to track whether the last URL change was self-initiated. Open the document list component and look for the URL synchronization logic — you'll see guards that prevent loops.

> **Senior aside:** *URL state is the right home for navigation state (what the user is looking at), not for transient UI state (is this tooltip open). A useful heuristic: if clicking the browser's back button should restore this state, it belongs in the URL. Filter rules should restore on back navigation; hover state should not.*

---

## localStorage: Cross-Session Persistence

The `DocumentListViewService` constructor reads from `localStorage`:

```typescript
let documentListViewConfigJson = localStorage.getItem(
  DOCUMENT_LIST_SERVICE.CURRENT_VIEW_CONFIG
)
```

This persists the user's last view configuration (sort, display mode, page size) across sessions. The `restoreListViewState` method validates the stored object's shape before applying it, preventing stale data from an older app version from crashing the service.

The validation is deliberately lenient: it ignores unrecognized keys and uses defaults for missing ones. This is the correct approach for `localStorage` deserialization — be strict about what you emit, lenient about what you accept.

---

## The Multi-View State: Saved Views

`listViewStates: Map<number, ListViewState>` stores one state per saved view ID. When the user switches between the default document list and a saved view, `_activeSavedViewId` changes and the service swaps state maps.

This is a significant design decision: the service keeps all view states in memory simultaneously, so switching between saved views is instant (no re-fetch of the view state). The trade-off is memory usage (proportional to the number of saved views the user has visited) and consistency (if the server-side saved view definition changes while the app is open, the local state won't reflect it).

---

## Derived State: selectionData

[src-ui/src/app/services/document-list-view.service.ts](../../src-ui/src/app/services/document-list-view.service.ts) has a `selectionData` field. This is the selection data (counts of tags, correspondents, etc. for the selected documents) fetched from the API for the bulk editor. It's "derived" in the sense that it's derived from the selection, but it lives separately because fetching it requires an API call.

This is a common tension: derived state that requires async computation. The clean options:
1. Recompute synchronously when inputs change (only for pure transformations)
2. Use `computed()` signals (Angular's built-in reactive derivation)
3. Use `switchMap` to update the derived state reactively: `selection$.pipe(switchMap(sel => api.getSelectionData(sel)))`

The current approach is manual: calling a method to update `selectionData` when selection changes. This is correct but requires the caller to remember to update it.

---

## State Reset and Initialization

One subtle bug source: forgetting to reset state when switching contexts. When the user switches from saved view A to saved view B, stale state from view A must not bleed into view B.

Look at how `DocumentListViewService` handles this. Find the `switchToView` or equivalent method that:
1. Sets `_activeSavedViewId`
2. Initializes a new `ListViewState` if one doesn't exist for the new view
3. Does NOT carry over filter rules or selection from the old view

The `RESTORABLE_LIST_VIEW_STATE_KEYS` array controls which fields survive view switches. Selection (`selected`, `allSelected`) is not in this list — intentionally cleared on every switch.

---

## Pitfall Checklist

- **State duplication across URL and service:** Filter rules exist in both the URL query params and the `ListViewState`. These must be kept in sync. Updating one without updating the other causes UI/URL divergence.
- **`localStorage` size limits:** Browsers limit `localStorage` to ~5MB per origin. Storing large filter rule sets (many IDs) can fill this up. The current code doesn't guard against this.
- **Cross-tab state conflicts:** Two tabs share `localStorage`. If the user is on the document list in two tabs and changes sort order in one, the next refresh in the other tab will apply those sort settings.
- **`Map` with `null` key:** JavaScript `Map` supports `null` as a key (`map.set(null, value)` is valid). The service uses `null` to mean "default view, not a saved view." This is intentional but surprising — document it in code reviews.
- **View state not restored on back navigation:** If the document list state is in the service (not the URL), pressing the browser's back button navigates to the previous URL but may not restore the previous filter state. The URL-encoding of filters partially solves this but only for filter rules, not sort/pagination.
- **Forgetting to save state on unmount:** If the component that uses `DocumentListViewService` navigates away without persisting state to localStorage, the next session won't restore it. Check when `localStorage.setItem` is called.
- **`selectionData` staleness:** If documents are added or removed after `selectionData` was fetched, the data is stale. The bulk editor must handle the case where `selectionData` doesn't reflect the current selection.

---

## Drills

1. Open [src-ui/src/app/utils/query-params.ts](../../src-ui/src/app/utils/query-params.ts). Find `queryParamsFromFilterRules`. Trace how a `FilterRule` with `rule_type: FILTER_CORRESPONDENT` and `value: 5` becomes a URL query parameter. What is the final query param key and value?

2. What happens if the user bookmarks a URL with filter rules and then opens it in a new session? Trace through the `DocumentListViewService` initialization, the URL parsing, and the data fetch.

3. Find where `selectionData` is updated in the document list flow. Is it updated reactively (using RxJS operators) or imperatively (called manually)? Which approach is more resilient to bugs?

4. The `restoreListViewState` method validates stored state before applying it. Add a new field to `ListViewState` (hypothetically). What changes would you need to make to ensure it is (a) saved to localStorage, (b) restored from localStorage, and (c) cleared when switching saved views?

5. Open the router configuration (search for `RouterModule.forRoot` or the routes array). How are the document list and document detail routes configured? Are they lazy-loaded? What impact does lazy loading have on which services are available?
