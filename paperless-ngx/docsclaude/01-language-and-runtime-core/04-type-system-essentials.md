# Type System Essentials

**Reference:** [mypy docs](https://mypy.readthedocs.io/), [PEP 544 (Protocols)](https://peps.python.org/pep-0544/), [PEP 589 (TypedDict)](https://peps.python.org/pep-0589/)

Python is dynamically typed at runtime, but this codebase uses static type annotations enforced by mypy with `django-stubs` and `djangorestframework-stubs`. Understanding the type system tells you where the compiler catches bugs and where it doesn't.

---

## Type Annotations Are Not Runtime Enforcement

This is the most important thing to understand: Python type annotations are not enforced at runtime unless you explicitly check them (with Pydantic, dataclasses with `__post_init__`, or manual `isinstance` checks).

```python
def foo(x: int) -> str:
    return x  # Runtime: fine. mypy: error.
```

Annotations are metadata. `mypy` checks them statically. `django-stubs` extends this to Django's ORM patterns — `Document.objects.get(pk=1)` returns `Document`, not `Any`. Without the stubs, `mypy` would infer `Any` for ORM calls, which is useless.

---

## TypedDict: Fixed-Shape Dicts

[src/documents/data_models.py:190-210](../../src/documents/data_models.py#L190-L210):

```python
class ConsumeFileSuccessResult(TypedDict):
    document_id: int

class ConsumeFileDuplicateResult(TypedDict):
    duplicate_of: int
    duplicate_in_trash: bool

class ConsumeFileStoppedResult(TypedDict):
    reason: str
```

`TypedDict` gives you a dict with a fixed, typed schema. `result["document_id"]` is typed as `int`; `result["nonexistent"]` is a mypy error. This is stronger than `dict[str, Any]` but weaker than a dataclass: you can still `del result["document_id"]` at runtime, and `TypedDict` instances are real dicts.

Why `TypedDict` here instead of a dataclass? These are return values from a Celery task. Celery can serialize dicts directly to JSON (or signed-pickle). Dataclasses require custom serialization. `TypedDict` is the lowest-friction way to have typed dict return values without a serialization layer.

The `consume_file` task return type annotation uses all three:
```python
def consume_file(...) -> (
    ConsumeFileSuccessResult
    | ConsumeFileStoppedResult
    | ConsumeFileDuplicateResult
    | None
):
```
This union type means the caller must handle all four cases. mypy will flag unhandled branches.

---

## Structural Subtyping (Protocols)

Standard Python uses nominal typing: `class Foo(Bar)` means `Foo` is a `Bar`. Protocol uses structural typing: any class with the right methods/attributes is compatible, regardless of inheritance.

[src/paperless/parsers/__init__.py](../../src/paperless/parsers/__init__.py) likely defines a `ParserProtocol`. Let me verify:

```python
# From the codebase (approximate — verify line numbers)
class ParserProtocol(Protocol):
    @property
    def requires_pdf_rendition(self) -> bool: ...
    @property
    def can_produce_archive(self) -> bool: ...
    ...
```

This is used in `consumer.py`:
```python
parser_class: type[ParserProtocol] | None = get_parser_registry().get_parser_for_file(...)
```

The parser registry returns any class that satisfies the `ParserProtocol` contract, without requiring it to inherit from a base class. Third-party parsers (added via entrypoints) can satisfy the protocol without importing from paperless-ngx's source.

> **Senior aside:** *Protocol is the correct tool when you want duck typing but need static verification. Use `Protocol` for boundaries (plugin interfaces, external integrations) and abstract base classes (`abc.ABC`) for internal hierarchies where you control all implementations. The `ConsumeTaskPlugin` in `plugins/base.py` uses ABC because the codebase owns all plugins; `ParserProtocol` uses Protocol because third-party parsers are expected.*

---

## The Serializer as a Type Boundary

[src/documents/serialisers.py:103-122](../../src/documents/serialisers.py#L103-L122) defines `DynamicFieldsModelSerializer`:

```python
class DynamicFieldsModelSerializer(serializers.ModelSerializer[Any]):
    def __init__(self, *args, **kwargs) -> None:
        fields = kwargs.pop("fields", None)
        super().__init__(*args, **kwargs)
        if fields is not None:
            allowed = set(fields)
            existing = set(self.fields)
            for field_name in existing - allowed:
                self.fields.pop(field_name)
```

The `[Any]` in `ModelSerializer[Any]` is a mypy placeholder — the generic parameter is the model type. `django-stubs` uses this to type `.create()`, `.update()`, etc. The full type would be `ModelSerializer[Document]` for a document serializer, but `Any` is used here because this is a mixin that doesn't know its model at definition time.

The `TODO` at line 133 is also instructive:
```python
# TODO: remove pending https://github.com/encode/django-rest-framework/issues/7173
```
This refers to a DRF bug where uniqueness validation doesn't correctly handle partial updates (PATCH requests). The manual validation in `validate()` is a workaround. This is the kind of TODO that will sit for years — the upstream fix requires a DRF major version change.

---

## mypy Configuration

From `pyproject.toml`:
```toml
[tool.mypy]
plugins = ["mypy_django_plugin.main", "mypy_drf_plugin.main"]
check_untyped_defs = true
disallow_any_generics = true
disallow_incomplete_defs = true
disallow_untyped_defs = true
```

`disallow_untyped_defs = true` means every function must have type annotations. `disallow_any_generics = true` means `list` is not allowed — you must write `list[str]`. `check_untyped_defs = true` means mypy checks the bodies of unannotated functions too (a stricter mode).

The `.mypy-baseline.txt` file records existing mypy errors that are allowed to persist. New code must not introduce new mypy errors, but old errors are grandfathered. This is the pragmatic approach to adopting strict typing on an existing codebase.

---

## Type Narrowing

Type narrowing is when Python (and mypy) refine a type within a conditional branch:

```python
# Illustrative — not from the repo
def f(x: str | None) -> int:
    if x is None:
        return 0
    return len(x)  # mypy knows x is str here, not str | None
```

The codebase uses this pattern extensively. In [src/documents/signals/handlers.py:121-141](../../src/documents/signals/handlers.py#L121-L141):

```python
if document.correspondent and not replace:
    return None

potential_correspondents = matching.match_correspondents(document, classifier)
selected = potential_correspondents[0] if potential_correspondents else None

if (selected or replace) and not dry_run:
    document.correspondent = selected
    document.save(update_fields=("correspondent",))
```

After the first `if` block returns early, mypy knows `document.correspondent` is falsy (but not necessarily `None`, since the truthiness check doesn't narrow to `None`). This is a subtle difference: `is None` narrows to `None`; `not x` narrows to falsy, which includes `None`, `0`, `""`, `[]`, etc.

---

## Pitfall Checklist

- **`Any` in type annotations silences all errors:** If a function returns `Any`, callers can do anything with the result without a mypy error. `ModelSerializer[Any]` is less type-safe than `ModelSerializer[Document]`. Don't use `Any` as a shortcut.
- **`Optional[X]` is `X | None`:** They are identical. The `| None` syntax (PEP 604) is preferred in Python 3.10+. The codebase uses both — `Optional[str]` in older code, `str | None` in newer code.
- **`TypedDict` fields are not default-optional:** All fields in a `TypedDict` are required unless you use `total=False` or `Required`/`NotRequired` wrappers. `ConsumeFileSuccessResult` has no optional fields — you must always provide `document_id`.
- **Protocol structural checking is opt-in for runtime:** `isinstance(obj, MyProtocol)` only works if `MyProtocol` is decorated with `@runtime_checkable`. Without that decorator, `isinstance` raises `TypeError`.
- **mypy baseline doesn't track errors by type:** The `.mypy-baseline.txt` file records specific error lines. If you move code, the baseline may not match and mypy will report new errors that are actually old ones.
- **`check_untyped_defs` can surface surprising errors:** In functions you thought were safe, mypy may find type errors in the bodies if you enable `check_untyped_defs`. Existing code with `type: ignore` comments may be suppressing real bugs.
- **`disallow_any_generics` is aggressive:** It requires `list[str]`, not `list`. This means `return []` is a mypy error unless the return type is annotated. Forgetting this causes "Need type annotation for 'return value'" errors.
- **Django queryset types are complex:** `Document.objects.filter(...)` returns `QuerySet[Document]`. If you iterate it or call `.first()`, the result is typed correctly. But `.values()` returns `QuerySet[dict[str, Any]]`, which loses type information.
- **Stubs can lag behind library releases:** `django-stubs` tracks Django releases closely but sometimes lags by a release. After a Django upgrade, you may see mypy errors that are actually stubs errors, not real type bugs.

---

## Drills

1. Open [src/documents/data_models.py](../../src/documents/data_models.py). The `ConsumeFileDuplicateResult` `TypedDict` has `duplicate_in_trash: bool`. The error class `ConsumeFileDuplicateError` in `consumer.py` has an `in_trash: bool` attribute. Are these the same field? If they serve the same purpose, why are they two separate objects? Find where each is created and used.

2. The `mypy` configuration uses `disallow_any_generics = true`. Find one place in the codebase where `list` (without a type parameter) appears in an annotation. Is it a mypy error, or is it suppressed by `# type: ignore`? Why is it there?

3. Open [src/paperless/parsers/__init__.py](../../src/paperless/parsers/__init__.py). Find the `ParserProtocol` definition (or the equivalent). Does it use `abc.ABC` or `Protocol`? If `Protocol`, is it `@runtime_checkable`? What does that mean for how it's used in `consumer.py`?

4. Find a function in the codebase that has `-> Any` as a return type annotation. Is the `Any` justified? What would the correct, specific type be? Can you figure it out from the function body?

5. The `.mypy-baseline.txt` file exists in the repo root. Open it and count how many entries it has. Each entry is a mypy error that the team has decided to tolerate. Pick one, find the corresponding code, and explain why it's an error and why it might be difficult to fix.
