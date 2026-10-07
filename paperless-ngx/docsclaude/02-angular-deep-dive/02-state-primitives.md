# State Primitives

**Reference:** [RxJS docs](https://rxjs.dev/guide/overview), [Angular Signals guide](https://angular.dev/guide/signals)

There are several ways to hold and react to state in Angular. Choosing the wrong one is a common source of bugs — either the UI doesn't update, or it updates too eagerly, or subscriptions leak. This file covers the options and when to use each.

---

## RxJS: Observables, Subjects, BehaviorSubjects

An `Observable` is a lazy sequence of values over time. Nothing happens until someone subscribes. This is the core primitive for async data in this codebase.

A `Subject` is both an Observable and an emitter — you can call `.next(value)` to push values to all subscribers. It replays nothing: a subscriber who joins after a value is emitted never sees that value.

A `BehaviorSubject` is a `Subject` that holds the last emitted value and replays it to new subscribers immediately. This is the right choice for "current state" (e.g., current filter rules, current user permissions).

```typescript
// Illustrative — not from the repo
const current$ = new BehaviorSubject<number>(0)  // initial value

// Subscriber A
current$.subscribe(v => console.log('A:', v))   // logs "A: 0" immediately

current$.next(1)  // logs "A: 1"

// Subscriber B joins after
current$.subscribe(v => console.log('B:', v))   // logs "B: 1" immediately (last value)

current$.next(2)  // logs "A: 2", "B: 2"
```

`DocumentListViewService` does **not** use this pattern (corrected 2026-10-06). Its active view state is a plain `ListViewState` object read through getters (`get documents()`, `activeListViewState`), and components re-render via Zone.js change detection when `reload()` mutates it. In this codebase, `BehaviorSubject` only appears in a few components (e.g. `document-detail.component.ts`). Compare the two designs: what does a getter-backed service lose (no push to `OnPush` components) and gain (no subscription bookkeeping)?

---

## The `Subject` as an Unsubscribe Mechanism

[src-ui/src/app/services/document-list-view.service.ts:127](../../src-ui/src/app/services/document-list-view.service.ts#L127):
```typescript
private unsubscribeNotifier: Subject<any> = new Subject()
```

This is the `takeUntil` idiom. When the service is destroyed, `unsubscribeNotifier.next()` is called, which completes all Observables piped through `takeUntil(this.unsubscribeNotifier)`.

Services with `providedIn: 'root'` are singletons — they are never destroyed during the application's lifetime. So this `unsubscribeNotifier` in `DocumentListViewService` is primarily for explicit cleanup when the service needs to reset its subscriptions (e.g., when reloading the document list for a new view).

---

## State Location Taxonomy

Angular state lives in one of four places. Knowing where state belongs is a senior judgment call.

| Location | Mechanism | When to use |
|---|---|---|
| Component local | `private value = ...` or `@Signal` | UI state: is this dropdown open? What is the hover state? |
| Service (lifted) | Injectable singleton service: `BehaviorSubject` in general Angular practice. Here: plain fields + getters + `Subject` notifiers (see note below) | Shared state: current user, current filter rules, document list |
| URL | Router query params | Navigation state: current page, current filters |
| Server | HTTP API response | Persisted data: documents, tags, correspondents |

**The correct question:** "If the user refreshes the page, should this state survive?"
- Yes → URL or Server
- No, but it should survive navigation within the app → Service
- No, just within this component → Component local

---

## `DocumentListViewService`: State Architecture in Practice

[src-ui/src/app/services/document-list-view.service.ts](../../src-ui/src/app/services/document-list-view.service.ts) is the best example of service-level state in this codebase. It holds:

- `listViewStates: Map<number, ListViewState>` — one state per saved view ID (`null` = default list)
- `_activeSavedViewId: number` — which view is active
- Pagination state, sort state, filter rules, selection state

All of this is in a singleton service rather than in the component because:
1. The component is destroyed when navigating away but the state should survive (browser back button, tab switching)
2. Multiple components (the list component, the bulk editor, the filter editor) all need access to the same state

The service persists state to `localStorage` so it survives page refresh:
```typescript
let documentListViewConfigJson = localStorage.getItem(
  DOCUMENT_LIST_SERVICE.CURRENT_VIEW_CONFIG
)
```

The `restoreListViewState` method rebuilds the state from JSON, with a `try/catch` that removes the corrupted state if parsing fails. This is a pattern worth memorizing: always wrap `localStorage` reads in try/catch and handle gracefully, because the stored value may be from an older version of the app.

> **Senior aside:** *Using `localStorage` for view state means the state is shared across tabs. If the user has two tabs open, changing filters in one tab won't update the other — and the next time they open the app, they get whichever tab's state was persisted last. This is a known fragility. A URL-based state approach (encoding filter rules in query params) would not have this problem but requires changing the URL on every filter change.*

---

## Angular Signals (Newer Pattern)

Angular 14+ introduced signals as an alternative to RxJS for simple synchronous state:

```typescript
// Illustrative — not from the repo
import { signal, computed, effect } from '@angular/core'

const count = signal(0)
const doubled = computed(() => count() * 2)  // reactive derived value

effect(() => {
  console.log(`count is ${count()}`)  // runs when count changes
})

count.set(5)  // logs "count is 5", doubled is now 10
```

Signals integrate with Angular's change detection: a component that reads a signal is automatically marked for re-check when the signal changes, without Zone.js. This allows Angular to eventually drop Zone.js (Angular's "zoneless" future).

The paperless-ngx codebase predates widespread signal adoption.

> **Verified 2026-10-06 (Angular ~21.2.10):** a grep of `src-ui/src/app` (non-spec `.ts`) finds **zero** `signal(`/`signal<` calls. `BehaviorSubject` appears in only four *components* (`config`, `settings`, `document-detail`, `saved-views`) and in **no** service. Shared service state such as `DocumentListViewService` lives in plain private fields (`listViewStates: Map<number, ListViewState>`, keyed by saved-view id, with `null` for the default view) exposed through getters like `get documents()`. Change notification uses `Subject`s and `takeUntil(this.unsubscribeNotifier)`. The dominant pattern is "mutable service fields + Zone.js change detection," not BehaviorSubject stores.

---

## Pitfall Checklist

- **`Subject` vs. `BehaviorSubject`:** Using `Subject` when you need the current value causes "missed emissions." A subscriber who joins after the last emission sees nothing. Always use `BehaviorSubject` for state that has a meaningful current value.
- **Calling `next()` on a completed Subject:** Once a Subject is `complete()`d (via `unsubscribeNotifier$.complete()`), calling `next()` is a no-op. If you complete the notifier and then try to use it again, nothing will happen.
- **Nested subscriptions:** `serviceA$.subscribe(a => serviceB$(a).subscribe(b => ...))` is a leak. Use `switchMap` instead: `serviceA$.pipe(switchMap(a => serviceB$(a)))`.
- **Hot vs. cold Observables:** HTTP Observables are cold — each subscription makes a new HTTP request. The `shareReplay` in `listAll()` makes them hot (one HTTP request shared). Forgetting `shareReplay` causes N+1 HTTP requests.
- **`BehaviorSubject` initial value:** The initial value is emitted to every new subscriber. If your component uses the initial value to conditionally render, make sure the initial value (`null`, `[]`, `0`) is handled in the template.
- **Signals and async:** Signals are synchronous. If you need to update a signal from an HTTP response, you must call `signal.set(value)` inside a `subscribe()` or `tap()` — you can't use signals directly in an Observable chain without adapters like `toSignal()`.
- **`toSignal()` requires injection context:** `toSignal(observable$)` must be called inside a constructor or `inject()` context. Calling it in `ngOnInit` will throw.
- **Shared mutable state in services:** A `BehaviorSubject` in a singleton service is shared across all components. If one component modifies the state and another is listening, they both react. This is the intent, but it means changes have wider effects than local component state. Test and review accordingly.
- **Memory leak via persistent BehaviorSubject references:** If a component subscribes to a BehaviorSubject and the BehaviorSubject references the component (e.g., via a closure), neither will be garbage-collected even after the component is destroyed. Use `takeUntil` to sever the reference.

---

## Drills

1. Open [src-ui/src/app/services/document-list-view.service.ts](../../src-ui/src/app/services/document-list-view.service.ts). The service stores `listViewStates: Map<number, ListViewState>`. What is the key? What does `null` as a key mean? How many `ListViewState` objects can coexist at once?

2. Find a `BehaviorSubject` in any service in the codebase. Identify its initial value. Is that initial value "safe" — i.e., does it represent a valid, renderable state, or does the template need to guard against it?

3. In the document list component, find where `filterRules` state is read and written. Is it stored in the component, the service, or the URL? How does changing a filter trigger a data reload?

4. Find one place in the Angular codebase where `switchMap` is used. Explain what would happen if `mergeMap` was used instead. Would the behavior be the same? What's the difference?

5. Search the Angular codebase for uses of `signal()`. How many are there? Where are they used? Is there a pattern to where signals are chosen over BehaviorSubject/Subject?
