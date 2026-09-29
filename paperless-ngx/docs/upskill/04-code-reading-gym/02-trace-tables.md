# Trace Tables

## UI-To-API Trace: Upload

| Step | File/Line | Value Shape | Owner | Transformation | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | [`upload-documents.service.ts:19-23`](../../../src-ui/src/app/services/upload-documents.service.ts#L19-L23) | `File` | UI | `File -> FormData` | duplicate filenames in status map |
| 2 | [`document.service.ts:315-320`](../../../src-ui/src/app/services/rest/document.service.ts#L315-L320) | `FormData` | UI service | POST to `post_document` | raw HTTP events |
| 3 | [`serialisers.py:2160-2178`](../../../src/documents/serialisers.py#L2160-L2178) | uploaded file | serializer | bytes + MIME | memory pressure |
| 4 | [`views.py:3127-3147`](../../../src/documents/views.py#L3127-L3147) | `ConsumableDocument`, overrides | API | queue payload | serialization boundary |
| 5 | [`tasks.py:123-220`](../../../src/documents/tasks.py#L123-L220) | task args | worker | plugin pipeline | partial failure |

## Persistence Trace: Custom Field Value

| Step | File/Line | Value Shape | Owner | Transformation | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | [`models.py:1036-1090`](../../../src/documents/models.py#L1036-L1090) | field definition | DB schema | name + data type | changing type after values exist |
| 2 | [`models.py:1099-1110`](../../../src/documents/models.py#L1099-L1110) | type enum | model | maps type to value column | wrong column read/write |
| 3 | [`serialisers.py:2204-2236`](../../../src/documents/serialisers.py#L2204-L2236) | JSON custom fields | serializer | validate field/value | target visibility for document links |
| 4 | [`views.py:3131-3147`](../../../src/documents/views.py#L3131-L3147) | dict/list custom fields | API | metadata overrides | null vs missing semantics |

## Auth Trace: Document List Visibility

| Step | File/Line | Value Shape | Owner | Transformation | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | [`permissions.py:34-41`](../../../src/documents/permissions.py#L34-L41) | HTTP method | permission class | method -> codename | wrong action mapping |
| 2 | [`filters.py:957-961`](../../../src/documents/filters.py#L957-L961) | queryset | filter backend | granted OR owned OR unowned | broad unowned access |
| 3 | [`permissions.py:166-204`](../../../src/documents/permissions.py#L166-L204) | user | helper | permitted document ids | must match filter backend |
| 4 | [`_query.py:433-442`](../../../src/documents/search/_query.py#L433-L442) | Tantivy query | search | owner/shared/no-owner | stale index grants |

## Error Trace: Consumer Failure

| Step | File/Line | Value Shape | Owner | Transformation | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | [`tasks.py:181-185`](../../../src/documents/tasks.py#L181-L185) | plugin | worker | setup/run | external parser failure |
| 2 | [`tasks.py:194-203`](../../../src/documents/tasks.py#L194-L203) | expected stop/duplicate | worker | result object | caller must interpret |
| 3 | [`tasks.py:205-213`](../../../src/documents/tasks.py#L205-L213) | exception | worker | progress FAILED + re-raise | task failure visible |
| 4 | [`upload-documents.service.ts:44-59`](../../../src-ui/src/app/services/upload-documents.service.ts#L44-L59) | HTTP error | UI | websocket fail before task id | does not cover worker failure |

## Realtime Trace: Worker To Browser

| Step | File/Line | Value Shape | Owner | Transformation | Risk |
| --- | --- | --- | --- | --- | --- |
| 1 | [`helpers.py:137-150`](../../../src/documents/plugins/helpers.py#L137-L150) | progress data | worker | payload to channel group | permission fields omitted |
| 2 | [`consumers.py:46-62`](../../../src/paperless/consumers.py#L46-L62) | event | websocket | `_can_view` filter | auth drift |
| 3 | [`websocket-status.service.ts:178-204`](../../../src-ui/src/app/services/websocket-status.service.ts#L178-L204) | JSON | UI | switch by type | parse/runtime shape |
| 4 | [`websocket-status.service.ts:228-270`](../../../src-ui/src/app/services/websocket-status.service.ts#L228-L270) | status | UI | update local state | stale status |
