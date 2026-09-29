# Module 02 — Angular Deep Dive

**Week 2–3 | Prerequisites: Module 01 TypeScript section, basic HTML/CSS**

This module covers Angular 21 as it is used in this codebase. Angular 21 has moved heavily toward standalone components, signals, and the inject() function, though this codebase still uses some NgModule-era patterns alongside newer ones. You will learn both, because the codebase mixes them.

---

## The Feature Thread for This Module

The primary thread for this module is the **document list view**: a user navigates to the document list, filters are applied via URL query parameters, the API is called, documents are rendered, and a WebSocket message updates the list when a document finishes processing.

This thread is rich because it exercises:
- Component lifecycle (`OnInit`, `OnDestroy`)
- Service injection and RxJS pipelines
- URL state management (filter rules in query params)
- HTTP data fetching with pagination
- WebSocket event handling
- Permissions-aware rendering

Secondary thread: the **document detail view** — form management with dirty tracking, reactive forms, and auto-save behavior.

---

## Files in This Module

| File | Topic |
|---|---|
| [01-how-it-renders.md](01-how-it-renders.md) | Angular's change detection model, the component tree, Zone.js vs. signals |
| [02-state-primitives.md](02-state-primitives.md) | RxJS Subject/BehaviorSubject, signals, local state in components |
| [03-state-architecture.md](03-state-architecture.md) | Local / lifted / URL / server state; the `DocumentListViewService` pattern |
| [04-forms-and-validation.md](04-forms-and-validation.md) | Reactive forms in `document-detail`, dirty tracking, async submission |
| [05-server-vs-client.md](05-server-vs-client.md) | SSR is not used here; covered instead: client-side routing, lazy loading |
| [06-data-fetching-and-cache.md](06-data-fetching-and-cache.md) | HttpClient, the abstract service cache, WebSocket updates |
| [exercises.md](exercises.md) | Predict-the-render drills, change detection exercises, refactor exercises |

---

## What Angular 21 Changes vs. Older Angular

Angular 21 uses:
- **Standalone components** — no `NgModule` declarations required
- **`inject()` function** — replaces constructor injection in many contexts
- **Signals** (`signal()`, `computed()`, `effect()`) — a new reactivity primitive alongside RxJS

The codebase uses all three but also retains some older patterns. You will see `@Injectable({ providedIn: 'root' })` (still valid), constructor injection in some places and `inject()` in others, and both RxJS Observables and occasional signal usage.

Do not learn Angular from Angular's official docs in isolation — the docs target new code. This codebase represents real production Angular that accumulated from earlier versions. Read the official docs for concepts, then use this codebase to see what the concepts look like in practice with accumulated history.
