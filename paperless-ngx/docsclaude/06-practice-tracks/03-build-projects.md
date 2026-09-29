# Build Projects

These are multi-day projects that require understanding large portions of the codebase, making architectural decisions, and writing production-quality code with tests.

Each project description includes: the user story, technical requirements, architectural decision points, and a deliverable checklist.

---

## Project 1: Document Version Diff Viewer

**User story:** As a user, I want to see what changed between two versions of a document (the original scan and the re-processed version), including which text was added or removed.

**Background:** paperless-ngx supports document versioning: a document can have multiple versions linked via `root_document_id`. Each version has its own `content` field with extracted text.

**Technical requirements:**
1. Add `GET /api/documents/{id}/diff/?version={version_id}` that returns a diff between the root document's content and the specified version's content
2. The diff format should be a list of operations: `{"type": "insert"|"delete"|"equal", "text": "..."}`
3. Use the `difflib` standard library (no new dependencies)
4. Cache the diff result (use the caching patterns from Module 04)
5. Invalidate the cache when either document version is updated
6. Add an Angular component that renders the diff with additions in green and deletions in red

**Architectural decision points:**
- Should the diff be computed in the API request or in a Celery task?
- What is the cache key? (hint: include both document checksums)
- The Angular diff view — should it be a new route or a panel in the document detail view?

**Deliverable checklist:**
- [ ] Django API endpoint with diff computation
- [ ] Caching with checksum-based invalidation
- [ ] Angular component rendering colored diffs
- [ ] Tests: API response format, cache invalidation, cache hit behavior
- [ ] Performance: diff computation time for a 10,000-word document

---

## Project 2: Scheduled Document Reports

**User story:** As a user, I want to receive a weekly email summary of documents I've added that week, including their titles and assigned tags.

**Background:** paperless-ngx has Celery Beat for periodic tasks and an email action in the workflow engine.

**Technical requirements:**
1. Add a `ScheduledReport` model: `user`, `frequency` (weekly/daily), `email`, `enabled`, `last_sent_at`
2. Add `GET/POST/PATCH /api/scheduled_reports/` with standard guardian permissions
3. Add a Celery Beat periodic task that runs daily and:
   - Queries `ScheduledReport` objects due for sending (based on `frequency` and `last_sent_at`)
   - For each report, queries documents created since `last_sent_at` owned by the user
   - Sends an email using the existing email infrastructure
   - Updates `last_sent_at`
4. The email must be HTML with a table of document titles, dates, and tag lists

**Architectural decision points:**
- Should each report be a separate Celery task, or should one task send all reports?
- How do you handle `last_sent_at = None` (first run)?
- How do you handle the case where the email send fails — do you update `last_sent_at` or retry?

**Deliverable checklist:**
- [ ] Model and migration
- [ ] CRUD API with permissions
- [ ] Celery Beat task with correct scheduling logic
- [ ] HTML email template
- [ ] Tests: scheduling logic (which reports are due), email content, last_sent_at update behavior

---

## Project 3: Full-Text Search Suggestions

**User story:** As a user, when I type in the search box, I want to see autocomplete suggestions based on document titles and common terms in my documents.

**Background:** paperless-ngx uses Tantivy for full-text search. The current search is executed on form submit, not on each keystroke.

**Technical requirements:**
1. Add `GET /api/search/suggest/?q=invoice` that returns up to 10 title suggestions and up to 5 term suggestions
2. The endpoint must complete in under 100ms for a database of 1,000 documents
3. Implement client-side debouncing: requests are sent only after the user stops typing for 300ms
4. Cache suggestions in Redis with a 5-minute TTL, keyed by query string
5. Add rate limiting: 30 requests per minute per user

**Architectural decision points:**
- Tantivy vs. database `icontains` for title suggestions — which is faster for short prefixes?
- Should term suggestions come from the Tantivy index or from a pre-computed `popular_terms` table?
- The debounce pattern in Angular: `switchMap` + `debounceTime` or something else?

**Deliverable checklist:**
- [ ] Django search suggest endpoint
- [ ] Redis caching with TTL
- [ ] Rate limiting
- [ ] Angular debounced search input component
- [ ] Performance test: measure p95 response time for 1,000 documents

---

## Project 4: Multi-User Document Comments

**User story:** As a user, I want to add text comments to documents and see comments from other users who have access to the document.

**Background:** Documents have no comment system. This requires a new model and API.

**Technical requirements:**
1. `DocumentComment` model: `document` FK, `author` FK (User), `content`, `created`, `modified`, `deleted_at` (soft delete)
2. `GET /api/document_comments/?document={id}` — paginated, ordered by `created` descending
3. `POST /api/document_comments/` — requires `view_document` on the referenced document
4. `DELETE /api/document_comments/{id}/` — soft-delete, only by the comment author or a superuser
5. WebSocket notification when a new comment is added (use the existing channel layer)
6. Angular component showing comments below the document detail

**Architectural decision points:**
- Comments should be visible to anyone with `view_document` — do they need their own guardian permissions, or can you inherit the document's permissions?
- What audit log events should be recorded?
- The WebSocket notification — should it go to all users viewing the document or just the document owner?

**Deliverable checklist:**
- [ ] Model, migration, soft-delete
- [ ] CRUD API with correct permission checks
- [ ] WebSocket notification on new comment
- [ ] Angular comment component with add/delete UI
- [ ] Tests: permission boundary (user without document access can't comment), soft-delete behavior, WebSocket message format

---

## Project 5: Document Health Dashboard

**User story:** As an admin, I want a dashboard showing the health of my document library: missing files, duplicate checksums, documents without OCR content, and consumption errors from the last 30 days.

**Background:** The sanity checker already detects orphaned files. This project adds a user-facing dashboard.

**Technical requirements:**
1. `GET /api/admin/health/` — admin-only endpoint returning:
   - `missing_files`: count of documents whose source file doesn't exist on disk
   - `zero_content`: count of documents with empty `content` field
   - `recent_failures`: `PaperlessTask` failures in the last 30 days (count and list)
   - `storage_usage_bytes`: total size of all original files on disk
2. The endpoint must complete in under 2 seconds for 10,000 documents
3. Cache the result for 10 minutes (the health check is not real-time)
4. An Angular dashboard page at `/admin/health` (requires superuser session)
5. Add a "Run sanity check" button that dispatches the `sanity_check` Celery task and shows the result

**Architectural decision points:**
- `missing_files` requires checking the file system for each document — at 10,000 documents, this is 10,000 `Path.is_file()` calls. How do you make this fast enough?
- Should the health check run in the API request or in a pre-computed Celery task?
- The storage usage calculation — `os.path.getsize` per file, or `du` shell command?

**Deliverable checklist:**
- [ ] Admin-only API endpoint
- [ ] All four health metrics
- [ ] Caching with appropriate TTL
- [ ] Angular admin dashboard page
- [ ] "Run sanity check" button with task dispatch and status polling
- [ ] Performance test: sub-2-second response for 10,000 documents
