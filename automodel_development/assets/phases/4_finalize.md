---
name: finalize
entry: The user confirmed the search is complete; CONTEXT.md records the finalists and the primary candidate, or that no eligible candidate exists.
exit: Outcome, metrics, limitations and job status recorded in CONTEXT.md.
description: Fourth and final phase. Validate and freeze the finalists, apply any agreed external check, and record the outcome, including an unsuccessful one.
---

# Phase 4 — Finalize

## 1. Validate and freeze
Final work spends the protected final-check allocation (after a stop, only if the user asked for it; `SKILL.md`,
endings) and obeys the latest stop or cancellation. If no eligible candidate exists, record that without another fit;
reserved data then stay sealed.

First refit the references in the final comparison whose fitting the plan controls, with the finalists' convergence
protocol (`checks.md`), so that gains are not measured against under-converged fits.

For the finalists (`SKILL.md`, selection and completion), exercise the script that applies the acceptance
checks and the interface through which the model will be used, on development data, including relevant branches and
boundaries. Record failures; repair only within scope, then revalidate and freeze the model, fitted state and
evaluation dependencies (the model tested must be the model selected). Verify their identities when evaluating or
reporting. For heavy searches, generate the gate decision from complete records; missing, non-finite or insufficient
coverage cannot pass.

## 2. External check, if agreed
Before opening reserved evidence, commit a pre-registration to version control (or, without it, an immutable versioned
bundle): the frozen finalists, the primary candidate, the eligible baseline, any agreed comparator and its role, the
decision rule and the claims. Record the effect of any prior exposure identified in Phase 1. The user approves the
registration when the final choice went to them or it departs from the approved plan. Check that a clean checkout (or
the bundle) recovers the exact model, fitted state, data, dependencies and analysis and runs the checks. Apply the
registered check and report all agreed metrics for every finalist tested. A predictive claim for the primary is
confirmatory only with independent evidence or an analysis that accounts for its prior use. Preferring another
finalist for its reserved-data score is exploratory unless the analysis accounts for selection.

Without external evidence, reverify the winner from its records within the allowance; identify anything not rechecked
and qualify predictive claims for adaptive selection. Validation gains can shrink on independent data; agreement does
not prove absence of selection bias. A failed gate stays failed: report it and let the user choose between accepting
the disclosed limitation and changing the candidate, which then needs new independent evidence.

## 3. Corrections and later versions
Preserve original outcomes and version changes. Recheck affected claims and test preserved behaviour to the declared
tolerance. Corrected evaluation of frozen candidates and the reference may reuse evidence, labelled as such. Data used
to choose revisions become development evidence; new independent predictive claims need fresh evidence or an
exploratory label. Deterministic constraints remain reusable. Re-reading a spent set for added statistics needs the
user's approval and a label.

## 4. Record
In `CONTEXT.md`: decision (accept / exploratory / no useful improvement / do not use), selected model and entry point,
metrics, checked claims and their populations, limitations, and job status. Sampled accuracy is not a region-wide
guarantee. Close the usage record (heavy: `heavy.md` §3). Stop owned jobs and processes. See `checks.md` for
conditional stress tests and audits.
