# Frontend Framework Questions — 12 Cards

Angular-anchored, but every card names the React translation — interviewers for JS roles accept either fluently; knowing both is a plus.

---

## Q1: "Walk me through the architecture of a large SPA you've worked in."
Repo anchor: [01-.../01-system-map.md](../01-codebase-cartography/01-system-map.md); components in [components/](../../../src-ui/src/app/components), state in [services/](../../../src-ui/src/app/services), HTTP in services/rest, cross-cutting in interceptors/guards.
Mid: layers with jobs — components render, services own state+IO, interceptors handle auth/CSRF/versioning, guards protect routes. Senior: what enforces the layering (nothing but convention + review) and where it strains (document-detail component at 1986 lines).
React translation: services ≈ stores + API layer; interceptors ≈ fetch wrapper; guards ≈ route loaders.

## Q2: "How does change detection / re-rendering work, and when does it hurt?"
Repo anchor: zone.js dependency ([package.json#L40](../../../src-ui/package.json#L40)); heavy list at [document-list.component.ts](../../../src-ui/src/app/components/document-list/document-list.component.ts).
Mid: zone patches async APIs → CD sweep; OnPush + immutable inputs to prune. Senior: signals as the modern replacement (Angular 21 supports them; this codebase still zone-based — legitimate observation), and the profiling-first rule.
React: reconciliation, memo, "why did this render."

## Q3: "Where do you put state: component or store/service?"
Repo anchor: [document-list-view.service.ts](../../../src-ui/src/app/services/document-list-view.service.ts) — filter/sort/selection survive navigation because a *service* owns them.
Mid: lifetime rule — state that outlives the view goes up. Senior: singleton-service tax: stale state when returning to the list (must be reset intentionally), multi-tab divergence. Cite the bug class, not just the pattern.

## Q4: "How do you cache API data client-side, and invalidate it?"
Repo anchor: `listAll` + `shareReplay` + `clearCache` on writes ([abstract-paperless-service.ts#L79-L163](../../../src-ui/src/app/services/rest/abstract-paperless-service.ts#L79-L163)).
Junior: "store it in a variable." Mid: memoized observable, write-through busting, why documents opt out (too big/volatile). Senior: invalidation gaps — other users' writes, other tabs; push invalidation via the WS channel as the fix; React Query comparison (staleTime ≈ this, but with refetch policies built in).

## Q5: "Tell me about handling file uploads with progress."
Repo anchor: [upload-documents.service.ts](../../../src-ui/src/app/services/upload-documents.service.ts) + `HttpEventType.UploadProgress`.
Mid: reportProgress events, FormData, per-file status objects. Senior: the async handoff — 200 means *queued* (task id), completion arrives over WebSocket; UI models phases (uploading/queued/processing/done) not just a spinner.

## Q6: "Real-time updates: WebSocket vs polling vs SSE?"
Repo anchor: [/ws/status/](../../../src/paperless/consumers.py) + [websocket-status.service.ts](../../../src-ui/src/app/services/websocket-status.service.ts).
Mid: WS for server-push progress; reconnect handling; auth at connect. Senior: per-message permission filtering server-side ([consumers.py#L46-L50](../../../src/paperless/consumers.py#L46-L62)) — push channels are *also* an authorization surface; SSE as the simpler alternative when unidirectional.

## Q7: "How do route guards / protected routes work?"
Repo anchor: [guards/permissions.guard.ts](../../../src-ui/src/app/guards/permissions.guard.ts), dirty-form guards.
Mid: CanActivate for authz UX, CanDeactivate for unsaved changes. Senior: guards are UX, not security — the server re-checks everything; say that sentence explicitly, it's a classic trap question.

## Q8: "Forms: how do you track dirty state and prevent data loss?"
Repo anchor: `@ngneat/dirty-check-forms` ([package.json#L25](../../../src-ui/package.json#L25)) + [dirty-doc.guard.ts](../../../src-ui/src/app/guards/dirty-doc.guard.ts); document-detail is the heavy consumer.
Mid: snapshot vs current comparison, guard prompts on nav. Senior: the open-documents service ([open-documents.service.ts](../../../src-ui/src/app/services/open-documents.service.ts)) persisting unsaved work across sessions — product-grade data-loss prevention.

## Q9: "How do you test components/services that make HTTP calls?"
Repo anchor: any [rest/*.spec.ts](../../../src-ui/src/app/services/rest/document.service.spec.ts); `HttpTestingController` idiom; `jest-websocket-mock` for WS.
Mid: assert request URL/params/body, flush fake response, no real network. Senior: what the spec should pin (the server contract) vs not (internal call order); test the reconnect edge for sockets.

## Q10: "Internationalization at scale?"
Repo anchor: `$localize` everywhere ([upload-documents.service.ts#L25](../../../src-ui/src/app/services/upload-documents.service.ts#L25)), [messages.xlf](../../../src-ui/messages.xlf), per-locale builds ([urls.py#L321-L327](../../../src/paperless/urls.py#L320-L327) redirects into locale-specific bundles).
Mid: extraction workflow, translator round-trip (Crowdin). Senior: compile-time i18n (bundle per locale — faster, but N builds) vs runtime dictionaries; date/number pitfalls (the `created` DateField!).

## Q11: "Accessibility: what do you actually do?"
Repo anchor: keyboard shortcuts service ([hot-key.service.ts](../../../src-ui/src/app/services/hot-key.service.ts)), ng-bootstrap components (focus management largely delegated).
Mid: semantic elements, labels, focus traps in dialogs, keyboard paths. Senior: a11y as review criterion, and honest assessment — delegating to a maintained component library is a legitimate strategy; auditing custom components (filterable dropdowns) is where effort goes.

## Q12: "Your bundle is too big. Go."
Repo anchor: pdfjs-dist ([package.json#L35](../../../src-ui/package.json#L35)) — the obvious suspect; lazy-loaded routes in [app-routing.module.ts](../../../src-ui/src/app/app-routing.module.ts) (*verify which routes lazy-load before claiming*).
Mid: measure (source-map-explorer), split routes, lazy-load the viewer. Senior: budget enforcement in CI (angular.json budgets), the codecov webpack plugin already present ([package.json#L55](../../../src-ui/package.json#L55)) showing bundle-analysis culture exists.
