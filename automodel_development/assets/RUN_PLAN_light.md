# Run plan — <project> (version <n>, <date>)

> Light search. Copy to the project root as `RUN_PLAN.md`: the authoritative record of decisions. Mark each line
> **[user chose]**, **[delegated]** or **[proposed]** (`SKILL.md`), table rows and plan items alike; record approvals
> and later changes at the bottom.
> Sections follow the order in which the user should check them: the key settings alone must let them judge the
> search's size and cost without reading further.
> Keep it to about 10 KB; settings in force stay in the table, superseded items move to the approvals list.

## Key settings
| Setting | Value | Mark |
|---|---|---|
| Search size | <stop rule with M as a cap (or a fixed M, saying why), S, I; expected candidate structures; expected fits per candidate, including nested optimization; why this size suits the search> | |
| Agents | <runtime; working mode (iterating agents or batch proposals); per direction: one-line task, model, effort; helpers: purpose, model, effort> | |
| Orchestrator | <model and effort of this session (the user's standing choice: mark it [user chose])> | |
| Usage budget | <the user's allowance (reading, or "not given"); share for this run; estimate; how it is enforced> | |
| Compute and time | <candidate or fit cap per allocation; wall-time limit and its kind; where computation runs> | |
| Pauses | <between meta-iterations (default off)> | |

## Plan (approved once)
1. **Goal and data:** <what the model is for; files and rows used>
2. **Decision rule:** "Among candidates passing <hard search gates, over which domain>, rank by <score, direction,
   tie grouping, margin needed to replace the incumbent>; <other checks> are reported only." Shown on: <a known
   reference, computed if cheap, and how it is ranked or rejected; known references the gates exclude>
3. **Evaluation:** <evaluator; references, and which are refitted under the candidates' protocol; fit settings;
   external check and the result that accepts a finalist over the baseline, or "none: exploratory, no independent
   check">
   **Requirements and checks:** <each requirement a hard search gate / in the score / reported only, and how the
   search enforces each gate; deferred acceptance checks listed separately, with their phase and evidence; complexity
   limits; checks adopted, and omissions that limit a claim>
4. **Ledger and stop rule:** <the approved caps as one ledger (setup, search, consolidation, protected final
   checks); the kind of each limit and how it is enforced; stop rule>
5. **Authority:** <what you may change without asking>

## Approvals and changes
- <date> — <version> approved by the user (<scope>)
