# 08 — Interview Prep

Target: **mid-level fullstack JS** loops. Typical structure: recruiter screen → technical deep-dive (JS/TS/framework) → practical coding → system design → behavioral. Some loops add a debugging or code-review round — increasingly common and badly prepared-for; we train them explicitly.

## How to use this repo as your portfolio

You spent weeks inside a real 26k-line production system. That is your unfair advantage: while other candidates define terms, you cite lines. The golden rule for every answer:

> **Concrete example → tradeoff → failure mode.** Never stop at the definition.

Junior: "Idempotency means safe to retry." You: "Idempotency means safe to retry — paperless-ngx retries webhooks up to 3 times with backoff, so receivers can see duplicates; that's why its *consumption* task is deliberately NOT retried: it deletes source files on success, so a retry would have different semantics. Retry policy has to follow idempotency."

## Contents

| File | Cards | Anchored |
| --- | --- | --- |
| [01-js-ts-node-deep-dive.md](01-js-ts-node-deep-dive.md) | 14 | ~80% |
| [02-frontend-framework-questions.md](02-frontend-framework-questions.md) | 12 | ~90% |
| [03-api-and-data-modeling-questions.md](03-api-and-data-modeling-questions.md) | 14 | ~90% |
| [04-system-design-from-this-repo.md](04-system-design-from-this-repo.md) | 1 full walkthrough + 4 variations | 100% |
| [05-debugging-and-code-review-rounds.md](05-debugging-and-code-review-rounds.md) | 6 timed simulations | 100% |
| [06-behavioral-star-stories.md](06-behavioral-star-stories.md) | 9 worksheets | sourced from tracks 03–06 |
| [07-two-week-cram-plan.md](07-two-week-cram-plan.md) | day-by-day schedule | — |

Practice protocol for every card: answer **aloud**, 90 seconds, before reading the graded answers. Reading without speaking trains recognition, not recall — interviews test recall under pressure.
