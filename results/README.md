# Project Results

This folder collects the evaluation outputs and the original report reference for the Kaplan–Meier-based nowcasting project.

## Evaluation tables

- [Model comparison](./model_comparison.csv): rolling-origin performance of the naive observed-count baseline, simple empirical delay correction, and Kaplan–Meier nowcast.
- [Delay-shift sensitivity](./delay_shift_sensitivity.csv): comparison of the 14-day and 56-day censoring-aware training windows under a simulated reporting-delay slowdown.

## Figures

The notebook generates the following figures when all cells are run:

1. Nowcast comparison: final counts, observed incomplete counts, and Kaplan–Meier estimates.
2. Reporting triangle: event-date cohorts by reporting delay, with not-yet-elapsed delays masked.
3. Prediction intervals: point nowcasts with bootstrap–Poisson 95% prediction intervals.
4. Backtest RMSE: error by elapsed reporting age.

Run [the notebook](../Survival_analysis_nowcasting.ipynb) to reproduce these figures. The current notebook is the source of truth for generated plots.

## Report

- [Full web-readable report](../docs/INTERNSHIP_PROJECT_REPORT.md)
- [Report overview](../docs/REPORT_OVERVIEW.md)

The supplied PDF is represented in the repository by the Markdown edition above; the original binary PDF has not been placed in this folder.

## Important interpretation note

The notebook uses synthetic epidemiological line-list data. These results demonstrate the method on simulated data and should not be interpreted as estimates from a live public-health surveillance system.
