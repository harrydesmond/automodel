# Run plan — <project> (version <n>, <date>)

> Heavy search. Copy to the project root as `RUN_PLAN.md`: the authoritative record of decisions. Mark each line
> **[user chose]**, **[delegated]** or **[proposed]** (`SKILL.md`), table rows and plan items alike; record approvals
> and later changes at the bottom.
> Sections follow the order in which the user should check them: the key settings alone must let them judge each
> part's size and cost without reading further.
> Keep it to about 15 KB; settings in force stay in the table, superseded items move to the approvals list.

## Key settings
Part A fills every row, marking the search rows provisional; part B sets them for the first meta-iteration. Before
each later one, replace the search size and agents rows with the settings the user chose for it, and move the
earlier ones to the approvals list.

| Setting | Value | Mark |
|---|---|---|
| Search size | <M (or stop rule), S, I; expected candidate structures; screens and scored fits per attempt; fits per candidate, including nested optimization> | |
| Agents | <runtime, execution mode and working mode (iterating agents or batch proposals); per direction: one-line task, model, effort; the pilot's and any helpers' (purpose, model, effort)> | |
| Orchestrator | <model and effort of this session (the user's standing choice: mark it [user chose]); any remote orchestrating session's> | |
| Usage budget | <the user's allowance (reading, or "not given"); share for this run; estimate per meta-iteration and in total; how it is enforced> | |
| Compute and time | <fits and compute per allocation (setup, search, consolidation, final checks); wall-time limits and their kind; where computation runs> | |
| Pauses and absences | <pause between meta-iterations (default on); unattended periods, the work queued and the idle time accepted> | |

## A. Setup — approve at the end of Phase 1
1. **Goal and claims:** <use of the model; region and quantities the final claims will cover>
2. **Decision rule:** "Among candidates passing <hard search gates, over which domain>, rank by <score, direction,
   tie grouping, margin needed to replace the incumbent>; <other checks> are reported only." Shown on: <a known
   reference and how it is ranked or rejected; known references the gates exclude>; the code that implements it and
   the protocol version
3. **Requirements:** <each a hard search gate, penalised or reported only, with statistic, population and how the
   search enforces each gate; deferred acceptance checks separately, with their phase and evidence>
4. **External evidence:** <reserved data and how they are locked; prior exposure; what may be refitted at the final
   check; the result that accepts a finalist over the baseline; fresh evidence for later claims; or none, with what
   that leaves unpriced (`phases/1_setup.md` §4)>
5. **Search space:** <operators, constants and literals allowed; complexity accounting; forbidden tricks>
6. **Data:** <files, cleaning, splits or folds; provenance of inherited parameters>
7. **References:** <which, at which settings; which are refitted under the candidates' protocol; expected time>
8. **Ledger:** <the ledger and caps of `phases/1_setup.md` §6, seeds/restarts per stage; the kind of each limit and
   how it is enforced>
9. **Execution details:** <if detached, worker permissions (write roots, network, compute) and where the launcher
   runs>
10. **Checks:** <adopted from checks.md; omissions that limit a claim>
11. **Estimate:** <how the key settings' usage, wall time and compute were estimated, including agreed finalization
    and contingency; what is unmeasured>

## B. Search — approve after Phase 2's calibration, before the first launch
12. **Directions and seeds:** <one line per agent; which directions are exploratory; why each has its model and
    effort>
13. **Working mode:** <why the mode in the key settings suits the search>
14. **Estimate from calibration:** <what the pilot measured and how it changed the key settings>
15. **Progress:** <update cadence>
16. **Delegated changes:** <what may change within a meta-iteration without asking, e.g. seeds and the order of
    attempts; record the settings agreed for any unattended period>

## Approvals and changes
- <date> — <version> approved by the user (<scope>)
