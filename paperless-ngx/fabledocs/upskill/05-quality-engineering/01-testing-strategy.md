# Testing Strategy

## The layers here

| Layer | Where | Runs | Belongs there |
| --- | --- | --- | --- |
| Backend unit/integration | [src/documents/tests/](../../../src/documents/tests) etc. (testpaths, [pyproject.toml#L286-L291](../../../pyproject.toml#L286-L291)) | every CI push | API contracts, permissions, consumer pipeline with sample files, matching logic |
| Marked "live" integration | markers `live/gotenberg/tika/greenmail/nginx` ([pyproject.toml#L308-L318](../../../pyproject.toml#L308-L318)) | only with services up | parser integrations, real IMAP against Greenmail |
| Frontend unit | `*.spec.ts` colocated with every service/component (e.g. [document.service.spec.ts](../../../src-ui/src/app/services/rest/document.service.spec.ts)) | every CI push | service logic, component behavior with HttpClientTestingModule |
| E2E | [src-ui/e2e/](../../../src-ui/e2e) Playwright | selective | critical user journeys |

Notice what the structure teaches: **tests are named by API surface** (`test_api_documents.py`, `test_api_permissions.py`, `test_api_bulk_edit.py`…) not by internal module — the contract is what's specified. Internal refactors shouldn't rewrite the suite.

## What belongs at each layer (the transferable rule)

- Business rule with no IO → pure unit test (e.g. matching algorithms).
- Anything touching the ORM → integration test against the test DB (Django makes this cheap; don't mock the ORM).
- Permission behavior → **API-level** test with two users (mocking the permission class tests your mock).
- Parser/OCR correctness → live-marked tests with sample files ([tests/samples/](../../../src/documents/tests/samples)).
- What NOT to test: framework behavior (DRF pagination itself), third-party internals (guardian), private helpers already covered through the API.

## Isolation, time, randomness — the flake-prevention kit

- Parallel by default: `--numprocesses=auto --dist=loadscope` ([pyproject.toml#L296-L299](../../../pyproject.toml#L292-L305)) — module-scoped grouping keeps shared fixtures on one worker.
- No shared services: in-memory cache + channels in test env (L320-L326); `PAPERLESS_DISABLE_DBHANDLER` stops log writes to DB.
- **time-machine** (L125) freezes time — any test asserting on `added`/`modified`/expiry should use it.
- **factory-boy + faker** ([tests/factories.py](../../../src/documents/tests/factories.py)) — builders over fixtures: each test states only what it cares about.
- pytest-rerunfailures exists (L122) but blanket rerunning is a last resort (see review kata 8).
- Note the commented-out `pytest-randomly` (L121) — *investigate*: order randomization is off, meaning hidden inter-test coupling may exist; don't add order-dependent tests.

## Frontend conventions

Every service/component has a colocated spec; HTTP is tested with Angular's `HttpTestingController` (assert request shape, flush fake response — see any `rest/*.spec.ts`); the WebSocket has a dedicated mock (`jest-websocket-mock`, [package.json#L67](../../../src-ui/package.json#L67)). Rule: a spec proves *the contract with the server* (URL, params, body), not that Angular works.

## Drill

Classify these five changes to the right layer before coding: (1) new filter param `page_count__gt`; (2) ASN barcode parsing tweak; (3) new toast on upload duplicate; (4) permission rule "viewers can't download originals"; (5) storage-path template new placeholder. Solid = 5/5 with reasons. Strong = for (4) you specify the negative tests (two-user API test asserting 403 *and* absence from list) — testing authorization means testing the deny path.

Interview angle: "how do you decide unit vs integration?", "how do you kill flaky tests?" — answer with loadscope, frozen time, and builders, citing this config. See [08-.../05](../08-interview-prep/05-debugging-and-code-review-rounds.md).
