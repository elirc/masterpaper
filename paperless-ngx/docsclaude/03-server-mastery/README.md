# Module 03 — Server Mastery

**Week 4–5 | Prerequisites: Module 01 Python section, basic HTTP knowledge**

This module covers the Django backend: how requests arrive, how they're validated and authorized, how the database is queried, and how async work is dispatched. By the end of this module you should be able to read any view in `views.py` and predict its behavior, write a new DRF serializer and viewset from scratch, and diagnose slow queries using Django's query inspection tools.

---

## Files in This Module

| File | Topic |
|---|---|
| [01-runtimes-explained.md](01-runtimes-explained.md) | Granian (ASGI) vs. Gunicorn (WSGI), multi-process architecture, what runs where |
| [02-http-handlers.md](02-http-handlers.md) | Django's request/response lifecycle, DRF viewsets, middleware, conditionals |
| [03-databases-and-data-layer.md](03-databases-and-data-layer.md) | Django ORM, filters, N+1 patterns, `select_related`, `prefetch_related`, transactions |
| [04-rpc-or-api-internals.md](04-rpc-or-api-internals.md) | DRF internals: router, serializer, authentication, pagination, filtering, OpenAPI schema |
| [05-auth-and-multi-tenancy.md](05-auth-and-multi-tenancy.md) | Django-allauth, DRF token auth, django-guardian object permissions, IDOR prevention |
| [exercises.md](exercises.md) | N+1 hunts, auth traces, performance counting, middleware writing |

---

## The Primary Thread for This Module

The primary thread: a request to `GET /api/documents/?tags__id__all=5&ordering=-created` — fetching documents tagged with tag ID 5, sorted by date descending.

This thread exercises:
- ASGI routing → DRF router → `UnifiedSearchViewSet`
- Authentication middleware
- Django-filter `DocumentFilterSet`
- Permission filtering (`get_queryset` filtering for user)
- `select_related` and `prefetch_related` to avoid N+1
- `DocumentListSerializer` rendering
- Pagination

Secondary thread: `POST /api/documents/` (document upload) — different path, exercises async task dispatch.

---

## What "Django REST Framework" Actually Is

DRF is a toolkit on top of Django that provides:
- `Serializer` classes (input validation + output rendering)
- `ViewSet` classes (one class handling GET/POST/PUT/PATCH/DELETE)
- `Router` (auto-generates URLs from ViewSets)
- Authentication backends
- Permission classes
- Filter backends
- Pagination classes
- OpenAPI schema generation

Without DRF, you'd write a raw Django view function that manually parses JSON, validates it, queries the database, and returns `JsonResponse`. DRF makes this structure explicit and composable.
