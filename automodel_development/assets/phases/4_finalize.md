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
Before opening the check, record in `CONTEXT.md` the final model(s), the baseline they are compared with, and the result that will count as acceptance. The acceptance rule must require a margin larger than the noise of the check itself (for instance, the uncertainty of the paired difference between model and baseline on the check data); a better point estimate alone is not enough. If the margin is not met, the simpler model stands. If the final model is refitted on train + validation, refit the baseline the same way.

Apply the external check agreed in Phase 1: evaluate the best model **and the baseline** on `test.X`, in the same single check, or run the agreed alternative (replication on an independent dataset, or the constraints the form must satisfy outside the fitted range). Report all metrics defined in Phase 1 (including run-time and memory), and decide acceptance by the recorded rule; a rule chosen after seeing the result makes the outcome exploratory.

### 3. Decide
- If the check comes out significantly worse than the search suggested: discuss with the user whether to return to Phase 3 — Iterate. **If you do, do not keep re-using the same check** — each repeated peek erodes its independence and reintroduces the overfitting it was meant to catch. Advise the user to obtain fresh data, or a fresh check, before iterating further.
- If the check is acceptable: finalize.

### 4. Refit for delivery
Unless the user wants the parameters frozen as checked, refit the accepted structure on all the data (training, validation and check) and deliver those parameters, so that no data are left unused. The check's scores remain the reported performance estimates.

## Context dump (end of phase)

Complete the Phase 4 — Finalize section of `CONTEXT.md` with:
- Final decision and selected model path;
- Concise usage entry point;
- Final validation and test metrics, including runtime and memory;
- Interpretation of the validation-to-test difference;
- Acceptance-criteria results;
- Most important limitations.
