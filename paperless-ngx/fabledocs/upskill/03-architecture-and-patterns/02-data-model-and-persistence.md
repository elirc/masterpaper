# Data Model and Persistence

## The entity map

```
User/Group ──owns──▶ almost everything (ModelWithOwner, models.py#L32)
Correspondent ─┐
DocumentType ──┤ MatchingModel (models.py#L46): match rules live ON the entity
StoragePath ───┤
Tag (tree) ────┘
      ▲ M2M
Document ──FK──▶ Correspondent/DocumentType/StoragePath, self-FK root_document (versions)
   ├── Note, CustomFieldInstance (typed values), ShareLink
   ├── soft delete (deleted_at) + owner
   └── files on disk via filename/archive_filename (unique, nullable)
Workflow ─▶ WorkflowTrigger(s) + WorkflowAction(s) ─▶ Email/Webhook sub-configs
WorkflowRun — execution ledger (dedupe for scheduled triggers)
PaperlessTask — DB mirror of Celery task state
```

Key fields and constraints, all in [models.py](../../../src/documents/models.py): checksum (L216, **not unique** — it was unique until migration `0005_alter_document_checksum_unique.py` dropped the constraint; duplicate handling is now procedural); `archive_serial_number` unique+indexed (L297-L310); `filename`/`archive_filename` unique (L264-L282); versioning pair `root_document`/`version_index` with a **conditional UniqueConstraint** (L341-L350); `content_length` as a **DB-generated column** (L198-L205) so statistics don't scan text; `created` is a `DateField` while `added`/`modified` are datetimes (L244-L262) — a subtle asymmetry that bites date-range queries.

## Transaction boundaries (the part interviews probe)

- **Consumption** wraps DB row + signal receivers + file copy in one `transaction.atomic()` ([consumer.py#L587-L729](../../../src/documents/consumer.py#L586-L729)): if file copy fails, the row rolls back. The *reverse* failure (commit succeeds, later crash) is handled by never deleting originals until after commit (L737-L743) plus the sanity checker. This "transaction + compensating janitor" combo is the honest answer to distributed state without 2PC.
- **Version creation** uses `select_for_update` on the root ([consumer.py#L265](../../../src/documents/consumer.py#L256-L295)) so two simultaneous "new version" uploads can't both read `max(version_index)=3` — a row lock defending a read-modify-write.
- **Content re-parse** deliberately uses `Document.objects.filter(pk=...).update(...)` instead of `save()` ([tasks.py#L318-L358](../../../src/documents/tasks.py#L316-L358)) to *avoid triggering* the file-renaming post_save signal while files aren't in place yet — the comment says so. When you see `.update()` where `.save()` would do, look for a signal being dodged; that's a code smell *and* a survival tactic.

## The three-store problem

Postgres (truth) + filesystem (bytes) + Tantivy (search) must agree. Mechanisms: FileLock for cross-process file mutual exclusion ([consumer.py#L670](../../../src/documents/consumer.py#L670)); index updates via signals and batch tasks ([tasks.py#L253-L275](../../../src/documents/tasks.py#L253-L275)); [sanity_checker.py](../../../src/documents/sanity_checker.py) audits checksums/paths on schedule; index is rebuildable by management command. Interview framing: *"derived stores get eventual consistency plus a reconciler; the DB keeps the invariants."*

## Migrations

[documents/migrations/](../../../src/documents/migrations) is long-lived but squashed — 20 migrations (`0001_squashed`, `0002_squashed`, then `0003`–`0020`) — and this project has migrated real users for years, including engine swaps (Whoosh→Tantivy) and the soft-delete retrofit. How to change schema safely here:

1. Change [models.py](../../../src/documents/models.py) → `uv run python src/manage.py makemigrations` (__inferred__).
2. For data backfills, write a separate data migration; keep schema and data steps distinct so failures are resumable.
3. Additive first (nullable column → backfill → constraint) — the `content_length` generated column shows the end state of such a sequence.
4. Ask the rollback question: DB migrations roll *forward* in this project (no automated down-path for data); your PR description must say what happens if the release is reverted after migrating.

## Drills

1. Trace what enforces "one root document per version family visible in lists" — [views.py#L1042](../../../src/documents/views.py#L1035-L1045) filters `root_document__isnull=True`. Is that an invariant or a view-level convention? (Convention — every list surface must repeat it. Find one other place that does; `check_scheduled_workflows` at [tasks.py#L468-L523](../../../src/documents/tasks.py#L466-L524) repeats the filter four times.) Strong = you propose where the invariant *could* live (a manager/default queryset) and the migration risk of moving it.
2. Design (on paper) the migration to make `checksum` unique. What blocks you? (Existing duplicates, versioned docs sharing content, trash.) Strong = a 3-step plan with a backfill audit query and an explicit decision for legacy dupes.

Interview angle: transactions around side effects, row locks vs optimistic checks, generated columns, and "how do you do zero-downtime migrations" — all anchored here. See [08-.../03-api-and-data-modeling-questions.md](../08-interview-prep/03-api-and-data-modeling-questions.md) Q10–Q14.
