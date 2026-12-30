# automodel — optional tips

These are practices that can sharpen an `automodel` search but are **deliberately not baked into the core recipes**. Treat them as a menu: raise them with the agent during a run, or fold the useful ones into your own fork of the skill.

---

## Attach uncertainty to metrics

Before committing to one structure over another:

- Report an error bar on the validation metric — via bootstrap resampling of the validation set, or the spread across cross-validation folds.
- Or run a paired test on per-example residuals between the candidate and the best-so-far, so a change is kept only when the improvement is robust rather than within noise.

The right method is domain-specific (a Poisson-count likelihood, a classification metric, and an ODE misfit each call for different tests).

## Control optimizer noise

Phase 2 checks convergence for the baseline; carry the same discipline into the search:

- Fix and **log the random seed(s)** for each fit.
- Run a few optimizer restarts per candidate (multi-start, or a global method such as basin-hopping / differential evolution for stiff landscapes) and keep the best.
- Record a convergence diagnostic and flag non-converged fits, so they are not compared as if trustworthy.

Note that expensive global optimizers can dominate per-candidate cost and blow the loop budget estimated in Phase 3 — size the search accordingly.

## Log structured results and a leaderboard

If your metrics are stable and numeric, it is worth also emitting:

- A machine-readable `results.json` per attempt (fixed fields: structure, `n_params`/complexity, train/val metrics, runtime, memory, converged, seed).
- One append-only `leaderboard.csv` across all meta-iterations.

Define a schema that suits your problem.

## Record trivial baselines

Where it makes sense for the problem (it may not for, say, a PDE), also record simple reference points — predict-the-mean, a linear regression, or the incumbent domain-standard model. If the discovered model barely beats the mean, that is critical to surface.
