# Writing Tests Here — 7 Recipes

Commands __inferred__. Backend: `uv run pytest <path> -k <expr>`; frontend: `cd src-ui && pnpm test -- --testPathPattern=<pattern>`. Skim two real files first to absorb house style: [test_api_documents.py](../../../src/documents/tests/test_api_documents.py) and any `rest/*.spec.ts`.

## Recipe 1: Happy-path API test (list endpoint)

Pattern from the existing suite: `APITestCase`-style class, create objects via [factories.py](../../../src/documents/tests/factories.py) or direct ORM, authenticate, GET, assert status + payload shape.

```python
# Illustrative fake code: not from this repo — shape of a new test in test_api_documents.py
def test_list_includes_page_count(self):
    doc = DocumentFactory(page_count=3, checksum="A")
    self.client.force_authenticate(self.user)
    resp = self.client.get("/api/documents/")
    assert resp.status_code == 200
    assert resp.data["results"][0]["page_count"] == 3
```

Run: `uv run pytest src/documents/tests/test_api_documents.py -k page_count` __inferred__.

## Recipe 2: Validation failure

Target a serializer rule, assert 400 + the error key. Example target: ASN above `0xFF_FF_FF_FF` on update ([models.py#L294-L310](../../../src/documents/models.py#L294-L310) validators). Assert the response body names `archive_serial_number` — error *shape* is contract too.

## Recipe 3: Permission failure (the two-user test)

House pattern in [test_api_permissions.py](../../../src/documents/tests/test_api_permissions.py): owner creates; other user (authenticated, non-superuser) must get 404-or-403 on detail **and** absence from list. Always assert both — detail checks and list filtering are separate mechanisms ([03-.../03](../../03-architecture-and-patterns/03-validation-auth-and-permissions.md)). Add the grant via `set_permissions_for_object` and assert access flips.

## Recipe 4: Cross-user leak via aggregates

The subtle one: user B's tag `document_count` must not count user A's private documents. Exercise [permissions.py#L223-L255](../../../src/documents/permissions.py#L223-L255) through `GET /api/tags/`. If you write only one permission test in your life, make it this genre — leaks through counts/suggestions are what reviewers miss.

## Recipe 5: Async side effect (Celery)

Two idioms: (a) call the task function directly (`consume_file` is importable — most consumer tests do this with sample files from [tests/samples/](../../../src/documents/tests/samples)); (b) assert the *enqueue* from the view with `mock.patch("documents.views.consume_file.apply_async")` and check kwargs (`ConsumableDocument`, overrides, headers). Don't run a real broker in unit tests.

## Recipe 6: Cache invalidation

Target [caching.py](../../../src/documents/caching.py): warm `set_suggestions_cache`, mutate the document, assert `get_suggestion_cache` returns None after `clear_document_caches` ([caching.py#L336](../../../src/documents/caching.py#L336-L346)). Cache tests assert the *invalidation*, not the caching — stale is the bug, hit-rate is an optimization.

## Recipe 7: Frontend service contract

```typescript
// Illustrative fake code: not from this repo — shape of a spec beside document.service.ts
it('busts the list cache on create', () => {
  service.listAll().subscribe()
  httpMock.expectOne(req => req.url.endsWith('/documents/')).flush({ results: [] })
  service.create({ id: null, title: 't' } as any).subscribe()
  httpMock.expectOne(req => req.method === 'POST').flush({})
  service.listAll().subscribe()          // must refetch — cache was cleared
  httpMock.expectOne(req => req.method === 'GET')
})
```

Run: `pnpm test -- --testPathPattern=abstract-paperless-service` __inferred__.

## Self-grade for any test you write

Basic: passes and fails when it should (mutate the code to check!). Solid: asserts contract not implementation; uses builders; no sleeps. Strong: includes the deny/negative path, controls time if time matters, and its name reads as a specification sentence.
