# Python Mental Model

**Reference:** [Python Data Model](https://docs.python.org/3/reference/datamodel.html) — read "Objects, values and types" before this file.

Python's runtime has one core rule: everything is an object, and names are references to objects, not containers for values. Every subtle bug involving mutability, equality, and unexpected sharing comes back to this rule. Until it is automatic, you will be surprised by bugs that experienced Python engineers see immediately.

---

## Names vs. Objects

In Python, a name is a binding — a pointer. Assignment does not copy a value.

```python
# Illustrative — not from the repo
a = [1, 2, 3]
b = a        # b and a point to the same list
b.append(4)
print(a)     # [1, 2, 3, 4]  — not a surprise once the model is clear
```

This matters in the codebase because `DocumentMetadataOverrides` is passed between plugins, and its `update()` method mutates `self` in place. Read [src/documents/data_models.py:38-99](../../src/documents/data_models.py#L38-L99):

```python
def update(self, other: "DocumentMetadataOverrides") -> "DocumentMetadataOverrides":
    if self.tag_ids is None:
        self.tag_ids = other.tag_ids
    elif other.tag_ids is not None:
        self.tag_ids.extend(other.tag_ids)
        self.tag_ids = list(set(self.tag_ids))
```

If you wrote `self.tag_ids = other.tag_ids` without the `list(set(...))` copy, you would share the same list object between both `self` and `other`. Extending one would extend both. The `.extend()` + `list(set(...))` pattern creates a new list, severing the shared reference. This is a deliberate choice — notice it, because forgetting it is a common bug.

> **Senior aside:** *Python's aliasing behavior is most dangerous in default argument values. `def f(x=[])` creates one list object shared across all calls. `DocumentMetadataOverrides` uses `None` as defaults for all list fields precisely to avoid this. The pattern `if field is None: field = []` is the standard idiom.*

---

## Equality vs. Identity

`==` calls `__eq__`; `is` checks object identity (same memory address). For most objects, `x == y` does not imply `x is y`.

```python
# Illustrative — not from the repo
a = Path("/tmp/foo")
b = Path("/tmp/foo")
a == b    # True  — same path value
a is b    # False — two distinct objects
```

Django's ORM relies on `__eq__` for model instances: two `Document` objects with the same primary key are equal even if fetched separately. This is the correct behavior for most comparisons, but `is` checks on model instances are always wrong.

---

## Closures and Late Binding

Python closures capture the variable, not the value at the time of closure creation. This is the source of one of the most common Python bugs:

```python
# Illustrative — not from the repo
funcs = [lambda: i for i in range(3)]
[f() for f in funcs]   # [2, 2, 2], not [0, 1, 2]
```

All three lambdas close over the same `i`, which ends at `2`. The fix is `lambda i=i: i` — binding the current value as a default argument.

In paperless-ngx, this pattern surfaces in signal handler wiring in [src/documents/signals/__init__.py](../../src/documents/signals/__init__.py). Signal receivers use explicit `sender=` and named function references rather than lambdas, which sidesteps this entirely.

---

## StrEnum and Invariant Encoding

[src/documents/consumer.py:103-122](../../src/documents/consumer.py#L103-L122) defines `ConsumerStatusShortMessage`:

```python
class ConsumerStatusShortMessage(StrEnum):
    DOCUMENT_ALREADY_EXISTS = "document_already_exists"
    DOCUMENT_ALREADY_EXISTS_IN_TRASH = "document_already_exists_in_trash"
    ...
    FINISHED = "finished"
    FAILED = "failed"
```

`StrEnum` (Python 3.11+) means each member is both a string and an enum member. `ConsumerStatusShortMessage.FINISHED == "finished"` is `True`. You can pass a `ConsumerStatusShortMessage` anywhere a string is expected.

The key invariant: by using an enum, all valid short message values are enumerated at the type level. If you add a new message, you must add it to the enum. A bare string `"new_thing"` passed where `ConsumerStatusShortMessage` is expected causes a type error at mypy time, not a runtime error.

Compare to the alternative — a module-level dict of string constants — which gives no such guarantee and allows silent typos.

---

## Dataclasses and `__post_init__`

[src/documents/data_models.py:162-187](../../src/documents/data_models.py#L162-L187) defines `ConsumableDocument`:

```python
@dataclasses.dataclass
class ConsumableDocument:
    source: DocumentSource
    original_file: Path
    root_document_id: int | None = None
    original_path: Path | None = None
    mailrule_id: int | None = None
    mime_type: str = dataclasses.field(init=False, default=None)

    def __post_init__(self) -> None:
        self.original_file = Path(self.original_file).resolve()
        self.mime_type = magic.from_file(self.original_file, mime=True)
```

`field(init=False, default=None)` tells the dataclass not to accept `mime_type` as a constructor argument. `__post_init__` runs immediately after `__init__`, setting it from the actual file. This enforces the invariant that `mime_type` is always derived from the file rather than being passed in by the caller.

The comment says "this function isn't called when the object is unpickled" — Celery uses pickle serialization, so when a task is deserialized, `__post_init__` does not run. The MIME type was detected when the object was first created and is stored in the pickle. This is correct but non-obvious; the comment is load-bearing.

> **Senior aside:** *Dataclasses are not a replacement for Django models or Pydantic. They provide struct-like value holders with no validation, serialization, or database integration. The right use case is what you see here: a bag of data passed between processing stages where the contract is defined by the code, not the framework.*

---

## The Import System and `from __future__ import annotations`

Many files start with:
```python
from __future__ import annotations
```

This makes all annotations strings (forward references) instead of evaluated expressions. Before PEP 563 was standard, you couldn't write `def f(x: "MyClass")` without quotes when `MyClass` was defined later in the same file, or in a circular import chain. With `from __future__ import annotations`, all annotations are implicitly strings and evaluated lazily.

This is why [src/documents/data_models.py:38](../../src/documents/data_models.py#L38) can have `def update(self, other: "DocumentMetadataOverrides")` — without the import at the top, this would need the quotes. With it, it works either way. The quotes are kept here for clarity, but they're redundant.

The practical consequence for debugging: if you add `from __future__ import annotations` to a file that did runtime annotation inspection (e.g., `get_type_hints()`), you will break it unless you also pass `include_extras=True`. Django and DRF do some annotation inspection internally; this is why mixing `from __future__ import annotations` with custom form/serializer metaclass tricks requires care.

---

## Pitfall Checklist

- **Mutable default arguments:** Never use `[]`, `{}`, or `set()` as a default argument value. Use `None` and assign inside the function.
- **`is` vs. `==` on strings:** String interning makes `"foo" is "foo"` often `True`, but it is an implementation detail. Always use `==` for value comparison.
- **`is` on Django model instances:** Two fetches of the same primary key return different Python objects. Use `instance.pk == other.pk` or `instance == other` (which calls `__eq__` on the model, which compares PKs).
- **Late binding in comprehensions:** `[lambda: x for x in range(3)]` produces three lambdas that all return the final value of `x`. Fix: `[lambda x=x: x for x in range(3)]`.
- **`StrEnum` in Python < 3.11:** `StrEnum` requires 3.11+. This codebase requires 3.11+ (see `requires-python` in `pyproject.toml`), so it's safe — but if you port any code, check.
- **`dataclass(frozen=True)` vs. `dataclass`:** Frozen dataclasses are immutable and hashable. `PaperlessDirs` in `conftest.py` uses `frozen=True` — reading it tells you it will not change after creation, and it can be used as a dict key.
- **`Path` objects and string concatenation:** `Path("/foo") + "/bar"` raises a `TypeError`. Use `/` operator: `Path("/foo") / "bar"`.
- **`None` is falsy, `0` is falsy, `[]` is falsy:** `if obj.correspondent_id:` silently skips `correspondent_id=0`. Prefer `if obj.correspondent_id is not None:` when zero is a valid value.
- **Unpickling skips `__post_init__`:** Any validation or initialization in `__post_init__` is not re-run on deserialization. `ConsumableDocument` relies on this: MIME type is set at creation and survives the Celery queue correctly.
- **`dict.update()` is shallow:** `overrides.custom_fields.update(other.custom_fields)` in `DocumentMetadataOverrides` merges the top-level keys but does not deep-merge nested dicts. If custom field values are themselves dicts, only the last writer wins.

---

## Drills

1. Open [src/documents/data_models.py:38-99](../../src/documents/data_models.py#L38-L99). The `tag_ids` merge uses `self.tag_ids.extend(other.tag_ids)` then `list(set(...))` to deduplicate. Write out what happens if you replace those two lines with `self.tag_ids = list(set(self.tag_ids + other.tag_ids))`. Is the behavior identical? What is the difference in terms of object identity?

2. In [src/documents/consumer.py:103-122](../../src/documents/consumer.py#L103-L122), `ConsumerStatusShortMessage` inherits from `StrEnum`. Without running it, predict: what does `str(ConsumerStatusShortMessage.FINISHED)` return? What does `ConsumerStatusShortMessage.FINISHED.value` return? Are they the same? Check your answer with Python 3.11.

3. Find all files in `src/` that start with `from __future__ import annotations`. Do they all have circular import relationships or forward references that require it? Can you find one where it's unnecessary? (Hint: grep for `TYPE_CHECKING` blocks — files that already guard all their potentially-circular imports may not need the future import.)

4. Open [src/documents/data_models.py:162-187](../../src/documents/data_models.py#L162-L187). The comment says `__post_init__` is not called when the object is unpickled. Verify this claim: write a short Python script that creates a `ConsumableDocument`-like dataclass, pickles it, unpickles it, and checks whether `__post_init__` ran. (Use `print()` in `__post_init__` as your probe.)

5. The `DocumentMetadataOverrides.update()` method uses `is not None` guards rather than truthiness checks. Find one field where using a truthiness check instead (`if other.title:`) would introduce a subtle bug. Explain why.
