# Codex (CLI checked on 0.167.0; tools vary by session)

Re-check flags and limits with `--help` and the exposed tools when planning, and record what you confirmed in
`CONTEXT.md`. Offer models as concrete names from a verified list.

## All runs
- **Questions:** use a structured question tool if one is callable in the active mode; otherwise open the approval
  message with the key settings (`SKILL.md`) as a short numbered list, each with its recommended value.
- **Messages and files:** keep `RUN_PLAN.md`, `CONTEXT.md` and briefs to their templates' structure and size; end
  every review message with the recommendation `SKILL.md` asks for; declare any helper agent (purpose, model, effort)
  before starting it and include it in the usage log.
- **In-session:** use the exposed agent tools within their limits; check effective capacity before launching S agents.
  Spawn search workers with the written brief and no forked history, as new agents each meta-iteration rather than
  follow-ups to earlier workers: full-history forks carry the orchestrator's context into every worker, which costs
  input and couples directions, and may require the inherited model and effort. Spawned agents
  receive the personal and project `AGENTS.md` even without inherited history; each session's rollout file shows what
  it received.
- **Waiting:** inspect the active tools and instructions. Observed maxima: `sleep` 12 h, `wait_agent` 1 h,
  `exec_command` yield 30 s, empty `write_stdin` poll 5 min. In 0.167 the tools discouraged blocking waits over 60 s,
  and workers mostly kept short sleeps despite longer-wait prompts, with almost all repeated input cached. Set
  cadences within the applicable limits (an orchestrator waiting for its agents: `wait_agent` timeouts near the
  maximum, not minute-scale cycles) and assess cost as in `resources.md` §3.
- **Usage:** at each review and at close run `python3 <skill>/scripts/usage_report.py codex --cwd <project> --since
  <start> --until <end>` for each host and home used (`--home <dir>`; heavy: windows and coverage as in `heavy.md`
  §3). It reads `$CODEX_HOME` or `~/.codex`; check its coverage against the sessions launched. It also shows the
  orchestrator's own model and effort (from the session's rollout file), which `RUN_PLAN.md` records. Allowance
  readings come from the user.

## Detached workers
- **Command:** `codex exec -m <model> -c 'model_reasoning_effort="<effort>"' -C <project> -o <reply> "<prompt>" <
  /dev/null` (`--skip-git-repo-check` outside repositories). Set the approved sandbox, write-root and network
  permissions explicitly; project-root access does not isolate agent folders. With `-s workspace-write` (the
  launcher's default) the network is off and background processes die with the command that started them (0.167): fine
  for evaluations run in the foreground; cluster submission, local background jobs and a meta-agent starting the
  launcher need the wider permissions the user approves.
- **Residual context:** by default a session also loads `$CODEX_HOME/AGENTS.md`, every `AGENTS.md` from the git root
  down to the working directory, the user's `config.toml` (MCP servers, plugins, memories) and the skills in
  `$CODEX_HOME` (0.170; `codex debug prompt-input` renders the prompt without a model call). The launcher turns off
  the user config, memories and project instruction files and passes `WORKER_RULES.md` as developer instructions; the
  personal `AGENTS.md` and user skills go only with a separate `CODEX_HOME` (`cluster.md`), which cuts a worker's
  fixed prompt by about a third.
- **Login on another machine** (`cluster.md`): `codex login` with `CODEX_HOME` set to the separate worker home
  (`--device-auth` without a browser), in a terminal rather than through an agent.
