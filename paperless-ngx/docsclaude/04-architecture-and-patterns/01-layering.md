# Layering

The codebase has two distinct architectural domains: the web API domain and the consumption pipeline domain. They share models but have different layering patterns.

---

## Web API Layer Diagram

```
HTTP Request
    ↓
Django Middleware (auth, sessions, CORS, compression)
    ↓
DRF Router → ViewSet.get/post/put/delete
    ↓
Permission classes (DjangoObjectPermissions, PaperlessObjectPermissions)
    ↓
Filter backends (DjangoFilterBackend → DocumentFilterSet)
    ↓
get_queryset() → filtered QuerySet
    ↓
Serializer.is_valid() [writes] / Serializer.to_representation() [reads]
    ↓
Django ORM → Database
    ↓
Response
```

The layering is "thin ViewSet, serializer-heavy." Business logic that belongs in a service layer is often in the serializer `validate()` or `create()`/`update()` methods. This is typical of DRF-based codebases and works well for CRUD-heavy apps, but makes the serializer tests heavier and makes it harder to reuse validation logic in non-API contexts (e.g., management commands, Celery tasks).

---

## Consumption Pipeline Layer Diagram

```
File system / API upload / Email
    ↓
ConsumableDocument (data class)
    ↓
consume_file Celery task
    ↓
Plugin chain (ordered list of ConsumeTaskPlugin instances):
  ConsumerPreflightPlugin → AsnCheckPlugin → CollatePlugin →
  BarcodePlugin → WorkflowTriggerPlugin → ConsumerPlugin
    ↓
ConsumerPlugin:
  MIME detection → parser selection → OCR/extraction → archive generation
    ↓
transaction.atomic():
  Document.save() → tags.add() → custom_fields → permissions
    ↓
Django signals:
  document_consumption_finished → add_inbox_tags, set_correspondent,
  set_document_type, set_tags, update_search_index
    ↓
WorkflowRun → WorkflowAction (email, webhook, assignment)
```

This pipeline is more sophisticated than the web API — it uses an explicit plugin system with lifecycle methods (setup/run/cleanup), data passing through a shared mutable `DocumentMetadataOverrides` object, and a signal-based post-processing system.

---

## Who Talks to Whom

The rule: higher layers call lower layers, never vice versa.

| Layer | May call | Must NOT call |
|---|---|---|
| ViewSet | Serializer, models, tasks, permissions | Nothing higher |
| Serializer | Models, permissions, validators | ViewSet, views |
| Celery tasks | Models, plugins, signals, parsers | ViewSet, DRF serializers |
| Plugins | Models (read), parsers, helpers | Tasks, views |
| Signal handlers | Models (write), matching, workflows | Views, plugins |
| Models | Database (ORM) | Everything above |

Violations in this codebase:
1. `consumer.py` imports from `rest_framework.reverse` (line 19): `from rest_framework.reverse import reverse`. This is technically a view-layer utility used in a task-layer file. The usage is benign (building a URL for the API), but it's a layer violation.
2. Signal handlers import from `documents.workflows` — fine because workflows are domain logic, not a higher layer.

---

## Where Business Logic Lives

In paperless-ngx, "business logic" (what the app does, not just how it persists data) lives in:

1. **Signal handlers** (`signals/handlers.py`) — post-save classification, inbox tag assignment
2. **Consumer plugins** (`consumer.py`, `plugins/`) — the consumption pipeline
3. **Workflow mutations** (`workflows/mutations.py`, `workflows/actions.py`) — workflow execution
4. **Matching** (`matching.py`) — document auto-classification
5. **Bulk operations** (`bulk_edit.py`) — multi-document operations

What's notably **absent**: a service layer. There are no `DocumentService`, `TagService` Python classes that encapsulate business rules. The logic is distributed across serializers, signal handlers, and standalone modules.

> **Senior aside:** *The service-layer pattern (a class with methods like `DocumentService.consume()`, `DocumentService.assign_correspondent()`) makes business logic testable in isolation from HTTP and database. This codebase lacks it. The result: tests for business logic are tightly coupled to either DRF serializers or Celery tasks. Refactoring to a service layer is a significant but achievable improvement for a large future sprint.*

---

## The Cost of Mixing Layers

The serializer `validate()` methods do database queries (uniqueness checks). This means:
1. Unit testing the validation requires a database
2. The validation can't be reused in non-API contexts without instantiating a DRF serializer
3. Performance: validation queries run per API call, not just per user action

For this codebase's scale (personal/small-team), this is acceptable. For a multi-tenant SaaS with thousands of API calls per second, the serializer-as-service pattern would be a bottleneck.

---

## Pitfall Checklist

- **Layer violations in imports:** If a plugin imports from `rest_framework`, or a Celery task imports from a view, you have a layer violation. These are rarely bugs immediately, but they make the codebase harder to test and refactor.
- **Signal handlers as hidden business logic:** Signal handlers are called implicitly when model events occur. A developer reading a view that calls `document.save()` may not know that three signal handlers run afterward. This "action at a distance" pattern is a source of hard-to-trace bugs.
- **Circular layer dependencies:** If your service calls your serializer calls your service, you have a cycle. Django apps avoid this with `TYPE_CHECKING` guards and explicit import ordering. Cycles mean one module can't be tested without the other.
- **Fat ViewSets:** A ViewSet with 500+ lines of business logic is a fat controller. Extract business logic to standalone functions or a service class, keeping the ViewSet as a thin HTTP adapter.
- **`create()` in serializers with side effects:** If `serializer.create()` sends an email or dispatches a Celery task, it's business logic in a serializer. Consider using Django signals or explicit service calls instead.

---

## Drills

1. Open [src/documents/consumer.py:19](../../src/documents/consumer.py#L19). The import `from rest_framework.reverse import reverse` is a layer violation. Find where `reverse` is used in `consumer.py`. Could you replace it with a simple string format? What are the trade-offs?

2. Find a serializer `create()` or `update()` method that does more than call `super()` and `instance.save()`. What business logic is embedded in it? Could it be moved to a signal handler or a standalone function?

3. The signal `document_consumption_finished` is connected to multiple receivers in `signals/handlers.py`. If you added a new post-consume step (e.g., "notify via Slack"), would you add it as a signal receiver or call it explicitly in `consumer.py`? What are the trade-offs of each approach?

4. Draw the dependency graph between: `tasks.py`, `consumer.py`, `signals/handlers.py`, `matching.py`, `workflows/mutations.py`. Which module depends on which? Are there any cycles?

5. The consumption pipeline uses a plugin architecture (`ConsumeTaskPlugin`). The web API uses a viewset/serializer architecture. Could the plugin pattern be applied to the serializer validation pipeline? What would that look like?
