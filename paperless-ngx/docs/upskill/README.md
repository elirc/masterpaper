# Paperless-ngx Upskill Curriculum

This curriculum turns this repository into a training lab for a junior engineer growing toward mid-level and senior judgment. It is not a product manual. It teaches how this specific codebase works while using it to practice transferable engineering skills: reading unfamiliar systems, changing behavior safely, testing, debugging, reviewing, and reasoning about risk.

Paperless-ngx is a document management system that ingests scans, email attachments, and uploaded files, extracts searchable text, stores documents and metadata, and exposes the result through a Django REST API and Angular web UI. The backend lives under [`src/`](../../src), with Django apps for core settings, documents, mail ingestion, and AI features. The frontend lives under [`src-ui/`](../../src-ui) and talks to the backend through typed Angular services. Runtime work is split across web requests, Celery tasks, Channels websockets, Redis, a database, filesystem storage, and optional services such as Tika/Gotenberg. This makes the repo useful for learning real production boundaries: API contracts, permissions, async work, file IO, indexing, and operational configuration.

## How To Use This

**One weekend:** start with [`00-fast-track.md`](00-fast-track.md), then read [`01-codebase-cartography/05-key-flows.md`](01-codebase-cartography/05-key-flows.md). Trace upload and search before attempting a small docs or UI test ticket.

**Two weeks:** read cartography, stack mastery, testing, and the first five good-first tickets. For each feature you study, fill one trace table and one review kata before writing code.

**Eight weeks:** work module by module. Week 1 maps the system. Weeks 2-3 focus on Python/Django/DRF/Celery and Angular/RxJS. Weeks 4-5 cover architecture, permissions, persistence, and async reliability. Weeks 6-7 practice tests, debugging, performance, and security. Week 8 writes a small RFC and one mid-level feature plan.

**Ongoing contribution practice:** use [`06-contribution-practice`](06-contribution-practice/README.md) as a backlog of realistic practice tickets. Before opening a real PR, check [`CONTRIBUTING.md`](../../CONTRIBUTING.md#L1-L37), prefer existing feature requests for enhancements, and avoid unrelated refactors.

## Learning Tracks

| Track | Start Here | Outcome |
| --- | --- | --- |
| Codebase cartography | [`01-codebase-cartography`](01-codebase-cartography/README.md) | Name the major surfaces and trace real flows. |
| Stack mastery | [`02-stack-and-language-mastery`](02-stack-and-language-mastery/README.md) | Explain Python/Django/DRF/Celery/Angular patterns through repo code. |
| Architecture judgment | [`03-architecture-and-patterns`](03-architecture-and-patterns/README.md) | Identify boundaries, invariants, risks, and migration paths. |
| Active reading | [`04-code-reading-gym`](04-code-reading-gym/README.md) | Annotate code, compare fake bad code, and review PR scenarios. |
| Quality engineering | [`05-quality-engineering`](05-quality-engineering/README.md) | Add tests, debug systematically, and check performance/security. |
| Contribution | [`06-contribution-practice`](06-contribution-practice/README.md) | Move from safe small PRs to design-backed projects. |
| Collaboration | [`07-career-and-collaboration`](07-career-and-collaboration/README.md) | Communicate like a trusted maintainer. |

## Recommended Paths

**Brand-new junior:** read the fast track, then the system map, glossary, language runtime model, testing strategy, and the first five good-first tickets.

**Junior with stack familiarity:** read key flows, boundaries, validation/auth, writing tests here, debugging scenarios, and review katas.

**Mid-level engineer new to this repo:** start with file reading order, key flows, pattern catalog, data model, async/reliability, risk register, and mid-level tickets.

**Senior doing architecture review:** read boundaries, architecture critique, performance, security, risk register, senior build projects, and RFC guidance.

## Conventions

- File anchors use relative links when practical, such as [`src/paperless/urls.py`](../../src/paperless/urls.py#L70-L90). If an anchor would be noisy, the docs use `path:line-line`.
- Fake code is always labeled `Illustrative fake code: not from this repo.`
- Drills are meant to be written down. A strong learner produces trace notes, not just mental answers.
- Self-grading uses observable behaviors: can you locate, explain, modify, test, and defend a change?
- Verification notes list inspected files, commands, and uncertainty. Treat uncertain claims as invitations to investigate.

## Senior Mindset

A junior asks, "How do I make it work?" A mid-level engineer asks, "Is this the right pattern for this codebase?" A senior asks, "What does this commit us to, who pays the cost, and how do we reduce risk?" This repo gives you room to practice all three: make the upload flow work, fit the existing DRF/Celery/Angular patterns, then reason about permissions, retries, search consistency, and operational blast radius.

## Verification Notes

Inspected root metadata (`README.md`, `CONTRIBUTING.md`, `pyproject.toml`, `src-ui/package.json`, CI workflows), backend core files under `src/`, frontend routes/services under `src-ui/src/app`, Docker compose files, tests, and git state. No product code was changed.
