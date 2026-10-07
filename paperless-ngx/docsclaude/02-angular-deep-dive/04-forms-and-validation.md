# Forms and Validation

**Reference:** [Angular Reactive Forms](https://angular.dev/guide/forms/reactive-forms)

The document detail component is the most complex form in the codebase. It uses Angular's reactive forms with dirty-state tracking, custom input components, and optimistic auto-save.

---

## Reactive Forms: The Mental Model

Angular has two form approaches:
- **Template-driven:** Form state lives in the template (`ngModel`). Simple, but hard to test.
- **Reactive:** Form state lives in the component class (`FormGroup`, `FormControl`). Testable, composable, predictable.

This codebase uses reactive forms. The mental model:

```
FormGroup
  ├── FormControl (title)
  ├── FormControl (created)
  ├── FormControl (correspondent)
  ├── FormArray (tags)  ← for lists
  └── FormGroup (permissions)  ← nested groups
```

Each control has a `value` (the current typed value), a `dirty` flag (has it changed?), a `touched` flag (has it been focused and blurred?), and a `valid` flag (does it pass validators?).

---

## Document Detail: Form Initialization

[src-ui/src/app/components/document-detail/document-detail.component.ts:156-160](../../src-ui/src/app/components/document-detail/document-detail.component.ts#L156-L160) shows a large component. The form is initialized in `ngOnInit`, after the document is loaded from the API:

```typescript
// Approximate structure — from reading the imports
this.documentForm = new FormGroup({
  title: new FormControl(null),
  created: new FormControl(null),
  correspondent: new FormControl(null),
  document_type: new FormControl(null),
  storage_path: new FormControl(null),
  tags: new FormControl([]),
  // ... custom fields, permissions ...
})
```

After loading the document, `patchValue()` fills the form with the API response. `patchValue` only sets the fields you provide; `setValue` requires all fields to be present. The document detail uses `patchValue` because not all fields may be present in every response.

---

## Dirty Tracking with `@ngneat/dirty-check-forms`

The import at line 21:
```typescript
import { dirtyCheck, DirtyComponent } from '@ngneat/dirty-check-forms'
```

`@ngneat/dirty-check-forms` tracks whether a form has changed from its last "clean" state. When the user navigates away from a modified document, the app can warn them. This is the `DirtyComponent` interface — it adds a `isDirty$: Observable<boolean>` observable that components check before navigation.

The `dirtyCheck` function takes the form and a "store" (an Observable representing the last saved state). It emits `true` when the form value differs from the stored state. This is a reactive, operator-based approach — more robust than manually comparing form values.

---

## Custom Input Components

The document detail uses custom input components for each field type:

```typescript
// From the imports at lines 101-111
import { CheckComponent } from '../common/input/check/check.component'
import { DateComponent } from '../common/input/date/date.component'
import { SelectComponent } from '../common/input/select/select.component'
import { TagsComponent } from '../common/input/tags/tags.component'
import { TextComponent } from '../common/input/text/text.component'
```

These are reusable components that implement `ControlValueAccessor`. `ControlValueAccessor` is the Angular interface that connects a custom component to a `FormControl` — it defines `writeValue(value)` (called when the form control's value changes programmatically) and `registerOnChange(fn)` (called to register a callback when the user changes the value).

This is the "bridge" between React's controlled component pattern and Angular's reactive forms. If you add a new custom field type (say, a color picker), you need to implement `ControlValueAccessor`.

---

## The `ng-select` Dropdown

The select inputs use `@ng-select/ng-select` for searchable dropdowns:
```typescript
import { NgSelectModule } from '@ng-select/ng-select'
```

`ng-select` supports:
- Async search (type-ahead that calls an API)
- Multi-select
- Custom option templates
- Binding to an array of objects with `bindValue` and `bindLabel`

The document detail uses it for correspondents, document types, and storage paths. These are bound to `number` (the ID), but displayed as strings (the name). The Angular service's `listAll()` provides the options.

---

## Auto-Save and Debounce

The document detail has an auto-save feature: changes are saved after a debounce period. Look for `debounceTime` in the document detail component:

```typescript
// Approximate pattern — not verbatim
this.documentForm.valueChanges.pipe(
  debounceTime(1000),
  distinctUntilChanged(),
  takeUntil(this.unsubscribeNotifier$)
).subscribe(() => {
  this.save()
})
```

`debounceTime(1000)` waits 1 second after the last change before emitting. `distinctUntilChanged()` prevents re-save if the form value hasn't actually changed (shallow comparison).

The auto-save makes the UX feel smooth but introduces a subtle bug: if the user navigates away within the debounce window, the save doesn't fire. The `DirtyComponent` check prompts the user to confirm navigation if there are unsaved changes, preventing this.

---

## Validation

Angular validators run on every form value change:
- `Validators.required` — the field must not be empty
- `Validators.maxLength(128)` — the title can't exceed 128 characters
- Custom validators for dates, URLs, etc.

The `valid` flag on the form group is `true` only when all controls are valid. The save button is disabled when `!documentForm.valid`. Validation errors are displayed in the template using `formControl.errors`.

The form-level validation is "client-side only" — the server also validates in the DRF serializer. Both layers are intentional: client-side validation gives instant feedback; server-side validation is the authoritative truth. If the server rejects a save, the component must handle the error and display it.

---

## Pitfall Checklist

- **`setValue` vs. `patchValue`:** `setValue` requires all form control keys to be present; `patchValue` sets only the provided keys. Using `setValue` with a partial object throws an error.
- **Forgetting to unsubscribe from `valueChanges`:** `formGroup.valueChanges` is an Observable that never completes. Always pipe through `takeUntil` in the component.
- **`ControlValueAccessor` and `writeValue(null)`:** Angular may call `writeValue(null)` when the control is initialized or reset. Your `ControlValueAccessor` component must handle `null` without crashing.
- **Validators and async validators:** Async validators (e.g., "check if this title is unique") return a Promise or Observable. They run after sync validators pass. The form status becomes "PENDING" while async validation is in progress. The save button must disable on "PENDING" too, not just "INVALID".
- **`FormArray` mutation:** Adding items to a `FormArray` using `push()` mutates the array in place. This is fine but it triggers `valueChanges`. If you're watching `valueChanges` for auto-save, adding a tag will trigger a save.
- **Form initialization timing:** If you call `patchValue` before `ngOnInit` completes (e.g., in the constructor), the form controls may not be set up yet. Always initialize forms in `ngOnInit`, not in the constructor.
- **`dirty` vs. `touched`:** `dirty` means the value has changed; `touched` means the control has been focused and blurred. A field can be dirty but not touched (programmatic change), or touched but not dirty (user focused and blurred without changing). The dirty-check library uses `dirty`.
- **Nested `FormGroup` reset:** `form.reset()` resets all controls to `null`. If your form has nested groups with non-null defaults, you must call `form.reset({ nested: { field: defaultValue } })` to reset to the correct defaults.
- **`ng-select` binding object IDs:** `ng-select` with `bindValue="id"` returns the ID from the selected option. If you accidentally use `bindValue` with an object instead of a primitive, the form value will be an object, which won't match the API's expected integer ID.

---

## Drills

1. Open [src-ui/src/app/components/document-detail/document-detail.component.ts](../../src-ui/src/app/components/document-detail/document-detail.component.ts). Find where the `FormGroup` is initialized. How many `FormControl` fields does it have? Are any of them `FormArray`?

2. Find the `dirtyCheck` usage. What is the "store" observable it compares against? When does the stored state update (i.e., when does "clean" reset)?

3. A custom field with `CustomFieldDataType.URL` needs a URL validator. Find where custom field validators are added to form controls. Is there a URL-specific validator?

4. The document detail component has a WebSocket subscription that watches for `DOCUMENT_UPDATED` messages for the currently open document. Find this subscription. What does it do when the document is updated by another source (e.g., a Celery task)?

5. Write (on paper or in a text file) the `ControlValueAccessor` implementation for a hypothetical "rating" input (1–5 stars). You need to implement `writeValue`, `registerOnChange`, `registerOnTouched`, and a template with 5 clickable stars.
