# Refactor And Design Katas

## Kata 1: Identify A Boundary Leak

Find duplicated permission semantics between [`StatusConsumer`](../../../src/paperless/consumers.py#L23-L34) and [`WebsocketStatusService`](../../../src-ui/src/app/services/websocket-status.service.ts#L208-L226). Self-grade: strong answer explains why frontend fallback exists and how to test parity.

## Kata 2: Propose An Outbox

Use workflow webhooks as the case. Self-grade: strong answer defines table schema, idempotency key, retry policy, redaction, and migration.

## Kata 3: Split A Large Module

Pick [`src/documents/views.py`](../../../src/documents/views.py). Self-grade: strong answer proposes ownership slices without moving code casually or breaking imports/schema.

## Kata 4: Remove Duplication

Compare visibility helpers in permissions/search/websocket. Self-grade: strong answer distinguishes true duplication from necessary runtime-specific implementation.

## Kata 5: Improve Type Safety

Target [`DocumentService.bulkEdit`](../../../src-ui/src/app/services/rest/document.service.ts#L334-L343). Self-grade: strong answer types one method without blocking legacy methods.

## Kata 6: Design A Migration

Add uniqueness for processed mail. Self-grade: strong answer handles existing duplicates, downtime, DB compatibility, and rollback.

## Kata 7: Reduce N+1

Add a fake serializer field that reads workflow runs. Self-grade: strong answer updates queryset or declines field based on cost.

## Kata 8: Write An RFC

Use compatibility retirement. Self-grade: strong answer includes motivation, current behavior, proposed change, migration, tests, risks, rollout, rollback.

## Kata 9: Review A Flawed PR

Use any review kata from [`04-code-reading-gym/04-review-katas.md`](../04-code-reading-gym/04-review-katas.md). Self-grade: strong answer blocks correctness/security kindly and gives a concrete path forward.
