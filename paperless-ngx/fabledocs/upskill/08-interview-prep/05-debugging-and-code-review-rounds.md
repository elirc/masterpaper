# Debugging & Code-Review Rounds — 6 Timed Simulations

These rounds test *process out loud*. The grading below rewards narration order, not just the answer. Get a friend/AI to play interviewer, or self-run with a timer.

## Debugging simulations (20 min each)

Rules: think aloud; state your narrowing question before each probe; you may "ask the interviewer" for any log/output (guess what it would say, then check the anchor).

### D1: "Uploads succeed but documents never appear" ([source scenario 1](../05-quality-engineering/03-systematic-debugging.md))
Interviewer follow-ups to expect: "The task shows SUCCESS — now what?" (→ visibility: owner/filters/duplicate-result types); "It returns a `ConsumeFileDuplicateResult` — is that a bug?" (→ no: contract; the *toast wording* might be).
Rubric: 4pts stating async boundary first · 4pts cheapest-probe ordering (task history before code) · 4pts naming the three meanings of "success" · 4pts regression test proposal · 4pts clean narration.

### D2: "Search returns a deleted document" ([scenario 2](../05-quality-engineering/03-systematic-debugging.md))
Follow-ups: "Rebuild fixed it. Are you done?" (No — drift will recur; find the missing removal hook.) "Where would you add detection?" (index-vs-DB count in status endpoint.)
Rubric: derived-store framing 5 · stale-vs-leak disambiguation 5 · removal-events insight 5 · prevention beyond the fix 5.

### D3: "Files 404 after storage-path rename" ([scenario 5](../05-quality-engineering/03-systematic-debugging.md))
Follow-ups: "Only some documents — why?" (partial batch); "Your fix reruns the mover — is it idempotent?" (must check `_path_matches_checksum` behavior, [handlers.py#L409](../../../src/documents/signals/handlers.py#L409-L415)).
Rubric: DB-vs-disk framing 5 · finds the signal-driven mover 5 · idempotent-repair thinking 5 · reconciler mention 5.

## Code-review simulations (15 min each — write the review, then compare)

### R1: Review kata 2 (removed prefetch + `cache_page`) — [katas](../04-code-reading-gym/04-review-katas.md)
Must-find: cross-user cache leak (blocking), reintroduced N+1 (blocking). Interviewer pushback to survive: "But it IS faster in my test." (One user, warm cache — describe the two-user repro.)

### R2: Review kata 3 (blanket retry on consume)
Must-find: non-idempotent task + deleted originals. Pushback: "Retries are best practice!" — your answer is the retry-follows-idempotency line with the file-deletion anchor ([consumer.py#L737-L743](../../../src/documents/consumer.py#L737-L743)).

### R3: Review kata 9 (authorization sampling)
Must-find: IDOR in 60 seconds — speed matters here; security findings lead the review. Pushback: "It's just an optimization for a hot path." (Show the existing bulk check is already set-based; ask for profiles.)

Rubric (all R): finds all blockers 8 · severity-tags correctly, no false blockers 4 · comment tone (impact→evidence→path) 4 · offers a test 4.

**Meta-skill:** in both round types, interviewers probe whether you *change your mind gracefully* when given new evidence. Practice saying "that falsifies my hypothesis — updating" out loud; it scores.
