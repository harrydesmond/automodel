---
name: setup
entry: No `CONTEXT.md` in the project root, or its status says Phase 1.
exit: "RUN_PLAN.md approved (light: whole plan; heavy: part A); CONTEXT.md created."
description: First phase. Agree the goal, data, decision rule, external evidence, budget and execution path; record them in RUN_PLAN.md and get approval.
---

# Phase 1 — Setup
Reuse explicit answers and delegation; ask the open questions together and follow up on any left unanswered
(`SKILL.md`).

## 0. Feasibility and size
Inspect the runtime, libraries, tools and delegation (`resources.md` §§1–2). Read the runtime adapter on both paths.
Choose the reserved data before any scoring. Time a cheap evaluation or estimate its cost, then classify the search.
Heavy: read `heavy.md` and agree the usage, wall-time and compute limits, which are hard and how each is enforced.
Detached: read `detached.md`; with the supplied launcher, run its fixture suite `<skill>/scripts/tests/run_tests.sh`
on the intended host (for a cluster, in a short job on that kind of node); agree permissions and any unattended
period. If unsupported, use a simpler path.

## 1. Goal and claims
Agree the terminology, what the model is for (input range, extrapolation, derivatives, runtime or interpretability),
required properties and the scope of the final claims. Read the project's `references/`. If the search is to recover a
known form, ask whether the agents' prior knowledge defeats blinding, and whether to add a blinded arm: fresh workers
given only a brief and inputs with names and domain context removed.

## 2. Existing code and data
Identify reusable code, data identity, variables, units, cleaning, groups and independent datasets (keep these for
replication); choose informative, affordable references (`checks.md`).

## 3. Objective
- Agree the training objective and reported metrics, including runtime and memory. Classify each requirement as a hard
  search gate, a deferred acceptance check, a score term or a diagnostic, with its statistic, population and phase.
  Downstream claims require the actual downstream analysis and its assumptions; otherwise label them diagnostic.
  Where a proxy stands in for a downstream objective, compare both on informative development cases. Agree
  which trade-offs determine selection and which downstream claims require separate evidence.
- Gate feasibility: on development evidence, test each gate on known passes and failures and on the references, and
  establish a credible candidate in the allowed family that passes all gates together (expensive fitting can wait for
  Phase 2's pilot). An unconstrained optimum failing a gate reveals a trade-off, not a defect. Specify how each search
  gate is enforced: constrained fitting, or a penalty that steers fits with remaining failures rejected. Escalate
  implementation errors, or the lack of a credible jointly feasible candidate. Check gates beyond the points used to
  set them, and for passes that come only from degenerate fits (constants running to a bound or to infinity).
- For a claimed observable feature, check its required signature in the development observations at the planned
  resolution. If evidence contradicts it or lacks power, agree what an exploratory search could still establish.
- Predictive selection with an unpenalised score uses a validation set or grouped, stratified or time-ordered
  cross-validation. A descriptive in-sample comparison needs explicit complexity limits and makes no independent
  predictive claim. An agreed information criterion may use all development data; distinguish descriptive from
  predictive goals, since a complexity penalty does not remove adaptive-selection optimism. Set a hybrid's penalty
  against the noise of its held-out score.
- Read back the rule: "Among candidates passing [hard search gates, over their domain], rank by [score and
  direction], with [tie grouping and promotion margin]; [other checks] are reported only." Show how a known reference
  ranks or is excluded (compute it if cheap), and which references the gates exclude. List deferred acceptance checks
  separately. A later change to the rule needs approval, a new protocol version and comparable rescores.
- Apply the rule to plausible challengers around the incumbent. Show what would win, including when thresholds pass
  and when the tie and promotion rules differ. Agree which rule selects the primary. Use score before an arbitrary
  tie-break and measure any decision-relevant runtime on the intended host.
- For constants that depend on score noise (tie tolerance, promotion margin; `checks.md`, score noise), approve the
  method and calibration comparisons before fitting them. Measure on development data in Phase 2 and freeze the values
  in `RUN_PLAN.md` before scoring discovery proposals. This completes the approved rule rather than changing it.

## 4. Splits and external evidence
Define the splits or folds; prevent leakage between entities, in time and through duplicates; fit preprocessing
within each training split. Agree a reserved test set, independent replication or an out-of-range constraint check
(which tests admissibility, not predictive accuracy); only if none is affordable and the user agrees, the result is
"exploratory, no independent check". Choose reserved evidence that matches the claim (interpolation, extrapolation,
new objects). Use development data to assess the planned precision and coverage for the actual decision. Fix the
design before opening the reserve. Record what the criterion does not account for, including the adaptive search over
candidates.

Store reserved data, and every result on them (references' included), outside every tree that workers or harness
commands read; the evaluator refuses them before any scoring. Record prior exposure and pools shared with sibling
runs. If these outcomes informed fitting or protocol choices, identify the affected claims and agree how to account
for that use, obtain fresh evidence or label the comparison exploratory. Specify permitted final refits and access to
fresh evidence for later claims. Development results of references stay visible unless the plan blinds them, saying
why.

## 5. Optimization routine
Agree an existing or library-based training or calibration routine with seeds, restarts and a stop criterion or fixed
schedule.

## 6. Budget and checks
Divide the budget across setup, search, consolidation and protected final checks, including reference refits. Count
distinct structures, screens and fits separately. Include closed-form fits, nested starts and folds. Choose the capped
unit and bound work per admission. Derive attainable breadth from the tightest attempt, fit, time or compute limit.
Heavy runs also set screen and fit allowances per attempt. Classify and enforce each limit (`resources.md` §4).
Include outages in wall time and exclude agreed review pauses. Ask for the usage budget as in `SKILL.md`.

Apply the required items of `checks.md` and choose conditional ones by cost and stakes; record those adopted and any
omission that limits a claim.

## 7. Plan and approval
Fill the applicable plan template as `RUN_PLAN.md` (heavy: part A now, part B after calibration), key settings first
(heavy part A: the setup's, plus a provisional search configuration), and create `CONTEXT.md` from its template, with
the status, project facts and a pointer to the plan; a fresh agent must be able to resume from these two files. Write
both files before asking for approval. Open with the key settings and recommendation as in `SKILL.md`. Show the
decision rule on the reference, then the open choices most likely to change the outcome (claim, score, reserved
evidence, comparator, gate exclusions), each with your recommendation and the alternative. Link the plan. Defer costly
feasibility or comparison work to approved setup. Follow the templates’ size guides. Current settings stay in the
table. Move superseded decisions to the approvals list or its linked archive.
