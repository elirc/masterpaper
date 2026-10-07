# Writing Tests Here

This file is a practical guide for writing new tests in this specific codebase. It covers the available fixtures, factories, and the patterns the existing tests follow.

---

## Factory Boy Factories

[src/documents/tests/factories.py](../../src/documents/tests/factories.py) provides Factory Boy factories for the main models:

| Factory | Model | Key customizable fields |
|---|---|---|
| `DocumentFactory` | `Document` | `title`, `checksum`, `content`, `correspondent`, `document_type` |
| `CorrespondentFactory` | `Correspondent` | `name`, `match`, `matching_algorithm` |
| `DocumentTypeFactory` | `DocumentType` | `name`, `match` |
| `TagFactory` | `Tag` | `name`, `is_inbox_tag` |
| `UserFactory` | `User` | `username`, Params: `superuser`, `staff` |
| `PaperlessTaskFactory` | `PaperlessTask` | `task_id`, `task_type`, `status` |

**Creating instances:**
```python
# Default values
doc = DocumentFactory()

# Custom values (keyword arguments override defaults)
doc = DocumentFactory(title="Invoice #42", content="...")

# Batch creation
docs = DocumentFactory.create_batch(10)

# Using traits (for UserFactory)
admin = UserFactory(superuser=True)
```

Factories call `Model.objects.create()`. The objects are committed to the test database and cleaned up after the test by the test runner's rollback.

---

## Fixture Reference

From `src/documents/tests/conftest.py`:

**`paperless_dirs`** — `PaperlessDirs` with `.originals`, `.archive`, `.thumbnails`, `.media` pointing at `tmp_path`. Must be used with `_media_settings`.

**`_media_settings`** — patches Django settings to point at temp dirs. Use as an implicit dependency: `def test_foo(_media_settings, ...):`. Has no return value.

**`sample_doc`** — a `Document` instance with real files copied into temp dirs. Depends on `_media_settings` automatically.

**`admin_client`** — DRF `APIClient` force-authenticated as a superuser, with `Accept: application/json; version=10` header set.

**`user_client`** — DRF `APIClient` force-authenticated as `regular_user`, v10 header.

**`v9_client`** — superuser client with `Accept: application/json; version=9` header.

**`rest_api_client`** — unauthenticated `APIClient`. Use when testing 401/403 responses.

**`regular_user`** — an unprivileged `User` instance. Use for permission boundary tests.

---

## Writing an API Test

```python
import pytest
from django.urls import reverse

from documents.tests.factories import DocumentFactory, CorrespondentFactory


@pytest.mark.django_db
def test_document_list_returns_only_owned_documents(user_client, regular_user):
    # Document owned by regular_user
    owned = DocumentFactory(owner=regular_user)
    # Document owned by nobody (default: owner=None means visible to all admins,
    # but not necessarily to regular_user — check the permission logic)
    other = DocumentFactory()

    url = reverse("api:document-list")
    response = user_client.get(url)

    assert response.status_code == 200
    ids = [d["id"] for d in response.data["results"]]
    assert owned.pk in ids
```

Key patterns:
- `reverse("api:document-list")` — use the router-generated name, not a hardcoded URL
- Assert the HTTP status code before inspecting the body
- Use factory-created objects rather than hardcoded PKs

---

## Writing a Consumer Test

Consumer tests require the file system to be in the right state. The pattern from `test_consumer.py`:

```python
import pytest
from pathlib import Path
from unittest import mock

from documents.consumer import ConsumerPlugin
from documents.data_models import ConsumableDocument, DocumentMetadataOverrides, DocumentSource


@pytest.mark.django_db
def test_consumer_creates_document_with_title(_media_settings, paperless_dirs):
    # Place a file in the originals directory
    test_file = paperless_dirs.originals / "test.pdf"
    test_file.write_bytes(b"%PDF-1.4 test")  # minimal valid-ish PDF bytes

    input_doc = ConsumableDocument(
        source=DocumentSource.ApiUpload,
        original_file=test_file,
    )
    overrides = DocumentMetadataOverrides(title="Forced Title")

    # Patch the parser so we don't need a real OCR engine
    with mock.patch("documents.consumer.get_parser_registry") as mock_reg:
        mock_parser = mock.MagicMock()
        mock_parser.get_content.return_value = "test content"
        # ...configure mock parser as needed
        pass
```

