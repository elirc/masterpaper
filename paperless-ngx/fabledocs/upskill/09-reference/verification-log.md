# Verification Log

Running log of what was inspected while authoring this curriculum. Anything not listed here as **read** should be treated as inferred from structure, not verified line-by-line.

**Date:** 2026-07-11. **Repo state:** paperless-ngx v2.20.15 (from `pyproject.toml` / `src-ui/package.json`), freshly cloned, **no `.git` directory** — git history is unavailable, so all claims come from the working tree, not commits.

> Status 2026-10-06: the tree now lives in a single snapshot commit ("Back up Desktop workspace snapshot") of the enclosing `masterpaper` repo — still no upstream history. A static re-verification pass against that commit confirmed: version 2.20.15 in both manifests; Angular `~21.2`, Jest 30.3, pnpm 10.17; every `path#Lx-Ly` anchor in this tree resolves inside its file; all listed line counts match except `webhooks.py` (138, not 139) and `consumers.py` (62, not 63). Fixed in that pass: 26 repo links in `00-fast-track.md` that used `../` instead of `../../`, 11 sibling-module links using `../../0x-…` instead of `../0x-…`, and the webhook private-IP block being described as default-on (it is opt-in; see risk-register row 13).

## Commands run

| Command | Result |
| --- | --- |
| `ls` of repo root, `src/`, `src-ui/src/app/`, all four Django apps, `src-ui` services/components dirs | OK — structure recorded |
| `wc -l` over backend `.py` and key frontend `.ts` files | OK — sizes recorded (views.py 5145 lines, serialisers.py 3440, document-detail.component.ts 1986) |
| `grep -n "^class \|^def "` outlines of views.py, models.py, tasks.py, permissions.py, matching.py, caching.py, bulk_edit.py, handlers.py, search modules, classifier.py, workflows/, mail.py, serialisers.py, file_handling.py | OK — class/function line numbers recorded |
| No install, build, test, or dev-server commands were run | All commands in `command-cheatsheet.md` and `00-fast-track.md` marked __inferred__ unless noted |

## Files read in full

- `pyproject.toml` (deps, ruff, pytest config, markers, pytest_env)
- `src-ui/package.json` (scripts, Angular 21, pnpm 10, Jest 30, Playwright)
- `src/documents/consumer.py` (1104 lines — plugin classes, preflight, dedupe, ASN, store, versioning)
- `src/documents/tasks.py` (767 lines — all Celery tasks)
- `src/documents/permissions.py` (345 lines)
- `src/paperless/urls.py` (429 lines — full route map)
- `src/documents/workflows/webhooks.py` (138 lines — SSRF-hardened transport)
- `src/paperless/consumers.py` (62 lines — WebSocket StatusConsumer)
- `src-ui/src/app/services/rest/abstract-paperless-service.ts` (164 lines)
- `src-ui/src/app/services/upload-documents.service.ts` (62 lines)

## Files read in part (line ranges)

- `src/documents/views.py` L943–1135 (DocumentViewSet), L3093–3227 (PostDocumentView, SelectionDataView), L4408–4547 (SharedLinkView, serve_file, BulkEditObjectsView)
- `src/documents/models.py` L157–376 (Document model incl. versioning fields, constraints)
- `src/documents/matching.py` L169–290 (`matches`, `_split_match`)
- `src/documents/signals/handlers.py` L854–973 (`run_workflows` core)
- `src-ui/src/app/services/rest/document.service.ts` L1–160
- `.github/workflows/ci-backend.yml`, `ci-frontend.yml` (first ~80 lines each — change detection + job shape)

## Uncertainties / not covered

- **No commands executed** — install/dev/test commands are read from manifests and CI, not exercised on this Windows machine (repo targets Linux/macOS; `tool.uv.environments` excludes Windows).
- `src/paperless_ai/` internals (indexing.py, chat.py) — outlined only; treat AI-flow claims as structural.
- `src/paperless_mail/mail.py` — outline + class list read; the IMAP protocol details are described from names, not full-body reads.
- `src/documents/barcodes.py`, `double_sided.py` — plugin roles inferred from names + registration order in `tasks.py` L140–155.
- Frontend `document-detail.component.ts` (1986 lines) — read selectively; opened for specific claims only.
- Migrations directory not enumerated file-by-file.
- The existing `docsclaude/` directory at repo root is a previous, differently-structured study pack; it was not used as a source and is untouched.

## Completion note

All 53 curriculum files authored 2026-07-11 in a single pass; no product code touched; the pre-existing `docsclaude/` pack and `docs/` (product documentation) were left untouched. Content counts delivered: 7 key flows, 16 pattern cards, 10 annotation drills, 5 trace tables, 10 fake-code contrasts, 9 review katas, 16 junior tickets, 12 mid tickets, 6 senior projects, 9 design katas, 5+3 debugging scenarios/sims, 40 interview question cards (+1 full system-design walkthrough with 4 variations, ~85% repo-anchored), 9 STAR worksheets, 1 two-week cram plan, security checklist, performance guide, PR/RFC guide, 12-row risk register.

## Anchor policy used

Every `path#Lx-Ly` anchor in this curriculum was taken from a fresh read or `grep -n` in this authoring session. Line numbers will drift as the upstream project moves; anchors are correct for the tree as cloned (v2.20.15). When a claim could not be re-confirmed, it is labeled *investigate* or *inferred* in place.
