# Module 01 Exercises

Self-grading scale for all predict-then-run drills:
- **0** — Couldn't attempt or prediction was completely wrong with no partial understanding
- **1** — Got the right answer but couldn't explain why, or got close with a key detail wrong
- **2** — Got it right with help from docs or running the code
- **3** — Got it right and can explain the underlying mechanism without running the code

---

## Python Mental Model Drills

### Exercise 1.1 — Shared Reference or Copy?

Predict the output **without running the code**:

```python
# Illustrative — not from the repo
from dataclasses import dataclass, field
from typing import Optional

@dataclass
class Override:
    tags: Optional[list[int]] = None

a = Override(tags=[1, 2])
b = Override()
b.tags = a.tags       # assign without copying
b.tags.append(3)
print(a.tags)         # predict: ??
```

Then predict what happens if you change the assignment to `b.tags = list(a.tags)`.

**Strong answer (grade 3):** Explains that `b.tags = a.tags` creates an alias (both point to the same list object), so `b.tags.append(3)` mutates `a.tags` too. The output is `[1, 2, 3]`. With `list(a.tags)`, a shallow copy is made — `b.tags` is a new list with the same values. Mutating `b.tags` does not affect `a.tags`. Output with copy: `[1, 2]`.

**Weak answer (grade 1):** Gets the output right but can't explain why, or confuses assignment with copy.

---

### Exercise 1.2 — StrEnum Equality

Predict without running:
```python
from enum import StrEnum

class Status(StrEnum):
    DONE = "done"
    FAILED = "failed"

print(Status.DONE == "done")          # ??
print(Status.DONE == Status.DONE)     # ??
print(Status.DONE is "done")          # ??
print(type(Status.DONE))              # ??
print(isinstance(Status.DONE, str))   # ??
```

**Strong answer (grade 3):** `True`, `True`, may be `True` (CPython string interning) but don't rely on it, `<enum 'Status'>`, `True`. Key insight: `StrEnum` members are `str` instances, so `isinstance(Status.DONE, str)` is `True` and `== "done"` is `True`. The `is` check is an implementation detail of string interning — never write code that depends on it.

---

### Exercise 1.3 — `__post_init__` Lifecycle

Given this code:
```python
# Illustrative — not from the repo
import dataclasses
import pickle

@dataclasses.dataclass
class Probe:
    value: int
    derived: str = dataclasses.field(init=False)
    
    def __post_init__(self):
        print(f"__post_init__ called with value={self.value}")
        self.derived = f"computed-{self.value}"

p = Probe(42)         # does __post_init__ run?
data = pickle.dumps(p)
p2 = pickle.loads(data)   # does __post_init__ run?
print(p2.derived)    # ??
```

Predict: which `print` statements execute and in what order?

**Strong answer (grade 3):** `__post_init__` runs once (during `Probe(42)`). Pickle/unpickle does not call `__post_init__`. `p2.derived` is `"computed-42"` because the `derived` attribute was already set on `p` and was pickled with the object. This is the mechanism `ConsumableDocument` relies on for the MIME type.

---

### Exercise 1.4 — Mutation in `DocumentMetadataOverrides`

