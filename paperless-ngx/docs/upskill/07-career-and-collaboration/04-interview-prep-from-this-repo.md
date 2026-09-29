# Interview Prep From This Repo

## Language/Runtime Questions

Question: Why should upload queue OCR instead of doing it in the request?  
Junior: "It might be slow."  
Mid-level: "The API validates and enqueues in [`PostDocumentView`](../../../src/documents/views.py#L3098-L3160), while Celery runs [`consume_file`](../../../src/documents/tasks.py#L123-L220)."  
Senior: "It separates latency budgets, failure visibility, retry/idempotency, and operational scaling; it also introduces scratch-file and queue availability risks."

## Framework Questions

Question: What belongs in a DRF serializer here?  
Junior: "Fields."  
Mid-level: "Request/response shape and validation, like [`PostDocumentSerializer`](../../../src/documents/serialisers.py#L2088-L2178)."  
Senior: "Serializer validation should not hide side effects or authorization. Object visibility still belongs in permission/query layers."

## Debugging Questions

Question: Search misses a document. Where do you look?  
Junior: "Search code."  
Mid-level: "Check `UnifiedSearchViewSet`, Tantivy backend, and tests under `src/documents/tests/search/`."  
Senior: "Determine whether the issue is query parsing, permission filtering, stale index, or DB/API intersection, then add a regression test."

## System Design Questions

Question: How would you add reliable workflow webhooks?  
Junior: "Call the webhook when workflow runs."  
Mid-level: "Validate URL and add tests."  
Senior: "Use an outbox, idempotency key, retry policy, redacted error state, rollout plan, and migration."

## Code Review Questions

Question: A PR adds `Document.objects.get(pk=id)` in a new endpoint. What do you say?  
Junior: "Maybe check permissions."  
Mid-level: "Use `PaperlessObjectPermissions` or owner-aware filtering."  
Senior: "This is a blocking IDOR risk; scope through the existing permission-aware queryset and add owner/granted/forbidden tests."

## Behavioral Prompts

- Tell me about a time you reduced risk before implementing. Use the compatibility/RFC pattern from [`CONTRIBUTING.md`](../../../CONTRIBUTING.md#L1-L18).
- Tell me about debugging an async issue. Use upload/websocket status.
- Tell me about reviewing for security. Use search permissions or share links.
- Tell me about performance. Use `DocumentViewSet.get_queryset`.
