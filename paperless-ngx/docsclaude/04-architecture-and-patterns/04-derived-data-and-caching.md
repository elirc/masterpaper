# Derived Data and Caching

Every value in the system is either stored or derived. Stored values live in the database. Derived values are computed on demand from stored values. The question is always: when does computation become expensive enough to justify caching?

---

## Stored vs. Derived

The paperless-ngx data model mixes stored and derived values on the `Document` model:

**Stored:**
- `title`, `content`, `created`, `modified`
- `checksum`, `archive_checksum` — SHA-256 of the files on disk
- `filename`, `archive_filename` — relative paths from `ORIGINALS_DIR` and `ARCHIVE_DIR`
- `correspondent`, `document_type`, `storage_path` — FK references

**Derived (computed at query time):**
- `document_count` on correspondents, tags, document types — `annotate(document_count=Count("documents"))`
- Tag breadcrumb paths via django-treebeard

**Derived and stored (computed once, written to DB):**
- `content_length` — a `GeneratedField` in PostgreSQL, maintained by the database engine:

[src/documents/models.py](../../src/documents/models.py) — `GeneratedField(expression=Length("content"), ...)` means the database recalculates this whenever `content` changes. No application code manages it. It's always consistent with `content` at no extra query cost.

The distinction matters: if you need `content_length` in a filter or sort, a `GeneratedField` outperforms application-level annotation because it's indexed on the column.

---

## The Two Cache Layers

The codebase has two distinct caches:

**Layer 1: Django's `default` cache** (Redis)

Used for: suggestion cache, metadata cache, thumbnail modified timestamps, classifier version and hash keys.

```python
from django.core.cache import cache  # the "default" cache
cache.get("doc_5_suggest")
```

**Layer 2: The `read-cache`** (Redis, separate key prefix)

Used for: `StoredLRUCache` (stem cache for NLTK text processing), cachalot ORM query cache.

