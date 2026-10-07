# Module 04 Exercises

---

## Exercise 4.1 — Layer Violation Audit

Read the layer table in [01-layering.md](01-layering.md). Then grep the codebase for imports that cross layer boundaries:

1. Find every `from rest_framework` import in files under `src/documents/` that are not view files. List them. Which are genuine layer violations and which are benign?
2. Find every signal handler in `signals/handlers.py` that calls `document.save()` without `update_fields`. Why is a save without `update_fields` in a signal handler risky?
3. The consumption pipeline (`consumer.py`, `tasks.py`) is considered a "task layer." Does it import from `views.py`? Does `views.py` import from `consumer.py`? Draw the dependency direction.

**Rubric:** A strong answer identifies at least 2 genuine violations, explains why each is risky (testability, coupling, refactoring cost), and correctly maps the import directions. A strong answer distinguishes "technically a violation but practically harmless" from "violation that could cause a bug."

---

## Exercise 4.2 — Validation Gap Analysis

[02-validation-and-boundaries.md](02-validation-and-boundaries.md) lists four things the codebase does not validate (file size, filename length, OCR content, workflow template strings).

Pick any two. For each:
1. Describe the failure mode when validation is missing (what actually breaks, for which user action)
2. Propose where the validation should be added (which layer, which file, which function)
3. Write the validation check — a few lines of Python, not a full diff

**Rubric:** A strong answer gives a concrete failure scenario (not "it might fail"). The proposed location is at the entry point (consumer pre-flight, serializer `validate()`), not deep in business logic. The validation code handles edge cases (empty string, None, type mismatch).

---

## Exercise 4.3 — Transaction Scope Reasoning

[03-transactions-and-audit.md](03-transactions-and-audit.md) describes two design questions about the consumer's transaction scope.

> **Status 2026-10-06:** in this snapshot the initial file copy happens *inside* the consumer's `atomic()` block (see the corrected section in 03-transactions-and-audit.md). Read the first scenario as "the worker is killed after the original was written into `ORIGINALS_DIR` but before COMMIT". The second scenario still applies as written to later renames done by `update_filename_and_move_files`.

Scenario: A document is consumed. Inside the `transaction.atomic()` block the original file has already been copied into place. Before COMMIT, the Celery worker process is killed (SIGKILL).

1. What is the state of the database?
2. What is the state of the file system?
3. Which mechanism would detect this inconsistency?
4. Can the inconsistency be automatically repaired? If so, how? If not, what human action is needed?

Now consider the opposite: the file move succeeds, but the process is killed before `document.save(update_fields=("filename",))` is called.

5. What is the state now?
6. Does the sanity checker detect this specific case?

**Rubric:** A strong answer correctly identifies both inconsistent states (no DB row but the file is on disk, an orphan; and the file moved on disk but the DB still has the old `filename`). It identifies the sanity checker as the detection mechanism and explains what the checker looks for (checksum vs. file path verification). It acknowledges that automatic repair is not implemented — only reporting.

---

## Exercise 4.4 — Cache Invalidation Design

You are adding a new API endpoint `GET /api/documents/{id}/preview/` that returns a rendered preview image. The preview is expensive to generate (2-3 seconds) and depends on:
- The document's `content` field (for text rendering)
- The document's original file (for image rendering)

Design a caching strategy:

1. What is the cache key? (Document ID alone, or document ID + something?)
2. What events should invalidate the cache?
3. Should you use the `default` cache or `read-cache`? Why?
4. What TTL? What are the trade-offs of short vs. long TTL?
5. Write a `get_preview_cache_key(document_id: int) -> str` function and a `clear_preview_cache(document_id: int) -> None` function that fits the pattern in [src/documents/caching.py](../../src/documents/caching.py).

**Rubric:** A strong answer uses the document's `checksum` or `modified` timestamp in the cache key (or verifies the checksum on read). It identifies `document.save()` as the invalidation trigger and explains where `clear_preview_cache` should be called (in the `clear_document_caches` function). It chooses the `default` cache for document-level data (separate from query-level cachalot) and justifies the TTL choice.

---

## Exercise 4.5 — Pattern Identification

Read the `run_workflows` function in [src/documents/signals/handlers.py:854-998](../../src/documents/signals/handlers.py#L854-L998).

1. The function has two distinct code paths controlled by `use_overrides = overrides is not None`. Name the design pattern this implements and explain why having two code paths in one function is justified (or not) here.

2. The function calls `document.refresh_from_db()` at the start of each workflow iteration. Why? What race condition does this prevent?

3. The `if TYPE_CHECKING: assert isinstance(document, Document)` pattern appears inside the function body. What problem does this solve? What would happen at runtime if `isinstance` raised `AssertionError`?

4. After the workflow loop, `document.save(update_fields=[...])` explicitly lists all fields *except* `filename` and `archive_filename`. The comment explains why (concurrent `update_filename_and_move_files` DB write). Classify this as one of the named patterns in the catalog. Is the design decision correct? What's the alternative?

**Rubric:** A strong answer identifies "use_overrides" as a Strategy variant (or Command Object variant), explains the `refresh_from_db` as a lost-update prevention, correctly identifies `TYPE_CHECKING` as a type narrowing hint (not a runtime check — at runtime `TYPE_CHECKING` is False so the assert never executes), and classifies the explicit `update_fields` as Pattern 13 (`update_fields` for Targeted Saves).

---

## Exercise 4.6 — Open-Ended: Missing Service Layer

[01-layering.md](01-layering.md) critiques the absence of a service layer in paperless-ngx.

Design a `DocumentService` class that extracts the business logic currently in `consumer.py`, `signals/handlers.py`, and the classification pipeline. Specifically:

1. What methods should `DocumentService` have? List 5-8 method signatures with their parameters and return types.
2. Which code (which files and functions) would move into these methods?
3. How would the Celery task `consume_file` change? Would it become thinner?
4. What would become testable in isolation that currently requires setting up the full consumption pipeline?
5. What are the costs of this refactor? (What breaks? What needs to change in tests?)

**Rubric:** A strong answer proposes methods like `consume(consumable: ConsumableDocument, overrides: DocumentMetadataOverrides) -> Document`, `classify(document: Document, classifier: DocumentClassifier) -> DocumentMetadataOverrides`, `apply_workflows(document: Document, trigger_type: WorkflowTriggerType) -> None`. It acknowledges that Django signals are implicit callers — moving logic into a service doesn't automatically remove signals, it requires either keeping the signals as thin wrappers or migrating callers. A strong answer identifies test isolation as the primary benefit: `DocumentService.classify()` can be unit-tested without the full consumption pipeline.