For full consumption pipeline tests, look at the `GetConsumerMixin` in `src/documents/tests/utils.py` — it provides a helper that constructs a properly configured `ConsumerPlugin` for use in tests.

---

## Testing Permissions

The pattern for testing that a non-owner cannot access a resource:

```python
@pytest.mark.django_db
def test_non_owner_cannot_view_document(user_client, regular_user):
    # Document owned by a different user (admin_user is created by a separate fixture)
    from documents.tests.factories import UserFactory, DocumentFactory
    other_user = UserFactory()
    doc = DocumentFactory(owner=other_user)

    url = reverse("api:document-detail", kwargs={"pk": doc.pk})
    response = user_client.get(url)

    assert response.status_code == 404  # not 403 — avoids leaking that the doc exists
```

Note: The correct response for a permission failure on a detail endpoint is `404`, not `403`. Returning `403` tells an attacker the document exists; `404` doesn't. This is the IDOR defense from Module 03.

---

## Testing Signal Handlers

Signal handlers are called implicitly. Testing them directly:

```python
@pytest.mark.django_db
def test_set_correspondent_assigns_matching_correspondent(_media_settings):
    from documents.models import Correspondent
    from documents.signals.handlers import set_correspondent
    from documents.tests.factories import DocumentFactory

    c = Correspondent.objects.create(
        name="ACME Corp",
        match="acme",
        matching_algorithm=Correspondent.MATCH_LITERAL,
    )
    doc = DocumentFactory(content="invoice from acme corp 2024")

    result = set_correspondent(
        sender=None,
        document=doc,
        classifier=None,
    )

    assert result == c
    doc.refresh_from_db()
    assert doc.correspondent == c
```

Calling the handler directly (not through a signal) makes the test faster and more focused. The handler's behavior is independent of how it's connected to the signal.

---

## Testing Celery Tasks

Tasks should be called synchronously in tests (not dispatched to a broker):

```python
@pytest.mark.django_db
def test_consume_file_task_creates_document(_media_settings, paperless_dirs):
    from documents.tasks import consume_file
    from documents.data_models import ConsumableDocument, DocumentMetadataOverrides, DocumentSource

    test_file = paperless_dirs.originals / "test.pdf"
    # ...set up file...

    input_doc = ConsumableDocument(
        source=DocumentSource.ConsumeFolder,
        original_file=test_file,
    )

    # Call the task function directly (synchronous)
    result = consume_file(input_doc=input_doc, overrides=DocumentMetadataOverrides())
    assert "document_id" in result
```

`@shared_task(bind=True)` tasks receive `self` (the task instance) as the first argument. When calling directly, use `consume_file(input_doc=..., overrides=...)` — the `self` is injected by Celery's machinery and not needed for direct calls.

---

## `override_settings` for Feature Flags

```python
from django.test import override_settings

@pytest.mark.django_db
@override_settings(AUDIT_LOG_ENABLED=True)
def test_audit_log_records_document_creation():
    # audit log signals are registered at import time, so this won't work
    # as-is. See Module 04's note on conditional imports.
    pass
```

`@override_settings(AUDIT_LOG_ENABLED=True)` patches the settings value, but the audit log signals are registered at module import time based on `settings.AUDIT_LOG_ENABLED` (`auditlog.register(...)` calls near the end of `src/documents/models.py`, ~line 1230), and the `auditlog` app/middleware are appended to `INSTALLED_APPS`/`MIDDLEWARE` at settings load. The conditional import has already run by the time the test starts.

