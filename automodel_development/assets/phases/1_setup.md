---
name: setup
entry: No `CONTEXT.md` in the project root, or its status says Phase 1.
exit: "RUN_PLAN.md approved (light: whole plan; heavy: part A); CONTEXT.md created."
description: First phase. Agree the goal, data, decision rule, external evidence, budget and execution path; record them in RUN_PLAN.md and get approval.
---

# Phase 1 — Setup
Ask the open questions together and follow up on any left unanswered (`SKILL.md`).

## 0. Feasibility and size
Inspect the runtime, libraries, tools and delegation (`resources.md` §§1–2) and read the runtime's adapter up to its
"Detached workers" section. Choose the reserved data before any scoring. Time a cheap evaluation or estimate its cost,
then classify the search. Heavy: read `heavy.md`; agree the usage, wall-time and compute limits, which of them are
hard, and how each is enforced. Detached: read `detached.md` and the rest of the adapter; with the supplied launcher,
run `<skill>/scripts/tests/run_tests.sh` on the intended host (on a cluster, in a short job on that kind of node);
agree permissions and any unattended period. If unsupported, use a simpler path.

## 1. Goal and claims
Agree the terminology, what the model is for (input range, extrapolation, derivatives, runtime or interpretability),
required properties and the scope of the final claims; read the project's `references/`. If the search is to recover a
known form, ask whether the agents' prior knowledge defeats blinding and whether to add a blinded arm (fresh workers
given only a brief and inputs, with names and domain context removed). Workers also receive the instruction files
their runtime loads (in-session agents always, whatever their brief; adapter), so a blinded arm needs workers that
load no file naming the target, and checking the first worker's recorded context before scoring its proposals. Where
recovery is the question, recommend withholding requirements that single out the target from its competitors and
checking them after selection; in a comparison with a published search, give workers the information that search
had, or label the difference.

## 2. Existing code and data
Identify reusable code, data identity, variables, units, cleaning, groups and independent datasets (kept for
replication); choose informative, affordable references (`checks.md`). If a target, reference or result the user names
cannot be found or reproduced, say so and agree a substitute before approval. Apply a restriction to content, not to
whole files: inspect what a restricted source holds and keep its permitted parts.

## 3. Objective
- Agree the training objective and reported metrics, runtime and memory included. Classify each requirement as a hard
  search gate, a deferred acceptance check, a score term or a diagnostic, with its statistic, population and phase.
  Downstream claims need the actual downstream analysis and its assumptions; otherwise label them diagnostic. Where a
  proxy stands in for a downstream objective, compare both on informative development cases. Agree which trade-offs
  decide selection and which downstream claims need separate evidence.
- Gate feasibility: on development evidence, test each gate on known passes and failures and on the references, and
  find a credible candidate in the allowed family that passes all gates together (expensive fits can wait for Phase
  2's pilot). An unconstrained optimum failing a gate shows a trade-off, not a defect. Specify how each gate is
  enforced: constrained fitting, or a penalty with remaining failures rejected. Escalate implementation errors or the
  lack of a jointly feasible candidate. Check gates beyond the points used to set them, and against passes that only
  degenerate fits achieve (constants at a bound or running away).
- For a claimed observable feature, check its signature in the development observations at the planned resolution; if
  the evidence contradicts it or lacks power, agree what an exploratory search could still establish.
- Predictive selection with an unpenalised score uses a validation set or grouped, stratified or time-ordered
  cross-validation. A descriptive in-sample comparison needs explicit complexity limits and makes no independent
  predictive claim. An agreed information criterion may use all development data, but its penalty does not remove
  adaptive-selection optimism. Set a hybrid's penalty against the noise of its held-out score. For claims forward in
  time, one validation block cannot reveal a change of regime: select on several rolling-origin blocks, or at least
  check the finalists on them.
- Read back the rule: "Among candidates passing [hard search gates, over their domain], rank by [score and direction],
  with [tie grouping and promotion margin]; [other checks] are reported only." Show how a known reference ranks or is
  excluded (computed if cheap) and which references the gates exclude; list deferred acceptance checks separately.
  Apply the rule to plausible challengers around the incumbent: show what would win, including when thresholds pass
  and when the tie and promotion rules differ, and agree which rule selects the primary. Order ties by score before
  any arbitrary key (an identifier or expression order, not a stated preference such as simplicity); measure
  decision-relevant runtime on the intended host. A later change to the rule needs approval, a new protocol version
  and comparable rescores.
- Noise-dependent constants (tie tolerance, promotion margin; `checks.md`, score noise): approve the method and
  calibration comparisons before fitting them, measure on development data in Phase 2, and freeze the values in
  `RUN_PLAN.md` before scoring discovery proposals. This completes the approved rule rather than changing it. Base
  them on how the score varies with the data, not only between optimizer restarts: a numerical tolerance alone makes
  every score difference decisive, so propose one only with that consequence stated. Where the score charges fitted
  parameters but not structure, check whether finalists sit at the structural cap; if they do, the cap is choosing,
  so report it and let near-ties go to the simpler candidate.

## 4. Splits and external evidence
Define splits or folds; prevent leakage between entities, in time and through duplicates; fit preprocessing within
each training split. Agree a reserved test set, independent replication or an out-of-range constraint check
(admissibility, not predictive accuracy); only if none is affordable and the user agrees is the result "exploratory,
no independent check". Match the reserved evidence to the claim (interpolation, extrapolation, new objects), check on
development data that its precision and coverage suit the decision, and fix the design before opening it. Record what
the criterion does not account for, including the adaptive search.

Store reserved data and every result on them (references' included) outside every tree that workers or harness
commands read; the evaluator refuses them. Record prior exposure and pools shared with sibling runs; if reserved
outcomes informed fitting or protocol choices, identify the affected claims and agree how to account for that use,
obtain fresh evidence or label them exploratory. Specify permitted final refits and access to fresh evidence for later
claims. References' development results stay visible unless the plan blinds them, saying why.

## 5. Optimization routine
Agree an existing or library-based training or calibration routine with seeds, restarts and a stop criterion or fixed
schedule.

## 6. Budget and checks
Divide the budget across setup, search, consolidation and protected final checks (reference refits included). Count
distinct structures, screens and fits separately; fits include closed-form ones, nested starts and folds. Choose the
capped unit, bound the work per admission and derive attainable breadth from the tightest limit; heavy runs also set
screen and fit allowances per attempt. Classify and enforce each limit (`resources.md` §4). Wall time includes outages
and excludes agreed review pauses. Ask for the usage budget (`SKILL.md`).

Apply the required items of `checks.md`; choose conditional ones by cost and stakes; record those adopted and any
omission that limits a claim.

## 7. Plan and approval
Fill the plan template as `RUN_PLAN.md` (heavy: part A now, with a provisional search configuration; part B after
calibration) and `CONTEXT.md` from its template; a fresh agent must be able to resume from these two files. Write both
before asking for approval. The approval message opens with the key settings and your recommendation (`SKILL.md`),
then shows the rule on the reference and the open choices most likely to change the outcome (claim, score, reserved
evidence, comparator, gate exclusions, inputs a restriction excludes beyond those the user named), each with your
recommendation and the alternative, then links the plan. Cheap checks the plan needs (timing, fixture tests, one
short verification job) may run before approval; defer costly feasibility or comparison work to approved setup.
Superseded decisions move to the plan's approvals list or its linked archive.
