# Testing Strategy

Understanding the test suite architecture before writing a single test is the difference between writing tests that catch bugs and writing tests that pass when the code is broken.

---

## The Test Infrastructure

The codebase uses pytest (not Django's `unittest.TestCase` exclusively). The configuration is in `pyproject.toml`:

```toml
# Excerpt from pyproject.toml (pytest 9 native [tool.pytest] table)
[tool.pytest]
minversion = "9.0"
pythonpath = [ "src" ]
strict_markers = true
testpaths = [ "src/documents/tests/", "src/paperless/tests/",
              "src/paperless_mail/tests/", "src/paperless_ai/tests" ]
addopts = [ "--pythonwarnings=all", "--cov", "--numprocesses=auto",
            "--maxprocesses=16", "--dist=loadscope", ... ]
DJANGO_SETTINGS_MODULE = "paperless.settings"

[tool.pytest_env]
PAPERLESS_CACHE_BACKEND = "django.core.cache.backends.locmem.LocMemCache"
PAPERLESS_CHANNELS_BACKEND = "channels.layers.InMemoryChannelLayer"
```

There is no separate test settings module: tests use `paperless.settings` and override it through environment variables injected by `pytest-env` (`[tool.pytest_env]`).

`pytest-randomly` is present only as a commented-out dependency, so test order is not randomized. Tests are still expected to be independent, because `pytest-xdist` (`--numprocesses=auto --dist=loadscope`) runs them in parallel worker processes by default.

`strict_markers = true` means any `@pytest.mark.X` marker must be pre-declared in the `markers` list (`live`, `nginx`, `gotenberg`, `tika`, `greenmail`, `date_parsing`, `management`, `search`, `api`). Undeclared markers fail immediately rather than silently passing.

---

## Test Categories and Coverage

**What is tested:**
- Consumer pipeline (unit and integration): `src/documents/tests/test_consumer.py`
- API endpoints (integration via `APIClient`): split across ~20 `src/documents/tests/test_api_*.py` files (e.g. `test_api_documents.py`, `test_api_bulk_edit.py`, `test_api_workflows.py`)
- Signal handlers: `src/documents/tests/test_consumer.py`, `test_task_signals.py`, `test_workflows.py`
- Permissions: `src/documents/tests/test_api_permissions.py` — auth boundary tests
- File handling: `src/documents/tests/test_file_handling.py`
- Matching algorithms: `src/documents/tests/test_matchables.py`
- Sanity checker: `src/documents/tests/test_sanity_check.py`
- Tasks: `src/documents/tests/test_tasks.py`

**What is deliberately undertested:**
- Frontend (Angular): Jest unit tests for service logic, Playwright for E2E — the Python test suite does not test Angular
- Celery task queue: most task tests mock the task execution, not the queue behavior
- Redis channel layer: WebSocket tests mock the channel layer
- Classifier training: training is tested against small fixture datasets, not real-world document distributions
- Audit log code paths: `AUDIT_LOG_ENABLED` defaults to true (`PAPERLESS_AUDIT_LOG_ENABLED`, `src/paperless/settings/__init__.py` ~line 1002), and a handful of tests target it with `@override_settings(AUDIT_LOG_ENABLED=True)` (e.g. `test_consumer.py`, `test_api_bulk_edit.py`). But `pyproject.toml`'s `[tool.coverage.report] exclude_also` drops every `if settings.AUDIT_LOG_ENABLED:` line from coverage, so gaps there are invisible in the report

**What is not tested at all:**
- Multi-process Granian behavior
- Network filesystem edge cases (NFS, CIFS)

---

## The Django Test Database

By default, pytest-django wraps each test in a transaction that is rolled back after the test. This means:
- Tests don't write to the real database
- Tests are isolated from each other (no leftover rows)
- `transaction.on_commit()` callbacks **do not run** — the transaction never commits

For tests that need `on_commit` callbacks to fire, use `@pytest.mark.django_db(transaction=True)`. This creates a real transaction that commits and is then cleaned up. It's significantly slower and should be used sparingly.

---

## The pytest-django `settings` Fixture

The `settings` fixture (from `pytest_django.fixtures.SettingsWrapper`) patches Django settings for the duration of a single test:

[src/documents/tests/conftest.py:53-61](../../src/documents/tests/conftest.py#L53-L61):
```python
@pytest.fixture()
def _media_settings(paperless_dirs: PaperlessDirs, settings) -> None:
    settings.MEDIA_ROOT = paperless_dirs.media
    settings.ORIGINALS_DIR = paperless_dirs.originals
    # ...
```

Settings changes are rolled back after the test. This is safe. However, it only patches the `settings` object — it does not reset module-level variables that were initialized from settings at import time. If a module does `ORIGINALS_DIR = settings.ORIGINALS_DIR` at import time, patching `settings.ORIGINALS_DIR` in a test does nothing to that module.

---

## The `paperless_dirs` / `_media_settings` Fixture Pattern

[src/documents/tests/conftest.py:38-61](../../src/documents/tests/conftest.py#L38-L61) — the standard test setup for any test that touches the file system:

1. `paperless_dirs` creates a `PaperlessDirs` struct pointing at `tmp_path` subdirectories
2. `_media_settings` patches Django settings to point at those temp dirs
3. Tests that depend on `_media_settings` (implicitly, via other fixtures) get a clean file system on each test

The `PaperlessDirs` struct uses `frozen=True, slots=True` — it's immutable and memory-efficient. The `slots=True` is a Python 3.10+ optimization that replaces `__dict__` with fixed slots, saving ~50 bytes per instance.

---

## The `sample_doc` Fixture

[src/documents/tests/conftest.py:65-95](../../src/documents/tests/conftest.py#L65-L95) — creates a `Document` model instance with real files in the temp directories. The checksums are hardcoded to match the actual sample files.

This fixture is used for tests that need to simulate a document that exists on disk. If you use `DocumentFactory()` alone (no `sample_doc`), the document has no files on disk — any code that tries to open the file will fail.

---

## `scope="session"` vs `scope="function"` Fixtures

The `samples_dir` fixture is `scope="session"` — the path to sample files is computed once per test session, not once per test. This is safe because the samples directory is read-only.

The `paperless_dirs` fixture is `scope="function"` (default) — each test gets its own temp directory. If it were `scope="session"`, test isolation would break: file writes from test A would be visible to test B.

The `faker_session_locale` and `faker_seed` fixtures are `scope="session"` — faker configuration is global. Setting them per-test would override the seed, breaking reproducibility.

---

## `@pytest.mark.django_db` Usage

Tests that hit the database must be marked with `@pytest.mark.django_db`. Without this marker, any DB access raises a `pytest.PytestUnraisableExceptionWarning` or fails immediately.

The marker has a `transaction=True` option for tests that need real commits. Almost all tests in this codebase use the default `transaction=False` (wrapped in a savepoint).

Class-based tests that inherit from `django.test.TestCase` get database access automatically without the marker.

---

## Mock Strategy

The test suite uses `unittest.mock.patch` extensively. The preferred pattern:

```python
with mock.patch("documents.consumer.magic.from_file") as mock_magic:
    mock_magic.return_value = "application/pdf"
    # ...
```

The important detail: patch the name where it's **used**, not where it's **defined**. `magic.from_file` is defined in the `python-magic` library, but it's used in `documents.consumer`. Patching `magic.from_file` would not work — you must patch `documents.consumer.magic.from_file`.

This is a systematic source of mock bugs. When a mock "doesn't work," verify you're patching the right import path.

---

## Test File Organization

Tests mirror the source structure:
- `src/documents/tests/test_consumer.py` → tests for `src/documents/consumer.py`
- `src/documents/tests/test_api_*.py` → tests for `src/documents/views.py`, one file per resource area
- `src/documents/tests/test_tasks.py` → tests for `src/documents/tasks.py`

Conftest files provide shared fixtures. There is no project-wide `src/conftest.py`; each app owns its own:
- `src/documents/tests/conftest.py` — document-specific fixtures (plus nested `search/` and `date_parsing/` conftests)
- `src/paperless/tests/conftest.py`, `src/paperless_mail/tests/conftest.py`, `src/paperless_ai/tests/conftest.py`

---

## Pitfall Checklist

- **`transaction.on_commit` not firing in tests:** Default `@pytest.mark.django_db` wraps everything in a savepoint that never commits. If your test asserts on behavior triggered by `on_commit`, use `transaction=True` or mock `transaction.on_commit`.
- **Patching the wrong import path:** Always patch where the name is used, not where it's defined. `mock.patch("documents.consumer.magic.from_file")` works; `mock.patch("magic.magic.from_file")` does not.
- **`scope="session"` fixture with mutable state:** A session-scoped fixture that creates mutable objects (files, DB rows) is shared across all tests. One test's mutation is visible to all subsequent tests. Only use `scope="session"` for immutable data.
- **`_media_settings` without `paperless_dirs`:** The `_media_settings` fixture depends on `paperless_dirs`. If you add `_media_settings` as a test dependency, pytest resolves `paperless_dirs` automatically. But if you use `settings.ORIGINALS_DIR` directly in a test without `_media_settings`, the path points at the production media directory (wherever `settings.py` defaults it), which may not exist in the test environment.
- **`DocumentFactory()` without files:** `DocumentFactory()` creates a DB row but no files on disk. Code that opens `document.source_path` will raise `FileNotFoundError`. Use `sample_doc` when you need a document with real files.
- **Testing implementation, not behavior:** A test that asserts `mock_save.call_count == 2` is testing that `save()` is called twice — an implementation detail. If you refactor to a single `save()` call, the test fails even if the behavior is correct. Test observable outputs (DB state, file system state, return values), not internal call patterns.
- **Audit log invisible to coverage:** Code paths guarded by `if settings.AUDIT_LOG_ENABLED:` are excluded from the coverage report via `exclude_also`, so a missing test will not show up as a coverage drop. If you add audit-log-dependent logic, add an explicit test with `@override_settings(AUDIT_LOG_ENABLED=True)` (the pattern `test_consumer.py` already uses).
- **Django test transaction isolation vs. Celery:** If a test dispatches a real Celery task (not mocked), the task runs in a separate process that opens its own DB connection. That connection does not see the test's uncommitted transaction. Always mock Celery tasks in tests unless you're writing a true integration test with `transaction=True`.

---

## Drills

1. Find a test in `test_consumer.py` that uses `mock.patch`. Verify the patch path: is it patching the name where it's used (in `documents.consumer`) or where it's defined? Would the test still pass if you used the wrong path?

2. The `sample_doc` fixture has hardcoded checksums. What happens if the sample PDF files are replaced with updated versions? What would break, and how would you fix it?

3. Find a test that uses `@pytest.mark.django_db(transaction=True)`. What behavior does it test that would fail with the default `transaction=False`?

4. Write the pytest fixture that creates a `ConsumableDocument` pointing at `paperless_dirs.originals / "test.pdf"`, without a real file. What happens when `ConsumableDocument.__post_init__` runs? What would you need to mock?
