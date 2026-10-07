# Reading Katas

Each kata is a focused code-reading exercise. The goal is to build the skill of extracting meaning from code you didn't write, without running it.

---

## Kata 1: The Plugin Chain

**File:** [src/documents/plugins/base.py](../../src/documents/plugins/base.py) and [src/documents/tasks.py](../../src/documents/tasks.py)

**Questions:**
1. What are the four lifecycle methods of `ConsumeTaskPlugin`? For each, when is it called?
2. What is the difference between `AlwaysRunPluginMixin`, `NoSetupPluginMixin`, and `NoCleanupPluginMixin`? Give a concrete reason why a plugin might use each.
3. What happens when `StopConsumeTaskError` is raised during `run()`? Does `cleanup()` still run?
4. In `tasks.py`, in what order are plugins instantiated? What does the ordering imply about which plugin's side effects are visible to later plugins?

**Deliverable:** Answer all four questions in writing. For question 3, trace the exception through the calling code in `tasks.py`.

---

## Kata 2: The Override Merge

**File:** [src/documents/data_models.py:38-99](../../src/documents/data_models.py#L38-L99)

**Questions:**
1. `update()` has two behaviors: "last writer wins" for scalar fields and "merge and deduplicate" for list fields. Write down which fields use each behavior.
2. What happens if `other.tag_ids = []` (empty list)? Does this mean "remove all tags" or "no change to tags"? Trace the code.
3. `update()` modifies `self` in-place and also returns `self`. What does this enable at the call site?
4. `owner_id` uses last-writer-wins. Is this the right behavior? When would you want the first-writer to win for owner?

**Deliverable:** Answer all four questions. For question 2, write out the exact state of `self.tag_ids` after `update()` when `self.tag_ids = [1, 2]` and `other.tag_ids = []`.

---

## Kata 3: The Permission Check

**File:** [src/documents/permissions.py](../../src/documents/permissions.py)

**Questions:**
1. `PaperlessObjectPermissions.has_object_permission()` has three branches. Draw a flowchart of the decision tree.
2. When is `has_global_statistics_permission` called? Why does it use `getattr(request, "user", None)` rather than `request.user`?
3. `set_permissions_for_object(merge=True)` vs `merge=False` — what is the difference in terms of SQL queries executed?
4. The function accepts both `users` (list of `User` objects) and `user_ids` (list of ints). Why provide both interfaces? When would you use each?

**Deliverable:** The flowchart for question 1. Written answers for 2-4.

---

## Kata 4: The Serializer Validation

**File:** [src/documents/serialisers.py:1-165](../../src/documents/serialisers.py#L1-L165)

**Questions:**
1. `DynamicFieldsModelSerializer.__init__()` accepts a `fields` parameter. Trace how `fields` is used to modify the serializer. What happens if `fields=["id", "title"]` is passed?
2. `MatchingModelSerializer.validate()` handles DRF issue #7173. Read the comment and the code. What does `self.instance` contain during a PATCH request? During a POST? Why does the uniqueness check need different behavior for each?
3. `CustomFieldSerializer.validate()` generates option IDs. If an option already has an `id` field, is a new ID generated? Trace the code.
4. The serializer imports `from rest_framework import serializers` at the top level. This is a view-layer import in a serializer file. Is this a layer violation? (Refer to Module 04.)

**Deliverable:** Written answers to all four questions. For question 2, write a minimal test case (no need to run it) that would expose the DRF #7173 bug if the workaround were removed.

---

## Kata 5: The Query Filter

**File:** [src/documents/filters.py](../../src/documents/filters.py)

**Questions:**
1. What is the difference between `CHAR_KWARGS`, `ID_KWARGS`, and `INT_KWARGS`? Give an example of a URL query parameter that each would match.
2. `DocumentFilterSet` has a `is_in_inbox` filter. Trace its implementation. What database query does `?is_in_inbox=true` produce?
3. Find a filter that involves a nested FK lookup (two or more `__` separators). What is the query it generates?
4. If a user sends `?created_after=2024-13-01` (invalid month), what happens? Does Django raise a 400 error, silently ignore the parameter, or something else?

**Deliverable:** Written answers. For question 1, write three example URLs that trigger each kwargs type.

---

## Kata 6: The Suggestion Cache

**File:** [src/documents/caching.py:132-160](../../src/documents/caching.py#L132-L160)

**Questions:**
1. The function calls `cache.get_many` with three keys. List the three keys. What Redis command does `get_many` map to?
2. Under what conditions does `get_suggestion_cache` return `None` even though a cached `SuggestionCacheData` exists for the document?
3. The function calls `cache.delete(doc_key)` when the hash doesn't match. What is the race condition here: could two workers simultaneously see a stale cache hit, both call `cache.delete`, and delete each other's newly set value?
4. `LLM_CACHE_CLASSIFIER_VERSION = 1000` is a sentinel. How does the code distinguish LLM-cached suggestions from ML-cached suggestions?

**Deliverable:** Written answers. For question 3, describe the race condition (if any) in detail.

---

## Kata 7: The File Move

**File:** [src/documents/signals/handlers.py:433-667](../../src/documents/signals/handlers.py#L433-L667) — `update_filename_and_move_files`

**Questions:**
1. The function calls `instance.refresh_from_db()` at the start of the critical section (inside the `FileLock`). Why? What happens without the refresh if two saves are queued for the same document?
2. `instance.filename = str(new_filename)` is written to the instance, but `Document.objects.filter(pk=instance.pk).update(...)` is used instead of `instance.save()`. Why? What would happen if `instance.save()` were used?
3. If both `move_original` and `move_archive` are False (no files need moving), what does the function do to the database?
4. The function recursively calls itself for version documents (lines 660-667). What is the recursion termination condition?

**Deliverable:** Written answers. For question 2, explain the "infinite recursion" risk.

---

## Kata 8: The Workflow Engine

**File:** [src/documents/signals/handlers.py:854-998](../../src/documents/signals/handlers.py#L854-L998) — `run_workflows`

**Questions:**
1. The function has two modes: `use_overrides=True` (consumption) and `use_overrides=False` (post-creation). What is different about how each mode handles `WorkflowAction.WorkflowActionType.ASSIGNMENT`?
2. After the workflow loop, `document.save(update_fields=[...])` deliberately excludes `filename` and `archive_filename`. The comment explains why. Write one sentence summarizing the invariant that this enforces.
3. `document.refresh_from_db()` is called at the start of each workflow iteration. Write a scenario where skipping this refresh causes a bug.
4. When `has_move_to_trash_action` is set, `execute_move_to_trash_action` is called **after** the `WorkflowRun.objects.create()` call. Is this ordering important? What would change if it ran before?

**Deliverable:** Written answers. For question 3, write the specific race condition scenario.

---

## Kata 9: The Angular State Service

**File:** [src-ui/src/app/services/document-list-view.service.ts](../../src-ui/src/app/services/document-list-view.service.ts)

**Questions:**
1. `listViewStates` is a `Map<number, ListViewState>` keyed by **saved-view id** (`_activeSavedViewId`). What is the `null` key used for?
2. The constructor-time code reads `DOCUMENT_LIST_SERVICE.CURRENT_VIEW_CONFIG` from localStorage and passes it to `restoreListViewState(savedState)`. What happens on first load when there is no localStorage entry, and what happens when the stored JSON is malformed?
3. The document list is exposed as a plain getter (`get documents()` returns `this.activeListViewState.documents`), not as an Observable. How does a component learn that `reload()` has replaced the list? What would change if the component used `ChangeDetectionStrategy.OnPush`?
4. The service is `providedIn: 'root'`. What are the implications for test isolation? If test A mutates `listViewStates`, does test B see the change?

**Deliverable:** Written answers. For question 4, explain how to reset the service state between tests.

---

## Kata 10: The Celery Task Lifecycle

**Files:** [src/paperless/celery.py](../../src/paperless/celery.py) and [src/documents/signals/handlers.py:1003-1314](../../src/documents/signals/handlers.py#L1003-L1314)

**Questions:**
1. The `before_task_publish` signal handler creates a `PaperlessTask` record in the **publishing process** (the Django web process), not the worker process. Why? What would be missing if this were done in `task_prerun` instead?
2. `task_postrun_handler` explicitly returns early for `FAILURE` states and defers to `task_failure_handler`. What is the benefit of this separation?
3. `task_revoked_handler` fires for tasks that are cancelled before execution. In the handler, `task_postrun` does NOT fire for pre-start revocations. Why does this matter for the `PaperlessTask` state machine?
4. `worker_process_init` closes the DB connection pool. Why is this necessary? What would happen without it?

**Deliverable:** Written answers. For question 1, explain what data the publish signal has access to that the prerun signal does not.
