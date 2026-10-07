# Validation and Boundaries

Every boundary where untrusted data enters trusted code is a potential attack surface. This file maps every validation boundary in paperless-ngx, explains what validation each performs, and names the bugs that occur when a boundary is skipped.

---

## The Three Entry Points

There are three ways untrusted data enters the system:

1. **HTTP API** — DRF serializer validation
2. **Consume folder / file upload** — MIME detection, parser selection, barcode check
3. **Email fetch** — imap-tools parsing, attachment extraction, mail rule matching

Each entry point has different trust levels and different validation requirements.

---

## API Validation: The Serializer Boundary

DRF serializers are the primary validation boundary for API inputs. Validation runs in three phases:
1. Field-level `to_internal_value()` — type coercion, range checks
2. Field-level `validate_<name>()` — field-specific custom validation
3. Serializer-level `validate()` — cross-field, uniqueness, complex rules

After `is_valid()`, `validated_data` contains only valid, type-coerced values. The view never reads `request.data` directly — it reads `serializer.validated_data` after validation passes.

The pattern "never touch request.data after creating a serializer" is the boundary in code. Violations look like:
```python
# Anti-pattern — bypass serializer validation
def create(self, request, *args, **kwargs):
    raw_title = request.data.get("title")  # untrusted
    Document.objects.create(title=raw_title)  # no validation
```

The correct version:
```python
serializer = DocumentSerializer(data=request.data)
serializer.is_valid(raise_exception=True)
serializer.save()  # only validated_data reaches the DB
```

---

## Consumption Validation: MIME Detection

The consumer's first validation is MIME type detection:

