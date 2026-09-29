# Domain Glossary

The product's nouns, with the code that defines them. Confusables flagged — misusing these in a PR review or interview reads as "didn't do the homework."

| Term | Meaning | Defined at |
| --- | --- | --- |
| **Document** | One stored file + its extracted text + metadata. DB row points at files on disk (`filename`, `archive_filename`) | [models.py#L157](../../../src/documents/models.py#L157-L350) |
| **Original / Archive file** | Original = the bytes as ingested. Archive = a generated PDF/A rendition for display/search (may not exist) | [consumer.py#L124-L189](../../../src/documents/consumer.py#L124-L189) decides whether to produce one |
| **Consumption** | The whole ingest pipeline: preflight → barcode → workflow overrides → parse/OCR → store | [tasks.py#L124-L220](../../../src/documents/tasks.py#L124-L220) |
| **Consume directory** | Watched folder; dropping a file there triggers consumption (vs upload via API/mail) | `DocumentSource` in [data_models.py](../../../src/documents/data_models.py) |
| **Correspondent** | Who the document is from/to (a person/company). A `MatchingModel` — can auto-assign itself | [models.py#L96](../../../src/documents/models.py#L96-L100) |
| **Document type** | Category like invoice/receipt. Also a `MatchingModel` | [models.py#L141](../../../src/documents/models.py#L141-L145) |
| **Tag** | Free-form label; hierarchical (TreeNode); inbox-tag flag marks "needs review" | [models.py#L102](../../../src/documents/models.py#L102-L139) |
| **Storage path** | Template controlling where the file lives on disk, e.g. `{created_year}/{correspondent}` | [models.py#L147](../../../src/documents/models.py#L147-L155), applied in [file_handling.py#L102-L185](../../../src/documents/file_handling.py#L102-L185) |
| **ASN (archive serial number)** | Number stamped on the *physical* paper linking it to the digital record. Unique, range-checked to uint32 | [models.py#L294-L310](../../../src/documents/models.py#L294-L310), checked at [consumer.py#L1067-L1101](../../../src/documents/consumer.py#L1067-L1101) |
| **Matching / MatchingModel** | Rules (any/all/literal/regex/fuzzy/auto) by which correspondents, types, tags, paths assign themselves to new documents | [matching.py#L169-L263](../../../src/documents/matching.py#L169-L263) |
| **Auto matching** | The ML path: a scikit-learn classifier trained on your past labeling | [classifier.py#L97](../../../src/documents/classifier.py#L97), retrained by [tasks.py#L88-L120](../../../src/documents/tasks.py#L88-L120) |
| **Workflow** | Trigger (consumption/added/updated/scheduled) + filters + ordered actions (assign, remove, email, webhook, trash) | models at [models.py#L1243-L1885](../../../src/documents/models.py#L1243-L1885), engine at [handlers.py#L854-L1024](../../../src/documents/signals/handlers.py#L854-L973) |
| **Custom field** | User-defined typed metadata (date, money, doc-link…) attached per document | [models.py#L1036-L1240](../../../src/documents/models.py#L1036-L1240) |
| **Saved view** | Persisted filter+sort combo, shown on dashboard or sidebar | [models.py#L517-L650](../../../src/documents/models.py#L517-L650) |
| **Share link** | Anonymous, slug-addressed access to ONE document, optional expiry. **Bundle** = zip of several | [views.py#L4408-L4470](../../../src/documents/views.py#L4408-L4470), built async at [tasks.py#L657-L745](../../../src/documents/tasks.py#L657-L745) |
| **Note** | Comment on a document | [models.py#L828](../../../src/documents/models.py#L828-L866) |
| **Trash / soft delete** | `SoftDeleteModel` — `deleted_at` set, purged after `EMPTY_TRASH_DELAY` by [tasks.py#L399-L432](../../../src/documents/tasks.py#L399-L432) |
| **Version** | A document can have newer file versions; children carry `root_document` + `version_index`. Root row represents the family in lists | [models.py#L312-L335](../../../src/documents/models.py#L312-L335) |
| **PaperlessTask** | DB mirror of Celery task status so the UI can show/acknowledge task results | [models.py#L664](../../../src/documents/models.py#L664-L826) |
| **Sanity check** | Scheduled audit of DB↔file↔checksum consistency | [sanity_checker.py](../../../src/documents/sanity_checker.py) |

## Confusables

- **`created` vs `added` vs `modified`** — `created` is the *document's* date (parsed from content, user-editable, a `DateField`); `added` is when paperless ingested it; `modified` is auto-now. Scheduled workflows can key off any of them ([tasks.py#L466-L524](../../../src/documents/tasks.py#L466-L524)). Mixing these up produces subtle workflow bugs.
- **`filename` vs `original_filename` vs title** — `filename` is current on-disk path (unique, machine-managed); `original_filename` is what the upload was called; `title` is display text.
- **checksum vs archive_checksum** — of the original vs of the generated archive file; duplicate detection checks *both* ([consumer.py#L983-L986](../../../src/documents/consumer.py#L983-L986)).
- **Document *content* vs *effective content*** — for versioned documents, the API surfaces the latest version's content on the root row via annotation ([views.py#L1035-L1045](../../../src/documents/views.py#L1035-L1045)); matching uses `get_effective_content()` ([models.py#L363-L376](../../../src/documents/models.py#L363-L376)).
- **Workflow vs mail rule** — mail rules ([paperless_mail/models.py](../../../src/paperless_mail/models.py)) decide *what to ingest from IMAP*; workflows act on documents already in the pipeline.

Drill: without looking, write one sentence each for ASN, storage path, and effective content. Check yourself against the table. Solid = you also name where each is enforced; Strong = you can say which one is a *public contract* (ASN uniqueness — physical archives depend on it).
