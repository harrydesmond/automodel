# Detached workers

Read when the plan uses detached workers. The meta-agent stays in the user's session and does not supervise attempts;
each attempt is a fresh non-interactive session started by `<skill>/scripts/launch_workers.sh` (Claude Code or Codex;
formats, options and recovery in its header).

1. **Inputs.** Write `meta_m/COMMON_PROMPT.md` (from `assets/COMMON_PROMPT.md`), `meta_m/agent_s/DIRECTION.md`,
   `meta_m/agents.conf` and the harness validator `meta_m/done_attempt.sh`; when evaluations run as scheduler jobs,
   also `meta_m/job_state.sh` (running / finished but not collected / none, per attempt), so that sessions end at job
   boundaries. A relaunch reuses these inputs unchanged: editing them mid-iteration changes the protocol for some
   attempts only.
2. **Permissions and rules.** Use the approved worker permissions (write roots, network, compute), the least the
   runtime supports; needing the network is no reason to drop every boundary. The launcher strips instruction files
   (the project's included), memory, plugins, skills and MCP servers as far as each CLI allows (adapter). So copy into
   `meta_m/WORKER_RULES.md` every rule from the user's and the project's instruction files that binds workers
   (resource limits, data access, scientific conventions, forbidden actions), end it with the rules left out and why,
   and show both to the user with the permissions; the pilot checks that the carried rules reach the worker. The
   launcher needs Bash ≥ 4, `setsid`, `pgrep` and GNU coreutils (`tests/run_tests.sh` checks the script and host; the
   real pilot checks the installed CLI). If the approved configuration is unavailable, run in-session or sequentially.
3. **Launch.** From a session whose processes may outlive their command (adapter), use a validated project launcher
   with this contract, or `setsid nohup <skill>/scripts/launch_workers.sh meta_m >> meta_m/launch.log 2>&1 < /dev/null
   &` (appending keeps earlier logs). The launcher must outlive the user's session for the whole meta-iteration: when
   evaluations run on a cluster, or the user will be away, run it there as a job (`adapters/cluster.md`). Reviews need
   the meta-agent, so for an absence show the user what will run and what will sit idle, and let them choose: size the
   queued work to fill it, or accept the idle time.
4. **How workers run.** Memory between attempts is the agent's `notes.md` (≤ 300 words); `exchange.md` lists
   components others may import. With `job_state.sh`, a worker submits work, writes `attempt_i/STATE.md` (≤ 150 words:
   pending work, how to collect it, next steps) and ends; the launcher polls the hook without model calls and starts a
   resume session when the jobs finish. Normal hand-offs and provider rate limits spend no retry; a session stopped by
   `AM_SESSION_MAX` spends one unless its output already validates. Nothing new starts once `meta_m/STOP` exists.
   Agree `AM_SESSION_MAX` as an execution limit from representative session times, leaving scheduler time for
   termination, cleanup and collection; child jobs keep their own limits.
5. **Recovery.** After a crash, `launch_workers.sh --reclaim meta_m` releases the lock only when the registered
   launcher and its worker groups are gone. Before relaunching, check each `.job` receipt with the scheduler: a
   finished job is collected by that agent's resume session (its `STATE.md` says how); harvest it yourself only if
   there is no `STATE.md`, and never resubmit a job whose receipt is uncertain. Stopping local processes does not
   cancel queued jobs; a cancellation (`SKILL.md`) cancels them from their receipts. After a stop the launcher starts
   no session, resumptions included: collect finished jobs through the harness or record them as pending. A
   scheduler's "completed" is not success: the validator decides.
6. **Watching.** Run `<skill>/scripts/worker_status.sh meta_m` at the agreed cadence (adapter; on a cluster,
   `adapters/cluster.md`); `--wait <s>` returns on launcher exit, failure or timeout (start it after the launcher has
   registered; it works only on the launcher's machine). The status shows each agent's latest `BLOCKER.md` line: deal
   with a blocker when it appears, since the agent reporting it is working around it. Review when all agents finish.
