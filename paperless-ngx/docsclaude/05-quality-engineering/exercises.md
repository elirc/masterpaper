# Module 05 Exercises

---

## Exercise 5.1 — Write a Regression Test

The IDOR vulnerability from Exercise 3.3 (using `Document.objects.get(pk=pk)` instead of `self.get_object()`) was described but not tested.

Write a pytest test that:
1. Creates two users: `alice` (who owns a document) and `bob` (who does not)
2. Makes a request as `bob` to fetch alice's document
3. Asserts that the response is 404 (not 200 or 403)
4. Write a second test that asserts `alice` can fetch her own document and gets 200

The test should fail against a hypothetical broken implementation that uses `Document.objects.get(pk=pk)` directly (i.e., the vulnerability would cause a 200 response for bob, failing your assertion).

**Rubric:** A strong answer creates isolated users with `UserFactory`, creates a document owned by alice with `DocumentFactory(owner=alice)`, uses `user_client` (or creates a separate client for bob), uses `reverse("api:document-detail", kwargs={"pk": doc.pk})`, and asserts `status_code == 404`. A strong answer also asserts `status_code == 200` for the alice case, confirming the positive path works.

---

## Exercise 5.2 — Query Count Test

Write a pytest test that asserts `GET /api/documents/` for a page of 25 documents makes no more than 5 database queries, regardless of how many distinct correspondents the documents have.

Setup: create 25 documents each with a different correspondent (`CorrespondentFactory.create_batch(25)` and assign one to each document).

Expected query breakdown (write this out before running the test):
1. Count query (pagination)
2. Document list query (with select_related for correspondent, document_type, etc.)
3. Tags prefetch
4. Guardian user permissions bulk fetch
5. Guardian group permissions bulk fetch

Use `django_assert_num_queries(5)` to enforce the count. If the test fails with "6 queries instead of 5," find the extra query.

**Rubric:** A strong answer specifies the expected queries before running the test, not after. A strong answer explains why the specific fields in `select_related` prevent N+1. A strong answer also explains what would change the query count (e.g., adding a new field that calls `get_perms(user, obj)` per document).

---

## Exercise 5.3 — Audit Log Test

> **Status 2026-10-06:** the premise below is stale. `AUDIT_LOG_ENABLED` defaults to true (`PAPERLESS_AUDIT_LOG_ENABLED`, `src/paperless/settings/__init__.py` ~line 1002), so `models.py` registers the auditlog signals during a normal test run, and a few tests already use `@override_settings(AUDIT_LOG_ENABLED=True)` (`test_consumer.py`, `test_api_bulk_edit.py`). What is still true: coverage excludes `if settings.AUDIT_LOG_ENABLED:` lines, and toggling the flag inside a test does not re-run the import-time registration. Do the exercise in the inverted form: prove that `@override_settings(AUDIT_LOG_ENABLED=False)` does **not** stop `LogEntry` rows from being written for `Document` saves, then write the fixture that truly disables it.

The `AUDIT_LOG_ENABLED` feature has thin, coverage-invisible tests. Write the test setup needed to verify that creating a document via the API writes an audit log entry.

Specifically:
1. Explain why `@override_settings(AUDIT_LOG_ENABLED=...)` alone cannot change whether models are registered
2. Write the test fixture that correctly enables audit logging (registers the Django signals) for the duration of the test
3. Write the test body that creates a document and asserts that `LogEntry.objects.filter(object_pk=str(doc.pk)).exists()` is True

**Rubric:** A strong answer identifies that audit log signals are registered at import time in `models.py` and that `override_settings` doesn't re-run the conditional import. A strong answer either uses `auditlog.register(Document)` in the fixture setup with `auditlog.unregister(Document)` in teardown, or sets up a separate test configuration file where `AUDIT_LOG_ENABLED=True` from the start.

---

## Exercise 5.4 — Performance Regression Guard

You've fixed an N+1 query in `DocumentViewSet.get_queryset()` by adding `select_related("correspondent")`. Write a test that:
1. Creates 10 documents each with a different correspondent
2. Asserts the list endpoint makes at most 4 queries (your expected count after the fix)
3. Add a comment explaining what would break this assertion (i.e., what change would cause it to fail)

Then: write a second version of the same test using `assertNumQueries(4)` (Django TestCase style) instead of `django_assert_num_queries`. Compare the two — which do you prefer and why?

**Rubric:** A strong answer both writes the test and explains the fragility: the query count assertion is tied to the exact implementation. If a future developer adds a legitimate query (e.g., fetching user preferences), the test fails even though there's no regression. The test needs a comment explaining what the 4 queries are so a future developer knows whether a new query is intentional or a regression.

---

## Exercise 5.5 — Security Review

Read the `execute_webhook_action` function in [src/documents/workflows/actions.py](../../src/documents/workflows/actions.py). Write a short security review (1-2 pages) covering:

1. What the function does
2. The SSRF attack vector (with a specific example: what URL would an attacker configure, and what data could they access?)
3. Three mitigations in order of implementation priority (most impactful first)
4. A test that verifies mitigation #1 is in place (what does the test assert?)

**Rubric:** A strong answer provides a concrete attack example (e.g., `http://169.254.169.254/latest/meta-data/iam/security-credentials/` for AWS, or `http://localhost:5432/` for Postgres). It ranks mitigations correctly: URL scheme allowlist (block `http://` or `file://`) > private IP range blocking > request timeout. The test verifies that configuring a webhook with a private IP raises a validation error or returns 400 from the API.

---

## Exercise 5.6 — Debugging Walkthrough

A user reports: "I uploaded a document 30 minutes ago and it still hasn't appeared in my library."

Without access to the production system, write a debugging protocol: a numbered list of checks you would perform, in order, along with the specific query, command, or log entry you would look for at each step.

Include at least 8 steps. After the protocol, identify the three most likely root causes for this symptom in this specific codebase (based on your knowledge of the consumption pipeline).

**Rubric:** A strong protocol starts at the outermost observable layer (is the task in the PaperlessTask table?) and works inward (is the Celery worker running? is the file in the consume folder? is there a duplicate checksum? did the parser fail?). A strong answer identifies the three most likely root causes as: (1) Celery worker not running or queue backed up, (2) duplicate document rejection, (3) parser/OCR failure for an unsupported or malformed file. A strong answer quotes the specific model, field, or log message to check at each step.
