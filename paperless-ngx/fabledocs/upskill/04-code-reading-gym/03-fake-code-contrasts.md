# Fake-Code Contrasts

Ten pairs. Every snippet is **illustrative fake code — none of it is from this repo**; each pair is tied to the real pattern the repo actually uses. Read the bad one first and articulate the problem *before* reading the better one.

---

## 1. Coupling UI shape to DB shape

```python
# Illustrative fake code: not from this repo
class DocumentSerializer(serializers.ModelSerializer):
    class Meta:
        model = Document
        fields = "__all__"   # ships checksum, storage filenames, soft-delete columns...
```

```python
# Illustrative fake code: not from this repo (better)
class DocumentSerializer(serializers.ModelSerializer):
    class Meta:
        model = Document
        fields = ["id", "title", "created", "correspondent", "tags", ...]  # explicit contract
```

Real anchor: the repo's `DocumentSerializer` enumerates fields and layers dynamic selection on top ([serialisers.py#L989-L1260](../../../src/documents/serialisers.py#L989-L1260)). `__all__` turns every future migration into a silent API change — say "the serializer *is* the public contract" in reviews.

## 2. Missing permission filter on a new read path

```python
# Illustrative fake code: not from this repo
@action(detail=False)
def recently_added(self, request):
    docs = Document.objects.order_by("-added")[:20]   # every user sees every doc
    return Response(DocumentSerializer(docs, many=True).data)
```

```python
# Illustrative fake code: not from this repo (better)
@action(detail=False)
def recently_added(self, request):
    docs = self.filter_queryset(self.get_queryset())[:20]  # reuses the backend chain
    return Response(self.get_serializer(docs, many=True).data)
```

Real anchor: the filter-backend chain including `ObjectOwnedOrGrantedPermissionsFilter` ([views.py#L956-L961](../../../src/documents/views.py#L956-L961)). New endpoints must route through the viewset plumbing or re-apply it — authorization by convention is only as strong as the convention.

## 3. N+1 in a list serializer

```python
# Illustrative fake code: not from this repo
def get_tag_names(self, doc):
    return [t.name for t in doc.tags.all()]   # one query per row without prefetch
```

```python
# Illustrative fake code: not from this repo (better)
# In the ViewSet:
queryset = Document.objects.prefetch_related("tags")  # 2 queries total, any page size
```

Real anchor: [views.py#L1047-L1065](../../../src/documents/views.py#L1035-L1066) prefetches tags, notes, custom fields (with `select_related` on the field!) precisely because the serializer walks them.

## 4. Stale client cache after mutation

```typescript
// Illustrative fake code: not from this repo
createTag(tag: Tag) {
  return this.http.post<Tag>('/api/tags/', tag)   // listAll() cache never busted
}
```

```typescript
// Illustrative fake code: not from this repo (better)
create(o: T): Observable<T> {
  this.clearCache()                                // bust before write, like the repo
  return this.http.post<T>(this.getResourceUrl(), o)
}
```

Real anchor: [abstract-paperless-service.ts#L145-L163](../../../src-ui/src/app/services/rest/abstract-paperless-service.ts#L145-L163). The bug appears only when someone bypasses the service layer — which is the review comment to write.

## 5. Side effects in an unreliable place

```python
# Illustrative fake code: not from this repo
def post(self, request):
    doc = consume_synchronously(request.FILES["document"])  # OCR in the web worker
    notify_webhooks(doc)                                    # external calls in-request
    return Response(DocumentSerializer(doc).data)
```

```python
# Illustrative fake code: not from this repo (better)
def post(self, request):
    path = save_to_scratch(request.FILES["document"])
    task = consume_file.apply_async(...)   # heavy + external work in the worker
    return Response(task.id)
```

Real anchor: [views.py#L3098-L3160](../../../src/documents/views.py#L3098-L3160); webhooks as their own retryable task ([webhooks.py#L71](../../../src/documents/workflows/webhooks.py#L71-L76)).

## 6. Swallowed errors

```python
# Illustrative fake code: not from this repo
try:
    parser.parse(path, mime)
except Exception:
    pass   # "it usually works"
```

```python
# Illustrative fake code: not from this repo (better)
except ParseError as e:
    self._fail(str(e), f"Error consuming {self.filename}: {e}", exc_info=True, exception=e)
```

Real anchor: `_fail` sends FAILED progress, logs with traceback, and re-raises a typed error carrying context ([consumer.py#L234-L243](../../../src/documents/consumer.py#L234-L243), used at L555-L568). Failure is *routed*, never dropped: user sees it, task history records it.

## 7. `any` laundering at the API boundary

```typescript
// Illustrative fake code: not from this repo
this.http.get<any>('/api/documents/').subscribe(r => this.docs = r.results)
```

```typescript
// Illustrative fake code: not from this repo (better)
this.http.get<Results<Document>>(this.getResourceUrl(), { params })
```

Real anchor: `Results<T>` ([results.ts](../../../src-ui/src/app/data/results.ts)) used throughout the abstract service. `any` at the boundary makes *every* downstream type a lie — the one place `unknown`/typed shapes matter most.

## 8. Casual public-contract change

```python
# Illustrative fake code: not from this repo
# "cleanup: rename confusing field"
class DocumentSerializer(...):
    date_created = serializers.DateField(source="created")   # was `created` — breaks every client
```

```python
# Illustrative fake code: not from this repo (better)
# Add alongside, deprecate, version: old field stays until API version N+1
created = serializers.DateField()
date_created = serializers.DateField(source="created")  # documented alias, removal scheduled
```

Real anchor: versioned serializers (`TaskSerializerV10`/`V9`, [serialisers.py#L2442-L2487](../../../src/documents/serialisers.py#L2442-L2487)) and [versioning.py](../../../src/documents/versioning.py) exist precisely so this never happens casually.

## 9. Un-scoped uniqueness check (soft-delete blindness)

```python
# Illustrative fake code: not from this repo
if Document.objects.filter(archive_serial_number=asn).exists():  # misses trashed docs
    raise ValidationError("ASN taken")
```

```python
# Illustrative fake code: not from this repo (better)
if Document.global_objects.filter(archive_serial_number=asn).exists():  # trash included
    ...
```

Real anchor: [consumer.py#L1087-L1096](../../../src/documents/consumer.py#L1087-L1101). With soft delete, *every* uniqueness or dedupe check must decide explicitly which manager is correct — the default is a trap.

## 10. Blocking the pipeline on unordered work

```python
# Illustrative fake code: not from this repo
for doc in documents:                      # serial awaits, one index write per doc
    backend.add_or_update(doc)
```

```python
# Illustrative fake code: not from this repo (better)
with get_backend().batch_update() as batch:
    for doc in documents:
        batch.add_or_update(doc)           # single writer session, one commit
```

Real anchor: [tasks.py#L267-L269](../../../src/documents/tasks.py#L253-L275). Same instinct as batching DB writes or Promise.all-ing independent IO in Node: find the unit of commit, don't pay it per item.

---

**Drill:** for pairs 2, 5, and 9, write the one-sentence review comment you'd leave on the *bad* version — specific, kind, and citing the repo pattern to follow. Compare with [07-.../01-code-review-mindset.md](../07-career-and-collaboration/01-code-review-mindset.md).
