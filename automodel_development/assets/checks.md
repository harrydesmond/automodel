# Checks

Apply the required items in their simplest adequate form, and conditional ones only where a wrong result would cost
more than the check. Provenance machinery (hash manifests, sealed bundles, independent replays) scales with the stakes
and the cost of rerunning; it never substitutes for search breadth.

## Required in every search
- **Decision rule read back** on a known reference (Phase 1); rule changes are new protocol versions, with earlier
  comparable candidates and references rescored.
- **Evaluator tests** (Phase 2), also of acceptance and reporting code: known passes and failures, expected coverage,
  finite values, named populations and denominators. Test scoring, ties, rounding, fixed literals and complexity
  against the plan's accounting, with one implementation of scoring and of each gate for references and candidates and
  canonical rewrites applied consistently. A literal chosen after reading a fitted value counts as a fitted constant.
  Run every building block of the agreed search space (operator, primitive, layer, input) once through the harness,
  using the project's own implementation where one exists, and check that what fixed components (solvers, gates,
  reporting) assume about the model still holds for what the block produces; repair a defective one with approval or
  report it before the loop. Narrowing the agreed search space needs approval.
- **Recorded evaluations** (Phase 2), screens, failures and start counts included; tables and fronts come only from
  the records.
- **Budget enforced** by the harness, charged at submission.
- **Convergence for finalists and for references whose fitting the plan controls**, judged against the agreed training
  procedure (an early-stopping rule or fixed schedule is part of the estimator): record each fit's stop reason against
  an agreed criterion; refit from the recorded optima plus new starts; compare the variation of the selection score
  with the claimed gain. A worse result on the same objective never overwrites a better valid fit; repeated starts
  show stability, not a global optimum. Apply this depth to all candidates whenever the cost preserves the approved
  breadth: unused time or compute is no reason for shallow fits. Keep the score's definition rather than optimising a
  different combined objective.
- **Nested references refitted** (Phases 2 and 4): when candidates modify a reference (a null setting recovers it),
  refit the reference's own parameters under the candidates' protocol, or jointly with the modification, before
  crediting any gain to structure; start from the supplied values where permitted and report the recalibration's own
  effect.
- **External evidence** (if any): locked before any scoring, exposure recorded, pre-registered before use (Phases 1
  and 4).

## Uncertainty and references
- *Uncertainty:* paired resampling for fixed-candidate comparisons, respecting groups and time order. Keep sampling,
  fitting and adaptive-selection uncertainty separate: bootstrap intervals or fold variation do not remove search
  optimism, and independent predictive claims may need an untouched check or nested evaluation. A gain smaller than
  the change from recalibrating the reference alone is not evidence for the structure.
- *References:* where informative and affordable, simple baselines and a strong alternative from another model family,
  on the same domain and target, with input/output conventions verified on reference cases, each reproduced at its
  declared settings. References whose fitting the plan controls get the finalists' convergence refits and, for
  structural comparisons, a matched fitting budget. Keep a fixed (published or pretrained) reference that the
  candidates do not modify as it is, with
  its provenance and how its training data and budget differ; a fair comparison does not require retraining every
  reference with the candidate optimizer.
- *A reported failure of another method:* reproduce the source criterion on permitted development inputs where
  available, and distinguish a failing method from a faulty criterion. Compare structures by controlled refits; rerun
  discovery, within the approved budget, when comparing methods. Choose the strongest relevant comparator on
  development evidence and report its eligibility and any prior exposure to reserved data.

## Conditional menu
Choose by the cost of a wrong result versus the cost of the check; record what you adopted, and an omission only where
it limits a claim.

**Setup**
- *Shared vs group-specific parameters* for grouped data: what is shared, what is refitted per group, what the final
  check freezes.
- *Data provenance:* what each inherited parameter or preprocessing statistic was fitted on; anything fitted on
  validation or test data makes those scores partly in-sample.
- *Score noise:* how the score varies between data blocks (resampling; rolling origin for time series); set hybrid
  penalties, tie tolerances and statistical thresholds against it on development data, matching the planned size and
  composition of new evidence. Use paired differences between representative close competitors; compare the resulting
  width with attainable gains and show its effect on selection before search.
- *Headroom and stop rule:* where cheap, estimate headroom from a credible reference or flexible fit that can recover
  the incumbent. A null search reports only what was not found under its budget.
- *Generated targets:* check requested inputs, returned metadata, units and conventions; check thresholds and tighten
  numerical controls on representative and difficult cases; verify the loaded implementation and version; record data
  identity. Distinguish numerical stability, disagreement between reference models, observation noise and
  fixed-template residuals; none alone certifies an accuracy floor.
- *Independent review of the setup* before expensive data generation or a large search.

**Baseline**
- *Where the baseline fails:* residuals by region, group, limit or regime, and the error share of fixed components;
  test fixed components independently, since learned parts can compensate for their errors. Unfreezing needs approval.
- *Loss shares:* which rows dominate the objective; whether a subsample objective transfers to the full data.
- *Constraints analytically* (singular arguments, bounds) where sampling can miss them; a constant penalty for
  infeasible candidates creates plateaus where optimizers stop and report success.
- *Operators and interfaces* added during the search, tested when introduced as in the evaluator tests (not an
  enumeration of the search space).
- *Machine budgets:* parallel agents on one machine need core and memory budgets.

**Iterate**
- *Screening* through the sanctioned screen (fewer starts, a data subset, one component or a batch of related
  variants); spend a small declared sample of refits on rejected candidates to check for false eliminations.
- *Components:* fit new parts on their own targets first, then jointly; merge overlapping parts and swap the best
  between agents. Before importing another agent's helper or fitted component, check its inputs, units, conventions
  and known or null cases against the shared evaluator; record side calibration data and check alternative sources.
- *Gates as well as the score:* report each leader's search-gate values and eligibility; a candidate failing a hard
  search gate cannot become the incumbent and stays only as a labelled exploratory alternative. Deferred acceptance
  checks play no part in selection: their code is tested on development data and the reserve stays sealed until Phase
  4. Carry runtime or size ceilings into every direction.
- *Runtime gates:* specify hardware, workload and warm or cold state; report repeats and spread; interleave reference
  comparisons where appropriate; measure compilation separately. Speed-ups need not transfer between machines.
- *Surroundings:* test every finalist, refits and add-on corrections included, on the agreed surrounding domain and
  limits (flexible parts can blow up just outside the fitted domain). Loss, regularisation or taper changes that alter
  the objective or requirements need approval.
- *Conditioning:* parameterise new terms so that their coefficients are of order one on the training data (scaled
  inputs or features), so that bounds, starts and step sizes mean the same across candidates.
- *Identifiability:* flag parameters at bounds, running away or trading off; report it for finalists.

**Finalize**
- *Stress the claims* with a budgeted fresh sample and targeted boundary, endpoint and singularity checks; label
  sampled accuracy as such (a region-wide guarantee needs analytic bounds or a certified search).
- *Interpretations are hypotheses* until evidence beyond goodness of fit tests the mechanism (an intervention where
  possible).
- *Rendering:* show compared models in one format, at a precision at which each still reproduces its fitted score.
- *Number audit:* check reported quantities against identified records, units, populations and rounding; fail on
  mismatches and state coverage. Finding the number elsewhere in a document is insufficient.
- *Independent audit* for high-stakes results: a fresh agent reimplements the evaluation; reproduce its findings
  before applying them, and audit the repairs.
