# Code Review Mindset

Review in layers:

1. Does it work?
2. Is it correct for all users, permissions, and failure modes?
3. Will it stay correct as the repo evolves?
4. Does it fit existing patterns?
5. Is it kind to future maintainers?

## Repo-Specific Checklist

- API route added? Check [`src/paperless/urls.py`](../../../src/paperless/urls.py#L70-L90), serializer, permission class, filter backend, tests.
- Document visibility involved? Check owner/grant/unowned semantics in [`permissions.py`](../../../src/documents/permissions.py#L28-L52).
- Search involved? Check index update and permission filter in [`_query.py`](../../../src/documents/search/_query.py#L416-L442).
- Async involved? Check task id, progress, retry/idempotency, and user-visible failure.
- File involved? Check MIME, path sanitization, scratch cleanup, archive/original consistency.
- Mail/OAuth involved? Check secrets, token refresh, provider-specific behavior, processed-mail idempotency.
- Frontend involved? Check service URL tests and route guards.
- Compatibility involved? Check v9/deprecated behavior in [`TasksViewSet`](../../../src/documents/views.py#L4076-L4141).

## Good Review Comments

> I think this endpoint needs to scope the document ids through the same permission-aware queryset used by `DocumentViewSet`. Otherwise a user could export metadata for a document they know the id of but cannot view.

> This serializer change adds a related field. Could you update the view queryset or add a query-count test? The current list queryset prefetches fields deliberately to avoid N+1 behavior.

> The webhook call needs a timeout and should use the existing URL validation path. This is both reliability and SSRF-sensitive.

## Drill

Take a fake PR from the review katas. Write one blocking comment, one important comment, and one optional comment. Strong comments name file/line, impact, and a concrete fix path.
