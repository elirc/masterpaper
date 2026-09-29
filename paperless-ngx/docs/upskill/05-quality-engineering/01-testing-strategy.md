# Testing Strategy

## Test Layers

| Layer | What Belongs Here | Repo Evidence |
| --- | --- | --- |
| Unit/model | pure validation, helpers, model invariants | tag/model tests under `src/documents/tests/test_models.py` |
| Serializer/API | request validation, status codes, permission failures | API tests under `src/documents/tests/test_api_*.py` |
| Worker/service | Celery task behavior, parser/consumer outcomes | `src/documents/tests/test_consumer.py`, `src/documents/tests/test_tasks.py` |
| Search | query parsing, schema, backend behavior | `src/documents/tests/search/` |
| Mail integration-ish | IMAP/OAuth/mocking behavior | `src/paperless_mail/tests/test_mail.py`, `test_mail_oauth.py` |
| Frontend service | exact API URLs and payloads | `src-ui/src/app/services/rest/document.service.spec.ts` |
| Frontend component | UI state and interactions | component specs under `src-ui/src/app/components/` |
| E2E | dashboard/document list/detail/permissions flows | `src-ui/e2e/` |
| CI | matrix and external services | [`ci-backend.yml`](../../../.github/workflows/ci-backend.yml#L77-L158), [`ci-frontend.yml`](../../../.github/workflows/ci-frontend.yml#L136-L204) |

## What Not To Test

- Do not snapshot huge serializers when one field contract matters.
- Do not mock so much that permissions or queryset filters disappear.
- Do not test Django/Angular framework behavior.
- Do not assert implementation ordering unless order is a real contract, as it is in the consume plugin list.

## Fixtures, Builders, Mocks

Use existing factories and test helpers before inventing new setup. Mail factories live in [`src/paperless_mail/tests/factories.py`](../../../src/paperless_mail/tests/factories.py). Consumer tests use sample files under `src/documents/tests/samples/`.

## Flake Prevention

- Control time when testing scheduled workflows.
- Avoid network calls except marked integration/container tests.
- Isolate media/index/cache directories.
- Prefer exact targeted tests before full suite.

Drill: choose a good-first ticket and list one unit, one API, and one frontend test that could catch regressions.
