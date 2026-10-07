# How Angular Renders

**Reference:** [Angular: Change detection](https://angular.dev/guide/change-detection), [Zone.js explainer](https://blog.angular.io/do-you-still-think-that-ngzone-zone-js-is-required-for-change-detection-in-angular-16-b14d87f6a78a)

Angular's rendering model is the foundation for understanding every re-render bug, performance issue, and subtle UI glitch. The model has two phases: detecting changes and committing them to the DOM.

---

## The Component Tree

Angular applications are trees of components. Each component has:
- A class (TypeScript) — the model
- A template (HTML) — the view
- Metadata (`@Component` decorator) — connecting the two

The component tree mirrors (roughly) the DOM tree. When data changes, Angular walks the tree to determine what needs to update.

A critical implication: **child components don't re-render because parent data changed — they re-render because their own inputs changed.** Angular checks `@Input()` values for changes. If an input is an object reference and the reference hasn't changed, Angular (in OnPush mode) assumes the data hasn't changed.

---

## Change Detection: Default vs. OnPush

Angular has two change detection strategies:

**Default (CheckAlways):** On every browser event (click, HTTP response, timer, WebSocket message), Angular re-evaluates every component's template bindings. This is simple but can be slow for large trees.

**OnPush:** A component is only re-checked when:
1. One of its `@Input()` references changes
2. An event originates inside it
3. An Observable piped through `async` pipe emits
4. `ChangeDetectorRef.markForCheck()` is called explicitly

The document list component uses default change detection — check [src-ui/src/app/components/document-list/document-list.component.ts](../../src-ui/src/app/components/document-list/document-list.component.ts) for the absence of `changeDetection: ChangeDetectionStrategy.OnPush`. This is common in older Angular code. Newer components in this codebase may use OnPush.

> **Senior aside:** *OnPush is not "the right way" — it is a performance optimization. Default works correctly at any scale; OnPush works correctly only if you treat inputs as immutable (always replace, never mutate). Mutating an object passed as an `@Input()` with OnPush is the most common Angular performance-debugging session starter.*

---

## Zone.js: The Trigger Mechanism

Zone.js patches browser APIs (`setTimeout`, `fetch`, `XMLHttpRequest`, event listeners, Promises) to track when asynchronous operations complete. When a patched operation finishes, Zone.js notifies Angular, which then runs change detection.

This is why Angular "just works" — you don't need to call `detectChanges()` after an `http.get()` response. Zone.js noticed the Promise resolved and triggered change detection automatically.

The downside: Zone.js patches everything, including operations Angular doesn't need to know about. If you call `setTimeout` 100 times per second for animation, Zone.js triggers 100 change detection cycles. The fix is `NgZone.runOutsideAngular()`:

```typescript
// Illustrative — not from the repo
constructor(private ngZone: NgZone) {}

startAnimation() {
  this.ngZone.runOutsideAngular(() => {
    // requestAnimationFrame runs outside Zone.js
    // Angular's change detection is not triggered
    requestAnimationFrame(() => this.updateCanvasFrame())
  })
}
```

The WebSocket service [src-ui/src/app/services/websocket-status.service.ts](../../src-ui/src/app/services/websocket-status.service.ts) uses `Subject` to bridge the WebSocket callbacks to Angular's change detection correctly — any `next()` call on a `Subject` inside Angular's zone triggers change detection.

---

## The Render Cycle: From Data to DOM

1. An event occurs (HTTP response, user click, WebSocket message, timer)
2. Zone.js notifies Angular
3. Angular starts change detection from the root component
4. For each component in the tree, Angular evaluates template expressions: `{{ document.title }}`, `[class.active]="isSelected"`, etc.
5. If the evaluated value differs from the last check, Angular updates the DOM
6. This continues recursively through the component tree

The `async` pipe integrates Observables into this cycle. When you write `{{ documents$ | async }}` in a template, Angular subscribes to `documents$` when the component is created, calls `markForCheck()` when the Observable emits, and unsubscribes when the component is destroyed.

---

## `ngOnInit` and `ngOnDestroy`

Components have a lifecycle. The two hooks used most in this codebase:

**`ngOnInit`:** Called once after Angular has set `@Input()` properties. This is where you initialize subscriptions and load data. Do not put this logic in the constructor — constructor runs before inputs are set.

**`ngOnDestroy`:** Called when the component is removed from the DOM. This is where you unsubscribe from Observables. Failing to unsubscribe causes memory leaks: the subscription holds a reference to the component, preventing garbage collection.

The standard pattern in this codebase:
```typescript
// Illustrative — not from the repo
private unsubscribeNotifier$ = new Subject<void>()

ngOnInit() {
  this.someService.data$
    .pipe(takeUntil(this.unsubscribeNotifier$))
    .subscribe(data => { ... })
}

ngOnDestroy() {
  this.unsubscribeNotifier$.next()
  this.unsubscribeNotifier$.complete()
}
```

`takeUntil` completes the subscription when `unsubscribeNotifier$` emits. `ngOnDestroy` emits, which completes all subscriptions that used `takeUntil(this.unsubscribeNotifier$)`. Look for this pattern in [src-ui/src/app/components/document-list/document-list.component.ts](../../src-ui/src/app/components/document-list/document-list.component.ts).

---

## Standalone Components and `inject()`

Angular 21 components use `standalone: true` (often implied) and `inject()` instead of constructor injection:

[src-ui/src/app/components/document-list/document-list.component.ts:74-80](../../src-ui/src/app/components/document-list/document-list.component.ts#L74-L80):
```typescript
@Component({
  selector: 'pngx-document-list',
  templateUrl: './document-list.component.html',
  styleUrls: ['./document-list.component.scss'],
  imports: [ ... ],
})
```

The `imports` array in the component decorator replaces the NgModule `declarations` and `imports`. Each component is self-contained.

```typescript
// inject() pattern — used in newer code
private router = inject(Router)
private documentService = inject(DocumentService)
```

vs. the older constructor injection:
```typescript
// Constructor injection — still valid
constructor(private router: Router, private documentService: DocumentService) {}
```

Both work. `inject()` is preferred in Angular 14+ because it works in factory functions and doesn't require constructor boilerplate. The codebase mixes both — you'll see `inject()` in newer code and constructor injection in older.

---

## The `async` Pipe: Subscription Management in Templates

The `async` pipe in templates handles subscription and unsubscription automatically:

```html
<!-- Template — not verbatim from the repo -->
<div *ngFor="let doc of documents$ | async">
  {{ doc.title }}
</div>
```

Angular subscribes to `documents$` when the component mounts, updates the template when it emits, and unsubscribes when the component is destroyed. No `ngOnDestroy` needed for this subscription.

The alternative — subscribing in the component class — requires manual cleanup:
```typescript
// Less idiomatic — avoids if possible
documents: Document[]
ngOnInit() {
  this.service.documents$.subscribe(docs => this.documents = docs)
}
```

This pattern (storing emitted values in component properties) is fine but requires `ngOnDestroy` cleanup. Use `async` pipe for display-only subscriptions; use component subscriptions when you need to act on values (side effects).

---

## Pitfall Checklist

- **Mutating input objects in OnPush components:** If a parent passes `[items]="myItems"` and you call `myItems.push(x)`, the reference doesn't change. OnPush child won't re-render. Always replace: `myItems = [...myItems, x]`.
- **Forgetting `takeUntil` or `async` pipe:** A subscription that outlives its component fires callbacks on a destroyed component, causing "ExpressionChangedAfterItHasBeenCheckedError" or silent bugs.
- **Calling `detectChanges()` in loops:** `detectChanges()` synchronously runs change detection. Calling it inside a loop for each item is O(n) change detection cycles. Instead, batch updates and call once.
- **Zone.js and third-party libraries:** Libraries that use `setTimeout` or Promises trigger Angular's change detection. If a third-party animation library causes performance issues, run it outside the Angular zone.
- **`ngOnInit` vs. constructor:** Inputs are not set in the constructor. Code in the constructor that reads `@Input()` values will see `undefined`. Use `ngOnInit`.
- **The `async` pipe returns `null` before the first emission:** `documents$ | async` returns `null` initially. Always guard: `<div *ngIf="documents$ | async as docs">` to avoid rendering `null` in a list.
- **`ExpressionChangedAfterItHasBeenCheckedError`:** Occurs in dev mode when a template expression changes during the change detection cycle that evaluated it. Usually caused by service or component state changes in lifecycle hooks. Move side-effecting code out of `ngOnChanges` / `ngAfterViewInit` or use `ChangeDetectorRef.detectChanges()` as a last resort.
- **Duplicate subscriptions:** Calling `observable$.subscribe()` twice creates two subscriptions. If `ngOnInit` is somehow called twice (rare but possible), you get two subscriptions. Guard with `this.subscription?.unsubscribe()` before resubscribing.
- **`*ngIf` destroys and recreates components:** Using `*ngIf` to show/hide is not the same as CSS `display: none`. `*ngIf=false` removes the component from the DOM and calls `ngOnDestroy`. The component's state is lost.
- **Template expression side effects:** Angular evaluates template expressions potentially many times per second. Never put side effects (`console.log`, HTTP calls, mutations) directly in template expressions.

---

## Drills

1. Open [src-ui/src/app/components/document-list/document-list.component.ts](../../src-ui/src/app/components/document-list/document-list.component.ts). Count how many `takeUntil(this.unsubscribeNotifier$)` calls there are. Are all subscriptions covered? Find one that might not be covered.

2. Find a component that uses `ChangeDetectionStrategy.OnPush` in the codebase (grep for it). Does it mutate any of its inputs? If so, does it call `markForCheck()` or `detectChanges()` after the mutation?

3. Open [src-ui/src/app/services/websocket-status.service.ts](../../src-ui/src/app/services/websocket-status.service.ts). Find where the WebSocket connection is established. Is the WebSocket event listener inside or outside Angular's zone? How do you know?

4. The document list component imports `AsyncPipe` directly (standalone component pattern). If you removed `AsyncPipe` from `imports`, what error would you get and when would it appear? (Compile time or runtime?)

5. Find the `DocumentListViewService` initialization in the document list component's `ngOnInit`. How many subscriptions are set up? Trace what triggers each one.
