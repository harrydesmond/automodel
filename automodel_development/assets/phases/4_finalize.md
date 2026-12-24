---
name: finalize
description: Fourth and final phase. Evaluate the best model against the external check agreed in Phase 1, decide whether to return to Iterate or accept results, and record the final outcome in CONTEXT.md.
entry: User satisfied with validation performance; CONTEXT.md has pointer to best model
exit: CONTEXT.md updated with final decision, test metrics, and key handoff details.
---

# Phase 4 — Finalize

---

## Steps

### 1. Restore context
Read `CONTEXT.md` to identify the best model path and its validation performance.

### 2. Final evaluation
The **test** is the external check agreed in Phase 1: evaluation on `test.X`, or the agreed alternative (replication on an independent dataset, or the constraints the form must satisfy outside the fitted range). Before running it:
- Refit the final model on train + validation, starting from its optimum, and the baseline the same way (unless fitting itself needs the validation set).
- Record in `CONTEXT.md` the final model, the baseline, and the gain required to prefer the final model (for constraints, what counts as passing). Default: one standard error of their paired difference on the test; use another value only if the user asks for it.

Then evaluate both, once. Report all metrics defined in Phase 1 (including run-time and memory) and the gain with its uncertainty. If the gain over the refitted baseline falls short, deliver the refitted baseline instead; if it is below about two standard errors, report it as unconfirmed. Either way, keep the parameters used in the test.

### 3. Decide
- If the test comes out significantly worse than the search suggested: discuss with the user whether to return to Phase 3 — Iterate. **If you do, do not keep re-using the same test** — each repeated peek erodes its independence and reintroduces the overfitting it was meant to catch. Advise the user to obtain fresh data, or a fresh test, before iterating further.
- If the test is acceptable: finalize.

## Context dump (end of phase)

Complete the Phase 4 — Finalize section of `CONTEXT.md` with:
- Final decision and selected model path;
- Concise usage entry point;
- Final validation and test metrics, including runtime and memory;
- Interpretation of the validation-to-test difference;
- Acceptance-criteria results;
- Most important limitations.
