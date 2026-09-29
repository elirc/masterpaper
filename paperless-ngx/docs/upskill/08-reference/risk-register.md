# Risk Register

| Risk | Evidence | File Anchors | Impact | Likelihood | Suggested Test | Suggested Fix | Confidence |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Search permission drift | Tantivy has separate permission query | [`_query.py`](../../../src/documents/search/_query.py#L416-L442) | High | Medium | owner/shared/unowned/forbidden search matrix | consistency tests, reindex hooks | High |
| Upload memory pressure | serializer reads full file bytes | [`serialisers.py`](../../../src/documents/serialisers.py#L2160-L2178) | Medium | Medium | large upload test/measurement | streaming/size limits if needed | High |
| Scratch file orphan | file written before Celery dispatch | [`views.py`](../../../src/documents/views.py#L3117-L3158) | Medium | Unknown | simulate `apply_async` failure | cleanup on dispatch exception | Medium |
| Websocket auth drift | Python and TS duplicate visibility logic | [`consumers.py`](../../../src/paperless/consumers.py#L23-L34), [`websocket-status.service.ts`](../../../src-ui/src/app/services/websocket-status.service.ts#L208-L226) | Medium | Medium | parity tests | shared docs/tests; backend authoritative | High |
| Public share slug leak | unauthenticated share route | [`views.py`](../../../src/documents/views.py#L4410-L4465) | High | Feature-dependent | expired/missing/log-safe tests | treat slug as credential, expiration UI | High |
| Mail duplicate race | code-level duplicate check | [`mail.py`](../../../src/paperless_mail/mail.py#L689-L697) | Medium | Unknown | concurrent duplicate test | investigate DB constraint | Medium |
| Workflow webhook SSRF | user-configured URL | [`serialisers.py`](../../../src/documents/serialisers.py#L3028-L3030), `settings:1151-1159` | High | Medium | unsafe URL tests | central URL policy + timeout | Medium |
| Compatibility branch decay | v9/deprecated paths | [`views.py`](../../../src/documents/views.py#L4076-L4141), [`filters.py`](../../../src/documents/filters.py#L798-L809) | Medium | High over time | compatibility tests | deprecation inventory | High |
| N+1 regressions | rich serializer/queryset | [`views.py`](../../../src/documents/views.py#L1035-L1066) | Medium | Medium | query-count tests | update prefetch/select | High |
| Celery signed-pickle assumptions | HMAC protects integrity but uses pickle | [`celery.py`](../../../src/paperless/celery.py#L13-L55) | High if broker exposed | Low/Medium | serializer tamper test | broker isolation, secret rotation docs | High |
| External network in request | mail test action connects to IMAP | [`views.py`](../../../src/paperless_mail/views.py#L125-L155) | Medium | Medium | timeout/error test | explicit timeout and UX | Medium |
| Task visibility confusion | non-staff sees unowned/system tasks | [`views.py`](../../../src/documents/views.py#L4116-L4141) | Low/Medium | Medium | task owner tests | document semantics | High |
