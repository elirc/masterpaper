# Systematic Debugging

Method: reproduce, narrow, hypothesize, test cheaply, fix root cause, add regression coverage.

## Scenario: Upload Stays At "Waiting"

**Reproduction:** upload a supported file from the UI; HTTP upload completes but no success/failure status appears.
**First question:** Is the bug in HTTP upload or websocket/worker status?
**Narrowing path:**
1. Check browser network for `post_document` response from [`document.service.ts`](../../../src-ui/src/app/services/rest/document.service.ts#L315-L320).
2. If no task id, inspect [`PostDocumentView`](../../../src/documents/views.py#L3149-L3160).
3. If task id exists, inspect worker logs and [`consume_file`](../../../src/documents/tasks.py#L123-L220).
4. If worker progresses, inspect websocket route [`urls.py`](../../../src/paperless/urls.py#L420-L422) and [`StatusConsumer`](../../../src/paperless/consumers.py#L46-L62).
**Useful probes:** network panel, Celery logs, Channels logs, websocket messages.
**Likely root causes:** worker not running, Redis unavailable, permission fields missing, frontend task id mismatch.
**Regression test to add:** service test for task id shape; websocket permission test if filtering issue.
**Senior lesson:** split upload completion from processing completion.

## Scenario: Search Shows Fewer Results Than Filtered List

**First question:** Is query parsing, permission filtering, or stale index responsible?
**Narrowing path:** compare plain list [`DocumentViewSet`](../../../src/documents/views.py#L943-L1066), active search path [`UnifiedSearchViewSet`](../../../src/documents/views.py#L2233-L2295), permission filter [`_query.py`](../../../src/documents/search/_query.py#L416-L442), and index update task [`tasks.py`](../../../src/documents/tasks.py#L252-L275).
**Useful probes:** backend test with known documents, inspect generated query, rebuild index.
**Regression test:** search test for owner/shared/unowned documents.
**Senior lesson:** derived read models can be correct and stale at the same time.

## Scenario: Non-Staff User Sees Another User's Task

**First question:** Is task owned, unowned/system, or incorrectly shared?
**Narrowing path:** inspect [`TasksViewSet.get_queryset`](../../../src/documents/views.py#L4116-L4141); check task owner and API version params.
**Useful probes:** API request as non-staff user, DB row owner/status.
**Regression test:** API task visibility test.
**Senior lesson:** operational visibility still needs data isolation.

## Scenario: Mail Account Test Fails But Credentials Work Elsewhere

**First question:** Is failure in validation, OAuth refresh, IMAP capability, or mailbox login?
**Narrowing path:** inspect [`MailAccountViewSet.test`](../../../src/paperless_mail/views.py#L86-L155), token refresh in [`mail.py`](../../../src/paperless_mail/mail.py#L557-L566), and OAuth manager tests.
**Useful probes:** logs under `paperless_mail`, mocked mailbox test, provider capability output.
**Regression test:** extend `src/paperless_mail/tests/test_api.py` or `test_mail_oauth.py`.
**Senior lesson:** external auth bugs need logs without secrets.

## Scenario: Share Link Bundle Returns 202 Forever

**First question:** Is bundle task queued, processing, failing, or not updating state?
**Narrowing path:** inspect [`SharedLinkView`](../../../src/documents/views.py#L4426-L4454), [`build_share_link_bundle`](../../../src/documents/tasks.py#L656-L670), and bundle fields in [`models.py`](../../../src/documents/models.py#L928-L960).
**Useful probes:** task table, worker logs, bundle `status`/`last_error`, media file existence.
**Regression test:** task failure-state test and view status test.
**Senior lesson:** async public endpoints need explicit pending/failed states.
