# Module 01 — Language and Runtime Core

**Week 1–2 | Prerequisites: basic Python familiarity**

This module covers the language-level foundation that everything else depends on. A junior with shaky language fundamentals can memorize Django patterns without understanding them; they make the same class of mistake repeatedly because they don't have a reliable mental model for what the interpreter does.

This codebase is primarily Python 3.11+ on the backend and TypeScript 5.9 on the frontend. Both are covered here. The Python section is heavier because the backend is where the complex processing lives. The TypeScript section focuses on the advanced type system features that make the Angular codebase's patterns legible.

---

## Files in This Module

| File | Topic |
|---|---|
| [01-mental-model.md](01-mental-model.md) | Python's name/object model, mutability, equality, closures, the import system |
| [02-concurrency-and-io.md](02-concurrency-and-io.md) | Celery's task model, Django Channels, asyncio vs. Celery, the signed-pickle protocol |
| [03-modules-and-tooling.md](03-modules-and-tooling.md) | uv, pyproject.toml, pnpm, ruff, mypy, how the build produces the deployable artifact |
| [04-type-system-essentials.md](04-type-system-essentials.md) | Python type hints, TypedDict, dataclasses, mypy integration with django-stubs |
| [05-type-system-power-tools.md](05-type-system-power-tools.md) | TypeScript conditional/mapped types, `infer`, branded types, `satisfies` — all from the Angular codebase |
| [exercises.md](exercises.md) | Predict-then-run drills, self-grading rubrics |

---

## What This Module Is Not

This module does not teach you to write Python from scratch. If you need that, do a Python basics course first and come back. This module teaches you to *read production Python like a senior* — to see `from __future__ import annotations` and know why it's there, to read a `dataclass` field with `init=False` and know what `__post_init__` is doing, to see `StrEnum` and know what it guarantees that a plain class of string constants doesn't.

Similarly for TypeScript: this module does not teach TypeScript basics. It teaches the intermediate-to-advanced features that make large Angular codebases legible.

---

## Why Both Languages?

You will spend your time mostly in one layer at a time. But understanding the type-level contracts that the Python backend exposes helps you read the Angular frontend service code more critically, and vice versa. A `Document` interface in TypeScript is a partial reflection of the Django `Document` model — knowing both helps you catch bugs at the boundary.