> **Status 2026-10-06:** in this snapshot the flag defaults to **on** (`get_bool_from_env("PAPERLESS_AUDIT_LOG_ENABLED", "true")`) and `[tool.pytest_env]` does not override it, so registration has already happened in a normal test run. `override_settings(AUDIT_LOG_ENABLED=True)` is therefore enough for the *runtime* branches (e.g. the version-history `LogEntry` in `consumer.py`), and existing tests in `test_consumer.py` and `test_api_bulk_edit.py` do exactly that. The import-time trap bites in the opposite direction: `override_settings(AUDIT_LOG_ENABLED=False)` does not unregister the models.

To test audit log behavior, you need to either:
1. Rely on the default: `AUDIT_LOG_ENABLED` comes from `PAPERLESS_AUDIT_LOG_ENABLED` and defaults to `"true"` (`src/paperless/settings/__init__.py`, ~line 1002). There is no separate test-settings module; pytest uses `DJANGO_SETTINGS_MODULE = "paperless.settings"` plus env vars from `[tool.pytest_env]` in `pyproject.toml`, so add `PAPERLESS_AUDIT_LOG_ENABLED` there only if you need to flip it for the whole run
2. Manually register the auditlog signals in a test fixture using `auditlog.register(Model)` / `auditlog.unregister(Model)`

This is the practical implication of the conditional import pattern described in Module 04.

---

## Pitfall Checklist

- **Forgetting `@pytest.mark.django_db`:** Tests that access the database without this marker raise an error. The error message is clear; just add the marker.
- **`DocumentFactory` without `_media_settings`:** The factory creates a DB row. If you then call any code that opens the document file, it will fail because the file doesn't exist. Ensure `_media_settings` is in scope for any test that exercises file I/O.
- **Shared mutable state in session fixtures:** If you add a `scope="session"` fixture that creates a document, every test in the session shares that document's PK. Tests that assume a fresh DB won't find what they expect.
- **`mock.patch` context manager vs. decorator:** Both work. The decorator form (`@mock.patch(...)`) passes the mock as an argument; the context manager form assigns it to a variable. Use the context manager when you need to inspect the mock before the function returns (e.g., checking `assert mock_fn.call_count == 1` inside the test body).
- **`force_authenticate` vs. `login`:** DRF's `force_authenticate(user=...)` bypasses all authentication middleware and directly sets the request user. `client.login(username=..., password=...)` uses the real authentication stack. Use `force_authenticate` in unit tests (faster, no password hashing); use `login` only when you're specifically testing authentication behavior.
- **Testing the wrong level of abstraction:** A test for `set_correspondent` should test that the correct correspondent is assigned (behavior), not that `mock_classifier.predict.return_value` was called with specific arguments (implementation). If the classifier interface changes, the behavior test still passes; the implementation test fails.
- **Hardcoded PKs in assertions:** `assert response.data["id"] == 1` fails if the test database auto-assigns a different PK. Use `assert response.data["id"] == doc.pk` instead.

---

## Drills

1. Write a test that verifies `PaperlessObjectPermissions.has_object_permission()` returns `True` when the request user is the document's owner and `False` when they are not. Do this without using the API client — call the permission class directly.

2. The `_media_settings` fixture patches settings. If the consumer reads `settings.ORIGINALS_DIR` at function call time (not at module import time), the patch works. Find a module that reads a settings value at import time. What would break if you tried to patch it in a test?

3. Write a test for `DocumentMetadataOverrides.update()` that verifies the merge behavior for `tag_ids`: merging `[1, 2]` with `[2, 3]` should yield `[1, 2, 3]` (deduplicated). This test needs no database, no fixtures — it's a pure unit test.

4. The `admin_client` fixture sets `HTTP_ACCEPT="application/json; version=10"`. Find a test that uses `v9_client`. What API behavior differs between v9 and v10? Write a test that verifies the version difference.