Open [src/documents/data_models.py:38-99](../../src/documents/data_models.py#L38-L99). Trace through this scenario:

```python
a = DocumentMetadataOverrides(tag_ids=[1, 2])
b = DocumentMetadataOverrides(tag_ids=[2, 3])
result = a.update(b)
print(a.tag_ids)    # ??
print(b.tag_ids)    # ??
print(result is a)  # ??
```

Without running, predict all three outputs. Then explain: is this a safe API design? What invariants does the caller need to know?

**Strong answer (grade 3):** After `a.update(b)`: `a.tag_ids` is `[1, 2, 3]` (deduplicated union), `b.tag_ids` is `[2, 3]` (unchanged), `result is a` is `True` (update returns `self`). The API design is "mutate-in-place and return self" — the return value is redundant. A caller who doesn't know this might think `result` is a new object. The real hazard: if `a.tag_ids` were `None` before the update, `a.tag_ids = b.tag_ids` would create an alias. The `update()` method intentionally handles this case by only aliasing when `a.tag_ids` is `None`, but callers must be aware that the result is not always a fresh list.

---

## Concurrency Drills

### Exercise 1.5 — Celery Worker Count Math

The `pyproject.toml` comment says:
> Multiple consumers may be run in parallel.
> Each consumer may process multiple pages in parallel.
> Each Tesseract OCR run may spawn multiple threads.

If `OMP_THREAD_LIMIT=1`, and you run 4 Celery workers, each processing 2 documents in parallel (Celery's `--concurrency=2`), how many Tesseract processes might be running simultaneously? Write out the multiplication. Then explain why setting `OMP_THREAD_LIMIT=1` helps and why `OMP_THREAD_LIMIT=4` would be harmful.

**Strong answer (grade 3):** 4 workers × 2 concurrency × 1 document each = 8 Celery tasks running simultaneously. With `OMP_THREAD_LIMIT=1`, each Tesseract process uses 1 thread → 8 total threads. With `OMP_THREAD_LIMIT=4`, each Tesseract uses 4 threads → 32 threads fighting for the same CPU cores. At 32 threads on a 4-core machine, the OS spends more time on context switches than OCR. The total throughput drops.

---

### Exercise 1.6 — The Channel Layer Round-Trip

Without looking at Django Channels source, sketch the message flow:
1. `ProgressManager._send_progress(50, 100, "working", "parsing")` is called inside a Celery task
2. The browser receives a WebSocket message with the progress data

Fill in every intermediate step. Then open the actual code ([src/documents/plugins/helpers.py](../../src/documents/plugins/helpers.py), [src/paperless/consumers.py](../../src/paperless/consumers.py)) and correct your sketch.

**Rubric:** A strong answer has 5+ distinct steps, names the channel layer, and correctly identifies that the Celery worker uses `async_to_sync` to call the async channel layer from synchronous code.

---

## TypeScript Drills

### Exercise 1.7 — Type Narrowing

What is the TypeScript type of `doc.tags` in each branch?

```typescript
function processDocument(doc: Document) {
  // Branch A: before any narrowing
  // type of doc.tags: ??

  if (doc.tags !== undefined) {
    // Branch B: inside the if
    // type of doc.tags: ??

    if (doc.tags.length > 0) {
      // Branch C: inside both ifs
      // type of doc.tags: ??
      const first = doc.tags[0]
      // type of first: ??
    }
  }
}
```

**Strong answer (grade 3):** Branch A: `number[] | undefined` (from the interface definition `tags?: number[]`). Branch B: `number[]` (TypeScript narrowed out `undefined`). Branch C: `number[]` (same, `length > 0` doesn't narrow further). `first`: `number`. Key insight: `?` in an interface makes the field `T | undefined`; the `!== undefined` guard narrows to `T`.

---

### Exercise 1.8 — Generic Service Typing

Complete the type annotation:

```typescript
// Incomplete — fill in the return types
class TagService extends AbstractPaperlessService<Tag> {
  getTagById(id: number): ___ {
    return this.get(id)
  }
  
  getAllTags(): ___ {
    return this.listAll()
  }
}
```

**Strong answer (grade 3):** `Observable<Tag>` and `Observable<Results<Tag>>`. Explaining why: `get(id)` is defined as `get(id: number): Observable<T>` in the base class, and `T = Tag` for this service. `listAll()` returns `Observable<Results<T>>`. The types flow automatically from the generic constraint.

---

### Exercise 1.9 — Open-Ended: Design Critique

Read [src-ui/src/app/services/rest/abstract-paperless-service.ts:79-96](../../src-ui/src/app/services/rest/abstract-paperless-service.ts#L79-L96). The `listAll()` cache uses `shareReplay({ bufferSize: 1, refCount: true })`.

Write a 2-paragraph critique:
1. What does this cache guarantee? What does it not guarantee?
2. Describe one realistic scenario where this cache produces stale data visible to the user. What would the correct fix be?

**Rubric:** A strong answer explains that `shareReplay` with `refCount: true` keeps the last emitted value alive as long as at least one subscriber exists, but disposes when all unsubscribe. It does NOT invalidate when the server-side data changes. A realistic stale scenario: user opens two browser tabs; Tab A deletes a tag; Tab B still shows the tag in dropdowns because `listAll()` in Tab B is still serving the cached result. The fix mentioned in `clearCache()` only helps if called explicitly — the cache has no TTL. A proper fix would add either a TTL or subscribe to WebSocket events to invalidate on mutations.

---

### Exercise 1.10 — Integrative: Trace a Type Across the Stack

Pick one entity from the domain: `Correspondent`. Trace its shape from:
1. The Django model field definitions in `models.py`
2. The DRF serializer in `serialisers.py`
3. The TypeScript interface (find it in `src-ui/src/app/data/`)
4. The Angular service method that fetches it

For each layer, note: what fields are present, what fields are added or removed by the layer, and what type information is lost or added.

**Rubric:** A strong answer identifies: model has `name`, `match`, `matching_algorithm`, `is_insensitive`, `owner`; serializer adds `document_count` and `slug`; TypeScript interface mirrors the serializer output; Angular service adds no fields but adds Observable wrapper. Key observation: `document_count` is computed by the serializer (via annotated queryset), not stored in the DB. TypeScript interface treats it like any other field — it can't distinguish stored vs. computed.
