# Side Effects, Async, and Reliability

A **side effect** is anything a function does beyond returning a value: writes, emails, HTTP calls, file moves. Reliability engineering is deciding *where* they happen, *what retries them*, and *how you notice failure*.

## Side-effect inventory

| Effect | Where | Retry story | Failure visibility |
| --- | --- | --- | --- |
| File writes/moves | [consumer.py#L670-L729](../../../src/documents/consumer.py#L670-L729), [handlers.py#L434](../../../src/documents/signals/handlers.py#L431-L434) | inside transaction → rollback; no retry | task FAILED status + logs |
| Search index update | signals + [tasks.py#L253-L275](../../../src/documents/tasks.py#L253-L275) | rebuildable (reconciler pattern) | sanity check / user reports |
| Webhooks | [webhooks.py#L71-L138](../../../src/documents/workflows/webhooks.py#L71-L138) | `retry_backoff=True, max_retries=3` on HTTP status errors | Celery task failure → PaperlessTask row |
| Email actions | [workflows/actions.py#L87-L189](../../../src/documents/workflows/actions.py#L87-L189) | — (*investigate*: no autoretry visible) | logs |
| Mailbox mutation (delete/move/flag) | [mail.py#L79-L208](../../../src/paperless_mail/mail.py#L79-L208) | none — external system, not idempotent by nature | ProcessedMail records |
| Pre/post-consume scripts | [consumer.py#L297-L406](../../../src/documents/consumer.py#L297-L406) | none; failure fails the consume | progress message |
| WebSocket notifications | [helpers.py / consumers.py](../../../src/paperless/consumers.py) | fire-and-forget | none (by design — advisory) |
| LLM index updates | [tasks.py#L646-L653](../../../src/documents/tasks.py#L646-L653) | task-level | logs |

## The reliability patterns present (name them in interviews)

- **Accept-then-queue**: HTTP returns a task id; heavy work is async (Flow 1). The *queue is the buffer* that absorbs load spikes — that's backpressure by design.
- **Idempotency via natural keys**: duplicate consumption is rejected by checksum ([consumer.py#L979-L1030](../../../src/documents/consumer.py#L979-L1030)); mail re-ingestion by `ProcessedMail` ledger; scheduled workflow re-runs by `WorkflowRun` history ([tasks.py#L536-L563](../../../src/documents/tasks.py#L536-L563)). None of these use an "idempotency key" header — they use domain identity, which is usually better.
- **Retries with backoff, bounded**: webhooks only ([webhooks.py#L71-L75](../../../src/documents/workflows/webhooks.py#L71-L76)). Note what is *not* retried: consumption itself — because it isn't idempotent end-to-end (originals get deleted). Retry policy must follow idempotency, never precede it. That sentence wins interviews.
- **Timeouts**: 5s webhook client timeout (L123). Every outbound call without a timeout is a worker-pool leak waiting to happen.
- **State machines on rows**: `ShareLinkBundle.status` PENDING→PROCESSING→READY/FAILED with `last_error` ([tasks.py#L657-L745](../../../src/documents/tasks.py#L656-L745)); `PaperlessTask` mirrors Celery lifecycle via signal handlers ([handlers.py#L1103-L1313](../../../src/documents/signals/handlers.py#L1103-L1313)) so users can see and acknowledge failures — **failure visibility as a product feature**.
- **Two-phase deletion**: soft delete now, hard delete + file cleanup after retention window (Flow 7) — a compensation window for human error.

## What's missing (tradeoffs to be able to argue)

- **No outbox pattern**: webhook/email tasks are enqueued during/after workflow execution; if the process dies between DB commit and broker publish, the action is lost. Low stakes here (self-hosted DMS), but know the fix: write intended effects to a DB table in the same transaction, publish from a relay. This exact gap is senior kata material ([06-.../04-refactor-and-design-katas.md](../06-contribution-practice/04-refactor-and-design-katas.md) K2).
- **At-least-once vs exactly-once**: Celery with retries = at-least-once ⇒ receivers may see duplicate webhooks (no dedupe key is sent). Correct answer in design rounds: "exactly-once is a lie; pick at-least-once + idempotent receivers."
- **No dead-letter queue**: after 3 webhook retries the failure lands in task history; nothing re-drives it automatically.

## Risky-place side effects to keep an eye on

- File renaming inside `post_save` ([handlers.py#L431-L434](../../../src/documents/signals/handlers.py#L431-L434)) — the workflow engine already collided with it once (see comment at L963-L973).
- Signal connect/disconnect around trash purge ([tasks.py#L413-L432](../../../src/documents/tasks.py#L413-L432)) — global mutable dispatch state scoped by try/finally.
- Subprocess hooks (pre/post-consume scripts) run with the worker's environment and privileges ([consumer.py#L317-L329](../../../src/documents/consumer.py#L317-L337)) — powerful, sharp, admin-configured.

## Drill

Take `send_webhook` and write its **failure matrix**: DNS fails / resolves private / connect timeout / 500 / 200-but-receiver-crashed. For each: is it retried, what state is left, what does the user see? Solid = matrix matches the decorator + transport code. Strong = you spot that `autoretry_for=(httpx.HTTPStatusError,)` means *connection* errors are NOT auto-retried (they raise `httpx.ConnectError`, outside the tuple) and can argue whether that's intentional (SSRF blocks shouldn't retry — likely deliberate; label it *investigate* before claiming it's a bug).

Interview angle: idempotency, retries, at-least-once, outbox, backpressure — the whole async vocabulary with anchors. Cross-link: [08-.../04-system-design-from-this-repo.md](../08-interview-prep/04-system-design-from-this-repo.md) step 5.
