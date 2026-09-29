# Maintainer Communication

Principle: **bring evidence, not homework.** Every message should show what you tried, what you observed, and the smallest question that unblocks you — help without outsourcing your thinking.

## Asking a question

```
Context: implementing <ticket>, following <pattern at path:lines>.
What I tried: <2-3 bullets with results>.
Where I'm stuck: <specific behavior/decision>.
My best guess: <hypothesis>. Am I missing a constraint?
```

The "my best guess" line is load-bearing: it converts "do my thinking" into "check my thinking," which experienced people answer 10x more readily.

## Reporting a bug

Minimal repro or it didn't happen: exact version (2.20.15), deployment (docker/bare), steps, expected vs actual, logs with the task-id correlation this repo gives you ([05-.../06](../../05-quality-engineering/06-observability-and-operations.md)). If you can point at code — [SECURITY.md](../../../SECURITY.md) exists for vulnerabilities; **never** open public issues for those.

## Proposing a feature

Lead with the user problem, not your solution. Reference how existing features solved similar shapes (workflows, custom fields). Offer to implement — and accept "no" gracefully; maintainers own the maintenance cost of your idea forever, which is why "what would make a maintainer reject this" appears in every ticket in this curriculum.

## Responding to review

- Every comment gets a response: fixed (with commit ref), pushback (with reasoning), or question.
- Pushback pattern: *"Went with X because Y; happy to switch if you feel strongly — you know the long-term costs here better."* Firm on evidence, soft on ego.
- Batch force-pushes; don't rewrite history mid-review on shared branches.

## Respectful disagreement (the transferable script)

1. Restate their position until they'd sign it. 2. Name the shared goal. 3. Present your evidence delta. 4. Propose a cheap experiment or a reversible default. 5. Commit fully to the outcome either way. This script is also the answer to the interview staple "tell me about a technical disagreement" — see [08-.../06](../../08-interview-prep/06-behavioral-star-stories.md) story 6.
