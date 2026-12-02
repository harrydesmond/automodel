---
name: automodel-development
description: Development version of automodel: discovers a better model structure from data (feature transformations, equation terms in ODEs or PDEs, neural-network layer compositions) with a meta-agent directing parallel sub-agents or detached worker sessions, from quick in-session searches to multi-day cluster runs. Only invoked when the user explicitly asks for /automodel-development, "use automodel-development" or the development version of automodel, including resuming such a run. Requests that name plain automodel, or ask for a model-structure search without naming this skill, do not invoke it.
license: Apache-2.0
---

# automodel
Search model structures (features, equation terms, architectures), not merely parameter values, with a meta-agent
directing several search directions in parallel or in turn.

| Phase | Recipe under `assets/phases/` | Done when |
|---|---|---|
| Setup | `1_setup.md` | Plan approved (heavy: setup part); `CONTEXT.md` created |
| Baseline | `2_baseline_model.md` | Harness and pilot validated; baseline and references scored; calibration recorded (heavy: search plan approved) |
| Iterate | `3_iterate.md` | The user confirms the search is complete |
| Finalize | `4_finalize.md` | Outcome recorded, including no eligible result |

The method needs an evaluator it can run and durable records of the results. The supplied detached-worker launcher
needs Bash with GNU tools and the Claude Code or Codex CLI; other runtimes need the capability record of
`resources.md` §2 and one real pilot.

## Start or resume
Without `CONTEXT.md`, start Setup. Otherwise read its status and `RUN_PLAN.md`, validate the referenced artifacts and
resume the first incomplete step; a directory's presence is not completion. Where status and disk disagree, trust the
disk: reconcile jobs from their receipts, and reclaim a stale launcher lock only once no owned launcher or worker
process survives. Before restarting, report the discrepancies, what will restart and what it may still spend. If the
phase is unclear, `bash <skill>/scripts/read_phases.sh` prints each phase's entry and exit conditions. Load only the
current phase and the files it names.

## Working with the user
This section is the one authority on approval, selection, completion, stopping and checkpoints.
- **Approval.** `RUN_PLAN.md` (from `assets/RUN_PLAN_light.md` or `assets/RUN_PLAN_heavy.md`) is authoritative. Mark
  decisions [user chose], [delegated] or [proposed]; reuse explicit choices and standing delegation. A general "your
  choice" does not delegate a gate or requirement that changes which known references are eligible: propose it and
  show its effect. Resolve every [proposed] item that changes the objective, the permitted work or the budget before
  approval (light: one plan; heavy: setup, then the calibrated search). Ask again at each agreed heavy review and for
  a changed objective or protocol, work outside the delegated authority, a material budget increase, an unresolved
  final trade-off, or completion. A skipped or partly answered question stays open; never settle it unseen.
- **Key settings, never silent.** The user chooses what fixes the search's size and cost: M (meta-iterations, or the
  stop rule), S (directions per meta-iteration), I (attempts per direction), the expected number of candidate structures
  and the working mode (iterating agents or batch proposals); the runtime, model and effort of each direction and of any
  other agent the run starts (helpers, a remote orchestrating session); the usage budget (their allowance, or that they
  decline to give it, and this run's share); compute and wall-time limits. Open each approval request with one
  recommended configuration, its estimated usage and why its size suits the search (`resources.md` §1), and ask the user
  to accept or change it, with a question tool where one is callable, otherwise as a short numbered list at the top of
  the message. Group directions that share settings. Agree setup helpers before starting them. A setting shown only in
  the plan stays provisional. The orchestrator's own model and effort are the user's standing choice: record them as far
  as the runtime shows them, and suggest a change only if clearly unsuitable, at a checkpoint where a fresh session
  resumes. Heavy: choose S, I and each direction's model and effort again before every meta-iteration, unless the user
  set them in advance for an unattended period. Light: fixed at approval; run to completion.
- **Selection and completion.** Recommend the finalists and the primary candidate under the rule. A clear winner
  becomes the primary without asking; unresolved trade-offs, unmet requirements or changed claims go to the user;
  heavy searches report the finalists regardless. Phase 4 starts only on the user's explicit confirmation that the
  search is complete; until then record "awaiting completion decision" and continue only on request, within the
  approved allowance.
- **Progress.** Report before launches, during long work and after each meta-iteration. At every heavy decision point,
  recommend the next action with reasons (search reviews: `phases/3_iterate.md` §4). Pause between meta-iterations as
  agreed (default: light continues, heavy pauses).
- **Endings.** A planned end (stop rule, M, or search allocation spent) opens consolidation; Phase 4 opens the
  protected final-check allocation. A stop (the user asks to stop) takes effect before any further submission: create
  `STOP` in the active `meta_m/` during a meta-iteration (launcher and harness check it), otherwise in the project
  root (harness). Admitted work finishes; collect it through the harness from its receipts, or record the receipts as
  pending. Consolidation or final checks after a stop need the user's go-ahead; then remove `STOP` first. A
  cancellation (user request or run-wide execution limit, `resources.md` §4) also ends owned sessions and cancels
  owned jobs from their receipts; record losses and verify cleanup. A submission cutoff cancels no admitted work.
- **Checkpoint.** Update `CONTEXT.md` (the user's status page and the resume index) at phase and review boundaries,
  status fields first. Where the project has an instruction file the runtime loads automatically (`CLAUDE.md`,
  `AGENTS.md`), or the user's instructions require their own start-up or log files, keep those, keep run state out of
  them, and add a line pointing to `CONTEXT.md` and `RUN_PLAN.md`. Never create such a file or write run rules into
  one: later turns present its contents as the user's instructions. Rules go in `RUN_PLAN.md`; never attribute text
  you wrote to the user. If context is tight, checkpoint before the next long step. Request a manual refresh only at
  an agreed pause with no active agent, where the runtime supports it. Update `CONTEXT.md` first; where the user must
  act, ask in the turn's closing message.

## Supporting material
`<skill>` is this folder. The phases name the templates, `checks.md`, `resources.md`, `heavy.md`, `COMMON_PROMPT.md`,
`detached.md` and `assets/adapters/` when needed. The scripts implement the supplied launcher and usage reports (the
adapters say for which runtimes). Domain references belong in the project's `references/`, never in this folder.
