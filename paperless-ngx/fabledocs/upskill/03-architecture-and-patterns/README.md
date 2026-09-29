# 03 — Architecture and Patterns

The judgment track. Cartography told you *where*; this track teaches *why it's shaped that way, what it costs, and when it breaks*.

1. [01-boundaries-and-layers.md](01-boundaries-and-layers.md) — who owns what; real boundary wins and real leaks.
2. [02-data-model-and-persistence.md](02-data-model-and-persistence.md) — schema, transactions, migrations, the three-store consistency problem.
3. [03-validation-auth-and-permissions.md](03-validation-auth-and-permissions.md) — every validation layer; the owner/object-permission model; what juniors miss vs what seniors check.
4. [04-side-effects-async-and-reliability.md](04-side-effects-async-and-reliability.md) — Celery, retries, idempotency, and where side effects hide.
5. [05-pattern-catalog.md](05-pattern-catalog.md) — 16 recognition-trained pattern cards.
6. [06-architecture-critique.md](06-architecture-critique.md) — strongest choices, real risks, and what to change first. Doubles as system-design interview prep (cross-linked from [08-.../04](../08-interview-prep/04-system-design-from-this-repo.md)).

Vocabulary contract for this track (also interview vocabulary): **invariant** = a condition that must always hold (ASN uniqueness); **boundary** = a line where representation or ownership changes (REST API, task queue); **contract** = shapes/behavior others rely on; **idempotency** = safe to run twice; **blast radius** = how much can break if this goes wrong. Each is defined again in context where used.
