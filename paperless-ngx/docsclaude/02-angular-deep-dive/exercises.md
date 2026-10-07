# Module 02 Exercises

---

## Predict-the-Render Drills

### Exercise 2.1 — Change Detection Sequence

Given this component:
```typescript
// Illustrative — not from the repo
@Component({
  template: `<div>{{ counter }}</div>`,
})
class CounterComponent {
  counter = 0
  
  ngOnInit() {
    setInterval(() => {
      this.counter++
    }, 1000)
  }
}
```

Does the template update every second? Why or why not? What changes if you add `changeDetection: ChangeDetectionStrategy.OnPush`?

**Strong answer (grade 3):** Yes, it updates. Zone.js patches `setInterval`. When the interval fires, Zone.js notifies Angular, which runs change detection. With `OnPush`, the interval fires but Angular doesn't check this component unless an Input changes or `markForCheck()` is called. The counter increments in memory but the DOM doesn't update. Fix: inject `ChangeDetectorRef` and call `this.cdr.markForCheck()` inside the interval callback.

---

### Exercise 2.2 — Observable vs. BehaviorSubject

```typescript
// Illustrative — not from the repo
const s = new Subject<number>()
const bs = new BehaviorSubject<number>(0)

s.next(1)
bs.next(1)

// Subscribe AFTER the values are emitted
s.subscribe(v => console.log('s:', v))
bs.subscribe(v => console.log('bs:', v))

s.next(2)
bs.next(2)
```

Predict all `console.log` output, in order.

**Strong answer (grade 3):** Only `bs: 1` (BehaviorSubject replays last value to new subscribers), then `s: 2` and `bs: 2` when `next(2)` is called. The `Subject` subscriber misses the `s.next(1)` emission because it wasn't subscribed yet. Output: `bs: 1`, `s: 2`, `bs: 2`.

---

### Exercise 2.3 — `switchMap` vs. `mergeMap`

```typescript
// Illustrative — not from the repo
const search$ = new Subject<string>()

// Version A: switchMap
const resultsA$ = search$.pipe(
  switchMap(query => this.http.get(`/api/search?q=${query}`))
)

// Version B: mergeMap
const resultsB$ = search$.pipe(
  mergeMap(query => this.http.get(`/api/search?q=${query}`))
)
```

The user types quickly: "a", then "ab", then "abc". What does each version show?

**Strong answer (grade 3):** `switchMap` cancels the in-flight HTTP request when a new value arrives. If all three requests overlap, only the "abc" result displays (the one for the last value). `mergeMap` runs all three requests concurrently and displays all three results as they arrive — results may arrive out of order. For a search box, `switchMap` is correct because earlier results for shorter queries are obsolete.

---

### Exercise 2.4 — `async` Pipe and `null`

```html
<!-- Template — illustrative -->
<ul>
  <li *ngFor="let doc of documents$ | async">{{ doc.title }}</li>
</ul>
```

Before `documents$` emits for the first time, what renders? What renders if `documents$` emits `null`? What renders if it emits `[]`?

**Strong answer (grade 3):** Before first emission, `async` returns `null`. `*ngFor="let doc of null"` throws a "Cannot iterate over null" error. Safe pattern: `<ul *ngIf="documents$ | async as docs"><li *ngFor="let doc of docs">`. `[]` renders an empty list (no `li` elements). `null` renders nothing (the `*ngIf` is falsy).

---

## Architecture Drills

### Exercise 2.5 — State Location Decision

For each piece of state below, decide: component local, service, URL, or server?

1. Whether a confirmation modal is open
2. The current user's display name
3. The currently selected document IDs for bulk edit
4. The sort order of the document list
5. Whether the right sidebar (document metadata) is expanded
6. The user's language preference
7. The search query text currently typed in the filter bar

