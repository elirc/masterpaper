# JS / TS / Runtime Deep-Dive — 14 Question Cards

Card format: what it tests · repo anchor · junior/mid/senior answer deltas · follow-ups · drill. Speak each answer aloud in ≤90s.

---

## Q1: "Explain the event loop. What's the difference between microtasks and macrotasks?"
Round: JS deep-dive. Testing: mental model, not trivia.
Repo anchor: [upload-documents.service.ts#L27-L60](../../../src-ui/src/app/services/upload-documents.service.ts#L27-L60) — interleaved progress callbacks for concurrent uploads on one thread.
Junior: one thread, callback queue. Mid adds: microtasks (promises) drain fully between macrotasks; concrete: multiple upload progress events interleave but each handler runs to completion, so no locks needed. Senior adds: starvation (a microtask loop blocks rendering), and zone.js patching these APIs to drive change detection.
Follow-ups: "Where does `await` resume?" "What happens to a long synchronous loop during upload?"
Drill: whiteboard the queue states for two overlapping HTTP progress events.

## Q2: "Promises vs Observables — when would you choose each?"
Testing: RxJS depth beyond buzzwords.
Repo anchor: [abstract-paperless-service.ts#L44-L96](../../../src-ui/src/app/services/rest/abstract-paperless-service.ts#L44-L96).
Junior: observables emit multiple values. Mid: lazy (no request until subscribe), cancellable (unsubscribe aborts XHR), and multicast-able — cites `shareReplay` caching `listAll()`. Senior: the `refCount: true` subtlety (source resets when subscribers drop to zero → surprise refetches) and where promises are still right (one-shot, no cancellation, simpler composition).
Follow-ups: "How do you cancel an in-flight request on route change?" (unsubscribe via takeUntil/destroy).
Drill: explain what `getCached(id)` emits for a missing id and who must handle it (L98-L102).

## Q3: "What is a closure? Show a real bug it can cause."
Repo anchor: [upload-documents.service.ts#L27-L43](../../../src-ui/src/app/services/upload-documents.service.ts#L27-L43) — each subscription callback closes over `status` and `file`.
Junior: function remembering outer scope. Mid: the classic stale-closure bug — if the callback closed over a loop variable in old `var` style, all uploads would report into the last file's status; keying `uploadSubscriptions` per name + fresh `const` bindings per call is the defense. Senior: closures as the memory-leak vector (subscriptions held in a service-lifetime map — what removes them? note `.complete()` calls at L41/L58).
Drill: rewrite `uploadFile` with a deliberate stale-closure bug, then fix it.

## Q4: "How does `this` work / arrow functions vs regular?"
Repo anchor: subscribe handlers throughout the services use arrows to keep the service `this` — any `rest/*.service.ts`.
Mid: arrows capture lexical `this`; class methods passed as callbacks lose binding. Senior: notes Angular's DI + class fields make this mostly a non-issue until you hand a method reference to a third-party lib.
Conceptual card — no deeper anchor.

## Q5: "Explain generics with a real example you've built or used."
Repo anchor: `AbstractPaperlessService<T extends ObjectWithId>` ([abstract-paperless-service.ts#L11](../../../src-ui/src/app/services/rest/abstract-paperless-service.ts#L11)).
Junior: "types as parameters." Mid: the bounded generic gives 20 services typed CRUD; the constraint (`extends ObjectWithId`) is what allows `o.id` inside. Senior: where the abstraction leaks (DocumentService overrides half of it) and variance intuition (you can't safely treat `Service<Tag>` as `Service<ObjectWithId>` for writes).
Drill: add a hypothetical `restore(id)` to the base — what constraint would soft-deletable resources need? (A discriminating interface — design it.)

## Q6: "Union types and narrowing — how do you model states?"
Repo anchor: `DocumentBulkEditMethod` string-literal union ([document.service.ts#L32-L40](../../../src-ui/src/app/services/rest/document.service.ts#L27-L47)); websocket message types in [data/websocket-*.ts](../../../src-ui/src/app/data/websocket-progress-message.ts).
Mid: discriminated unions for message types; `switch` + `never` exhaustiveness. Senior: unions as the *contract* mirror of backend enums — and what happens when backend adds a variant the union lacks (runtime value passes through; compile-time safety is only as fresh as the mirror — connects to ticket M11).

## Q7: "`any` vs `unknown` — why does it matter?"
Repo anchor: `Results<T>` typed responses vs the untyped `extraParams?` parameter ([abstract-paperless-service.ts#L49](../../../src-ui/src/app/services/rest/abstract-paperless-service.ts#L44-L67)) — a real `any`-shaped hole worth mentioning honestly.
Mid: `unknown` forces narrowing before use; `any` disables checking transitively. Senior: boundaries deserve the strictness (HTTP responses, JSON.parse); internal plumbing can relax; cite how one `any` param infects every caller.

## Q8: "How do you keep frontend types in sync with a backend API?"
Repo anchor: hand-written [data/](../../../src-ui/src/app/data) mirrors + drf-spectacular schema ([urls.py#L266-L282](../../../src/paperless/urls.py#L266-L282)).
Junior: "write interfaces." Mid: names the drift problem and the codegen fix (openapi-typescript), plus runtime validation (zod) as the alternative. Senior: incremental adoption plan (drift alarm before hard fail — ticket M11) and the cost argument (generated types are only as good as the schema fidelity).

## Q9: "Explain async error handling patterns."
Repo anchor: upload error branch mapping 400 → field errors vs generic HTTP ([upload-documents.service.ts#L44-L58](../../../src-ui/src/app/services/upload-documents.service.ts#L44-L58)); `_fail` on the backend ([consumer.py#L234-L243](../../../src/documents/consumer.py#L234-L243)).
Mid: errors are part of the contract — 400 carries structured validation detail; typed error classes carry context. Senior: the taxonomy — retryable vs permanent, user-caused vs system-caused — and routing each class differently (retry, surface, page someone).

## Q10: "What are modules? ESM vs CJS pain points?"
Conceptual — no direct anchor (Angular hides bundling; note [extra-webpack.config.ts](../../../src-ui/extra-webpack.config.ts) as the escape hatch).
Mid: static imports enable tree-shaking; circular imports break initialization. Senior: Python comparison from this repo — deferred imports inside functions ([tasks.py#L254](../../../src/documents/tasks.py#L253-L255)) to break cycles/costs, same disease, different syntax.

## Q11: "How would you introduce strict typing to a legacy codebase?"
Repo anchor: mypy/pyrefly **baselines** ([pyproject.toml#L258-L274, L345-L348](../../../pyproject.toml#L258-L274)).
Mid: strict for new code, freeze existing errors, ratchet down. Senior: the social half — baselines make strictness a default not a fight; CI fails only on *new* debt. Directly transfers to `tsc --strict` adoption.

## Q12: "Why lock the package manager? What's in a lockfile?"
Repo anchor: `only-allow pnpm` + `packageManager` pin ([src-ui/package.json#L5,L73](../../../src-ui/package.json#L5)).
Mid: reproducible resolution, one lockfile format, supply-chain surface. Senior: `onlyBuiltDependencies` (L74-L82) — pnpm blocks postinstall scripts except allowlisted ones; that's a real supply-chain control most candidates have never seen. Name it.

## Q13: "How do you handle a request that kicks off slow work?"
Repo anchor: the whole of Flow 1 — [views.py#L3098-L3160](../../../src/documents/views.py#L3098-L3160).
Junior: "background job." Mid: durable input first, ticket back, progress channel, task status store. Senior: contract subtleties — what the ticket promises, client polling vs push, at-least-once effects, and what happens to in-flight tasks during deploys.

## Q14: "Node scaling: cluster, worker_threads, or queues?"
Conceptual with cross-stack anchor: Celery prefork ≈ cluster/queues ([02-.../01](../02-stack-and-language-mastery/01-language-runtime-model.md)).
Mid: CPU-bound → processes; IO-bound → the loop already scales; queues decouple across machines. Senior: chooses *queues* for anything needing retries/persistence/backpressure and says why threads are the wrong default for CPU work in both runtimes (GIL / loop blocking).
