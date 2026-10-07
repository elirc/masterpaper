# Concurrency and I/O

**Reference:** [Celery docs: tasks](https://docs.celeryq.dev/en/stable/userguide/tasks.html), [Django Channels: ASGI](https://channels.readthedocs.io/en/latest/)

Paperless-ngx has two distinct concurrency models running simultaneously, for different purposes. Understanding both — and why each one was chosen — is essential for debugging performance issues, race conditions, and message ordering bugs.

---

## Two Models, Two Purposes

| Model | Technology | Used for |
|---|---|---|
| Task queue | Celery + Redis | CPU-bound work: OCR, ML classification, file parsing |
| Async I/O | Django Channels + asyncio | I/O-bound work: WebSocket connections, real-time progress |

The separation is deliberate. OCR and ML classification are CPU-bound and benefit from multi-process parallelism (multiple Celery workers). WebSocket connections are I/O-bound and benefit from async I/O within a single process (one Django Channels server handles thousands of concurrent connections without threads).

Running OCR in asyncio would be wrong: a synchronous OCR call blocks the event loop, preventing all other WebSocket messages from being processed. Running WebSockets in Celery would be wrong: spawning a task per connection is heavyweight and doesn't support bi-directional streaming naturally.

---

## Celery: The Task Queue

[src/paperless/celery.py](../../src/paperless/celery.py) is the Celery application. The key lines:

```python
app = Celery("paperless")
app.config_from_object("django.conf:settings", namespace="CELERY")
app.autodiscover_tasks()
```

`autodiscover_tasks()` walks registered Django apps and imports any `tasks.py` module it finds. Every `@shared_task` in [src/documents/tasks.py](../../src/documents/tasks.py) becomes a Celery task automatically.

The `consume_file` task is the most important:

```python
@shared_task(bind=True)
def consume_file(
    self: Task,
    input_doc: ConsumableDocument,
    overrides: DocumentMetadataOverrides | None = None,
) -> ConsumeFileSuccessResult | ConsumeFileStoppedResult | ConsumeFileDuplicateResult | None:
```

`bind=True` means the task receives `self` — a reference to the task instance. This allows `self.request.id` (the Celery task ID, used for progress tracking) and retry with `self.retry()`.

### How Arguments Cross the Process Boundary

Celery serializes task arguments to send them through Redis, then deserializes them in the worker. The default serializer is JSON, but JSON can't represent `Path` objects or dataclasses. This repo uses a custom `signed-pickle` serializer defined in [src/paperless/celery.py:20-55](../../src/paperless/celery.py#L20-L55):

```python
def signed_pickle_dumps(obj: object) -> bytes:
    data = pickle.dumps(obj, protocol=pickle.HIGHEST_PROTOCOL)
    signature = hmac.new(_get_signing_key(), data, sha256).digest()
    return signature + data
```

The signing is security-critical. Pickle deserialization can execute arbitrary code. If an attacker can inject a message into the Redis broker, they could execute arbitrary code in the Celery worker. The HMAC signature using Django's `SECRET_KEY` prevents this: only messages signed with the correct key are accepted.

> **Senior aside:** *The standard advice "never use pickle as a serializer" assumes an untrusted or shared broker. This repo's defense — HMAC-signing with a secret key — is a sound mitigation. The weakness is that if the Redis broker is exposed to the network, an attacker with Redis access could read messages (confidentiality, not integrity). The signature only prevents injection/modification, not interception.*

### Celery Beat: Scheduled Tasks

[src/paperless/settings/__init__.py](../../src/paperless/settings/__init__.py) configures `CELERY_BEAT_SCHEDULE`. Paperless uses Celery Beat to schedule periodic tasks: the classifier training, the mail fetcher, sanity checks, and LLM index updates. If you see inconsistent behavior on a schedule (e.g., mail not being fetched), the Beat scheduler and the Celery worker are separate processes — check both.

---

## Django Channels: WebSocket Real-Time

### The ASGI Stack

Django normally runs as WSGI (synchronous request/response). Django Channels extends it to ASGI, which supports WebSockets and long-polling.

The ASGI application is configured in [src/paperless/asgi.py](../../src/paperless/asgi.py) (not explored yet; open it). The entry point routes HTTP to Django's WSGI app and WebSocket connections to `StatusConsumer`.

### The StatusConsumer

[src/paperless/consumers.py](../../src/paperless/consumers.py) defines `StatusConsumer`, a `WebsocketConsumer` subclass. Look at the `connect` method: it joins a channel group based on the user, then listens for messages. When the Celery worker's `ProgressManager` publishes a message, it goes through the channel layer (Redis), the `StatusConsumer` receives it, and forwards it over WebSocket to the browser.

The channel layer (Redis) is the broker between the synchronous Celery worker world and the async Django Channels world. The Celery worker calls `channel_layer.group_send(...)` — a synchronous call to an async system, handled by Django Channels' `async_to_sync` wrapper.

### ProgressManager

[src/documents/plugins/helpers.py](../../src/documents/plugins/helpers.py) contains `ProgressManager`. Each consumption task creates a `ProgressManager` with the task ID as its identifier. As plugins execute, they call `_send_progress(current, total, status, message)`, which publishes a message to the channel layer. The Angular frontend subscribes to these via `WebsocketStatusService`.

---

## The Most Common Bug Pattern in This Concurrency Model

**Race condition on shared mutable state in Celery workers.**

Multiple Celery worker processes can run simultaneously. If two tasks both load and modify the same Django model without a database lock, the last writer wins and data is lost. The canonical example: two tasks both load `Document(pk=1)` and set different fields. Without `select_for_update()` or `update_fields=`, one task's changes are silently overwritten.

Paperless-ngx uses `document.save(update_fields=("correspondent",))` in [src/documents/signals/handlers.py:149](../../src/documents/signals/handlers.py#L149) — this limits the `UPDATE` to only the correspondent column, reducing (but not eliminating) the risk of collision.

The correct defense for non-idempotent operations is `select_for_update()` inside `transaction.atomic()`. The codebase uses `transaction.atomic()` around the document save in `consumer.py`, but not around every signal handler. This is a known fragility.

---

## asyncio vs. Celery: When to Use Which

| Situation | Use |
|---|---|
| CPU-bound: OCR, ML, file conversion | Celery (separate process, can parallelize) |
| I/O-bound, short-lived: HTTP request handler | Django (sync) or FastAPI/async Django view |
| I/O-bound, long-lived: WebSocket, SSE | Django Channels (async consumer) |
| Periodic jobs | Celery Beat |
| Fan-out to many workers | Celery with canvas (chain, group, chord) |

The distinction between "asyncio concurrency" and "process-level parallelism" is the most important one: asyncio is cooperative concurrency within one thread — it doesn't bypass the GIL and doesn't help with CPU-bound work. Celery bypasses the GIL by using separate processes.

---

## Pitfall Checklist

- **Calling `async` functions from Celery tasks:** Celery tasks run in a synchronous context. To call async functions, use `asyncio.run()` or `async_to_sync()`. Don't try to `await` inside a `@shared_task`.
- **Database connections in Celery workers:** Each worker process has its own connection pool. Django's `close_old_connections()` is called by a signal handler in [src/documents/signals/handlers.py](../../src/documents/signals/handlers.py) on `task_prerun`. Forgetting this leads to "connection already closed" errors after worker restarts.
- **Task arguments must be serializable:** Every argument to a `@shared_task` must be picklable (or JSON-serializable if using the default serializer). Django model instances are not safe to pass as task arguments — pass the primary key and re-fetch inside the task.
- **Signed-pickle requires SECRET_KEY consistency:** If you rotate `SECRET_KEY`, all pending tasks in the queue will fail HMAC verification on the next dequeue. Drain the queue before rotating.
- **Channel layer group names must be unique per user:** If two users share a group name, they receive each other's progress messages. Check the group naming convention in `StatusConsumer.connect()`.
- **Celery `bind=True` vs. `bind=False`:** `bind=True` gives you `self.request.id`; `bind=False` does not. A task that needs to report progress or retry itself must use `bind=True`.
- **Retry with exponential backoff:** Celery's `self.retry(countdown=...)` re-enqueues the task. Without `max_retries`, a task can retry forever.
- **WebSocket connection auth:** `StatusConsumer` must verify the user is authenticated before joining a channel group. If it doesn't, any anonymous WebSocket client could receive progress messages.
- **The GIL and CPU-bound work:** Python's GIL means threading does not help for CPU-bound work. OCR in threads would be slower than OCR in processes. Celery uses processes.
- **`sync_to_async` vs. `async_to_sync`:** Use `sync_to_async` to call a synchronous function from async code. Use `async_to_sync` to call an async function from synchronous code. Mixing these up causes deadlocks.

---

## Drills

1. Open [src/paperless/celery.py](../../src/paperless/celery.py). The `signed_pickle_loads` function calls `pickle.loads(data)` after HMAC verification. If an attacker controls `SECRET_KEY`, they can craft a valid signature for a malicious pickle payload. What is the minimal deployment configuration change that would make this attack impossible? (Answer does not require modifying code.)

2. Find the `ProgressManager` in [src/documents/plugins/helpers.py](../../src/documents/plugins/helpers.py). Trace one call to `_send_progress` from the Celery worker to the Angular browser. List every layer the message passes through, in order.

3. Open [src/documents/tasks.py:140-200](../../src/documents/tasks.py#L140-L200). The plugin list for new documents includes `AsnCheckPlugin` twice. Read the comment or surrounding code. Why? What would happen if it only ran once, before the barcode plugin?

4. In [src/documents/signals/handlers.py](../../src/documents/signals/handlers.py), find where `close_old_connections()` is called. Why is this necessary in a Celery worker context but not in a normal Django web request?

5. The `consume_file` task uses `bind=True`. Find all places in the task where `self.request.id` is used. If you changed it to `bind=False`, what would break and what would need to be changed?
