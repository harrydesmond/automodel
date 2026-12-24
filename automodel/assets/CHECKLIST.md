# Checklist for automodel

Progress tracker — copy to project root and update as you complete each step. Tick a "with user" item only once the user has answered or delegated it.

## Phase 1 — Setup
- [ ] Goal, data, metrics, and optimization routine reviewed with user; extras agreed
- [ ] Selection score agreed with user; splits created accordingly
- [ ] `CONTEXT.md` created; suggest compacting if this phase left bulky output

## Phase 2 — Baseline Model
- [ ] Mock model implemented (an inherited model refitted); end-to-end pipeline verified by a sub-agent
- [ ] `CONTEXT.md` updated with baseline metrics; suggest compacting if this phase left bulky output

## Phase 3 — Iterate
- [ ] M, S, I chosen with user
- [ ] Meta-iteration 1 complete; shortlist refitted; `CONTEXT.md` updated; suggest compacting if this phase left bulky output
- [ ] *(repeat for each subsequent meta-iteration)*
- [ ] Progress reviewed with user; `CONTEXT.md` updated with best model pointer; suggest compacting if this phase left bulky output

## Phase 4 — Finalize
- [ ] Final model, refitted baseline and required gain recorded; then both evaluated once on the test agreed in Phase 1; baseline delivered if the gain falls short
- [ ] Final decision, test metrics, and limitations recorded in `CONTEXT.md`
