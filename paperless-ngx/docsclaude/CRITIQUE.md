# Curriculum Self-Critique

This document is an honest assessment of what this curriculum gets right, what it gets wrong, and where its coverage is thin. Read it before recommending the curriculum to others.

---

## What This Curriculum Does Well

**It teaches from real code, not toy examples.** Every pattern is anchored to a specific file and line range. The reader can verify every claim by opening the source. This is harder to write but substantially more valuable than abstract explanations.

**It teaches the why, not just the what.** The `transaction.atomic()` module doesn't just say "use transactions" — it explains what's inside the transaction, what's outside, and the performance trade-off that drove the design decision. The reader learns to reason about new situations, not just apply memorized patterns.

**It names the bugs.** Each pitfall checklist is grounded in real failure modes. "N+1 if you add a SerializerMethodField that calls `get_perms(user, obj)`" is a specific, actionable warning — not "watch out for performance."

**It acknowledges the codebase's technical debt.** The missing service layer critique in Module 04 is honest: this is how the codebase works, and here's what's wrong with it. Curricula that pretend the code under study is perfect don't prepare readers to work on real codebases.

---

## What This Curriculum Gets Wrong or Incomplete

**Coverage of the Angular test suite is thin.** The curriculum mentions Jest and Playwright but doesn't go deep into how to write Angular component tests or E2E tests for the specific UI patterns in this codebase. The `document-detail.component.ts` has complex form logic that deserves a dedicated testing section. A learner who completes this curriculum will be comfortable with Python tests but unprepared for Angular testing.

**Module 01 is heavy on concepts, light on exercises.** The language and runtime module covers many patterns (StrEnum, TypedDict, Protocols, structural typing) in a compressed space. A learner new to Python 3.11+ features would benefit from more graduated exercises before the integrative ones.

**The LlamaIndex / LLM integration is not covered.** The codebase has a significant LLM feature (`llmindex_index`, `update_document_in_llm_index`, the AI config system). This curriculum treats it as out-of-scope. A learner who needs to modify the AI features will need to supplement this curriculum.

**The email integration is mentioned but not taught.** `paperless_mail/` is a complete subsystem with its own models, tasks, and IMAP handling. It's mentioned in the validation boundaries (Module 04) but there's no dedicated module. The drill asking "find the mail ingestion code and analyze its validation" presupposes familiarity with a subsystem the curriculum never explains.

**The barcode/collation pipeline is not covered.** `BarcodePlugin` and `CollatePlugin` are referenced in the plugin chain but not explained. Learners working on multi-page document handling or ASN-from-barcode features will have a gap.

**Module 07 (Career Skills) is generic.** The code review and RFC sections could apply to any codebase. Only the interview prep questions are specific to this stack. The PR examples use placeholder content rather than examples from actual PRs in the paperless-ngx repository.

---

## Citation Verification

The following line numbers were verified against the actual source files:

- `src/documents/consumer.py:586-650` (transaction.atomic): the opening is verified, but the block actually runs to the `except` at ~760 and includes the file writes. See the status note below.
- `src/documents/consumer.py:427-475` (MIME detection) — verified
- `src/documents/models.py:18-19` (conditional auditlog import) — verified
- `src/documents/caching.py:50` (`read_cache = caches["read-cache"]`) — verified
- `src/documents/caching.py:53-123` (LRUCache, StoredLRUCache) — verified
- `src/documents/caching.py:132-160` (get_suggestion_cache) — verified
- `src/documents/classifier.py:136-154` (HMAC) — verified
- `src/documents/signals/handlers.py:149` (update_fields correspondent) — verified
- `src/documents/signals/handlers.py:854-998` (run_workflows) — verified
- `src/documents/tests/conftest.py:38-61` (paperless_dirs) — verified

