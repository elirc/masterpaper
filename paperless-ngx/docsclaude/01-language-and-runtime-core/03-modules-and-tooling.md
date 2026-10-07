# Modules, Tooling, and the Build

**Reference:** [uv docs](https://docs.astral.sh/uv/), [pnpm docs](https://pnpm.io/), [ruff docs](https://docs.astral.sh/ruff/)

This file is about reading the project's package and tooling files as a senior would: not "what do I run" but "what guarantees does this configuration make, and what happens when those guarantees are violated."

---

## The Python Side: uv and pyproject.toml

### uv Replaces pip, venv, and pip-tools

`uv` is a fast Python package manager that handles dependency resolution, virtual environments, and lock files in a single tool. It is a drop-in replacement for `pip install`, `python -m venv`, and `pip-compile`.

The lock file is `uv.lock`. It records the exact resolved versions of every dependency, including transitive ones. When you run `uv sync`, you get exactly the versions in the lock file — reproducible across machines and time.

**What the lock file guarantees:** Every developer and every CI run installs the same packages. What it does not guarantee: that those packages have not been tampered with since they were published. For that, you need a mirror or hash pinning, which `uv.lock` does provide via `sha256` entries.

### Reading pyproject.toml Like a Senior

[pyproject.toml](../../pyproject.toml) has several sections worth reading carefully:

**`requires-python = ">=3.11"`** — This is a hard constraint. `StrEnum` (used in `consumer.py`) requires 3.11. The `tomllib` standard library module (used internally by uv and ruff) requires 3.11. If you try to run on 3.10, you will get cryptic `ImportError`s rather than a clean "wrong version" message.

**Dependency groups:**
```toml
[dependency-groups]
dev = [
  { include-group = "docs" },
  { include-group = "lint" },
  { include-group = "testing" },
]
```
The comment at the top of `[project]` says:
```toml
# TODO: Move certain things to groups and then utilize that further
# This will allow testing to not install a webserver, mysql, etc
```
This is load-bearing context: the codebase installs *everything* into one environment right now. The consequence is that the testing environment includes production server dependencies (Granian, mysql client) even though tests don't use them. This inflates Docker image build time and test environment setup time.

**Optional dependencies:**
```toml
[project.optional-dependencies]
mariadb = ["mysqlclient~=2.2.7"]
postgres = ["psycopg[c,pool]==3.3", ...]
webserver = ["granian[uvloop]~=2.7.0"]
```
These are installed with `uv sync --extra postgres`. The production Docker image installs all extras. Tests run without them by default, using SQLite.

**`tool.uv.sources` for platform-specific wheels:**
```toml
psycopg-c = [
  { url = "https://github.com/paperless-ngx/builder/releases/download/...", 
    marker = "sys_platform == 'linux' and platform_machine == 'x86_64'" },
]
torch = [{ index = "pytorch-cpu" }]
```
`psycopg-c` is a compiled C extension for PostgreSQL. The project builds its own wheels to avoid the long compile time in Docker. `torch` is pulled from PyTorch's CPU wheel index, not PyPI, because PyPI's torch includes CUDA support and is ~2GB; the CPU-only wheel is ~200MB. These choices are in `uv.sources` precisely so that developers on macOS or Windows (not in the Docker image) get the right packages automatically.

---

## The Python Import System

Python's import system resolves module names to files. When you write `from documents.models import Document`, Python looks for `documents/models.py` in the directories listed in `sys.path`. Django's test runner and `manage.py` both set `sys.path` to include `src/`, which is why you can write `from documents.models import Document` without `from src.documents.models import Document`.

**Circular imports** are Python's most common large-codebase problem. They occur when module A imports from module B, and module B imports from module A. Python handles this by only partially executing a module the second time it's imported. The result is `ImportError: cannot import name 'X'` where `X` is defined but not yet executed.

Paperless-ngx uses `TYPE_CHECKING` blocks to break circular imports at the type level:

```python
from typing import TYPE_CHECKING
if TYPE_CHECKING:
    from documents.classifier import DocumentClassifier
```

`TYPE_CHECKING` is `False` at runtime, so the import never executes. mypy and pyright see the import and use it for type-checking. This allows `DocumentClassifier` to appear in type annotations in files that would otherwise create circular imports.

> **Senior aside:** *`from __future__ import annotations` combined with `TYPE_CHECKING` is the standard pattern for breaking circular imports cleanly. Without `from __future__ import annotations`, you'd need string-quoted annotations (`"DocumentClassifier"`) everywhere, which is uglier and less IDE-friendly. The combination is found throughout this codebase and is the idiomatic Python 3.11+ approach.*

---

## ruff: Linter and Formatter

ruff replaces flake8, isort, and black. It is configured in `pyproject.toml` under `[tool.ruff]`.

The `extend-select` section enables extra rule sets:
- `DJ` — Django-specific rules (e.g., `DJ001` warns about `CharField(null=True)`, which is ignored here)
- `FBT` — boolean-trap rules (catches `def f(flag: bool)` — use keyword-only arguments instead)
- `TC` — type-checking import rules (enforces `TYPE_CHECKING` blocks for runtime-unneeded imports)
- `PTH` — enforces `pathlib.Path` over `os.path`

The `per-file-ignores` for migrations (`E501`, `SIM`) are pragmatic: auto-generated migration files have long lines and verbose patterns that ruff can't simplify without breaking the Django migration system.

---

## The Frontend Side: pnpm

[src-ui/package.json](../../src-ui/package.json) specifies `"packageManager": "pnpm@10.17.1"`. The `preinstall` script runs `npx only-allow pnpm` — if you try `npm install` or `yarn`, it exits with an error. This enforces the pnpm lockfile and prevents the "works on my machine" problem from npm's non-deterministic install behavior.

pnpm stores packages in a content-addressable store and hard-links them into `node_modules`. This means if two projects depend on lodash@4.17.21, there is one copy on disk, linked into both. The `pnpm-lock.yaml` records exact resolved versions.

**The Angular build:**

```json
"build": "ng build",
"test": "ng test --no-watch --coverage"
```

`ng build` invokes the Angular CLI, which uses webpack (with the custom webpack config at `extra-webpack.config.ts`) to bundle the app. The output goes to `src-ui/dist/`. For the production Docker image, this output is copied into the Django static files directory.

---

## How the Build Produces the Deployable Artifact

The Docker image (`Dockerfile` in the root) is the deployable artifact. The high-level steps:

1. Install Python deps with `uv sync`
2. Install Node deps with `pnpm install`
3. Build Angular with `pnpm run build`
4. Copy Angular output to the Django staticfiles directory
5. Run `python manage.py collectstatic` to gather static files under `STATIC_ROOT`
6. Start Granian (ASGI server) for the Django app
7. Start Celery worker(s) separately (separate process)
8. Start Celery Beat separately (separate process)

In development, `python manage.py runserver` serves the Django app, and `pnpm run start` serves the Angular dev server with proxy to Django. In production, Granian serves both via Django's `whitenoise` static file middleware.

---

## Pitfall Checklist

- **Mixing pip and uv:** Running `pip install something` in the same virtual environment as uv breaks the lock file. Use `uv add` to add dependencies, which updates both `pyproject.toml` and `uv.lock`.
- **`uv sync` vs. `uv install`:** `uv sync` installs exactly what's in the lock file. `uv install` resolves fresh and may change the lock file. Always use `uv sync` in CI.
- **Forgetting `--extra` in uv sync:** If you run `uv sync` without `--extra postgres`, psycopg is not installed. The Django app will fail at startup with `ImproperlyConfigured: 'django.db.backends.postgresql'`.
- **pnpm node_modules not populated after clone:** Run `pnpm install` in `src-ui/` before running `ng serve`. The lockfile is committed but `node_modules` is gitignored.
- **ruff's `fix = true`:** In `pyproject.toml`, `fix = true` means ruff auto-fixes linting issues when run. If you run ruff in CI, you'll get unexpected file changes unless you explicitly pass `--no-fix`. Check the CI configuration.
- **Circular imports and `TYPE_CHECKING`:** Adding a new import for a type annotation may create a circular import. Always use `TYPE_CHECKING` guards for annotations that are only needed at check time.
- **Django's `INSTALLED_APPS` order:** Django processes `INSTALLED_APPS` in order for signal connections and migration dependencies. Adding a new app in the wrong position can cause `AppRegistryNotReady` errors.
- **pnpm workspaces (not used here):** This repo does not use pnpm workspaces — `src-ui` is a standalone package. If you add a shared package, you'd need to restructure.
- **`ng build` vs. `ng build --configuration production`:** Development builds include source maps and skip tree-shaking. Production builds minify and tree-shake. The deployed Docker image should always be built with `--configuration production`.
- **uv Python version mismatch:** `uv` can manage Python versions. If your system Python is 3.10 but `pyproject.toml` requires 3.11, `uv sync` will fail or automatically download 3.11. Know which Python `uv` is using before debugging import errors.

---

## Drills

1. Open [pyproject.toml](../../pyproject.toml). Find the `torch` dependency. Why is it pulled from a custom index (`pytorch-cpu`)? What would happen if you removed the `[tool.uv.sources]` entry and ran `uv sync`? (Think about size, not just function.)

2. Find all uses of `TYPE_CHECKING` in `src/documents/`. For each one, identify the circular import it prevents. Draw the dependency graph for three of them.

3. Open [src/paperless/settings/__init__.py](../../src/paperless/settings/__init__.py). The `OMP_THREAD_LIMIT` is set to `"1"` via `os.environ`. Why does this need to be set before the Django app starts rather than as a setting in `pyproject.toml`? (Hint: what reads `OMP_THREAD_LIMIT`?)

4. Run `ruff check src/documents/models.py --select ALL` (if ruff is installed). Compare the output to what CI actually runs. Which rules are disabled and why?

5. The `pnpm preinstall` script runs `npx only-allow pnpm`. What does `npx` do here (it's running a package without installing it globally)? Why is this enforcement at the `preinstall` hook rather than just documentation?
