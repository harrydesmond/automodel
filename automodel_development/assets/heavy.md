# Heavy searches

Read once a search is classified heavy (`resources.md` §1), alongside the phase recipes. Detached workers have their
own file (`detached.md`).

## 1. Harness additions (Phase 2)
- **A failure command** that records what the harness cannot detect itself (e.g. a lost job) with its reason: agents
  never write records or results by hand, so every number traces to a fit.
- **A metrics card** (`card.md`, first line a one-line summary) generated from the record, carrying the diagnostics
  agents need most (error breakdowns by the main data dimensions and the regions the requirements single out).
- **A starting toolkit**, seeded from the tools the pilot's agent wrote (Phase 2 §3): the analyses agents would
  otherwise each write, such as evaluation at fixed constants, residual breakdowns, per-gate diagnostics (which
  component fails and by how much), oracle floors and, where the model family allows it, the gain of adding a
  component with the rest held fixed.
- **A completion validator** `done_attempt.sh <attempt_dir>`: exit 0 only when every required variant or control has a
  validated result or recorded failure, no job remains pending, and the attempt’s own outcome identifies its collected
  records. Validate those IDs against the ledger. Keep pending handoffs and mutable notes out of completion checks.
- **Long jobs:** submission that leaves `attempt_i/.job` (how to harvest) while one runs; a wait command that blocks
  up to a given time and then reports the job's state; a non-blocking job-state command (running / finished but not
  collected / none) for the launcher's `job_state.sh` hook. Under phase sessions, submit returns once the receipt is
  written and the worker ends its session.
- **Remote evaluation:** check before every submission that the remote code matches the local code; jobs write
  outputs atomically (temporary file, then rename); harvesting records a missing, unreadable, empty or truncated
  output as a failed work unit with its reason and carries on, since stopping on one would block the attempt.
  Results compared across hosts use tolerances declared per metric, not exact equality.

## 2. Models and effort (where the runtime exposes them)
Set them per direction as in `resources.md` §2. After the pilot and each review, compare each direction's usage with
the quality of its returns and offer reallocations as options, with their estimated cost and uncertainty: a cheaper
model or lower effort where the work proved mechanical, a stronger one where a direction failed to diagnose its
failures, or fewer agents at a higher level. Effort settings mainly change output tokens; check the effect in the
usage log.

## 3. Usage log
At each review and at close, collect adjacent UTC windows from setup onward. Match sessions to the run and their
assigned roles, including setup and final work. Mark absent telemetry as missing. Record usage by role and per
direction: proposals, screens, scored fits, attempts validated and quarantined, gain over its seed, wall time and
compute, plus the usage the runtime exposes (calls, context, input, cache, output) and its coverage; unavailable
fields are unknown, not zero (the adapters say how to collect it). Put a summary line in `CONTEXT.md` (allowance
readings unknown unless the user supplies them) and, in each progress message, usage against the token budget and what
the next meta-iteration will change because of it. Missing telemetry does not block a search. Whether a usage cap is
enforceable depends on an enforcement mechanism, not on telemetry; without one it is an estimate (`resources.md` §4).