[src/documents/consumer.py:427-475](../../src/documents/consumer.py#L427-L475):
```python
mime_type = magic.from_file(self.working_copy, mime=True)

parser_class = get_parser_registry().get_parser_for_file(
    mime_type, self.filename, self.working_copy
)
if not parser_class:
    self._fail(
        ConsumerStatusShortMessage.UNSUPPORTED_TYPE,
        f"Unsupported mime type {mime_type}",
    )
```

`python-magic` reads the file's magic bytes (not its extension) to determine the MIME type. This prevents extension spoofing — a file named `malicious.pdf` that is actually an EXE will be detected as `application/x-executable`.

The validation is "fail-closed": if no parser supports the MIME type, the document is rejected with a status message. There is no "accept anyway" path.

---

## The `ConsumerPreflightPlugin`: Early Rejection

[src/documents/consumer.py](../../src/documents/consumer.py) — `ConsumerPreflightPlugin` (~line 954) runs first. Its `run()` calls exactly three checks:
- `pre_check_file_exists()`: does the input file still exist?
- `pre_check_duplicate()`: does a `Document` (including trashed ones, via `global_objects`) already have this SHA-256 as `checksum` or `archive_checksum`?
- `pre_check_directories()`: create scratch/thumbnail/originals/archive dirs if missing

These checks happen before any expensive processing (OCR, parsing). This is the "fail fast" principle: reject invalid inputs as early as possible, before wasting CPU on them.

**Duplicates are only rejected when configured to be.** `pre_check_duplicate` always logs a warning, but it raises `ConsumeFileDuplicateError` (and deletes the incoming file) only when `CONSUMER_DELETE_DUPLICATES` is true (`PAPERLESS_CONSUMER_DELETE_DUPLICATES`, default **false**, `src/paperless/settings/__init__.py` ~line 781). By default a duplicate is consumed as a second document.

> **Senior aside (dedupe TOCTOU):** *The duplicate check is a check-then-act race. `pre_check_duplicate` does a `SELECT ... exists()` at preflight, but the `Document` row is inserted minutes later (after OCR) inside `transaction.atomic()` in `ConsumerPlugin.run()`. `Document.checksum` has no `unique=True` and no `UniqueConstraint` (`src/documents/models.py` ~line 216), so nothing at the DB level backs the check. Two identical files consumed concurrently by two Celery workers both pass preflight and both get stored, even with `CONSUMER_DELETE_DUPLICATES=true`. Compare `archive_serial_number`, which *is* `unique=True`: there the DB is the real guard and `AsnCheckPlugin` is only a friendly early error.*

---

## The `ConsumeFileDuplicateError`: Enriched Error Objects

```python
class ConsumeFileDuplicateError(ConsumerError):
    def __init__(self, message: str, duplicate_id: int, *, in_trash: bool) -> None:
        super().__init__(message)
        self.duplicate_id = duplicate_id
        self.in_trash = in_trash
```

The `duplicate_id` and `in_trash` fields carry structured error data. The caller (the Celery task) can inspect these fields to decide what to do: if the duplicate is in the trash, offer the user a different message.

This is the "enriched error object" pattern: instead of raising a generic exception and putting metadata in the message string (which requires parsing), structured attributes let callers branch on the error type without string parsing.

> **Senior aside:** *The `*` in `__init__` makes `in_trash` keyword-only. This is deliberate: it forces callers to write `ConsumeFileDuplicateError("...", duplicate_id=5, in_trash=False)` rather than positionally passing booleans. A function with multiple bool parameters is a Boolean Trap — `f(True, False)` is unreadable; `f(is_archived=True, in_trash=False)` is clear.*

---

## Validation in Serializers: The `CustomFieldSerializer` Example

[src/documents/serialisers.py:723-780](../../src/documents/serialisers.py#L723-L780) shows multi-level validation for custom fields:

1. `data_type` must be a valid `FieldDataType` choice
2. If `data_type == SELECT`, `extra_data.select_options` must be a non-empty list with non-empty labels
3. If `data_type == MONETARY`, `extra_data.default_currency` must be a 3-character string if provided
4. The validator generates IDs for options that don't have them

This is "validation with normalization" — the validator both rejects invalid data AND transforms valid data (auto-generating IDs). This is acceptable in small systems. In large systems, separate the concerns: validate in one place, normalize in another.

---

## Workflow Mutation: The Override Pattern

Workflows are the most complex validation story. During consumption, workflows run and produce `DocumentMetadataOverrides`. After all plugins run, the overrides are merged into the document. This means:

1. The file is the input
2. MIME detection, parsers, and barcode scanning are the first layer of validation
3. Workflow triggers match against the document/filename (second validation layer)
4. Workflow actions produce overrides (not direct DB writes — they're queued in the override object)
5. The consumer merges overrides and writes to the DB in one transaction

The indirection through `DocumentMetadataOverrides` is important: workflow actions don't write to the database directly. They can't cause partial writes or inconsistent state. All their output is merged into one atomic write.

---

## What Is Not Validated

The codebase does not validate:
- File size (no hard limit enforced in the consumer before processing)
- Filename length (the `MAX_STORED_FILENAME_LENGTH = 1024` is checked at save time, not before)
- Content of the OCR output (any text is accepted, including garbage from bad scans)
- Workflow template strings (syntax errors in `parse_w_workflow_placeholders` are caught at render time, not at save time)

The last one is worth noting: a workflow action with a malformed title template (`{{ title | undefinedfilter }}`) would fail at render time, leaving the document with an unmodified title. The `except Exception` fallback in [src/documents/workflows/mutations.py:56-60](../../src/documents/workflows/mutations.py#L56-L60) catches the error and writes it to the server log (`logger.exception`), but nothing reaches the user who configured the workflow.

---

## Pitfall Checklist

- **`is_valid()` without `raise_exception=True`:** `serializer.is_valid()` returns `False` on failure and populates `serializer.errors`. Without `raise_exception=True`, a failed `is_valid()` doesn't raise — you must manually check the return value. Always use `is_valid(raise_exception=True)` in views.
- **`partial=True` and missing required fields:** `partial=True` skips required field validation. This is correct for PATCH but wrong for POST. Forgetting to set `partial=False` (the default) for POSTs allows required fields to be omitted.
- **MIME detection spoofing:** `magic.from_file` reads magic bytes. A file with valid PDF magic bytes but corrupt body will be treated as a PDF. The parser will fail, but the error message may be confusing.
- **Validate at the boundary, not deep inside:** If a view has validation logic that's duplicated in a Celery task that calls the same model method, the validation boundary is unclear. Put validation at the entry point.
- **`select_options` with non-unique IDs:** The serializer generates IDs for options without them, but doesn't check for duplicate IDs in the provided list. An attacker could submit two options with the same ID.
- **Workflow template injection:** `parse_w_workflow_placeholders` is a template rendering function. If the template includes user-controlled content (e.g., document title) as a template variable, and the template engine supports arbitrary code execution, you have a template injection vulnerability. In this snapshot it renders through `_template_environment` (`src/documents/templating/environment.py`), a Jinja2 `SandboxedEnvironment` subclass, so verify that any new template entry point reuses it rather than a plain `jinja2.Template`.

---

## Drills

1. Find `ConsumerPreflightPlugin` in [src/documents/consumer.py](../../src/documents/consumer.py). What checks does it perform? For each check, what is the failure mode if the check is skipped?

2. The duplicate file check uses a SHA-256 checksum. First, sketch the interleaving of two workers that defeats it (see the TOCTOU aside above), and name the schema change plus the error handling in `_store()` that would close it. Then: Under what circumstances could two identical files have different checksums? (Hint: think about file encoding, BOM, CRLF/LF, metadata.)

3. `parse_w_workflow_placeholders` is used to render workflow action titles. Find its implementation. Does it use Jinja2? If so, does it restrict the template to safe operations? What happens if a user puts `{{ 7*7 }}` in a workflow title template?

4. The `CustomFieldSerializer.validate()` auto-generates option IDs. If a client sends a `PATCH` to update a SELECT field with new options that include some existing options (with IDs) and some new options (without IDs), does the validator generate new IDs for the new options while preserving the existing ones? Trace the code.

5. Find the mail ingestion code in [src/paperless_mail/mail.py](../../src/paperless_mail/mail.py). What validation does it perform on incoming emails before handing them to the consumer? What email-specific attacks does it protect against (e.g., malformed headers, oversized attachments)?
