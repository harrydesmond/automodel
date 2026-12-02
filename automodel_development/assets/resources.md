# Resources

## 1. Search size
Start light. Honour an explicitly requested execution path; otherwise choose it from the expected total work, latency,
runtime capacity and recovery needs, measured in the pilot where possible. High stakes call for stronger scientific
checks (`checks.md`), not heavier execution, and a scheduler for evaluations does not itself require detached model
sessions. Heavy runs add `heavy.md`. Revisit the choice after the pilot.

Size the search to converge, not to the smallest affordable run: prefer a stop rule (end after a meta-iteration that
fails to improve the best eligible score by more than the tie tolerance and leaves no promising family unexplored)
with M as a cap, and enough candidates per meta-iteration for the headroom (`checks.md`); justify the size by expected
gain against cost. Recommend the working mode with it: batch proposals cost little per candidate but neither diagnose
nor screen between proposals.

## 2. Execution
Use the simplest execution the runtime supports. Record in `CONTEXT.md` the evaluator and where results persist;
worker capacity; permitted tools, write roots and network access; the completion mechanism; process lifetime; recovery
and cancellation of owned work; and the model, effort and usage controls available. Assume nothing the runtime does
not expose.
- **In-session:** independent briefs without the orchestrator's history, run in parallel within capacity and reviewed
  on completion; fresh agents each meta-iteration where supported.
- **Detached:** for long work, `detached.md` and the adapter's detached section. The supplied launcher covers the
  runtimes with adapters; others need a compatible adapter or project launcher. When evaluations run on a cluster, or
  the run should continue with the user's machine off, offer to run the launcher there (`adapters/cluster.md`), first
  looking in the user's instructions and memory for a tested unattended setup.
- **Sequential:** without delegation, work the S directions in turn in this session, each with its own notes and
  records and one shared budget, then review as usual; record that they shared context and were not independent.
- **Models and effort** (where exposed): workers use the orchestrator's own runtime unless the user asks for another.
  Recommend a model and effort for each direction from its task, not from the orchestrator's setting: stronger where
  diagnosis is hard, cheaper or lower effort for mechanical work where the pilot supports it; directions usually
  differ. Name concrete models (adapter), each with an effort and its estimated usage. No allocation has been compared
  under controlled conditions.

## 3. Waiting and context (worker briefs)
Starting defaults, revised after the pilot and each review from the measured calls, context, input, output, latency
and useful work.
- Never poll from a model session where a non-model wait exists. Prefer, in order: sessions that end at job
  boundaries, completion notifications, watchers that do not wake the model, blocking waits; otherwise check rarely,
  at a cadence suited to the job. Submit and collect each batch in one cycle, one line per candidate.
- Keep bulky outputs in files; print compact summaries or tails (about 40 lines); change large files with scripts or
  targeted edits; reuse scripts; read others' work through summaries; generate tables from records.
- End long sessions at useful boundaries (about 50 model calls where countable; `AM_SESSION_CALLS` is a prompt guide,
  not a cap). Detached hand-offs leave `STATE.md` and pending receipts; in-session agents update their notes before
  returning. Notes give the best record IDs, assumptions, what worked, unresolved failures and next hypotheses. Where
  calls cannot be counted or sessions replaced, checkpoint at natural boundaries.
- Worker defaults only: attempt plan ≤ 150 words, rationale ≤ 200, final reply ≤ 3 lines, summary about 300 words
  (longer if a diagnosis needs it) with record IDs, best structure, failure causes, reusable components and next step.
- Stay within the direction and the budget: no unplanned side audits or score-only reruns. If reproduction, provenance
  or scoring contradicts the plan, stop the affected comparisons, report the evidence briefly (detached: `BLOCKER.md`)
  and run only the smallest diagnostic needed.
- Before a session ends, record its results or leave `.job` receipts saying how to harvest them.

## 4. Budget, limits and estimates
The harness charges the ledger (`phases/1_setup.md` §6) at submission, failures and restarts included. Each limit is
an estimate (reported and revised), a submission cutoff (new work refused, admitted work finishes) or an execution
limit (owned work stopped, checkpointed if possible). Reserve outstanding commitments before admitting work. An
execution limit needs a mechanism covering every affected job, not only the launcher (deadlines set from the remaining
allowance, or a controller that cancels from receipts); without one, call it a cutoff or an estimate.

Without an enforcing mechanism (a provider quota can exist without readable usage), a usage allowance is controlled
only through the work queued, chosen conservatively from the user's readings around the pilot; it remains an estimate,
since retries and resumptions can draw more. Explain before approval what can be enforced. Never convert tokens into
money or a share of the allowance without the user's prices or readings.

Estimate representative attempts plus setup, review, finalization and contingency; state unknowns; update after the
first meta-iteration. Usage: before the pilot, estimate from calls × typical context and say so; later, sum the worker
estimates over the planned meta-iterations, then add orchestration and helpers (heavy: from the measured pilot or the
last meta-iteration, calls × typical context; give workers a soft guide and never interrupt an agent for exceeding an
estimate). Orchestration is often the largest term: its calls × its own context, which grows during the run. Say whether
an estimate counts cached input, and give cached input, uncached input and output separately where the runtime reports
them. Wall time: from the actual schedule (sequential directions add up; limited capacity runs in waves), including
queueing, noticing and review. Compute ≈ fits × cost. Without telemetry, use fit counts, elapsed time and available
costs.

## 5. Re-plan at boundaries
Adjust directions, seeds, S, I, allocations and session guides from results and measured costs. Retire directions
whose premise the evidence contradicts or that another component blocks, not every null round; keep a bounded share
for distinct untested hypotheses. Merge lineages that have converged or become compatible; keep directions separate
where diversity is informative. Diagnose wasted fits before changing allocations, and persistent gate failures before
proposing continued work, a changed requirement or no eligible result. Record the reasons, report the next plan and
seek approval for changes outside the delegated authority (heavy: `phases/3_iterate.md` §4).
