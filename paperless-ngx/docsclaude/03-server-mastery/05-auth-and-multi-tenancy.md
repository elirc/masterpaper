# Auth and Multi-Tenancy

**Reference:** [django-guardian docs](https://django-guardian.readthedocs.io/), [django-allauth docs](https://docs.allauth.org/)

Paperless-ngx is primarily a single-user system, but it supports multiple users with per-object access control. The permission model has three layers: global model permissions, object-level permissions (django-guardian), and an owner concept.

---

## Authentication Mechanisms

Django-allauth handles user authentication with support for:
- Username/password
- MFA (TOTP)
- Social accounts (OAuth2)

DRF token auth (`rest_framework.authtoken`) handles API authentication for programmatic access. A token is generated per user and included as `Authorization: Token {token}` on API requests.

The Angular frontend uses session cookies (after login via django-allauth) for browser-based authentication. The CSRF token is also in a cookie. The `LoginRequiredMiddleware` (or its equivalent) redirects unauthenticated requests to the login page for non-API routes.

---

## The Three-Layer Permission Model

### Layer 1: Global Model Permissions

Django's built-in permission system gives each user a set of model-level permissions: `view_document`, `add_document`, `change_document`, `delete_document`. These are assigned via Django admin or `assign_perm`.

The DRF `DjangoModelPermissions` class enforces these: a user without `add_document` can't `POST /api/documents/`.

### Layer 2: Object-Level Permissions (django-guardian)

For each document, additional users and groups can be granted view or change permission. This is stored in `UserObjectPermission` and `GroupObjectPermission` tables (separate from the document table).

[src/documents/permissions.py:93-165](../../src/documents/permissions.py#L93-L165) shows `set_permissions_for_object`. It handles:
- Adding view and change permissions for users
- Granting view when change is assigned (change implies view)
- Removing permissions for users not in the new list (unless `merge=True`)

### Layer 3: Ownership

`ModelWithOwner` adds `owner = ForeignKey(User, null=True)`. Documents and metadata objects have an owner. The `PaperlessObjectPermissions` class in [src/documents/permissions.py:28-51](../../src/documents/permissions.py#L28-L51):

```python
class PaperlessObjectPermissions(DjangoObjectPermissions):
    def has_object_permission(self, request, view, obj):
        if hasattr(obj, "owner") and obj.owner is not None:
            if request.user == obj.owner:
                return True      # owner has all permissions
            else:
                return super().has_object_permission(request, view, obj)
        else:
            return True          # no owner → accessible to all
```

The owner bypass is intentional: owners always have full access to their own objects. Objects without an owner are globally accessible (shared by all users). This is the right model for metadata objects like document types and correspondents that all users may need to use.

---

## IDOR Prevention

IDOR (Insecure Direct Object Reference): an attacker increments a document ID in a URL to access another user's document.

The defense is in `get_queryset()`. In `UnifiedSearchViewSet` (look for `get_objects_for_user_owner_aware` in views.py):

```python
def get_queryset(self):
    if self.request.user.is_superuser:
        return Document.objects.all()
    return get_objects_for_user_owner_aware(
        self.request.user,
        "documents.view_document",
        Document,
    )
```

`get_objects_for_user_owner_aware` returns only documents the user can view — either documents they own, documents with explicit guardian permissions for them, or documents with no owner.

This is the correct defense: filter at the queryset level, not at the view level. Any `Document.objects.get(pk=id)` that bypasses `get_queryset` is a potential IDOR. The pattern to watch for: `Document.objects.get(pk=self.kwargs["pk"])` in a view that doesn't use `get_object()` — `get_object()` calls `check_object_permissions`, which enforces permissions.

> **Senior aside:** *The `get_object()` call in DRF viewsets does two things: fetches the object by PK and checks permissions. Views that bypass `get_object()` and call `Model.objects.get(pk=...)` directly skip the permission check. This is a recurring source of IDOR in DRF codebases. Always use `get_object()` unless you have an explicit reason not to.*

---

## The Cross-Tenant Attack Path

Imagine a multi-user installation with User A and User B. User A has documents with `owner=A` and no guardian permissions for B. User B tries `GET /api/documents/1234/` where 1234 is A's document.

1. DRF calls `get_queryset()` for User B
2. `get_objects_for_user_owner_aware` returns only documents where `owner=B` or guardian permissions include B
3. Document 1234 is not in this queryset
4. DRF tries to retrieve document 1234 from the filtered queryset — it doesn't exist in that queryset
5. DRF raises `Http404` (or `PermissionDenied`, depending on implementation)

User B cannot see, modify, or delete User A's document.

**Attack path that DOESN'T work:**
- `GET /api/documents/1234/` — fails at `get_queryset`
- `PATCH /api/documents/1234/` — same
- `DELETE /api/documents/1234/` — same

**Attack paths to check for:**
- Shared link endpoints: does `GET /share/{token}/` check the owner?
- Bulk edit: does `POST /api/bulk_edit/` filter the list of document IDs by the user's permissions before processing?
- Mail attachment: does fetching a mail attachment check the user's permission on the associated document?

---

## The `has_global_statistics_permission` Pattern

[src/documents/permissions.py:59-65](../../src/documents/permissions.py#L59-L65):

```python
def has_global_statistics_permission(user: User | None) -> bool:
    if user is None or not getattr(user, "is_authenticated", False):
        return False
    return getattr(user, "is_superuser", False) or user.has_perm(
        "paperless.view_global_statistics",
    )
```

This is a custom permission check for a non-model permission. `paperless.view_global_statistics` is not auto-generated by Django — it must be created explicitly. Check `src/paperless/models.py` for its definition.

The `getattr(user, "is_superuser", False)` pattern (rather than `user.is_superuser`) is defensive: the function accepts `User | None`, and an anonymous user object (`AnonymousUser`) doesn't have `is_superuser` as a standard attribute. The `getattr` defaults to `False` safely.

---

## Pitfall Checklist

- **`has_permission` vs. `has_object_permission`:** DRF calls `has_permission` first (model-level check); if it passes, calls `has_object_permission` (object-level check). A custom permission class that only overrides `has_object_permission` will never be called if `has_permission` fails (or vice versa).
- **`get_objects_for_user` caching:** django-guardian doesn't cache object permissions. Every call fetches from the DB. For list views with many objects, always use the bulk prefetch pattern (`BulkPermissionMixin`).
- **Anonymous user object permissions:** `request.user` for anonymous requests is an `AnonymousUser` instance, not `None`. It has `is_authenticated=False`. Always check `is_authenticated` before checking permissions.
- **`assign_perm` on unsaved objects:** django-guardian requires objects to have a primary key. If you call `assign_perm` before `instance.save()`, it fails. Always save first.
- **Token vs. session auth:** DRF processes authentication in order: token auth, then session auth. If both are enabled, a request with a valid token is authenticated as a specific user regardless of the active session. This allows "run as user X" workflows but can cause confusion in tests.
- **Ownership and group membership:** If a user is in a group that has permission on an object, `has_object_permission` returns `True` via `super()`. But if the user is also the owner of a different object without group permissions, the owner bypass only applies to their own objects.
- **Missing permission check on custom actions:** A custom `@action` method does not automatically inherit the viewset's `permission_classes`. Always verify that `self.check_permissions(request)` or `self.check_object_permissions(request, obj)` is called in custom actions.

---

## Drills

1. Open [src/documents/permissions.py](../../src/documents/permissions.py). The `PaperlessObjectPermissions.has_object_permission` returns `True` when `obj.owner is None`. Is this safe? Describe a scenario where this could be abused in a multi-user installation.

2. Find `get_objects_for_user_owner_aware` in [src/documents/permissions.py](../../src/documents/permissions.py). How is it different from django-guardian's built-in `get_objects_for_user`? What does "owner aware" add?

3. The bulk edit endpoint (`POST /api/bulk_edit/`) accepts a list of document IDs. Trace through the view to find where it verifies that the current user has permission to modify each document in the list. If this check is missing, what attack does it enable?

4. A new user is created via the API. Do they automatically have any document permissions? Trace through the user creation flow to find where initial permissions are assigned (or confirm that no initial permissions are assigned).

5. Find the `ShareLink` model. When a user creates a share link, who can access the linked document? Is there a rate limit or expiry? What prevents a user from sharing a document they don't own?