**Strong answer (grade 3):**
1. Component local (transient UI state)
2. Service (persisted by Django session, loaded once at startup — `PermissionsService`)
3. Service (shared between bulk editor and list component)
4. URL and service (should be bookmarkable, but service holds it too for fast navigation)
5. User preference → service, persisted in `localStorage`
6. Server (Django's `UiSettings` / `SettingsService` persists to backend)
7. Component local or URL — if search should be bookmarkable, URL

---

### Exercise 2.6 — Cache Invalidation Scenario

A user has two tabs open. In Tab A, they create a new tag "Invoice 2024". In Tab B, they open the document detail for a document and try to assign the "Invoice 2024" tag.

1. Will "Invoice 2024" appear in the tag dropdown in Tab B?
2. What would need to change in the codebase to make it appear?
3. Write the Django signal handler and Angular WebSocket handler (pseudocode is fine) needed to invalidate the tag cache.

**Rubric:** A strong answer identifies: (1) No — Tab B's tag cache was populated before the tag was created. (2) The backend would need to send a `TAG_CREATED` WebSocket message; the frontend would need to subscribe and call `tagService.clearCache()`. (3) Django signal: `post_save` on `Tag` → `channel_layer.group_send("all_users", {"type": "tag.created", "tag_id": ...})`. Angular: subscribe to `TAG_CREATED` message in `WebsocketStatusService`, emit on `tag$` Subject, `TagService` subscribes and calls `clearCache()`.

---

### Exercise 2.7 — Reactive Forms Invariant

The document detail has a form with a `tags` control. The user adds three tags. The form is now dirty. They click "Save". The save fails (server returns 422). 

1. After the failed save, is the form still dirty?
2. Should it be?
3. What should the user see?

**Rubric:** Strong answer: The form should remain dirty (the tags haven't been saved). The user should see an error toast. The form should NOT reset to "clean" on failure. If the component resets `patchValue(originalDocument)` on failure, the user's changes are lost — that's wrong. The correct behavior: on failure, show the error, keep the form dirty with the user's changes. On success, reset to "clean" with the saved values.

---

### Exercise 2.8 — Open-Ended: Design a Refactor

The `AbstractPaperlessService.listAll()` cache has no TTL. Read [src-ui/src/app/services/rest/abstract-paperless-service.ts:79-96](../../src-ui/src/app/services/rest/abstract-paperless-service.ts#L79-L96).

Propose a TTL-based cache implementation. Your proposal should:
1. Specify the cache lifetime (seconds) — justify your choice
2. Show how `listAll()` changes
3. Handle the edge case where a user creates a new correspondent and immediately opens the document detail form (which uses `listAll()` for the correspondent dropdown)
4. Identify what the TTL approach breaks that the current approach doesn't break

**Rubric:** Strong answers: TTL of 30–60 seconds for a "feels fresh" experience. Implementation stores `_listAllTimestamp` alongside `_listAll`; in `listAll()`, if the timestamp is older than TTL, set `_listAll = null` first. Edge case: create → `clearCache()` already handles it (mutations clear the cache immediately). TTL doesn't break anything the current approach doesn't already break. But: if TTL is too short, a component re-subscribing frequently causes repeated HTTP requests. If TTL is too long, data is stale.

---

## Reading Kata

### Exercise 2.9 — Read the WebSocket Service

Open [src-ui/src/app/services/websocket-status.service.ts](../../src-ui/src/app/services/websocket-status.service.ts). Read all of it (approximately 200 lines).

Answer:
1. How is the WebSocket URL determined? Is it configurable?
2. What is the `FileStatus` class and how does `getProgress()` compute the progress percentage?
3. When a `DOCUMENT_UPDATED` message arrives, what information does it contain and who subscribes to it?
4. Does the service handle WebSocket reconnection? If so, how?

**Rubric:** A strong answer cites specific line ranges. The URL is built from `environment.apiBaseUrl` (with ws/wss protocol). `FileStatus.getProgress()` maps phase to a 0–1 range: UPLOADING = 0–20%, WORKING = 20–100%, SUCCESS/FAILED = 100%. `DOCUMENT_UPDATED` contains `document_id` and `modified` timestamp. Reconnection: look for retry logic or `timer()` in the RxJS pipeline; if none, reconnection is not automatic — a page refresh is needed.

---

### Exercise 2.10 — Self-Grading Final

Review a feature you understand well in the document list component. Write a 1-page explanation of how it works, including:
- The component(s) involved
- The services involved
- The RxJS operators used and why
- One thing that could be improved

Share with a colleague or mentor and ask them to rate your explanation on the 0–3 scale. If you don't have a colleague, ask an AI to play devil's advocate and challenge your explanation.
