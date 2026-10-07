# OSS Contribution Guide

Contributing to the real paperless-ngx project is the highest-fidelity practice available. This guide explains how.

---

## Before You Write Code

**Read the contributing guide:** `CONTRIBUTING.md` in the repo root. Follow it. Project maintainers receive many contributions; ones that follow the guide get reviewed faster.

**Find the right issue:**
- Search GitHub issues for `good first issue` or `help wanted` labels
- Avoid picking up issues that are already assigned or have an active PR
- If you want to work on something that has no issue, open one first and wait for feedback before writing code

**Comment on the issue before starting:** Write "I'd like to work on this, here's my approach: ..." Maintainers may have context that saves you from going in the wrong direction.

---

## Development Setup

The repo uses `uv` for Python dependencies and `pnpm` for Node.

```bash
# Python setup
uv sync --dev

# Run tests
uv run pytest src/documents/tests/ -x -v

# Frontend setup
cd src-ui
pnpm install
pnpm test:ci

# Run linting
uv run ruff check src/
uv run mypy src/
```

The `docker-compose.yml` in the repo root runs the full stack including Redis and PostgreSQL. For backend-only changes, the test suite runs against SQLite by default.

---

## What Maintainers Look For

**Tests:** Every functional change needs a test. The test must fail without the change. The test must pass with it. A PR with no tests will be asked to add them.

**Type annotations:** New functions should have type annotations. mypy should pass (`uv run mypy src/`). The baseline file (`.mypy-baseline.txt`) tracks known violations — don't add new ones.

**Migration quality:** Database migrations should be reversible when possible. Review the generated migration for correctness — Django sometimes generates suboptimal migrations.

**Changelog entry:** Check if `CHANGELOG.md` or a `changelog/` directory (with per-PR fragments) is required. The contributing guide specifies the format.

**Commit message style:** Look at recent commits in the repo for the style. Many projects use Conventional Commits (`feat:`, `fix:`, `chore:`, etc.).

---

## The Review Process

**Expect iteration:** A first review usually has 5-15 comments. This is normal. Respond to all comments, even if just "acknowledged" or "fixed."

**Don't argue with style comments:** If a maintainer says "we prefer `for x in queryset:` over `list(queryset)` here," change it. Save the discussion for architectural questions.

**Squash vs. merge:** Some projects prefer squashed commits (one commit per PR), others want the full history. The contributing guide will say.

**Don't force-push after a review starts:** It makes it impossible for reviewers to see what changed. Use a new commit for each review round, then squash at the end if required.

---

## Good First Issues in This Codebase

Based on reading the codebase, areas that tend to welcome contributions:

1. **Test coverage improvements:** The audit log code paths are thinly tested and excluded from the coverage report (`exclude_also` in `pyproject.toml`). A few `@override_settings(AUDIT_LOG_ENABLED=True)` tests already exist in `test_consumer.py` and `test_api_bulk_edit.py`. Extending them to other audited models (`Tag`, `Note`, `CustomFieldInstance`) is a contained, well-defined contribution.

2. **Validation gaps:** The codebase documents (in Module 04) things it doesn't validate. Implementing file size validation in the consumer is a small, well-scoped change.

3. **Documentation:** The API serializers have minimal docstrings. Adding `help_text` to model fields (which appear in the OpenAPI spec) improves the generated documentation.

4. **Translation:** The `locale/` directory contains translation strings. If you speak a language other than English, contributing translations is a valued but non-technical contribution.

5. **Performance tests:** The codebase has no explicit query-count tests (as far as the read found). Adding tests that assert specific query counts would prevent N+1 regressions.

---

## What Not to Do

- **Don't submit a PR that reformats all the code:** Style-only PRs are rarely accepted and generate noise in `git blame`.
- **Don't change the database schema without a migration:** The test runner will fail with `DatabaseError: relation does not exist`.
- **Don't add dependencies without justification:** New Python dependencies require adding to `pyproject.toml` and may need platform-specific wheels (see the `uv.sources` patterns in `pyproject.toml`).
- **Don't skip the test suite:** Run `pytest src/ -x` before submitting. CI will run it anyway, but submitting a failing PR wastes maintainer time.
- **Don't open a PR for an issue that's already being worked on:** Check existing PRs and issue comments.

---

## Learning From the Review

The most valuable part of an OSS contribution is the review feedback. Treat review comments as:
- Free expert feedback on your code quality
- Signals about what the project values (consistency, performance, simplicity)
- An opportunity to understand why the code is the way it is

Keep a log of the patterns you see in review comments. After three or four PRs, you'll know what reviewers care about and can self-review before submitting.

---

## A Contribution Checklist

Before submitting a PR:

- [ ] `uv run pytest src/ -x` passes locally
- [ ] `uv run ruff check src/` passes (or shows only pre-existing violations)
- [ ] `uv run mypy src/` does not add new errors to the baseline
- [ ] The test for the change fails without the code change
- [ ] The migration (if any) is reversible
- [ ] The PR description explains **why** the change is needed, not just what it does
- [ ] Related issues are linked in the PR description (`Fixes #1234`)
- [ ] No debug code, print statements, or commented-out code
- [ ] API changes have corresponding OpenAPI spec updates (via drf-spectacular annotations if needed)
