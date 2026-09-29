# Maintainer Communication

## Ask For Help Without Outsourcing Thinking

Good question shape:

- Context: what you are changing and why.
- Evidence: files/lines inspected.
- Attempt: what you tried.
- Specific ask: the decision you need.

Template:

```md
I am looking at [feature]. I traced [file:lines] and [file:lines]. My current understanding is [short summary]. I am unsure whether [specific design choice] should preserve [compatibility/risk]. Would maintainers prefer [option A] or [option B]?
```

## Bug Report Template

```md
## Reproduction
1. ...

## Expected
...

## Actual
...

## Environment
version, install method, DB, browser if relevant

## Logs/Screenshots
redact secrets and document content

## Investigation
I inspected [anchors] and suspect [hypothesis].
```

## Feature Proposal Template

```md
## Problem
Who has this problem?

## Existing behavior
Anchor files/docs.

## Proposal
Smallest useful change.

## Alternatives
...

## Maintenance cost
Tests, docs, compatibility, support impact.
```

## Responding To Requested Changes

Use:

> Good catch. I added a permission test for the forbidden document case and changed the endpoint to use the existing queryset filter. The relevant test is `...`.

Avoid:

> Fixed.

Senior lesson: maintainers trust contributors who make review cheaper.
