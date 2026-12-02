---
name: iterate
entry: Phase 2 done and the search plan approved; status says Phase 3 (resume the active meta-iteration from its recorded state).
exit: The search has ended (stop rule, budget, M or the user), CONTEXT.md records the finalists and the primary candidate (or that no eligible candidate exists), and the user has confirmed the search is complete.
description: Third and main phase. Run M meta-iterations of S directions with I attempts or proposal rounds each, using the approved execution mode; review, report and re-plan within budget.
---

# Phase 3 — Iterate

## Setup
Diagnose the baseline or the last review: where the error is, what limits it and which hypotheses are informative; aim
a direction at a failing region or gate only once you know what drives it. Choose iterating agents (default), batch
proposals (cheap, compact candidates fitted centrally) or a hybrid, and the execution mode (`resources.md` §2). Fill
missing decisions from the approved plan (light, or heavy part B) and `resources.md`.

## Each meta-iteration m
### 1. Launch
Checkpoint the active meta-iteration, protocol version, incumbent, remaining budget and next action in `CONTEXT.md`.
Report m of M, the best eligible score, each direction's model and effort, the remaining allowance and when the next
update is due.

Give each direction its seed (the baseline or the review's choice; the incumbent per target where there are several),
hypothesis, whether it is exploratory, references, scope and the brief of `assets/COMMON_PROMPT.md` (a file for
detached workers, the prompt for in-session agents). It writes only in its own `meta_m/agent_s/` and the shared
`tools/`.

**Shared tools.** Add one when reuse appears, indexed in `tools/INDEX.md`; comparisons use the approved versions. A
fix to a shared tool is a new version: its author labels its own use in the records, logs fault, evidence and test in
`tools/CHANGES.md` and notifies the orchestrator (detached: `BLOCKER.md`); others keep the approved version until the
review unless the orchestrator finds their results wrong. Agents report, never edit, faults in scoring, eligibility or
record machinery; the orchestrator fixes them.

Launch with the approved capacity and mode: native parallel agents (fresh each meta-iteration where supported),
sequential directions, or detached workers after reproducing each seed through the harness, with the job-state hook
for scheduler jobs (`detached.md`). After an interruption, inspect the records, reconcile and harvest jobs, and resume
through the runtime's mechanism.

### 2. Attempts (I per direction)
Plan one structural modification, or an assigned bounded control, from the previous results, especially where the
model fits worst; screen first if fits are expensive, always through the sanctioned screen; implement it in
`attempt_i/`, then fit and score through the harness and record the outcome and rationale. An attempt is complete only
when its required results or failures are recorded and none of its jobs is pending; a hand-off leaves recoverable
receipts and state. Continue from the better of parent and attempt or, in an exploratory direction, from a worse but
valid candidate within its budget; the incumbent (what is claimed) changes only under the rule. Label convergence,
recalibration and execution gains as controls, not structural discoveries.

Batch mode: I proposal rounds; each direction supplies the agreed number of candidates with one-line rationales.
Validate and de-duplicate them, fit them centrally through the harness and return the leaderboard, failures and, where
defined, the score cost of complexity. Use fresh agents each round where available.

### 3. Review
- Quarantine invalid or incomplete attempts, keeping earlier valid records; harvest or cancel owned pending work as
  the ending in force allows; compare validated candidates only. If a worker fitted outside the harness, record its
  scope, the proposals it influenced and how that limits budget-matched claims.
- Within the allowance, refit the shortlist from its optima and new starts with comparable settings (`checks.md`,
  convergence), on the full training data if search fits used a subsample. Recombine compatible components after
  checking their interfaces; choose seeds, keeping distinct valid families for exploration. Tie and promotion rules
  decide what is claimed, not what is explored: seed from the best-scoring valid candidates even within the margin.
- Independently verify consequential claims (floors, infeasibility, null directions, a report that an incumbent fails
  a gate) and record each resolution. Reproduce and test logged tool fixes, then promote or revert them; merge
  duplicated tools into the harness with tests and tell the next workers. Test harness changes on a copy first;
  changed scores or gate checks need a new protocol version, comparable rescores and the gates re-applied to the
  incumbents and finalists.
- Record candidates, screens and fits against the allowance and a usage summary covering the orchestrator, directions
  and helpers (heavy: `heavy.md` §3), with identifiable overhead and its coverage; where overhead exceeds the work it
  supports, propose a simpler next round.
- Re-orient: what the results, failures included, imply about the mechanism and which families are now less plausible;
  whether gains are structural or come from added flexibility (`checks.md`, uncertainty; matched parent refits and
  complexity controls); remaining systematic residuals; whether the variables or representation should change;
  incremental versus fundamental changes; wasted fits; the most informative next work.
- Re-plan (`resources.md` §5) and apply the stop rule. Use a fresh reviewer when the data, evaluator or protocol
  changed, a result is disputed or the stakes are high, if one is available; otherwise disclose that. Write
  `meta_m/review.md` (results, lessons, decisions) and update `CONTEXT.md` (completed meta-iteration, incumbent,
  budget, pending receipts, next action) before another launch.

### 4. Report and continue
Report the eligible incumbent and its attempt, diagnostic failures, what changed, and budget spent and remaining
(heavy: usage against the estimate).

Light: the settings stay as approved; continue until the stop rule, M or the allocation's end.

Heavy: end with a reasoned recommendation, another meta-iteration or ending the search (consolidation, then Phase 4 on
the user's confirmation), grounded in the review (remaining headroom and residuals, informative hypotheses, the stop
rule, expected gain against cost) and naming the alternative. If continuing, the next plan opens with the next
meta-iteration's key settings (S, I, each direction's task, model and effort and why they suit it, usage estimate),
chosen afresh from the review and asked of the user before launching (`SKILL.md`), unless set in advance for an
unattended period.

Stopping and cancelling follow `SKILL.md`.

## Ending the search
After a planned end, or a stop once the user authorises consolidation, spend the consolidation allocation on refits
and recombination (on the full training data if search fits used a subsample) and on diagnosing residuals against the
target's own uncertainty, to set priorities, not to change the target. Respect the latest stop and the protected
final-check allocation.

Recommend the finalists and the primary candidate under the rule, with gate values and trade-offs, or the options if
none is eligible (continue, change the requirement, or no eligible result). Changes to gates or the rule need approval,
a new version and rescores; the original result is still reported. Report the score progression (plot), structural
gains, usage, time and compute, and the cost of another meta-iteration, with a reasoned recommendation to finalise or to
continue (with which directions and agents). If the last meta-iteration still improved the best eligible score by more
than the tie tolerance, or a flexible reference shows large headroom, the search has not converged: say so, and weigh
another meta-iteration's expected gain against its cost. Record "awaiting completion decision": go to Phase 4 only on
explicit confirmation that the search is complete, and return to Setup (numbering on, the primary as incumbent) only on
an explicit request to continue. Stop owned processes once their work has ended, reconcile queued jobs and record
unresolved work. Update `CONTEXT.md`: finalists and primary (or none), files, budget and why the search ended.
