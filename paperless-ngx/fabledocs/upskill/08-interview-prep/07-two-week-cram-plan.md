# Two-Week Cram Plan

Assumes ~2.5 h/day weekdays, 5 h/day weekends, interview at end of week 2. Everything references files in this pack. **Aloud** means spoken, standing if possible.

## Week 1 — build the anchored answers

- **Day 1:** [00-fast-track.md](../00-fast-track.md) §1–3 (skim setup, read Flow A files). Aloud: the upload teach-back. Evening: [08 README](README.md) golden rule; pick your 3 killer anchors (suggested: SSRF webhook, task-id contract, permission subquery).
- **Day 2:** [05-key-flows.md](../01-codebase-cartography/05-key-flows.md) Flows 1–3 with the pause-and-predicts. Cards: JS/TS Q1–Q5 aloud.
- **Day 3:** Flows 4–7. Cards: JS/TS Q6–Q10. Write STAR story 1 draft ([06-behavioral](06-behavioral-star-stories.md)).
- **Day 4:** [03-.../03-validation-auth-and-permissions.md](../03-architecture-and-patterns/03-validation-auth-and-permissions.md) + the IDOR drill (do it fully — it feeds Q6, your highest-value card). Cards: API Q1–Q7.
- **Day 5:** [03-.../04-side-effects](../03-architecture-and-patterns/04-side-effects-async-and-reliability.md) + failure-matrix drill. Cards: API Q8–Q14 + JS/TS Q11–Q14.
- **Day 6 (long):** **Mock system design #1** — full 35-min walkthrough of [04-system-design](04-system-design-from-this-repo.md), recorded. Listen back (painful, essential). Then frontend cards Q1–Q6.
- **Day 7 (long) — checkpoint:** Self-assess against [09-reference/learning-rubrics.md](../09-reference/learning-rubrics.md) interview-ready column. Redo the two weakest cards' anchors in the actual code. Frontend Q7–Q12. STAR stories 2, 4, 7 drafted.

## Week 2 — pressure and polish

- **Day 8:** Timed **debugging round D1** ([05-debugging...](05-debugging-and-code-review-rounds.md)), full rubric scoring. Review misses against [systematic-debugging](../05-quality-engineering/03-systematic-debugging.md).
- **Day 9:** Timed **review rounds R1 + R3**. Re-read [review katas](../04-code-reading-gym/04-review-katas.md) expected findings for the ones you missed.
- **Day 10:** **Mock system design #2** — variation prompt 1 or 2 (multi-tenant / 10×). Should be 30% smoother than #1.
- **Day 11:** Timed **D2 + R2**. STAR rehearsal: stories 1, 2, 6 aloud at 2-min and 30-sec lengths.
- **Day 12:** Weak-spot day: whatever the rubrics flagged. Re-speak your 3 killer anchors until they're 30-second riffs. Pattern catalog skim ([05-pattern-catalog](../03-architecture-and-patterns/05-pattern-catalog.md)) — read only the *Interview angle* lines.
- **Day 13 — checkpoint:** full dress rehearsal: 1 system design variation + 1 debugging round + 4 random cards + 3 STAR stories, back to back, timed. Score everything. Fix nothing tonight; sleep.
- **Day 14 (pre-interview):** light: golden rule, your killer anchors, story mapping table. No new material — cramming past day 13 trades confidence for noise.

## Self-assessment gates

Day 7 gate: any question card where you can't produce *example + tradeoff + failure mode* in 90s goes on the Day 12 list. Day 13 gate: system design has ≥5 anchored choices and ends with tradeoffs; every STAR story lands under 2:00. If a gate fails badly, prioritize: Q6 (IDOR) > system design step 4 > debugging narration > everything else — that's the descending order of interview weight for mid-level fullstack loops.
