# HTTP Handlers

**Reference:** [DRF: ViewSets](https://www.django-rest-framework.org/api-guide/viewsets/), [Django: Middleware](https://docs.djangoproject.com/en/5.2/topics/http/middleware/)

---

## The Request Lifecycle

A `GET /api/documents/?tags__id__all=5&ordering=-created` request travels through:

1. **Granian:** accepts the TCP connection, parses HTTP, calls the ASGI application
2. **Django ASGI application:** routes to Django's request/response cycle
3. **Django middleware chain:** executed top-to-bottom for the request, bottom-to-top for the response
4. **URL router:** matches `/api/documents/` to the DRF router, which resolves to `UnifiedSearchViewSet.list`
5. **DRF authentication:** checks the token or session cookie
6. **DRF permission classes:** checks global permissions
7. **`get_queryset()`:** builds the base queryset, filtered for the current user
8. **Filter backends:** `DjangoFilterBackend` applies query param filters, `OrderingFilter` applies sort
9. **Pagination:** slices the queryset to the requested page
10. **Serializer:** renders each document to JSON
11. **Response:** Django constructs the HTTP response, middleware runs in reverse

---

## DRF ViewSets and the Router

[src/paperless/urls.py:70-95](../../src/paperless/urls.py#L70-L95):
```python
api_router = DefaultRouter()
api_router.register(r"correspondents", CorrespondentViewSet)
api_router.register(r"documents", UnifiedSearchViewSet)
api_router.register(r"tags", TagViewSet)
```

`DefaultRouter.register(prefix, viewset)` generates these URL patterns automatically:
- `GET /api/{prefix}/` → `viewset.list`
- `POST /api/{prefix}/` → `viewset.create`
- `GET /api/{prefix}/{pk}/` → `viewset.retrieve`
- `PUT /api/{prefix}/{pk}/` → `viewset.update`
- `PATCH /api/{prefix}/{pk}/` → `viewset.partial_update`
- `DELETE /api/{prefix}/{pk}/` → `viewset.destroy`

Custom actions (decorated with `@action`) get additional URLs:
- `@action(methods=["get"], detail=True)` → `GET /api/{prefix}/{pk}/{url_path}/`
- `@action(methods=["post"], detail=False)` → `POST /api/{prefix}/{url_path}/`

---

## The `PassUserMixin`: Passing Request Context to Serializers

[src/documents/views.py:360-382](../../src/documents/views.py#L360-L382):

```python
class PassUserMixin(GenericAPIView[Any]):
    def get_serializer(self, *args, **kwargs):
        serializer_class = self.get_serializer_class()
        if isinstance(serializer_class, type) and issubclass(
            serializer_class, SerializerWithPerms
        ):
            kwargs.setdefault("user", self.request.user)
            ...
        return super().get_serializer(*args, **kwargs)
```

DRF serializers don't have access to the request by default. The `PassUserMixin` injects the current user into serializer instantiation. This allows the serializer to compute per-user fields like `user_can_change` (can the current user edit this object?).

This is a clean solution to a common DRF pain point: serializers that need request context. The alternative — reading `self.context["request"]` inside the serializer — works but is more fragile (the context may not always have a request).

---

## The `BulkPermissionMixin`: N+1 Defense for Permissions

[src/documents/views.py:385-440](../../src/documents/views.py#L385-L440):

```python
class BulkPermissionMixin:
    """
    Prefetch Django-Guardian permissions for a list before serialization, to avoid N+1 queries.
    """

    def _get_object_perms(self, objects, perm_codenames, actor):
        model = self.queryset.model
        obj_perm_model = get_user_obj_perms_model(model)
        ...
        perms_qs = obj_perm_model.objects.filter(
            content_type=ctype,
            object_pk__in=object_pks,
            permission__codename__in=perm_codenames,
        ).values_list("object_pk", id_field, "permission__codename")
```

django-guardian stores object permissions in separate tables (`UserObjectPermission`, `GroupObjectPermission`). Without this mixin, the serializer would query permissions for each object individually — one query per object per permission type. For a page of 25 documents with 3 permission types, that's 75 extra queries.

`BulkPermissionMixin` fetches all permissions for all objects on the page in one query, builds a dict keyed by object PK, and passes it to the serializer via context. The serializer looks up permissions from the dict instead of making a database call.

> **Senior aside:** *This is the correct solution to django-guardian's N+1 problem. The pattern — "load all related data for a batch, pass it as context" — is the general form. Apply it whenever you have list endpoints that include per-item authorization metadata.*

---

## Django Middleware

Middleware is code that runs on every request/response. The middleware stack is defined in `MIDDLEWARE` in settings. Common middleware in paperless-ngx:

- `CompressionMiddleware` — gzip/brotli response compression
- `SessionMiddleware` — loads the user session from the cookie
- `AuthenticationMiddleware` — attaches `request.user` from the session
- `CorsMiddleware` (django-cors-headers) — handles CORS headers for cross-origin requests
- `LocaleMiddleware` — sets the active language from the user's preferences

Middleware ordering matters. `AuthenticationMiddleware` must run after `SessionMiddleware` (it depends on the session). `CorsMiddleware` must run before any middleware that processes the request body.

---

## HTTP Conditional Requests

DRF doesn't support conditional HTTP (`If-None-Match`, `If-Modified-Since`) out of the box. The document detail view uses Django's `@condition` decorator to support efficient caching:

Look for `@condition`, `@last_modified`, `metadata_etag`, and `preview_etag` in [src/documents/views.py](../../src/documents/views.py) and [src/documents/conditionals.py](../../src/documents/conditionals.py). These let the browser cache thumbnails and previews efficiently: the server checks if the document has changed since the last request and returns `304 Not Modified` if not, without regenerating the thumbnail.

---

## Custom Actions

The `UnifiedSearchViewSet` has many custom `@action` methods beyond the standard CRUD. Look for `@action(detail=True)` decorators:
- `download` — serve the original file
- `preview` — serve the PDF preview
- `thumbnail` — serve the thumbnail image
- `metadata` — return extended metadata
- `suggestions` — return AI/classifier suggestions for a document

These actions return non-JSON responses (file downloads, streamed bytes) using `FileResponse` and `StreamingHttpResponse`. These are patterns you'll see in any DRF app that serves binary data.

---

## Pitfall Checklist

- **Mutable `request.data`:** DRF parses the request body once and caches it. Don't modify `request.data` in a view — create a copy instead. Modifying it affects subsequent reads.
- **`get_queryset()` side effects:** `get_queryset()` is called multiple times per request (once for the main query, once for each action that calls it). Don't put side effects (logging, state modification) in `get_queryset()`.
- **Missing `permission_classes` on ViewSets:** If you forget to set `permission_classes`, DRF uses the default, which may be `IsAuthenticated` (secure) or `AllowAny` (insecure). Always set explicit permissions on every viewset.
- **`@action` without `detail`:** `@action` requires `detail=True` (action on a specific object, URL has `{pk}`) or `detail=False` (action on the collection, URL has no `{pk}`). Getting this wrong generates the wrong URL.
- **Middleware exception handling:** Exceptions raised in middleware are not caught by DRF's exception handler. They propagate to Django's default error handler, which may return HTML instead of JSON.
- **Returning wrong HTTP status codes:** DRF's `Response(data, status=...)` takes status integers or `rest_framework.status` constants. Always use constants: `status.HTTP_201_CREATED`, not `201`. Returning `200` for `POST /create` is technically wrong; most clients don't care but some do.
- **`self.request` in serializers:** Serializers can access the request via `self.context.get("request")`. If the serializer is used outside a view context (in tests, in tasks), there's no request. Always guard with `if self.context.get("request")`.
- **`FileResponse` and stream exhaustion:** `FileResponse` sends a file and closes it. If you call `FileResponse(open(path, "rb"))` and the response is never read (e.g., the client disconnects), the file handle is leaked. Use `FileResponse` with `as_attachment=True` to set the `Content-Disposition` header for downloads.

---

## Drills

1. Open [src/documents/views.py](../../src/documents/views.py) and find the `UnifiedSearchViewSet` class. What base classes does it inherit from? What mixins? How does each mixin affect its behavior?

2. The `BulkPermissionMixin._get_object_perms` fetches permissions in bulk. Without the mixin, how many database queries would a page of 25 documents generate for permissions? With the mixin, how many? Write the calculation.

3. Find the `@action` decorator for serving thumbnails. What HTTP methods does it support? What response class does it use? Why isn't it a `Response(json_data)` like other actions?

4. Find `PassUserMixin` in `views.py`. Remove it hypothetically and explain what would break. Which serializer fields would no longer have access to the current user? What would be their fallback behavior?

5. The `GET /api/documents/` endpoint returns both paginated results and metadata like `count` (total matching documents). Where is `count` computed? Is it a separate database query or part of the main queryset?
