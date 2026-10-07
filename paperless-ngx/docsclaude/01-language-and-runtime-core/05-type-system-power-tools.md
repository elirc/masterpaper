# TypeScript Type System Power Tools

**Reference:** [TypeScript Handbook: Advanced Types](https://www.typescriptlang.org/docs/handbook/2/types-from-types.html)

This file covers the TypeScript features that make the Angular codebase's patterns legible. These are the features that make library code feel like magic — understanding them demystifies the patterns you'll see in services and components.

---

## Interfaces and Structural Typing

TypeScript uses structural typing: two types are compatible if they have the same shape, regardless of their names. This is different from Python's nominal typing (where `class Foo(Bar)` explicitly declares the relationship).

The Angular data models use pure interfaces:

[src-ui/src/app/data/object-with-permissions.ts](../../src-ui/src/app/data/object-with-permissions.ts):
```typescript
export interface ObjectWithId {
  id?: number
}

export interface PermissionsObject {
  view: { users: Array<number>; groups: Array<number> }
  change: { users: Array<number>; groups: Array<number> }
}

export interface ObjectWithPermissions extends ObjectWithId {
  owner?: number
  permissions?: PermissionsObject
  user_can_change?: boolean
  is_shared_by_requester?: boolean
}
```

`Document extends ObjectWithPermissions` in [src-ui/src/app/data/document.ts:115](../../src-ui/src/app/data/document.ts#L115). Because TypeScript is structurally typed, any object with the right fields is assignable to `ObjectWithPermissions` — even without explicit inheritance.

The `AbstractPaperlessService<T extends ObjectWithId>` constraint means the service can only be used with objects that have an `id` field. This is the minimum contract the service needs to build URLs like `/api/documents/{id}/`.

---

## Union Types and Discriminated Unions

Union types in TypeScript mirror Python's `X | Y`:

```typescript
// Illustrative — not from the repo
type ApiResult = { status: 'success'; data: Document } | { status: 'error'; message: string }

function handle(result: ApiResult) {
  if (result.status === 'success') {
    result.data  // TypeScript knows this is Document here
  } else {
    result.message  // TypeScript knows this is string here
  }
}
```

The `status` field is the "discriminant" — a literal type that narrows the union. TypeScript's type narrowing works exactly like Python's: the type is refined within each branch.

In the Angular codebase, `PermissionType` uses template literal types as discriminated values:

[src-ui/src/app/services/permissions.service.ts:12-34](../../src-ui/src/app/services/permissions.service.ts#L12-L34):
```typescript
export enum PermissionType {
  Document = '%s_document',
  Tag = '%s_tag',
  ...
}
```

These are string enums, not discriminated unions — the `%s` placeholder is formatted at call time. A more type-safe design would use template literal types: `type PermissionType = \`${PermissionAction}_${ModelName}\`` — but this would require more TypeScript infrastructure. The current approach is pragmatic.

---

## Generic Types and Constraints

`AbstractPaperlessService<T extends ObjectWithId>` is a generic class:

[src-ui/src/app/services/rest/abstract-paperless-service.ts:11](../../src-ui/src/app/services/rest/abstract-paperless-service.ts#L11):
```typescript
export abstract class AbstractPaperlessService<T extends ObjectWithId> {
  ...
  get(id: number): Observable<T> { ... }
  create(o: T): Observable<T> { ... }
  update(o: T): Observable<T> { ... }
}
```

When `DocumentService extends AbstractPaperlessService<Document>`, TypeScript substitutes `Document` for every `T`. `get(id)` returns `Observable<Document>`, not `Observable<unknown>`. This is the value of generics: the type flows through the API automatically.

The `extends ObjectWithId` constraint means you can't write `AbstractPaperlessService<string>` — `string` doesn't have an `id` field. Constraints let you call `o.id` inside the generic class body safely.

---

## Mapped Types

Mapped types transform every key of an existing type. The pattern `{ [K in keyof T]: ... }` iterates every key of `T`.

```typescript
// Illustrative — not from the repo
type Optional<T> = { [K in keyof T]?: T[K] }
// Optional<Document> makes all Document fields optional
```

The Angular codebase doesn't use mapped types heavily, but they underlie Angular's built-in utilities like `Partial<T>` (all fields optional) and `Required<T>` (all fields required). When you see a function accept `Partial<Document>`, it means "a document-shaped object where any field may be missing" — useful for patch operations.

---

## `satisfies` Operator

TypeScript 4.9+ introduced `satisfies`:

```typescript
// Illustrative — not from the repo
const config = {
  apiUrl: '/api/v2/',
  timeout: 5000,
} satisfies ApiConfig
```

`satisfies` checks that the right-hand side matches the type but preserves the narrowest inferred type on the left. Without `satisfies`, `const config: ApiConfig = {...}` widens the type to `ApiConfig`, losing the information that `apiUrl` is the specific literal `'/api/v2/'`. With `satisfies`, you get both validation and the narrow type.

The Angular codebase doesn't use `satisfies` extensively yet (it's relatively new), but you'll see it in newer code.

---

## Template Literal Types

TypeScript can construct types from string templates:

```typescript
// Illustrative — not from the repo
type PermissionCode = `${PermissionAction}_${Lowercase<ModelName>}`
// Produces: "add_document" | "view_document" | "change_document" | "delete_document" | ...
```

This is the more type-safe version of the string enum pattern in `PermissionsService`. The `%s` format string approach in the current code is not type-checked; template literal types would be.

---

## `infer` and Conditional Types

Conditional types evaluate to one type or another based on a condition:

```typescript
// Illustrative — not from the repo
type Unwrap<T> = T extends Observable<infer U> ? U : never
// Unwrap<Observable<Document>> is Document
// Unwrap<string> is never
```

`infer U` extracts the type parameter from `Observable<U>`. This is how utility types like `ReturnType<T>` are implemented in TypeScript's standard library.

In the Angular context, RxJS makes heavy use of conditional inference — `map`, `switchMap`, and `filter` operators all have types that use `infer` internally to thread the wrapped value type through the observable chain.

---

## The `Document` Interface and Python Mirror

Compare the TypeScript interface at [src-ui/src/app/data/document.ts:115-170](../../src-ui/src/app/data/document.ts#L115-L170) with the Django model at [src/documents/models.py:157-300](../../src/documents/models.py#L157-L300).

Key differences:
- `tags?: number[]` in TypeScript vs. `ManyToManyField(Tag)` in Django — the frontend sees IDs, not full objects. This is a serialization boundary choice.
- `__search_hit__?: SearchHit` — present in TypeScript, not in the Django model. The search backend annotates results with score/highlights; the serializer adds this as a non-model field.
- `__changedFields?: string[]` — a frontend-only field for tracking which fields have been edited since load. The backend never sees this.

This divergence is inevitable in a full-stack app with a serialization boundary. The TypeScript interface is a projection of what the API returns, not a direct mirror of the model. Keeping them in sync requires discipline; this codebase does it manually.

> **Senior aside:** *The `__changedFields` frontend-only field is a code smell: it conflates the data model (what a document is) with UI state (what the user has changed). A cleaner design would track dirty state in the component, not in the document object. This is a common anti-pattern in apps that treat API response objects as view models.*

---

## Pitfall Checklist

- **Interface vs. type alias:** `interface` can be augmented (declaration merging); `type` cannot. Both support structural typing. For data models, either works; the codebase uses `interface` for data shapes.
- **Optional fields and `undefined` vs. `null`:** TypeScript distinguishes them. An optional field `x?: string` is `string | undefined` — not `string | null`. JSON APIs often use `null`; TypeScript's `strictNullChecks` requires handling both.
- **Generic constraint erasure at runtime:** TypeScript's generics are erased at compile time. At runtime, `AbstractPaperlessService<Document>` is just `AbstractPaperlessService`. You cannot do `instanceof AbstractPaperlessService<Document>`.
- **`any` is contagious:** A value of type `any` can be assigned to anything and assigns to `any`. Avoid `any` in type annotations. The `as unknown as T` double-cast pattern is safer when you must override types.
- **`never` is the bottom type:** A function that throws always returns `never`. A union like `string | never` is `string`. An exhaustive switch should have a `default: assertNever(x)` where `assertNever(x: never): never` — TypeScript will flag unhandled cases.
- **Template literal types are not string validation:** `type Hex = \`#${string}\`` accepts any string after `#`. It does not validate that the string is hex digits. Runtime validation is still needed.
- **`satisfies` does not narrow for assignments:** `const x = {} satisfies Config` still has the type inferred from `{}`. If `Config` has required fields, `satisfies` will error if they're missing, but won't add them to the type.
- **Mapped type modifiers:** `{ [K in keyof T]-?: T[K] }` removes the optional marker (the `-?`). `{ readonly [K in keyof T]: T[K] }` adds `readonly`. Forgetting the modifier produces a different type than intended.
- **`keyof` vs. `Object.keys()`:** `keyof T` is a compile-time type; `Object.keys(obj)` is a runtime operation that returns `string[]`, not `keyof T`. TypeScript widens `Object.keys` to `string[]` because the runtime may have more keys than the type expects.
- **Enum values vs. enum keys:** `PermissionType.Document` has value `'%s_document'`. `Object.values(PermissionType)` gives the values. `Object.keys(PermissionType)` gives the names (`'Document'`). Confusing them causes permission string bugs.

---

## Drills

1. Open [src-ui/src/app/services/permissions.service.ts:48-56](../../src-ui/src/app/services/permissions.service.ts#L48-L56). The `currentUserCan` method uses `this.currentUser?.is_superuser` — the `?.` optional chaining. What happens if `this.currentUser` is `undefined`? Is this a bug or intentional? What should happen before `currentUserCan` is called?

2. In [src-ui/src/app/data/document.ts:115-170](../../src-ui/src/app/data/document.ts#L115-L170), the `Document` interface has `tags?: number[]`. Write a TypeScript function `getTagNames(doc: Document, tags: Tag[]): string[]` using only the types in the interface. How does TypeScript's type system guide you to handle the case where `doc.tags` is undefined?

3. The `AbstractPaperlessService.listAll()` returns `Observable<Results<T>>` and uses `shareReplay`. Write the TypeScript type for `shareReplay`'s return type in terms of the input observable type. (Hint: RxJS operators are generics themselves.)

4. Find where `PermissionType` values like `'%s_document'` are formatted with actual permission actions. Is the format operation type-safe? Could it be made type-safe with template literal types? Sketch what that would look like.

5. The `Document` interface has `__changedFields?: string[]`. Open a component that uses this field (search for `__changedFields` in the Angular source). Is this a good design? Write a one-paragraph critique arguing that the dirty-state tracking should live in the component, not the data interface.
