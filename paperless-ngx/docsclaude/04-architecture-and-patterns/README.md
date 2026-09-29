# Module 04 — Architecture and Patterns

**Week 5–6 | Prerequisites: Modules 01–03**

This module is about taste: turning "I can read the code" into "I can argue about whether the code is right." It covers the layering decisions, validation model, plugin architecture, workflow engine, and caching patterns that make this codebase work and the places where they fall short.

Every file in this module asks you to do something harder than reading: to form and defend an opinion about a design choice.

---

## Files in This Module

| File | Topic |
|---|---|
| [01-layering.md](01-layering.md) | The layer diagram, who talks to whom, the cost of mixing layers |
| [02-validation-and-boundaries.md](02-validation-and-boundaries.md) | Where untrusted becomes trusted, the error class hierarchy |
| [03-transactions-and-audit.md](03-transactions-and-audit.md) | Transaction scopes, audit logging, fail-closed design |
| [04-derived-data-and-caching.md](04-derived-data-and-caching.md) | What's stored vs. derived, the LRU and Redis cache layers |
| [05-patterns-catalog.md](05-patterns-catalog.md) | 15+ named patterns from the codebase with file anchors |
| [exercises.md](exercises.md) | Open-ended design questions with rubrics |

---

## What Architecture Is

Architecture is the set of decisions that are hard to change later. Choosing Django vs. FastAPI is an architectural decision — it shapes everything from URL routing to ORM to test patterns. Choosing to put validation in serializers vs. in service classes is an architectural decision — it shapes where your tests go and where bugs hide.

This module names the decisions paperless-ngx made and argues for why. Some are excellent. Some are compromises. Some are technical debt. By the end of this module, you should be able to identify which is which.
