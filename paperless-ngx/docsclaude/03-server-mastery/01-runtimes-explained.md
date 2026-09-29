# Runtimes Explained

**Reference:** [Granian docs](https://github.com/emmett-framework/granian), [ASGI spec](https://asgi.readthedocs.io/)

---

## The Production Stack

In production, paperless-ngx runs these separate processes:

| Process | Binary | Purpose |
|---|---|---|
| Web server | `granian` | Serves HTTP requests and WebSocket connections |
| Task queue | `celery worker` | Executes background tasks (OCR, classification, etc.) |
| Task scheduler | `celery beat` | Dispatches periodic tasks on a schedule |
| (Optional) | `flower` | Celery monitoring UI |

Redis acts as the broker: Celery tasks are enqueued there, and Django Channels uses it as the channel layer for WebSocket messages.

---

## WSGI vs. ASGI

**WSGI** (Web Server Gateway Interface) — the original Python web standard. Synchronous request/response. One thread per request (in multi-threaded mode) or one process per request (in prefork mode). Django's `wsgi.py` provides the WSGI entry point.

**ASGI** (Asynchronous Server Gateway Interface) — the modern extension. Supports asynchronous operations and long-lived connections (WebSockets, SSE). Django's `asgi.py` provides the ASGI entry point.

Granian runs paperless-ngx as ASGI. This is necessary because Django Channels uses ASGI for WebSocket support. Granian is fast and supports `uvloop` (a faster event loop implementation that replaces Python's default asyncio loop).

---

## Multi-Process Architecture

Granian starts multiple worker processes. Each process has its own Django application instance, its own database connection pool, and its own in-memory state. Requests are distributed across workers by the OS.

**Critical implication:** There is no shared in-memory state between Granian workers. Django's `LocMemCache` (used in tests) would have N separate caches in production — one per worker. The production cache backend must be Redis or Memcached. Check [src/paperless/settings/__init__.py](../src/paperless/settings/__init__.py) for `PAPERLESS_CACHE_BACKEND`.

Each Celery worker process is also separate. A classifier model loaded in worker 1 is not available in worker 2. Each worker loads its own copy.

> **Senior aside:** *The transition from WSGI to ASGI is not free. WSGI guarantees one request per thread — you can use thread-locals safely. ASGI allows one thread to handle many concurrent requests — thread-locals are unsafe for per-request state. Django's `request` object is still the right place for per-request state in ASGI.*

---

## The ASGI Application

[src/paperless/asgi.py](../src/paperless/asgi.py) defines the ASGI application. Django Channels' `ProtocolTypeRouter` routes connections:

```python
# Approximate — verify in asgi.py
from channels.routing import ProtocolTypeRouter, URLRouter
from channels.auth import AuthMiddlewareStack

application = ProtocolTypeRouter({
    "http": get_asgi_application(),       # Django handles HTTP
    "websocket": AuthMiddlewareStack(     # Channels handles WebSocket
        URLRouter([
            path("ws/status/", StatusConsumer.as_asgi()),
        ])
    ),
})
```

HTTP requests go to Django's standard request handling. WebSocket connections go to `StatusConsumer`. The `AuthMiddlewareStack` wraps the WebSocket handler with Django's session auth — users must be authenticated to connect.

---

## Development vs. Production

In development:
- Django's `manage.py runserver` starts a single synchronous process
- Celery workers are started separately (or not at all — tasks execute synchronously with `CELERY_TASK_ALWAYS_EAGER=True` in some dev setups)
- The Angular dev server (`ng serve`) runs separately and proxies API calls to Django

In production (Docker):
- Granian starts multiple worker processes
- Celery workers and Beat are separate containers
- Redis is a dedicated service container
- PostgreSQL or SQLite is the database

The Docker Compose file at [docker/compose.yml](../docker/compose.yml) (or equivalent) shows how these services are wired together.

---

## Thread Safety and Django's ORM

Django's ORM is thread-safe in the sense that each thread gets its own database connection from the connection pool. But model instances are not thread-safe — if two threads share a model instance and both modify it, the last write wins without synchronization.

In practice, Granian workers don't share model instances because each request runs to completion in one worker. Celery workers are more dangerous: a task that loads a model instance and then sleeps may find it modified by another task running concurrently.

---

## Pitfall Checklist

- **`LocMemCache` in multi-worker production:** Django's `LocMemCache` (in-memory cache) is not shared between Granian workers. Use Redis for the cache backend in production. Symptoms: inconsistent cache hits, "new" data appearing stale in some requests.
- **Django `db` connections in Celery:** Celery workers don't use Granian's connection pool — they have their own. If your Django settings limit database connections, account for both Granian workers AND Celery workers.
- **WSGI and ASGI compatibility:** Django views are synchronous by default and work fine in both WSGI and ASGI. But long synchronous operations in an ASGI worker block the event loop. For CPU-bound work, use Celery. For sync DB calls in an async view, use `sync_to_async`.
- **`manage.py runserver` is single-threaded:** Django's development server processes one request at a time (unless you use `--nothreading=False`). Symptoms: API calls hang while another request is being processed.
- **Granian workers and signal handlers:** Unix signal handlers (SIGTERM, SIGHUP) only run in the main process. Celery handles graceful shutdown via signals; Granian handles it via its own mechanism. Don't rely on Django's `signal.signal()` for shutdown hooks in workers.
- **Channel layer and Granian:** All Granian workers share the same Redis channel layer. A WebSocket connection on worker A can receive messages sent by worker B. This works correctly because the channel layer is the broker.

---

## Drills

1. Open [src/paperless/asgi.py](../src/paperless/asgi.py). What protocols does the application handle? If you added SSE (Server-Sent Events) support, which protocol type would you add?

2. The test suite uses `PAPERLESS_CHANNELS_BACKEND = "channels.layers.InMemoryChannelLayer"`. Why does this work for tests but not for multi-worker production? What would happen if a test ran with multiple Granian workers?

3. Find `PAPERLESS_CACHE_BACKEND` in [src/paperless/settings/__init__.py](../src/paperless/settings/__init__.py). What is the default? What happens if you forget to set Redis as the cache backend and deploy with multiple Granian workers?

4. Granian uses `uvloop` when available. What does `uvloop` do that Python's default asyncio event loop doesn't? Why does it matter for a document management system with many concurrent WebSocket connections?

5. Open the Docker Compose file (if present). How many Granian worker processes are configured by default? How many Celery worker processes? Are they on the same machine or separate containers?
