# Workers on a cluster

When evaluations run on a cluster, the launcher can run there too, as a long job on a compute node: workers submit and
collect jobs directly, the meta-agent stays local and nothing depends on the user's machine. If the user's
instructions, memory or an earlier project record a working unattended setup on that cluster (where each CLI and its
credential live, the agent home, a tested job script), follow it end to end for the orchestrator's runtime and verify
it with one short job rather than installing or logging in again. Otherwise it needs:
- The CLI on the cluster; compute nodes that reach the model API and, if workers submit, may submit jobs.
- A tree holding only what workers need (code, data, brief), with no instruction files in or above it unless intended;
  check it matches the local copy before each launch.
- A separate agent home (Claude `CLAUDE_CONFIG_DIR`, Codex `CODEX_HOME`) without personal instructions, memory, skills
  or old sessions, which also keeps worker logs apart (`usage_report.py --home`, run where that home is); log it in
  once and keep the credential owner-only (adapter).
- A job script that runs the launcher in the foreground (a backgrounded launcher would end with the script). Its time
  limit bounds the launcher and its sessions, not the jobs workers submit: a run-wide execution limit also needs
  deadlines on those jobs, or cancellation from their receipts. Keep the credential and the launcher job's scheduler
  variables out of workers' jobs. A requeued job starts fresh processes: its script removes `meta_m/.lock` on restart
  (the lock records its host, so `--reclaim` elsewhere refuses).
- One copy of the run state: while the launcher runs, the cluster tree's `meta_m/`, records, budget counter and
  `tools/` are authoritative, and the local project keeps the plan, `CONTEXT.md` and harness source. Copy the state
  back (or review on the cluster) only after the launcher has ended.
- Watching: `worker_status.sh` checks the launcher's processes, so run it on the launcher's node, one check at a time,
  inside the launcher's job (Slurm: `srun --jobid=<launcher job> --overlap <skill>/scripts/worker_status.sh meta_m`).
  Never run `--wait` on a login node.
