# Code Review Mindset

Code review is a technical activity and a social one. The technical part is finding bugs, inefficiencies, and architectural problems. The social part is communicating these findings in a way that the author accepts and learns from.

Both parts fail independently. A review that finds every bug but is delivered dismissively damages the team. A kind review that misses a security vulnerability ships the bug.

---

## What to Review

**Correctness:** Does the code do what the PR description says it does? Does it handle edge cases?

**Security:** Check the security checklist from Module 05. Specifically:
- New API endpoints: is `self.get_object()` used (not `Model.objects.get()`)?
- New file handling: is MIME type checked, not extension?
- New HTTP calls (webhooks): is the URL validated?

**Performance:** New queries on existing endpoints. New `select_related`/`prefetch_related` gaps. New in-request operations that should be async.

**Tests:** Is there a test that fails without the change? Is the test testing behavior or implementation?

**Layering:** Does new code cross layer boundaries? (Plugin imports from view layer, task imports from serializer, etc.)

---

## Comment Taxonomy

Not all review comments are equal. Label your comments so the author knows what's required vs. optional:

**`[blocking]`** — Must be fixed before merge. Used for: correctness bugs, security issues, missing tests, test failures.

**`[suggestion]`** — The author should consider this but isn't required to act on it. Used for: alternative approaches, performance improvements, style preferences that differ from the codebase convention.

**`[nit]`** — Minor style or formatting issue. Authors are free to ignore nits if they disagree. Used for: variable names, comment wording, minor restructuring.

**`[question]`** — You don't understand something and want clarification. Not a request for change — you may understand after the answer.

If you don't label a comment, the author has to guess whether you're blocking the merge. This creates unnecessary back-and-forth.

---

## How to Write Specific, Actionable Comments

**Vague comment:** "This could be cleaner."

**Specific comment:** "[suggestion] The `if result is None: return None; else: return result.value` pattern can be simplified to `return result.value if result is not None else None`, or even `return result and result.value` if `0` and empty string are falsy values you'd want to treat as None."

**Vague comment:** "Is this safe?"

**Specific comment:** "[blocking] `Document.objects.get(pk=pk)` bypasses the queryset permission filter. Use `self.get_object()` instead, which calls `get_queryset()` → permission check → PK lookup. Without this, any authenticated user can read any document by guessing a PK."

The specific comment explains what, why, and what to do instead. The author can act on it immediately.

---

## When to Approve vs. Request Changes

**Approve:** The code is correct, has tests, and the remaining comments are suggestions or nits. You're not required to agree with every decision to approve.

**Request changes:** There is at least one blocking issue. A blocking issue is one that would cause a bug, security vulnerability, or test failure if shipped.

**Comment (without approving or requesting changes):** You have questions or suggestions but no blocking issues and no opinion on whether this should merge. Use sparingly — it's ambiguous and frustrates authors.

---

## Giving Feedback on Architecture

Architecture comments are the hardest to give well because they're often subjective and require more context to justify.

Pattern: "I notice X pattern here. I've found that X leads to Y problem (example from Module 04 or from experience). Have you considered Z instead? I'm not blocking on this, but would like to understand your reasoning."

Example: "I notice the new `ReportService` class imports from `views.py` (line 42). This is a layer violation as described in our arch docs. The risk is that tests for `ReportService` will need a Django request object. Is there a way to extract just the user ID from the request and pass that, rather than the whole request?"

This gives the author the architectural principle, the practical risk, and a proposed alternative — without being prescriptive about the exact solution.

---

## Receiving Reviews

**Respond to every comment.** Even if your response is "acknowledged, fixed in latest commit." This tells the reviewer you've read their comment.

**Separate acknowledgment from agreement.** "I see your point about the layer violation. I've kept the import for now because extracting it would require a larger refactor, but I've filed a follow-up issue (#1234). Does that work for you?" is better than ignoring the comment or silently reverting to your original.

**Push back with evidence.** If you disagree with a blocking comment, explain why. "I used `Document.objects.get(pk=pk)` here intentionally — this is an internal admin endpoint accessible only to superusers, and the superuser permission check is enforced at the router level in `urls.py`. The queryset filter would add a redundant query. But I'm happy to add it if you prefer consistency." The reviewer may not have seen the router-level check.

**Don't take nits personally.** Variable name nits are about the code, not about you.

---

## The Author's Role in a Smooth Review

Before submitting for review:
1. Review your own diff — pretend you're the reviewer and look for the things you would comment on
2. Add comments to surprising code (the "why is this not obvious?" comment)
3. Write a PR description that explains the problem, the solution, and what to look for in the review

After submitting:
1. Tag specific reviewers with context ("I'd especially like your input on the caching strategy in `caching.py`")
2. Respond to reviewer questions before the reviewer has to follow up

---

## Pitfall Checklist

- **Approving without reading:** An approval that didn't look at the code is worse than no review — it gives false confidence. If you don't have time to review properly, say so.
- **Reviewing tone, not substance:** "This naming is confusing" is a style comment. "This naming caused me to misread what the function returns on failure" is a substance comment. Prefer substance.
- **Blocking on opinion:** "I would have done this differently" is not a blocking comment unless your way is demonstrably more correct. Block on bugs and security issues; suggest on style and architecture.
- **Rewriting in review:** If your review comment rewrites 50 lines of the author's code, you're doing the work for them and teaching them nothing. Write the principle and a short example. Let them implement.
- **Long review cycles:** A review that takes 3 rounds because the reviewer found one issue at a time, instead of all issues at once, wastes everyone's time. Read the whole diff before commenting.
