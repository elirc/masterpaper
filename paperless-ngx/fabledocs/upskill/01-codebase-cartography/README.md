# 01 — Codebase Cartography

Before you can change a codebase safely you must be able to answer: where does a request enter, who owns each layer, and where do side effects happen. This track builds that map for paperless-ngx.

1. [01-system-map.md](01-system-map.md) — repo shape, runtime processes, ownership, public vs private surfaces.
2. [02-file-reading-order.md](02-file-reading-order.md) — 28 files in reading order, with junior/mid/senior paths.
3. [03-domain-glossary.md](03-domain-glossary.md) — the product nouns (correspondent, ASN, storage path…) with code locations.
4. [04-runtime-and-tooling-map.md](04-runtime-and-tooling-map.md) — uv/pnpm, build, test, the four runtime processes.
5. [05-key-flows.md](05-key-flows.md) — seven end-to-end flows with trace tables and drills. **The most important file in this track.**

Transferable skill: this is exactly what you do in week one of any new job — and "walk me through how you approach an unfamiliar codebase" is a standard mid-level interview question. Your answer after this track: *"Entry points first (urls/router), then the schema, then one full write path end to end, then where authorization and side effects live."*
