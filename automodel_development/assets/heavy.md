# Heavy searches

Read once a search is classified heavy (`resources.md` §1), with the phase recipes; detached workers also need
`detached.md`.

## 1. Harness additions (Phase 2)
- **A failure command** recording, with its reason, what the harness cannot detect itself (e.g. a lost job): agents
  never write records or results by hand.
- **A metrics card** (`card.md`, first line a one-line summary) generated from the records, with the diagnostics
  agents need most (error breakdowns by the main data dimensions and the regions the requirements single out).
- **A starting toolkit**, seeded from the tools the pilot's agent wrote: analyses agents would otherwise each write,
  such as evaluation at fixed constants, residual breakdowns, per-gate diagnostics, oracle floors and, where the model
  family allows, the gain of adding one component with the rest fixed.
- **A completion validator** `done_attempt.sh <attempt_dir>`: exit 0 only when every required variant or control has a
  validated result or recorded failure, no job is pending, and the attempt's own outcome names its collected records,
  checked against the ledger. Pending hand-offs and mutable notes play no part in it.
- **Long jobs:** submission leaves `attempt_i/.job` (how to harvest) while one runs; a wait command blocks up to a
  given time and reports the job's state; a non-blocking job-state command (running / finished but not collected /
  none) serves the launcher's `job_state.sh` hook. Under phase sessions, submit returns once the receipt is written
  and the worker ends its session.
- **Remote evaluation:** before every submission, check that the remote code matches the local code; jobs write
  outputs atomically (temporary file, then rename); harvesting records a missing, unreadable, empty or truncated
  output as a failed work unit with its reason and carries on. Results compared across hosts use tolerances declared
  per metric.

## 2. Models and effort
Set them per direction as in `resources.md` §2. After the pilot and each review, compare each direction's usage with
the quality of its returns and offer reallocations with their estimated cost and uncertainty: cheaper or lower effort
where the work proved mechanical, stronger where a direction failed to diagnose its failures, or fewer agents at a
higher level. Effort mainly changes output tokens; check its effect in the usage log.

## 3. Usage log
At each review and at close, collect adjacent UTC windows from setup onward, matching sessions to the run and their
roles (setup and final work included). Record usage by role and per direction: proposals, screens, scored fits,
attempts validated and quarantined, gain over its seed, wall time and compute, and the usage the runtime exposes
(calls, context, input, cache, output) with its coverage; unavailable fields are missing, not zero (the adapters say
how to collect them). Put a summary line in `CONTEXT.md` (allowance readings unknown unless the user supplies them)
and, in each progress message, usage against the budget and what the next meta-iteration will change because of it.
Missing telemetry does not block a search; without an enforcement mechanism a usage cap is an estimate (`resources.md`
§4).
