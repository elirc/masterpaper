# Fake Code Contrasts

Each example is illustrative fake code, not from this repo.

## 1. Coupling UI Shape To DB Shape

Bad:

```ts
// Illustrative fake code: not from this repo.
this.http.post('/api/documents/', { document_type_id: form.type.id })
```

Better:

```ts
// Illustrative fake code: not from this repo.
this.documentService.patch({ id, document_type: selectedTypeId })
```

Repo pattern: centralize URLs and API shape in [`DocumentService`](../../../src-ui/src/app/services/rest/document.service.ts#L80-L120); let serializers own API shape.

## 2. Missing Permission Filter

Bad:

```py
# Illustrative fake code: not from this repo.
return Document.objects.all()
```

Better:

```py
# Illustrative fake code: not from this repo.
filter_backends = (ObjectOwnedOrGrantedPermissionsFilter,)
```

Repo pattern: [`DocumentViewSet`](../../../src/documents/views.py#L943-L962).

## 3. N+1 Serializer Change

Bad:

```py
# Illustrative fake code: not from this repo.
def get_custom_field_names(self, obj):
    return [f.field.name for f in obj.custom_fields.all()]
```

Better: update queryset prefetch like [`DocumentViewSet.get_queryset`](../../../src/documents/views.py#L1035-L1066).

## 4. Stale State/Cache Key

Bad:

```ts
// Illustrative fake code: not from this repo.
this.searchResults = oldResults
```

Better: reload through the service and honor query params.

Repo pattern: filters flow through [`listFiltered`](../../../src-ui/src/app/services/rest/document.service.ts#L173-L188).

## 5. Side Effects In Request Path

Bad:

```py
# Illustrative fake code: not from this repo.
def post(self, request):
    run_ocr(request.FILES["document"])
```

Better: validate, write scratch, enqueue like [`PostDocumentView`](../../../src/documents/views.py#L3098-L3160).

## 6. Swallowing Worker Errors

Bad:

```py
# Illustrative fake code: not from this repo.
try:
    plugin.run()
except Exception:
    return None
```

Better: send failed progress and re-raise like [`consume_file`](../../../src/documents/tasks.py#L205-L213).

## 7. Overusing `any`

Bad:

```ts
// Illustrative fake code: not from this repo.
bulkEdit(selection: any, method: any, args: any)
```

Better: use discriminated unions where stable. Current repo has `args: any` in [`document.service.ts`](../../../src-ui/src/app/services/rest/document.service.ts#L334-L343), so tests must compensate.

## 8. Changing Public Contracts Casually

Bad:

```py
# Illustrative fake code: not from this repo.
fields = ["id", "name"]  # removed old field without migration note
```

Better: add compatibility branch or deprecation tests like [`TasksViewSet`](../../../src/documents/views.py#L4076-L4141).

## 9. Unsafe Public Link

Bad:

```py
# Illustrative fake code: not from this repo.
return FileResponse(Document.objects.get(pk=id).file.open("rb"))
```

Better: bearer slug, expiration, controlled file path like [`SharedLinkView`](../../../src/documents/views.py#L4410-L4465).

## 10. Unbounded External URL

Bad:

```py
# Illustrative fake code: not from this repo.
requests.post(user_webhook_url, json=data)
```

Better: validate URL against policy, timeout, log safely. Repo validation entry is [`WorkflowActionWebhookSerializer.validate_url`](../../../src/documents/serialisers.py#L3028-L3030).

## 11. Search Without Auth Filter

Bad:

```py
# Illustrative fake code: not from this repo.
return backend.search_ids(query, user=None)
```

Better: pass requesting user so permission filter applies as in [`search_ids`](../../../src/documents/search/_backend.py#L650-L681).

## 12. Duplicate Mail Processing

Bad:

```py
# Illustrative fake code: not from this repo.
for message in mailbox.fetch():
    consume(message)
```

Better: check processed `(rule, uid, folder)` before consuming like [`mail.py`](../../../src/paperless_mail/mail.py#L689-L697).
