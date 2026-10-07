# REST API Internals

**Reference:** [DRF: Serializers](https://www.django-rest-framework.org/api-guide/serializers/), [drf-spectacular](https://drf-spectacular.readthedocs.io/)

This codebase uses REST with DRF. This file covers how DRF works under the hood, not just how to use it.

---

## How DRF Serializes: The Flow

When `CorrespondentViewSet.list()` runs:
1. `get_queryset()` returns a `QuerySet[Correspondent]`
2. The queryset is filtered by `filter_backends`
3. `paginate_queryset()` slices it to the requested page
4. `get_serializer(queryset, many=True)` creates a `ListSerializer` wrapping `CorrespondentSerializer`
5. `serializer.data` iterates the queryset and calls `to_representation(instance)` for each item
6. `to_representation` reads the declared fields and calls `.to_representation()` on each
7. The result is passed to `Response()`, which calls the content negotiator to pick JSON rendering

DRF serializers have two modes:
- **Read (output):** Serialize a model instance to a dict (`to_representation`)
- **Write (input):** Validate and deserialize a dict to validated data (`to_internal_value`, then `create`/`update`)

---

## `SerializerMethodField`

`SerializerMethodField` adds a read-only field computed by a method:

```python
class CorrespondentSerializer(MatchingModelSerializer):
    document_count = serializers.IntegerField(read_only=True)
    slug = SerializerMethodField()

    def get_slug(self, obj) -> str:
        return slugify(obj.name)
```

`document_count` is not a method field — it's an `IntegerField` that comes from an annotation on the queryset. The viewset annotates `document_count` via `annotate_document_count_for_related_queryset` in `permissions.py`. If the annotation is missing (e.g., `Correspondent.objects.all()` without the annotation), `document_count` will be absent or error.

`slug` is a computed field — not stored in the database, derived from `name`. This is the correct pattern for fields that are pure transformations of other fields.

---

## Validation in Serializers

DRF validation runs in this order:
1. `Field.to_internal_value()` — per-field type coercion (string → int, etc.)
2. `Field.validate_<field_name>()` — per-field custom validator
3. `Serializer.validate()` — cross-field validation

The `MatchingModelSerializer.validate()` in [src/documents/serialisers.py:132-153](../../src/documents/serialisers.py#L132-L153) handles the uniqueness constraint for name+owner:

```python
def validate(self, data):
    # TODO: remove pending DRF issue #7173
    name = data.get("name", self.instance.name if hasattr(self.instance, "name") else None)
    owner = data["owner"] if "owner" in data else self.user if hasattr(self, "user") else None
    ...
    if self.Meta.model.objects.filter(name=name, owner=owner).exclude(pk=pk).exists():
        raise serializers.ValidationError({"error": "Object violates owner / name unique constraint"})
    return data
```

The `TODO` references a DRF bug where `validate()` is called with the partial update data only, not the full object state. The workaround reads `self.instance` to get current values. This is load-bearing: without it, partial updates (PATCH) would fail the uniqueness check if `name` is not included in the PATCH body.

---

## The `DynamicFieldsModelSerializer`

[src/documents/serialisers.py:103-121](../../src/documents/serialisers.py#L103-L121) allows callers to specify which fields to include:

```python
class DynamicFieldsModelSerializer(serializers.ModelSerializer[Any]):
    def __init__(self, *args, **kwargs):
        fields = kwargs.pop("fields", None)
        super().__init__(*args, **kwargs)
        if fields is not None:
            allowed = set(fields)
            existing = set(self.fields)
            for field_name in existing - allowed:
                self.fields.pop(field_name)
```

This reduces response size when the caller doesn't need all fields. The document list view uses `fields=["id", "title", ...]` to exclude heavy fields like `content` when listing many documents.

> **Senior aside:** *The field exclusion in `__init__` mutates `self.fields`, which is safe for one-time use but not for cached/reused serializer instances. DRF serializer instances are created fresh per request, so this is fine in practice. Be careful if you ever cache a serializer instance.*

---

## Custom Field Validation: The SELECT Type

[src/documents/serialisers.py:743-765](../../src/documents/serialisers.py#L743-L765) shows complex validation for `CustomField`:

```python
if attrs["data_type"] == CustomField.FieldDataType.SELECT:
    if "extra_data" not in attrs or "select_options" not in attrs["extra_data"] or ...:
        raise serializers.ValidationError(...)
    # labels are valid, generate ids if not present
    for option in attrs["extra_data"]["select_options"]:
        if option.get("id") is None:
            option["id"] = get_random_string(length=16)
```

The validator both validates and normalizes: it generates IDs for options that don't have them. This is acceptable here — the ID generation is deterministic and the client doesn't need to provide IDs. But note that validation and normalization mixed together make unit testing harder (you can't test the validation without the normalization running too).

---

## API Versioning

The `TODO: remove backwards compatibility code when API v9 is dropped` comments at multiple places in `serialisers.py` (e.g., line 1410, 1437, 1702) indicate that the API has two versions: v9 (old, deprecated) and v10 (current). The compatibility code maps v9 request shapes to v10 shapes internally.

The version is determined from the request URL: `/api/` is v10, and legacy v9 URLs are handled separately. Check [src/paperless/urls.py](../../src/paperless/urls.py) for the versioning routing.

This is the cost of maintaining backwards compatibility: the code has branches for both versions, making it harder to read and test. When v9 is dropped, all the compatibility code should be removed — but until then, it's load-bearing.

---

## OpenAPI Schema with drf-spectacular

The codebase uses `drf-spectacular` to generate an OpenAPI schema from the DRF code. Annotations like `@extend_schema`, `@extend_schema_view`, and `@extend_schema_field` add metadata that drf-spectacular can't infer automatically.

The schema is served at `/api/schema/` (yaml or json) and browsable at `/api/schema/swagger-ui/`. The `drf-spectacular-sidecar` package provides the Swagger UI assets without an internet connection.

---

## Pitfall Checklist

- **`many=True` vs. `ListSerializer`:** Passing `many=True` to a serializer creates a `ListSerializer` that handles the list iteration. Don't manually create `ListSerializer` — use `many=True`.
- **`read_only` fields in write operations:** `read_only=True` fields are ignored on write (create/update). If a client sends them, they are silently discarded. This is correct behavior for computed fields like `slug`.
- **`write_only` fields in read operations:** `write_only=True` fields are omitted from output. If you mark `password` as write-only, the serializer will accept it on create but never return it.
- **`PrimaryKeyRelatedField` queryset must be filtered for permissions:** `TagField(get_queryset)` returns all tags. If the user should only see their own tags, `get_queryset` must filter by owner. Failing to filter is an IDOR vulnerability.
- **`serializer.is_valid()` mutates `serializer.validated_data`:** Always call `is_valid()` before reading `validated_data` or calling `save()`. The validated data is built during `is_valid()`, not during serializer construction.
- **`unique_together` and partial updates:** Django's `unique_together` constraint is checked by the database, but DRF's `UniqueTogetherValidator` runs during `is_valid()`. With PATCH requests, the validator must handle the case where some fields are not present.
- **`to_representation` is called in list context too:** If your `to_representation` makes a DB query, it's N+1 in a list. Annotate or prefetch instead.
- **`@extend_schema` on custom actions:** drf-spectacular can't always infer the response schema of custom actions. Always annotate custom actions with `@extend_schema(responses=...)` to produce accurate API docs.

---

## Drills

1. Open [src/documents/serialisers.py](../../src/documents/serialisers.py). Find `DocumentListSerializer` and `DocumentSerializer`. What is the difference between them? Why are there two serializers for documents?

2. The `MatchingModelSerializer.validate()` reads `self.instance` for PATCH handling. Write a test scenario (pseudocode) where omitting `self.instance` fallback would cause a false validation error on a valid PATCH request.

3. Find `@extend_schema` decorators in [src/documents/views.py](../../src/documents/views.py). Pick one. What does the decorator add that drf-spectacular couldn't infer automatically? Is the annotation accurate to the actual behavior?

4. The API v9 compatibility code in `serialisers.py` uses `if "task_id" in self.initial_data:` to detect v9 requests. Is this a reliable detection method? What could go wrong with this approach?

5. Find a serializer that has both `read_only=True` fields and `write_only=True` fields. For each, explain why the field must be read-only or write-only rather than bidirectional.
