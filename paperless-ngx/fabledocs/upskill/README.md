# Paperless-ngx Upskill Curriculum

A training lab built on this repository for one learner: a **junior fullstack JS engineer** (React/Node/TS-style CRUD experience) who wants to reach mid-level fast, build senior judgment, and pass interviews for mid-level fullstack roles. Every page teaches two things at once: *where things live in this repo* and *the transferable pattern you can name in any codebase — and in an interview*.

## What this repo is

Paperless-ngx is a community-maintained document management system: you feed it scans, PDFs, and email attachments; it OCRs them, extracts text and dates, auto-classifies them with a trained model, indexes them for full-text search, and serves them through a web UI with per-object permissions, share links, and automation workflows. The backend is **Django 5.2 + Django REST Framework**, with **Celery** workers over Redis doing all heavy processing, **Tantivy** for search, and Postgres/MariaDB/SQLite for persistence ([pyproject.toml](../../pyproject.toml#L16-L82)). The frontend is a separate **Angular 21 + TypeScript** SPA in [src-ui/](../../src-ui/src/app), talking to the API over REST and a WebSocket status channel. It is a mature, security-conscious codebase (~41k lines of backend Python excluding tests and migrations, ~105k including them; hundreds of frontend components) — big enough that navigating it *is* the skill being trained.

The stack twist for you: the frontend is squarely in your JS/TS lane; the backend is Python. That is deliberate practice — mid-level engineers are expected to read an unfamiliar server language and still find the validation boundary, the transaction, and the authorization check. Each backend module here maps the Django idea to its Node/Express/Nest equivalent.

## Tracks

| Track | Directory | What you get |
| --- | --- | --- |
| Cartography | [01-codebase-cartography/](01-codebase-cartography/README.md) | System map, reading order, glossary, 7 traced key flows |
| Stack mastery | [02-stack-and-language-mastery/](02-stack-and-language-mastery/README.md) | Angular/TS deep mental models + Django/Celery for JS devs |
| Architecture | [03-architecture-and-patterns/](03-architecture-and-patterns/README.md) | Boundaries, data model, authz, async reliability, 16 pattern cards, critique |
| Reading gym | [04-code-reading-gym/](04-code-reading-gym/README.md) | Annotation drills, trace tables, fake-code contrasts, review katas |
| Quality | [05-quality-engineering/](05-quality-engineering/README.md) | Testing, debugging, performance, security checklist, observability |
| Contribution | [06-contribution-practice/](06-contribution-practice/README.md) | 16 junior tickets, 12 mid-level tickets, 6 senior projects, katas |
| Career | [07-career-and-collaboration/](07-career-and-collaboration/README.md) | Review mindset, PRs/RFCs, maintainer communication |
| **Interview prep** | [08-interview-prep/](08-interview-prep/README.md) | 40 question cards (14 JS/TS + 12 frontend + 14 API/data, mostly repo-anchored), system design walkthrough, STAR stories, cram plan |
| Reference | [09-reference/](09-reference/) | Command cheatsheet, risk register, rubrics, verification log |

## How to use it

- **One weekend:** do [00-fast-track.md](00-fast-track.md) end to end. Nothing else.
- **Two weeks:** fast track → [01-.../05-key-flows.md](01-codebase-cartography/05-key-flows.md) → [03-.../05-pattern-catalog.md](03-architecture-and-patterns/05-pattern-catalog.md) → two junior tickets from [06-.../01-good-first-tickets.md](06-contribution-practice/01-good-first-tickets.md) → the reading gym drills.
- **Interview in two weeks:** go straight to [08-interview-prep/07-two-week-cram-plan.md](08-interview-prep/07-two-week-cram-plan.md); it schedules everything else.
- **Eight weeks / ongoing:** tracks 01→05 in order, one contribution ticket per week, interview prep interleaved from week 3.

**Recommended paths by profile**

- *Brand-new junior:* 00 → 01 (all) → 02 → 04 (drills before katas) → one Easy ticket.
- *Junior comfortable with TS/Angular or React:* 00 → 01-05-key-flows → 03 → 04 review katas → Medium tickets.
- *Mid-level, new to this repo:* 01-01-system-map → 03-06-architecture-critique → 05 → senior katas.
- *Senior doing architecture review:* [03-.../06-architecture-critique.md](03-architecture-and-patterns/06-architecture-critique.md) + [09-reference/risk-register.md](09-reference/risk-register.md).
- *Candidate, interview in two weeks:* [08-interview-prep/07-two-week-cram-plan.md](08-interview-prep/07-two-week-cram-plan.md).

## Conventions

- **File anchors** look like [consumer.py#L979-L1030](../../src/documents/consumer.py#L979-L1030) — repo-relative path plus line range, verified at authoring time (see [verification log](09-reference/verification-log.md)). Line numbers drift as upstream moves; the symbol names won't.
- **Fake code is labeled.** Any snippet that isn't from this repo starts with `// Illustrative fake code: not from this repo` (or the `#` Python equivalent). Everything else is real.
- **Commands** are marked __verified__ (actually run while authoring) or __inferred__ (read from manifests/CI). Almost everything here is __inferred__ — this pack was authored on Windows and the repo targets Linux/macOS.
- **Drills grade themselves.** Each drill ends with Basic/Solid/Strong criteria. Grade honestly; "Strong" always requires naming an invariant, a risk, or an alternative — that is also what separates a mid-level interview answer from a junior one.
- **Uncertainty is labeled.** Anything not directly read is marked *investigate* or *inferred*, never asserted.
- **Status 2026-10-06:** re-verified statically against the repo's single snapshot commit (v2.20.15 unchanged). All line anchors still resolve; two seams were sharpened — the dedupe TOCTOU (checksum uniqueness was *removed* by migration 0005) and the webhook SSRF defense (private-IP block is opt-in, default off). Details in the [verification log](09-reference/verification-log.md) and [risk register](09-reference/risk-register.md) row 13.

## The mindset ladder

- **Junior asks:** "How do I make it work?"
- **Mid-level asks:** "Is this the right pattern? What does it cost? Where does it break?"
- **Senior asks:** "What does this commit us to, who pays that cost over time, and how do we shrink the blast radius?"

Interviews for mid-level roles test exactly the second and third questions. When an interviewer says "tell me about pagination," they are not asking for a definition — they want you to say something like "paperless-ngx caps a `listAll()` call at page_size 100000 and caches it with `shareReplay` ([abstract-paperless-service.ts#L81-L96](../../src-ui/src/app/services/rest/abstract-paperless-service.ts#L81-L96)), which is fine for tags but would be a memory bomb for documents — so documents go through real server pagination instead." Concrete example, tradeoff, failure mode. This curriculum exists to give you a hundred of those.
