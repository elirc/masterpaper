# Module 05 — Quality Engineering

**Week 7 | Prerequisites: Modules 01–04**

Quality engineering is not just writing tests. It is understanding which bugs are possible, designing systems that surface them early, and building the skills to find them when they escape to production.

This module covers the test infrastructure in paperless-ngx, how to write tests that actually catch bugs, systematic debugging, performance thinking, and the security checklist.

---

## Files in This Module

| File | Topic |
|---|---|
| [01-testing-strategy.md](01-testing-strategy.md) | How the test suite is structured, what it covers, and what it deliberately skips |
| [02-writing-tests-here.md](02-writing-tests-here.md) | The fixtures, factories, and patterns for writing new tests in this codebase |
| [03-systematic-debugging.md](03-systematic-debugging.md) | How to find bugs with reasoning, not luck |
| [04-performance-thinking.md](04-performance-thinking.md) | Query counting, profiling, and the specific performance risks in this stack |
| [05-security-checklist.md](05-security-checklist.md) | The attack surface, what's defended, and what isn't |
| [exercises.md](exercises.md) | Open-ended exercises with rubrics |

---

## What Quality Engineering Is

Writing tests is the easy part. The hard part is knowing:
- Which behaviors are worth testing (the contract), versus which are implementation details (the mechanism)
- When a test is testing the wrong thing (it passes even when the code is broken)
- How to find the bug when the test fails and gives you no stack trace
- When "it's slow in production" means "you wrote an N+1 query" versus "this algorithm is fundamentally O(n²)"

This module treats these as engineering skills, not intuition.
