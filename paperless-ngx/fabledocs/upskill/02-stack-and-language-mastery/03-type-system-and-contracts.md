# Type Systems and Contracts

Three type systems meet in this repo: TypeScript (frontend), Python typing under mypy/pyrefly (backend), and the OpenAPI schema that bridges them. A **contract** is any shape two parties rely on without reading each other's code — types are how you write contracts down.

## TypeScript in src-ui

The data contracts live in [src-ui/src/app/data/](../../../src-ui/src/app/data) — one interface per API resource (`document.ts`, `tag.ts`, `saved-view.ts`…), all extending `ObjectWithId` ([object-with-id.ts](../../../src-ui/src/app/data/object-with-id.ts)). The generic service is bounded by it: `AbstractPaperlessService<T extends ObjectWithId>` ([abstract-paperless-service.ts#L11](../../../src-ui/src/app/services/rest/abstract-paperless-service.ts#L11)) — generics + a structural constraint giving every service typed CRUD for free. This is the pattern to narrate when asked "how have you used generics in production?"

Union types as domain vocabulary: `DocumentBulkEditMethod` is a string-literal union ([document.service.ts#L32-L40](../../../src-ui/src/app/services/rest/document.service.ts#L27-L47)) and `BulkEditSourceMode` an enum — the compiler rejects a typo'd method name at build time, whereas the backend validates the same field at runtime in a serializer. Same contract, enforced twice, in each side's native idiom.

Honest weakness to notice (and say in reviews): these interfaces are **hand-maintained mirrors** of DRF serializer output. Nothing fails the build if the backend renames a field — drift is caught by Jest mocks at best, users at worst. The backend *does* publish an OpenAPI schema via drf-spectacular ([urls.py#L266-L282](../../../src/paperless/urls.py#L266-L282)); generating the TS client from it is a classic improvement proposal — see [06-.../02-mid-level-feature-tickets.md](../06-contribution-practice/02-mid-level-feature-tickets.md) ticket M11.

## Python typing, the retrofit story

- Strict flags are on (`disallow_untyped_defs`, etc. — [pyproject.toml#L258-L269](../../../pyproject.toml#L258-L269)) but legacy violations are frozen in **baselines** (`.mypy-baseline.txt`, [pyproject.toml#L345-L348](../../../pyproject.toml#L345-L348); pyrefly baseline L271-L274). New code must be clean; old code is grandfathered. Remember this technique.
- Runtime-shape guarantees come from dataclasses: `ConsumableDocument` / `DocumentMetadataOverrides` ([data_models.py](../../../src/documents/data_models.py)) type the Celery message contract.
- `TYPE_CHECKING` blocks ([consumer.py#L193-L197](../../../src/documents/consumer.py#L192-L197)) import types without runtime cost — Python's version of `import type`.
- TS→Python translation table: `interface` → `TypedDict`/dataclass (see `SearchHit` TypedDict, [search/_backend.py#L83](../../../src/documents/search/_backend.py#L83)); `unknown` → `object`; `A | B` → `A | B`; narrowing `typeof` → `isinstance`; `satisfies` → no direct equivalent (closest: annotated assignment); enums → `StrEnum` ([consumer.py#L103-L121](../../../src/documents/consumer.py#L103-L121)).

## The API contract itself

Versioning is explicit: clients send a version header and [documents/versioning.py](../../../src/documents/versioning.py) + serializer switches (e.g. `TaskSerializerV10` vs `V9`, [serialisers.py#L2442-L2487](../../../src/documents/serialisers.py#L2442-L2487)) keep old mobile clients working. The frontend pins its expected version in the api-version interceptor. This is what "casual public-contract changes" break — the review question is always *"which API version does this change appear in, and what do old clients see?"*

## Drills

1. Pick `SavedView` and diff the TS interface ([saved-view.ts](../../../src-ui/src/app/data/saved-view.ts)) against the serializer ([serialisers.py#L1324](../../../src/documents/serialisers.py#L1318-L1420)). Any field in one but not the other? Solid = you check optionality too; Strong = you explain which direction of drift fails silently (backend adds field → harmless; backend removes/renames → runtime undefined in UI).
2. Write the TS type for `DocumentMetadataOverrides` from the Python dataclass. Strong = you preserve optionality semantics (`None` vs missing).

## Interview angle

- "any vs unknown; how do you keep types honest at IO boundaries?" → hand-mirrored interfaces + the OpenAPI generation pitch ([08-.../01-js-ts-node-deep-dive.md](../08-interview-prep/01-js-ts-node-deep-dive.md) Q8–Q10).
- "How do you evolve an API without breaking clients?" → header versioning + versioned serializers ([03-api questions](../08-interview-prep/03-api-and-data-modeling-questions.md) Q9).
- "How would you add strict typing to a legacy codebase?" → baseline technique (JS/TS Q11).
