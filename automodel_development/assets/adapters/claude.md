# Claude Code (checked on 2.1.x)

Re-check flags and limits with `--help` or the tool definitions when planning, and record what you confirmed in
`CONTEXT.md`. Offer concrete model names from the exposed tool choices or a verified list (`--model` accepts names but
does not enumerate them).

## All runs
- **Questions:** ask the key settings (`SKILL.md`) with AskUserQuestion, recommended option first. It holds at most
  four questions of two to four options, so offer whole configurations (recommended, cheaper, broader) and put the
  per-direction table in the message.
- **In-session sub-agents:** the Agent tool, with each agent's `model` and `effort` as the approved plan sets them for
  its direction. Launch a meta-iteration's agents in one message, in the background; resume a stopped one with
  SendMessage. The orchestrator is the session's model, chosen by the user (`/model`). Sub-agents receive the
  personal and project `CLAUDE.md` files, those in parent directories included, whatever their brief; their
  transcripts (`subagents/*.jsonl`) show what each received.
- **Harness-only fitting:** in-session workers have the orchestrator's shell access, so the rule rests on the brief.
  At each review, check this iteration's workers' executed commands (the session's `subagents/*.jsonl`) against
  harness admissions, inspect a called script whose purpose is unclear, and report confirmed exceptions or missing
  coverage.
- **Usage:** completion notices give per-agent tokens and duration. At each review and at close run `python3
  <skill>/scripts/usage_report.py claude --cwd <project> --since <start> --until <end>` for each host and home used
  (`--home <dir>`; heavy: windows and coverage as in `heavy.md` §3). It reads `~/.claude/projects/` (or
  `$CLAUDE_CONFIG_DIR`); transcripts expire after some weeks, so keep prompts and returns in the project. The
  allowance reading (`/usage`) comes from the user.
- **Waiting:** a foreground command blocks for at most 10 min, so a long wait is a harness command that blocks ≈ 9.5
  min (with the tool timeout at the maximum) and reports the job's state, repeated.
- **Known behaviour:** sub-agents' writes of report-like files are sometimes refused; have them return the text
  (within the summary limit) and save it yourself. A usage-limit stop ends all running in-session sub-agents at once:
  after the reset, harvest pending jobs, then resume each with SendMessage.
- **Orchestrator context:** the orchestrator cannot compact itself, and the runtime compacts automatically only when
  the window is nearly full. When `SKILL.md` (checkpoint) calls for it, ask in the turn's closing message for
  `/compact` or for a new session that resumes from `CONTEXT.md` (usually leaner). An in-session sub-agent re-reads
  its fixed context on every call; check its size from the first call in the usage log.

## Detached workers
- **Command:** `claude -p "<prompt>" --model <model> --effort <low|medium|high|xhigh|max>` with the approved
  permission flags in `AM_CLAUDE_FLAGS`: `--permission-mode default` (a headless session is refused anything not
  allowed) with `--allowedTools` rules for reading, the write roots (`Edit(<dir>/**)` covers writes too; the launcher
  turns `{agent_dir}` into each worker's folder) and the harness commands. Under `acceptEdits`, or with a shell rule
  that runs code the worker wrote, the write roots hold only as far as the operating system enforces them; say so when
  proposing permissions. `bypassPermissions` only with the user's explicit approval. A `-p` session ends with its
  turn: a worker waits in the foreground and leaves no background job behind.
- **Residual context:** by default a session also loads the personal instruction file, instruction files in the
  directories above it (and in subfolders it reads), auto-memory, plugins, skills and MCP listings, roughly doubling a
  worker's fixed context (2.1.x). The launcher turns these off, the project's instruction files included
  (`launch_workers.sh` header); `--bare` would do more but accepts only API-key authentication.
- **Waiting (detached):** prefer phase sessions (`detached.md`). In the interactive session, a background command that
  returns when work is done (e.g. `worker_status.sh meta_m --wait <s>` on the launcher's machine) wakes the
  meta-agent; cache expiry can make long gaps costlier, so compare total cost.
- **Limits:** a detached worker stops with a "hit your … limit" (rate_limit, HTTP 429) error, which the launcher waits
  through.
- **Login on another machine** (`cluster.md`): run `claude setup-token` once, in a terminal rather than through an
  agent; keep the token in an owner-only file and pass it as `CLAUDE_CODE_OAUTH_TOKEN` in the job script. Several
  accounts, where their terms allow one workload across them: one token file each, in order of preference, in
  `AM_CLAUDE_TOKENS`; workers move to the next on a usage limit and return to the first once it has usage again.