[src/documents/caching.py:50](../../src/documents/caching.py#L50):
```python
read_cache = caches["read-cache"]
```

[src/paperless/settings/__init__.py:736-740](../../src/paperless/settings/__init__.py#L736-L740):
```python
"read-cache": {
    "BACKEND": _CACHE_BACKEND,
    "LOCATION": cachalot_settings["CACHALOT_REDIS_URL"],
    "KEY_PREFIX": _REDIS_KEY_PREFIX,
},
```

The two caches can be pointed at different Redis instances (or the same, with key prefix separation). Having a separate `read-cache` for ORM queries means a cache flush of the default cache (e.g., to drop suggestion data) doesn't invalidate the ORM query cache.

---

## The LRUCache and StoredLRUCache

[src/documents/caching.py:53-123](../../src/documents/caching.py#L53-L123):

`LRUCache` is a straightforward in-process LRU using Python's `OrderedDict`. `move_to_end` on get makes the accessed item the most-recently-used; `popitem(last=False)` evicts the least-recently-used on overflow.

`StoredLRUCache` extends this with Redis persistence:
1. `load()` — read the entire cache contents from Redis (as a pickle blob)
2. use `get()`/`set()` in memory
3. `save()` — write the entire contents back to Redis

This pattern is used for the **stem cache**: NLTK word stemming results. A worker loads the stem cache from Redis at startup, stems words for document processing, and writes the updated cache back. This avoids each Celery worker independently building a stem cache from scratch.

The stem cache key is versioned: `f"stem_cache_v{self.FORMAT_VERSION}"`. When the classifier format version bumps, the old stem cache is ignored (the key no longer matches).

> **Senior aside:** *`StoredLRUCache.load()` pickles an `OrderedDict`. The `StoredLRUCache` is on the same Redis instance as general application data. If an attacker can write to that Redis key, they can execute arbitrary code when the cache is loaded. The application trusts the integrity of its own Redis instance — acceptable for a self-hosted tool, not for multi-tenant SaaS.*

---

## Suggestion Cache: The Version-Hash Guard

The suggestion cache is the most sophisticated cache in the codebase. A document's suggestions (predicted correspondent, document type, tags) are valid only when the classifier that produced them matches the classifier currently in use.

[src/documents/caching.py:132-160](../../src/documents/caching.py#L132-L160):

```python
cache_hits = cache.get_many([CLASSIFIER_VERSION_KEY, CLASSIFIER_HASH_KEY, doc_key])
if doc_key in cache_hits:
    doc_suggestions: SuggestionCacheData = cache_hits[doc_key]
    if (
        CLASSIFIER_VERSION_KEY in cache_hits
        and cache_hits[CLASSIFIER_VERSION_KEY] == DocumentClassifier.FORMAT_VERSION
        and cache_hits[CLASSIFIER_VERSION_KEY] == doc_suggestions.classifier_version
    ) and (
        CLASSIFIER_HASH_KEY in cache_hits
        and cache_hits[CLASSIFIER_HASH_KEY] == doc_suggestions.classifier_hash
    ):
        return doc_suggestions
```

Three checks must all pass:
1. The global classifier format version in cache matches the current `FORMAT_VERSION` constant
2. The cached suggestion was generated by a classifier with the same format version
3. The MD5 hash of the classifier's vectorizer matches the current classifier's hash

`cache.get_many(...)` fetches all three keys in one Redis round-trip (vs. three separate `cache.get()` calls). This is intentional.

`SuggestionCacheData` stores the classifier version and hash alongside the suggestions:

[src/documents/caching.py:34-39](../../src/documents/caching.py#L34-L39):
```python
@dataclass(frozen=True)
class SuggestionCacheData:
    classifier_version: int
    classifier_hash: str
    suggestions: dict
```

When a new classifier is trained (either format version bump or content change), the `CLASSIFIER_VERSION_KEY` or `CLASSIFIER_HASH_KEY` in cache is updated, all cached suggestions become invalid on the next read, and they're deleted at that point (`cache.delete(doc_key)`).

**LLM suggestions use the same cache key with a different invalidation strategy:**

[src/documents/caching.py:200-233](../../src/documents/caching.py#L200-L233) — `LLM_CACHE_CLASSIFIER_VERSION = 1000` is a sentinel that distinguishes LLM-generated from ML-generated suggestions. The `classifier_hash` field stores the backend identifier (`"openai-like:gpt-4"`) instead of a content hash. Cache invalidation happens on document save via the signal handler.

---

## Metadata Cache: Checksum-Based Invalidation

Document metadata (embedded metadata read from the file) is expensive to recompute — it requires re-reading and parsing the file. The metadata cache stores the result keyed by document ID, but validates it against the current file checksum:

[src/documents/caching.py:256-290](../../src/documents/caching.py#L256-L290):

```python
doc = Document.objects.only("pk", "checksum", "archive_checksum", "archive_filename").get(pk=document_id)
if (
    doc_metadata.original_checksum == doc.checksum
    and doc.has_archive_version
    and doc_metadata.archive_checksum is not None
    and doc_metadata.archive_checksum == doc.archive_checksum
):
    cache.touch(doc_key, CACHE_50_MINUTES)  # refresh TTL on hit
    return doc_metadata
```

The cache hit does one DB query to verify the checksums. If the document's file changes (re-OCR, regenerated archive), the checksum changes, the cached metadata is stale and deleted.

`MetadataCacheData` is a frozen dataclass — it cannot be mutated after creation. Storing immutable data in cache prevents the class of bug where a caller mutates the returned object and changes the cached state.

---

## Cache Invalidation: The `clear_document_caches` Function

[src/documents/caching.py:336-346](../../src/documents/caching.py#L336-L346):
```python
def clear_document_caches(document_id: int) -> None:
    cache.delete_many([
        get_suggestion_cache_key(document_id),
        get_metadata_cache_key(document_id),
        get_thumbnail_modified_key(document_id),
    ])
```

This is called in two places:
1. `update_filename_and_move_files` — after a document file is moved (metadata cache is now stale)
2. `update_llm_suggestions_cache` signal handler — on every `Document.save()`

`cache.delete_many(...)` is a single Redis call. The three keys use a consistent naming scheme: `doc_{id}_suggest`, `doc_{id}_metadata`, `doc_{id}_thumbnail_modified`. The scheme makes invalidation predictable — you can always construct the key from the document ID.

---

## The Cachalot ORM Query Cache

Cachalot (when `PAPERLESS_DB_READ_CACHE_ENABLED=true`) intercepts Django ORM queries and caches them in the `read-cache` Redis cache. It uses custom key generators:

[src/paperless/settings/__init__.py:701-702](../../src/paperless/settings/__init__.py#L701-L702):
```python
"CACHALOT_QUERY_KEYGEN": "paperless.db_cache.custom_get_query_cache_key",
"CACHALOT_TABLE_KEYGEN": "paperless.db_cache.custom_get_table_cache_key",
```

The table-level key changes whenever any row in the table changes. All queries against that table are invalidated. This is the "thundering herd" risk: a high-write table will constantly invalidate its cached queries, turning cachalot from a performance win into overhead.

Cachalot is disabled by default (`PAPERLESS_DB_READ_CACHE_ENABLED=no`) precisely because it's only beneficial for specific access patterns (read-heavy, low-write rate).

---

## Classifier File: HMAC-Signed Pickle

The trained classifier is stored on disk as a pickle file. Pickle loading executes arbitrary Python objects — a tampered pickle file is code execution.

[src/documents/classifier.py:136-141](../../src/documents/classifier.py#L136-L141) and [src/documents/classifier.py:143-154](../../src/documents/classifier.py#L143-L154):

```python
@staticmethod
def _compute_hmac(data: bytes) -> bytes:
    return hmac.new(settings.SECRET_KEY.encode(), data, sha256).digest()

def load(self) -> None:
    raw = Path(settings.MODEL_FILE).read_bytes()
    if len(raw) <= self.HMAC_SIZE:
        raise ClassifierModelCorruptError
    signature = raw[:self.HMAC_SIZE]
    data = raw[self.HMAC_SIZE:]
    if not hmac.compare_digest(signature, self._compute_hmac(data)):
        raise ClassifierModelCorruptError
```

The first 32 bytes of the file are the HMAC-SHA256 signature. The rest is the pickle payload. Before unpickling, the HMAC is verified using `hmac.compare_digest` (constant-time comparison, immune to timing attacks). If the signature doesn't match, `ClassifierModelCorruptError` is raised and the file is deleted.

This is the same defense-in-depth pattern used for Celery task payloads (signed-pickle in `paperless/celery.py`).

---

## Pitfall Checklist

- **Stale suggestion cache after classifier retrain:** The version-hash guard catches format changes, but a rare race exists: if a worker loads the classifier at time T, another worker retrains at T+1, and the first worker computes suggestions between T and T+1, the suggestions are cached with the old hash. The next call invalidates them. Short window, low impact, but worth knowing.
- **`cache.get_many` atomicity:** `cache.get_many` is not transactional in Redis. Between fetching `CLASSIFIER_VERSION_KEY` and `CLASSIFIER_HASH_KEY`, a retrain could update one key but not the other. The guard requires both to match, so the worst case is a spurious cache miss (safe), not a stale hit.
- **`StoredLRUCache` load/save is not atomic:** If two workers call `load()` → modify → `save()`, the second save overwrites the first. For the stem cache this is acceptable (entries are idempotent — the same word always stems to the same result), but it would be wrong for non-idempotent data.
- **Metadata cache requires a DB query per hit:** `get_metadata_cache()` always queries the DB to verify checksums. This is a deliberate consistency trade-off: avoid returning stale metadata at the cost of one `.only()` query per cache hit. Profile before assuming this is free.
- **TTL refresh on hit (`cache.touch`):** Both the metadata and suggestion caches call `cache.touch(key, CACHE_50_MINUTES)` on a hit. This means a frequently-accessed document's cache entry never expires as long as it's being read. The LRU semantics are time-based only on misses.
- **`clear_document_caches` on every Document.save():** The `update_llm_suggestions_cache` signal calls `invalidate_llm_suggestions_cache` (which checks before deleting), but `clear_document_caches` is the nuclear option that deletes three keys unconditionally. This runs for every save, including `update_fields=("modified",)` saves. Low cost (one Redis call), but generates write traffic.
- **Cachalot and multi-tenant:** Cachalot caches ORM queries per SQL string + parameters. If row-level permissions are applied at the application layer (guardian) rather than SQL layer, cachalot may cache a query result that was filtered for user A and return it for user B if the SQL is identical. The custom key generators in this codebase address this, but any modification to the key generator logic risks introducing cross-user cache leaks.
- **Pickle in `StoredLRUCache.load()`:** Unlike the classifier file, the `StoredLRUCache` pickle is not HMAC-signed. An attacker who can write to the Redis key `stem_cache_v10` could execute code. The threat model assumes Redis is an internal, trusted service.

---

## Drills

1. The suggestion cache calls `cache.get_many` to fetch the classifier version, classifier hash, and document suggestions in one round-trip. What is the alternative (three separate `cache.get` calls), and why does `get_many` matter here? Under what load would the difference be significant?

2. `MetadataCacheData` and `SuggestionCacheData` are `frozen=True` dataclasses. What does `frozen=True` prevent, and why is that property specifically valuable for objects stored in a shared cache?

3. Trace `set_metadata_cache` in [src/documents/caching.py:293-313](../../src/documents/caching.py#L293-L313). What triggers a cache miss that falls through to disk I/O? Under what conditions does the metadata cache stay warm indefinitely?

4. The `StoredLRUCache.load()` method clears `self._data` if the pickle load fails. What is the failure mode if two workers: Worker A loads the cache (10,000 entries), Worker B retrains and saves a new stem cache, Worker A processes 500 more words and calls `save()`. What is the state in Redis after Worker A's save?

5. Find where `CLASSIFIER_VERSION_KEY`, `CLASSIFIER_HASH_KEY`, and `CLASSIFIER_MODIFIED_KEY` are set in [src/documents/classifier.py](../../src/documents/classifier.py). What event triggers their update? How long after a retrain does it take for a suggestion cache hit to become invalid?
