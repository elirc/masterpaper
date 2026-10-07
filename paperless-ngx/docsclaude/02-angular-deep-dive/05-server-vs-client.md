# Server vs. Client: Routing and Lazy Loading

**Reference:** [Angular Router guide](https://angular.dev/guide/routing)

This codebase does not use Angular Universal (SSR). The entire Angular application is client-side rendered — the server sends an empty HTML shell, and Angular bootstraps in the browser. This is the standard SPA (Single-Page Application) model.

Instead of covering SSR, this file covers the client-side boundary decisions that matter most for this codebase: client-side routing, lazy loading, and the guard system for permissions.

---

## Client-Side Routing

Angular's `Router` maps URL paths to components. The routing configuration is in [src-ui/src/app/app-routing.module.ts](../../src-ui/src/app/app-routing.module.ts). Routes define which component renders for each URL path.

When the user clicks a link or calls `router.navigate()`, Angular:
1. Matches the URL to a route
2. Runs any route guards (auth checks, permission checks)
3. If guards pass, creates/reuses the component
4. Updates the browser's address bar (without a full page load)

No HTTP request is made for the navigation itself — the HTML, CSS, and JavaScript are already in the browser. Only data (API calls) triggers network requests.

---

## Route Guards

Route guards control whether a user can navigate to a route. Open [src-ui/src/app/guards/](../../src-ui/src/app/guards/) to see the guards defined in this codebase. Common guard types:

**`CanActivate`:** Can the user navigate to this route? Used for auth and permission checks.
**`CanDeactivate`:** Can the user navigate away from this route? Used for unsaved-changes warnings.

The document detail component likely implements a `CanDeactivate` guard via the `DirtyComponent` interface — if the form is dirty, the guard prompts the user before letting them navigate away.

---

## Lazy Loading

Large Angular apps use lazy loading to split the bundle into chunks. Instead of downloading all components on startup, the app loads chunks on demand when routes are first visited.

Search [src-ui/src/app/app-routing.module.ts](../../src-ui/src/app/app-routing.module.ts) for `loadComponent` or `loadChildren` — these indicate lazy-loaded routes.

```typescript
// Illustrative structure — verify in actual file
{
  path: 'documents/:id',
  loadComponent: () =>
    import('./components/document-detail/document-detail.component')
      .then(m => m.DocumentDetailComponent)
}
```

The trade-off: lazy loading reduces initial load time (smaller initial bundle) at the cost of a slight delay when the user first visits a lazy-loaded route (the browser must fetch the chunk). For a document management app where users navigate deeply, this is generally the right trade-off.

---

## The `async` Pipe and HttpClient

The Angular frontend talks to the Django backend via `HttpClient`. All calls return `Observable<T>`, not promises. The `async` pipe in templates subscribes and unsubscribes automatically.

The Django backend is on the same origin (or configured via CORS for development). In production, Granian serves both the Django app and the Angular static files. In development, `ng serve` proxies `/api/` to the Django dev server.

The proxy configuration in the `angular.json` or a separate `proxy.conf.json`:
```json
{
  "/api": {
    "target": "http://localhost:8000",
    "secure": false
  }
}
```

This means during development, a request to `/api/documents/` from the Angular app goes to `localhost:8000/api/documents/` (Django). In production, they're on the same server, so no proxy is needed.

---

## CSRF Protection

Django uses CSRF tokens to protect state-changing requests (POST, PUT, PATCH, DELETE). Angular's `HttpClient` does not automatically include CSRF tokens.

The codebase uses the `ngx-cookie-service` package to read the `csrftoken` cookie that Django sets, and an Angular HTTP interceptor adds the `X-CSRFToken` header to mutating requests.

Look in [src-ui/src/app/interceptors/](../../src-ui/src/app/interceptors/) for the CSRF interceptor. This is a standard Angular pattern: interceptors wrap all HTTP requests/responses, making them the right place for cross-cutting concerns like auth, error handling, and CSRF.

---

## Client-Side Rendering and SEO

Client-side rendering means search engine crawlers see an empty page until they execute JavaScript. For a private document management system accessed only by authenticated users, this is acceptable — there is nothing to index.

If you were adding public-facing features (e.g., the share link page), you'd need either SSR (Angular Universal), pre-rendering (static HTML generation), or a server-side fallback. The current share link view at `/share/{token}` is served by Django (see `SharedLinkView` in `views.py`), not Angular — a pragmatic hybrid where the server renders the public view.

---

## Pitfall Checklist

- **`Router.navigate` vs. `RouterLink`:** `router.navigate(['/documents'])` is programmatic; `[routerLink]="['/documents']"` is declarative in templates. Both trigger the router. But `router.navigate` inside `ngOnInit` runs before the component is fully initialized, which can cause timing issues.
- **Route parameter subscriptions:** `ActivatedRoute.params` is an Observable. In a single component that handles multiple routes (e.g., document detail for any document ID), you must subscribe to `params` rather than reading it once. Failing to subscribe means re-using the same component instance doesn't update on route change.
- **Lazy loading and `@Injectable({ providedIn: 'root' })`:** Services with `providedIn: 'root'` are singletons across the whole app, even in lazy-loaded modules. Services with `providedIn: LazyModule` are scoped to that module and destroyed when the module is unloaded. Most services in this codebase use `root`, which is correct for shared state.
- **Guard execution order:** Multiple guards on a route execute in sequence. If any guard returns `false`, the navigation is cancelled. A redirect in one guard prevents subsequent guards from running.
- **CSRF token expiry:** Django CSRF tokens expire with the session. If the user's session expires and they try to submit a form, they'll get a 403. The Angular app should handle this by refreshing the token or redirecting to login.
- **HttpClient and `observe: 'response'`:** By default, `HttpClient` returns the response body. To access headers (e.g., for `Content-Disposition` in file downloads), use `{ observe: 'response' }`. The document download endpoint likely uses this.
- **Zone.js and `async`/`await`:** Using `async`/`await` in Angular is fine — Zone.js patches `Promise`. But long `async` chains can be harder to cancel than Observable chains. Use RxJS `switchMap` for cancellable async operations (e.g., type-ahead search).

---

## Drills

1. Open [src-ui/src/app/app-routing.module.ts](../../src-ui/src/app/app-routing.module.ts). Which routes are lazy-loaded? Which are eagerly loaded? Is the document list lazily loaded? The settings page?

2. Find the CSRF interceptor in `src-ui/src/app/interceptors/`. What conditions cause it to skip adding the CSRF header? (Hint: GET, HEAD, and OPTIONS requests don't need CSRF protection.)

3. Find the route guard for the document detail that warns about unsaved changes. What method on the `DirtyComponent` does it call? How does the guard handle the case where the component is not a `DirtyComponent`?

4. The share link page (`/share/{token}`) is served by Django, not Angular. Open [src/paperless/urls.py](../../src/paperless/urls.py) and find the `SharedLinkView`. Why does this design decision make sense for a page that must be publicly accessible?

5. If you added a new top-level route `/admin-dashboard` that should only be accessible to superusers, where would you add it and what guard would you write? Sketch the guard implementation.