> **Status 2026-10-06 (re-verification pass):** the repo now has a single snapshot commit ("Back up Desktop workspace snapshot"). All ~100 `path:line` anchors in this tree were re-checked against it. Every cited file exists and every range is within its file. The anchors listed above still land on the named code (`conftest.py:38-61` spans `paperless_dirs` *and* `_media_settings`). Substantive errors found and corrected in this pass:
>
> - **Transaction scope (04/03, 00, 04/05, 06/04, 07/03):** the consumer copies files *inside* `transaction.atomic()`, not after commit.
> - **`transaction.on_commit` (04/03, 04/05):** described as used, but there is no non-test call in `src/`.
> - **Webhook SSRF (05/05):** described as "no defense," but `paperless/network.py` + `WebhookTransport` implement scheme/port/IP checks with IP pinning. Internal targets are still allowed by default (`PAPERLESS_WEBHOOKS_ALLOW_INTERNAL_REQUESTS=true`).
> - **Duplicate rejection (04/02, 04/03, 04/05, 07/03):** only happens with `CONSUMER_DELETE_DUPLICATES`, which is off by default. The new dedupe TOCTOU aside notes that `Document.checksum` has no unique constraint.
> - **Audit log in tests (05/01, 05/02, 05 exercises, 04/03):** the flag defaults to *on* and is exercised by tests. Only coverage reporting excludes it.
> - **Test infrastructure (05/01, 05/02):** the pytest config block, `paperless.settings.testing`, `test_api.py`, `test_matching.py`, and `src/conftest.py` were phantoms.
> - **Angular state (02/02, 06/01):** no service uses `BehaviorSubject`, there are zero `signal()` calls, and `currentDocuments$` does not exist.
> - **Other:** mail passwords are stored in plaintext, not encrypted. Docker runs Celery inside the webserver container via s6. `docker/compose.yml` → `docker/compose/`.
> - **Links:** every source link in module subfolders used `../src/...`, which resolves to the non-existent `docsclaude/src/`. Fixed to `../../src/...`.

**Line numbers are accurate as of the commit referenced at curriculum creation time.** The codebase is actively maintained. If you're reading this more than a few months after the curriculum was written, re-verify line numbers before citing them.

---

## What to Do If You Find an Error

1. Check the source file at the cited line range. If the code has moved, search for the function or class name.
2. If the description is factually incorrect (not just stale), it's a bug in the curriculum.
3. If you're using this curriculum in a team context, file an issue against the curriculum with the correct line range or description.

---

## The Fundamental Limitation

**This curriculum cannot teach you to write good code. It can only teach you to read and reason about it.**

The only way to develop the muscle memory for writing correct, performant, well-tested code is to write a large amount of code and receive feedback on it. The Practice Tracks (Module 06) are the closest this curriculum gets to that. Use them.

The senior katas are valuable specifically because they require reasoning without a correct answer key. The rubrics describe quality of reasoning, not specific conclusions. Do them seriously.

---

## Expected Learning Time

| Module | Estimated time (focused study) |
|---|---|
| 00 Fast Track | 8 hours |
| 01 Language and Runtime | 12-16 hours |
| 02 Angular Deep Dive | 10-14 hours |
| 03 Server Mastery | 12-16 hours |
| 04 Architecture and Patterns | 10-14 hours |
| 05 Quality Engineering | 8-12 hours |
| 06 Practice Tracks | 20-40 hours |
| 07 Career Skills | 6-8 hours |

Total: 86-128 hours of focused study. This is 8-10 weeks at 10-14 hours per week — achievable alongside a full-time job if treated seriously, or in 3-4 weeks if done full-time.

The Practice Tracks estimate is the widest range because it depends heavily on the difficulty of the tickets and projects chosen. Expert tickets can take a full day for an experienced engineer; a beginner might take a week.

---

## What This Curriculum Does Not Replace

- Working on a real team with code review from experienced engineers
- Reading the official documentation for Django, DRF, Angular, Celery
- Building features that users actually use (the feedback loop of "does this work in practice?")
- The paperless-ngx community (issues, discussions, PRs) as a source of context for why specific decisions were made
