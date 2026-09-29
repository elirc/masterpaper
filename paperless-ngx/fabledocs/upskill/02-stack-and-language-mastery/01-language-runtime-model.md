# Language & Runtime Model

## Frontend: the event loop you already know, plus zone.js

The SPA is standard browser JS: one thread, task queue, microtasks. Angular (still using zone.js here — [package.json#L40](../../../src-ui/package.json#L40)) monkey-patches async APIs so it knows when "something happened" and change detection should run. Two practical consequences you can see in this repo:

- **Observables everywhere, promises rarely.** The HTTP layer returns RxJS `Observable`s ([abstract-paperless-service.ts#L44-L77](../../../src-ui/src/app/services/rest/abstract-paperless-service.ts#L44-L77)). Observables are lazy (nothing happens until `subscribe`) and cancellable (unsubscribe aborts the request) — two properties promises lack, and the reason Angular chose them for HTTP.
- **Serial vs parallel:** `uploadFile` ([upload-documents.service.ts#L19-L61](../../../src-ui/src/app/services/upload-documents.service.ts#L19-L61)) keeps one subscription per file name in a map — uploads run concurrently, and progress events for each file arrive interleaved on the single JS thread. There is no lock because there is no preemption *within* a callback; the hazard is instead **stale closure state** across callbacks.

Sharp edge with real consequences here: `listAll()` caches an observable with `shareReplay({bufferSize: 1, refCount: true})` ([abstract-paperless-service.ts#L79-L96](../../../src-ui/src/app/services/rest/abstract-paperless-service.ts#L79-L96)). With `refCount: true`, when the last subscriber unsubscribes the source resets — so the "cache" quietly refetches depending on subscriber lifetimes. Every write method calls `clearCache()` (L145-L163) to avoid stale lists. Predict-then-verify: what happens if two components call `listAll()` simultaneously before the first response lands? (One HTTP request, both share it — that's the point of the pattern.)

## Backend: Python's model, explained to a Node dev

| Node concept | Python/Django equivalent here |
| --- | --- |
| Single-threaded event loop | *Two* worlds: ASGI async views/websockets ([consumers.py](../../../src/paperless/consumers.py) uses `async def` + `aexists`) AND classic sync views run in a threadpool |
| `await` freeing the loop | Same in ASGI; but the ORM is mostly sync, so Django hops between async and sync layers |
| Worker threads / job queue (BullMQ) | **Celery** ([tasks.py](../../../src/documents/tasks.py)) — separate OS processes, message broker (Redis), `apply_async` ≈ `queue.add` |
| `JSON.stringify` for job payloads | Celery serializes task args — which is why tasks take dataclasses ([data_models.py](../../../src/documents/data_models.py)) and IDs, never live ORM objects |
| GIL? | Yes: one Python thread executes bytecode at a time per process. CPU-bound OCR work scales via *processes* (Celery prefork), not threads — same reason you'd use worker_threads or clustering in Node |

The mental model that transfers: **the web process must never do slow work.** [views.py#L3149-L3160](../../../src/documents/views.py#L3149-L3160) enqueues and returns; parsing happens in another *process*, possibly another *machine*. Everything the task needs crosses the broker as data. When you see a Celery task signature, read it like an HTTP contract: versioned, serialization-safe, backward compatible during deploys (old workers may receive new-format messages mid-rollout).

Context propagation without ALS: Node uses `AsyncLocalStorage`; Python uses `contextvars` — see `consume_task_id` ([tasks.py#L134](../../../src/documents/tasks.py#L134), set/reset around the whole task) feeding log correlation in [paperless/logging.py](../../../src/paperless/logging.py). Same pattern, different runtime.

Blocking and locking: because workers are separate processes, in-process locks are useless across them. File operations use `FileLock` on a shared lock file ([consumer.py#L670](../../../src/documents/consumer.py#L670-L729)) — cross-process mutual exclusion via the filesystem. DB race protection uses `select_for_update` ([consumer.py#L265](../../../src/documents/consumer.py#L256-L295)) — row locks in the database. Choosing the right lock for the right shared resource is a senior signal.

## Drills

1. In [consumers.py](../../../src/paperless/consumers.py), explain why `_can_view` is `async` and uses `.aexists()` while `_authenticated` is sync. (Group membership hits the DB; auth state is already on the scope.) Solid = you can say what would happen if you called a sync ORM query in the async consumer (Django raises `SynchronousOnlyOperation`).
2. Sketch what `shareReplay({refCount: true})` does across: subscribe A → response → subscribe B → A and B unsubscribe → subscribe C. Strong = you identify that C triggers a *new* HTTP request and connect it to why `clearCache()` sets `_listAll = null` rather than resubscribing.

## Interview angle

- "Explain the event loop / microtasks vs macrotasks" → answer with the upload progress interleaving. See [08-.../01-js-ts-node-deep-dive.md](../08-interview-prep/01-js-ts-node-deep-dive.md) Q1–Q3.
- "Observables vs promises?" → lazy + cancellable + multi-value; cite `shareReplay` caching (Q4).
- "How do you handle long-running work in a request/response cycle?" → Flow 1; task id contract (Q13, and [04-system-design](../08-interview-prep/04-system-design-from-this-repo.md)).
- "What's the GIL / how does Python scale CPU work?" → prefork processes ≈ Node cluster (Q14).
