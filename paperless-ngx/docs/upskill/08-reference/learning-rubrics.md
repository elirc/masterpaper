# Learning Rubrics

## Junior

Observable behaviors:

- Can run or identify install/test commands.
- Can locate route, view, serializer, model, and frontend service for a feature.
- Can make a small test or UI/service change without unrelated refactors.
- Can explain validation vs authorization.

Self-assessment:

- [ ] I can trace upload from UI to Celery.
- [ ] I can find the document model and serializer.
- [ ] I can run a targeted test.
- [ ] I can ask for help with file/line evidence.

## Mid-Level

Observable behaviors:

- Can modify a feature across UI/API/model/tests.
- Can choose the right test layer.
- Can debug by narrowing layers.
- Can review for permissions, async failure, and API compatibility.
- Can write a small design note before cross-layer work.

Self-assessment:

- [ ] I can add a filter or serializer field and update tests.
- [ ] I can explain owner/grant/unowned visibility.
- [ ] I can reason about search index consistency.
- [ ] I can avoid N+1 regressions.

## Senior

Observable behaviors:

- Can identify architecture risks and migration paths.
- Can separate confirmed issues from hypotheses.
- Can design rollout/rollback and observability.
- Can review kindly but block security/correctness risks.
- Can teach the system to others.

Self-assessment:

- [ ] I can write an RFC for workflow outbox or compatibility retirement.
- [ ] I can explain who pays the cost of a design.
- [ ] I can design tests before refactors.
- [ ] I can reduce blast radius in staged PRs.

## Grading A Drill

Weak: names a file but cannot explain ownership.  
Solid: traces input/output and validation boundary.  
Strong: identifies invariant, risk, test strategy, and alternative design.
