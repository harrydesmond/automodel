---
name: finalize
entry: The user confirmed the search is complete; CONTEXT.md records the finalists and the primary candidate, or that no eligible candidate exists.
exit: Outcome, metrics, limitations and job status recorded in CONTEXT.md.
description: Fourth and final phase. Validate and freeze the finalists, apply any agreed external check, and record the outcome, including an unsuccessful one.
---

# Phase 4 — Finalize

## 1. Validate and freeze
Final work spends the protected final-check allocation (after a stop, only if the user asked; `SKILL.md`) and obeys
the latest stop or cancellation. If no eligible candidate exists, record that without another fit; reserved data stay
sealed.

First refit the controlled references in the final comparison with the finalists' convergence protocol (`checks.md`),
so that gains are not measured against under-converged fits. For the finalists, exercise the acceptance-check script
and the interface through which the model will be used, on development data, including relevant branches and
boundaries. Run any permitted final refit first; if it fails or leaves the feasible region, report that and agree
which fitted state is tested. Record failures; repair only within scope, then revalidate and freeze the model, fitted
state and evaluation dependencies (the model tested must be the model selected), and verify their identities when
evaluating or reporting. Heavy: generate the gate decision from complete records; missing, non-finite or insufficient
coverage cannot pass.

## 2. External check, if agreed
Before opening reserved evidence, commit a pre-registration to version control (or, without it, an immutable versioned
bundle): the frozen finalists, the primary candidate, the eligible baseline, any agreed comparator and its role, the
decision rule, the acceptance rule (which reserved-data result accepts each finalist over the baseline, and what is
used otherwise), the claims and the effect of any prior exposure identified in Phase 1. The user approves it when the
final choice went to them or it departs from the approved plan. Check that a clean checkout (or the bundle) recovers
the exact model, fitted state, data, dependencies and analysis and runs the checks. Apply the registered check to the
finalists, the baseline and any comparator together (scoring them is part of the one check, not a further look) and
report all agreed metrics for each; acceptance follows the registered acceptance rule, not the gates alone or a
rule chosen after the results. A
predictive claim for the primary is confirmatory only with independent evidence or an analysis that accounts for its
prior use; preferring another finalist for its reserved-data score is exploratory unless the analysis accounts for
that selection.

Without external evidence, reverify the winner from its records within the allowance, identify anything not rechecked
and qualify predictive claims for adaptive selection: validation gains can shrink on independent data, and agreement
does not prove absence of selection bias. A failed gate stays failed: report it and let the user choose between
accepting the disclosed limitation and changing the candidate, which then needs new independent evidence.

## 3. Corrections and later versions
Preserve original outcomes and version changes; recheck affected claims and test preserved behaviour to the declared
tolerance. Corrected evaluation of frozen candidates and the reference may reuse evidence, labelled as such. Data used
to choose revisions become development evidence: new independent predictive claims need fresh evidence or an
exploratory label. Deterministic constraints remain reusable. Re-reading a spent set for added statistics needs the
user's approval and a label. A later result showing an accepted model losing to its baseline or comparator reopens the
recorded decision and any defaults shipped with the model.

## 4. Record
In `CONTEXT.md`: decision (accept / exploratory / no useful improvement / do not use), selected model and entry point,
metrics, checked claims and their populations, limitations (sampled accuracy is not a region-wide guarantee) and job
status. Close the usage record (heavy: `heavy.md` §3) and stop owned jobs and processes. Conditional stress tests and
audits are in `checks.md`.
