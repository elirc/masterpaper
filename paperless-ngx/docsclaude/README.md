# Paperless-ngx Engineering Curriculum

This curriculum uses the paperless-ngx codebase as a laboratory for upskilling a junior software engineer to mid/senior level. It covers the full stack: Python/Django backend, Angular frontend, Celery async processing, Django Channels WebSockets, and the domain of document management systems.

**Who this is for:** A junior or early-mid engineer who can read code but hasn't yet internalized why code is written the way it is. You should know basic Python and have touched a web framework. You don't need to know Django or Angular specifically — you'll learn them here, grounded in production code.

**What makes this different:** Every concept is anchored to a real file and line range in this repository. No toy examples, no synthetic demos. When this curriculum says "here is how transactions work," it shows you the actual transaction in `consumer.py`. When it says "here is how Angular services cache data," it points to `abstract-paperless-service.ts`. The goal is not to teach you paperless-ngx — it is to teach you the language, frameworks, and architectural reasoning that this codebase demonstrates.

**The learning contract:** You are not a passive reader here. Every module ends with drills that require you to open files, modify code, and explain your reasoning. Skipping the drills is how people stay junior for years.

---

## The Stack at a Glance

| Layer | Technology |
|---|---|
| Backend language | Python 3.11+ (`requires-python = ">=3.11"`) |
| Web framework | Django ~5.2.13 + Django REST Framework ~3.16 |
| Async tasks | Celery ~5.6.2 (`celery[redis]`) + Redis |
| Real-time | Django Channels ~4.2 + channels-redis |
| ASGI server | Granian ~2.7 (`granian[uvloop]`) |
| Search | Tantivy ~0.26 (Rust FTS, Python bindings) |
| OCR | ocrmypdf ~17.4 + Tesseract; Tika; Gotenberg |
| AI | LlamaIndex (`llama-index-core>=0.14.21`) + OpenAI-like/Ollama LLMs, FAISS vector store |
| Frontend framework | Angular ~21.2 |
| Frontend language | TypeScript ^5.9.3 |
| Reactive library | RxJS ^7.8.2 |
| UI library | ng-bootstrap ^20 + Bootstrap ^5.3.8 |
| PDF viewer | pdf.js (`pdfjs-dist` ^5.6) |
| Frontend testing | Jest 30 + jest-preset-angular ^16 via `@angular-builders/jest` (`pnpm test` = `ng test`) |
| E2E testing | Playwright ^1.59 |
| Backend testing | pytest ~9.0 + pytest-django ~4.12 + pytest-xdist + Factory Boy |
| Python package manager | uv |
| Frontend package manager | pnpm 10.17.1 (`packageManager`) |
| Linter (Python) | ruff |
| Type checker | mypy (with django-stubs) |

Versions are the specifiers in `pyproject.toml` and `src-ui/package.json`, verified 2026-10-06 against this repo's single snapshot commit ("Back up Desktop workspace snapshot"). Resolved versions live in `uv.lock` and `src-ui/pnpm-lock.yaml`.

---

## Week-by-Week Journey

| Week | Module | Goal |
|---|---|---|
| 1 | 01 — Language & Runtime Core (Python) | Understand Python's execution model, type system, async model (Celery + asyncio), and how uv manages dependencies |
| 2 | 01 continued (TypeScript) + 02 intro | TypeScript type system power; start Angular's rendering model |
| 3 | 02 — Angular Deep Dive | Component lifecycle, RxJS state, forms, data fetching, WebSocket integration |
| 4 | 03 — Server Mastery | Django request lifecycle, DRF serializers and viewsets, database layer, auth |
| 5 | 03 continued + 04 intro | Transactions, audit logging; start architecture module |
| 6 | 04 — Architecture and Patterns | Layering, validation boundaries, plugin system, workflow system, caching |
| 7 | 05 — Quality Engineering | Testing strategy, debugging, performance, security |
| 8 | 06 + 07 — Practice + Career | Tickets, builds, senior katas, code review, PR writing, interview prep |

This schedule is tight. A disciplined junior spending 2–3 hours per weekday and 4–6 hours per weekend day can finish in 8 weeks. Slower pace is fine — the modules are independent enough that you can revisit 01 after finishing 04.

---

## Module Index

| Module | File | Hook |
|---|---|---|
| Fast Track | [00-fast-track.md](00-fast-track.md) | One-weekend orientation for time-constrained learners |
| 01 — Language & Runtime Core | [01-language-and-runtime-core/](01-language-and-runtime-core/README.md) | Python's memory model, type system, async, uv/pnpm tooling, TypeScript advanced types |
| 02 — Angular Deep Dive | [02-angular-deep-dive/](02-angular-deep-dive/README.md) | Angular's render cycle, RxJS state primitives, forms, HTTP services, WebSockets |
| 03 — Server Mastery | [03-server-mastery/](03-server-mastery/README.md) | Django request lifecycle, DRF viewsets and serializers, ORM and transactions, Celery, auth |
| 04 — Architecture and Patterns | [04-architecture-and-patterns/](04-architecture-and-patterns/README.md) | Layering, plugin system, workflow engine, validation boundaries, caching, 15+ named patterns |
| 05 — Quality Engineering | [05-quality-engineering/](05-quality-engineering/README.md) | Test pyramid, pytest-django recipes, systematic debugging, performance, OWASP checklist |
| 06 — Practice Tracks | [06-practice-tracks/](06-practice-tracks/README.md) | 10 reading katas, 10 modify tickets, 5 build projects, 10 senior katas |
| 07 — Career Skills | [07-career-skills/](07-career-skills/README.md) | Code review mindset, PR/RFC writing, 50 interview questions from this codebase |
| Critique | [CRITIQUE.md](CRITIQUE.md) | Honest self-assessment of this curriculum's strengths and gaps |

---

## Conventions Used Throughout

**File references** link directly to source with line ranges:
```
[src/documents/consumer.py:408-500](../src/documents/consumer.py#L408-L500)
```
Links are relative to the file you are reading. `docsclaude/` sits inside `paperless-ngx/`, so top-level pages use `../src/...` and pages inside a module folder use `../../src/...`. Open the link in your IDE. If the line numbers have drifted since this was written, find the function by name — the code is more stable than the line numbers.

**Quoted code** is copy-pasted from the repo. If it has a citation, it is real code.

**Illustrative code** is hand-written to demonstrate a pattern more cleanly than production code allows. It is always labeled:
```python
# Illustrative — not from the repo
```
Never confuse illustrative code for actual behavior. Mislabeled examples produce confidently wrong mental models.

**Senior aside** callouts mark observations that a senior engineer would have and a junior might miss. They look like:
> **Senior aside:** *Italicized, 1–2 sentences.*

They are rare by design. When they appear, slow down and absorb them.

---

## The Senior Mindset

Senior engineers are not faster juniors. They are engineers who have accumulated enough failure that they can predict which shortcuts will hurt. They ask "what breaks this?" before they ask "does this work?" They know that readable code and correct code are different axes, and that tests are a bet against your own future self's memory. The goal of this curriculum is not to fill your head with facts — it is to give you enough real exposure that you start developing that predictive sense. That only happens if you modify code, break things, fix them, and explain your reasoning to someone who will push back.
