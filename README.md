# Rock City Read

Rock City Read is a sports analytics dashboard for QISO, a prediction system
designed to compare pregame model projections with market prices and measure
how those projections perform after games settle.

## What the dashboard is designed to show

- **Predictions** — Projected scores, spreads, totals, and win probabilities
  where the model supports them.
- **Market comparisons** — Timestamped odds and the difference between model
  and market probabilities for the same selection and line.
- **Performance** — Results by league and model version, including sample size,
  calibration, simulated flat-stake returns, and closing-line value where
  comparable prices are available.
- **Data freshness** — The latest successful run, missing inputs, and data
  collection errors.

## How the workflow works

1. Record each pregame prediction with its timestamp, model version, and
   matching market quote.
2. Match each prediction to the exact selection, line, and settled outcome.
3. Score settled predictions and report sample size and data coverage.
4. Compare out-of-sample performance against a market baseline before
   reporting any betting edge.

## Current milestone

Generate the first reproducible dashboard report from real, timestamped,
settled QISO predictions. Verify the runnable project files, reconcile the
prediction ledger against outcomes, and document the setup commands once
the workflow runs end to end.
