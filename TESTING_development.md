# Testing automodel-development

`automodel_development/` is the development version of the automodel skill. It keeps the original's light,
agent-led search loop and adds guards where conclusions are drawn (a refitted baseline, refits of shortlisted models,
an acceptance rule recorded before the final check, model and baseline scored together), a few search improvements
(seeds that balance exploration and exploitation, cross-agent imports, recombination), and
optional machinery in `assets/extras/` that the orchestrator reads only when a search needs it (long and unattended runs,
planning and budgets, further checks).

## Install
Copy or link the folder as its own skill (both versions can coexist; remove `automodel` if you want only this one):
    ln -s <repo>/automodel_development ~/.claude/skills/automodel-development     # Claude Code
    ln -s <repo>/automodel_development ~/.codex/skills/automodel-development      # Codex
Start a session in your project and say e.g. "use automodel-development to find a better model for …".

## Notes
- Long searches can launch unattended worker sessions (`assets/extras/scripts/launch_workers.sh`) with permissions you
  approve (`AM_CLAUDE_FLAGS` / `AM_CODEX_FLAGS`); see `assets/extras/long_runs.md`. Short searches run inside your session.
- `bash assets/extras/scripts/tests/run_tests.sh` checks the launcher, status and usage scripts with fake CLIs (no model
  calls).
- `assets/extras/scripts/usage_report.py claude|codex --cwd <project> --since <time>` summarises token usage from session
  logs.

## What to send back
Process records only, no data: `CONTEXT.md`, `CHECKLIST.md` and the `meta_*/agent_*/attempt_*/evaluation.md` files
(or the run folder zipped without data), the `usage_report.py` output if you used it, and three short answers:
1. What did you have to add or work around?
2. What went wrong or had to be redone, and when was it noticed?
3. What should the skill have asked or suggested that it did not?
