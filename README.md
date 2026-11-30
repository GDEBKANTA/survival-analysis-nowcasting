# Survival Analysis-Based Nowcasting

A Python project exploring how survival analysis can correct incomplete recent epidemiological case counts caused by reporting delays.

## Overview

In public-health surveillance, the number of cases recorded for a recent event date is often incomplete because reports arrive after a delay. Reading these provisional counts as final can make an outbreak appear to decline when cases are simply not yet in the database.

This project investigates a transparent, non-parametric nowcasting approach based on the **Kaplan–Meier estimator**. It estimates reporting completeness from historical delay patterns, adjusts observed recent counts, and quantifies uncertainty using bootstrap resampling and Poisson simulations.

The project was developed as an autumn internship project at the **Institute of Data Engineering, Analytics and Science (IDEAS), Indian Statistical Institute (ISI), Kolkata**.

## Main objectives

- Reconstruct historical data snapshots (data vintages) using only records available at each past cutoff date, preventing temporal information leakage.
- Organize event-date and reporting-delay information into reporting triangles.
- Implement a discrete-time Kaplan–Meier estimator for reporting-delay survival and cumulative completeness.
- Compare nowcasts with naive observed counts and a simple empirical delay correction using rolling-origin backtesting.
- Estimate uncertainty with bootstrap resampling and Poisson count simulation.
- Study model adaptation under a simulated reporting-delay slowdown and compare shorter and longer rolling training windows.

## Method at a glance

Let $D$ denote the reporting delay for a case. The **reporting-delay survival function** is

$$
S(d) = P(D > d),
$$

which represents the probability that a case has not yet been reported by delay day $d$. The corresponding **reporting completeness function** is

$$
F(d) = 1 - S(d).
$$

At a data cutoff date $T$, let $C_t(T)$ denote the number of cases with event date $t$ that have been reported by date $T$. The elapsed reporting age of that event-date cohort is $a = T - t$.

The nowcast estimates the final number of cases for event date $t$ by adjusting the observed count for the estimated proportion already reported:

![Nowcast equation: N-hat sub t of T equals C sub t of T divided by the maximum of F-hat of a and 0.15](https://latex.codecogs.com/svg.image?%5Cdisplaystyle%20%5Cwidehat%7BN%7D_t(T)%3D%5Cfrac%7BC_t(T)%7D%7B%5Cmax%5Cleft(%5Cwidehat%7BF%7D(a)%2C%5C%200.15%5Cright)%7D)

Here, $\widehat{F}(a)$ is the estimated reporting completeness at age $a$. The completeness floor of **0.15** prevents the estimate from becoming excessively large when only a small proportion of cases has been reported, particularly for very recent event dates.

To quantify uncertainty, the workflow uses **bootstrap resampling** of historical reporting delays and **Poisson simulation** of the unreported cases. The resulting simulated nowcasts are used to construct 95% prediction intervals.

## Reported results

The internship report's rolling-origin comparison reports:

| Model | MAE | RMSE | Mean bias |
|---|---:|---:|---:|
| Naive observed count | 32.95 | 42.47 | -32.95 |
| Simple empirical delay correction | 8.23 | 14.71 | -3.65 |
| Kaplan–Meier nowcast | 8.23 | 14.71 | -3.65 |

The report gives **83.0% empirical coverage** for the nominal 95% prediction intervals. It also reports that, under the simulated delay slowdown, the 14-day censoring-aware window had MAE 34.72, compared with 44.83 for the 56-day window. The report discusses the limitations of treating only already-observed line-list rows as right-censored, since unreported cases are absent from the line list at the cutoff.

These are results reported in the project document, not independently re-run or verified as part of this repository update.

## Repository contents

- [`Survival_analysis_nowcasting.ipynb`](./Survival_analysis_nowcasting.ipynb) — Python notebook containing the synthetic-data demonstration, Kaplan–Meier completeness correction, reporting-triangle visualization, bootstrap/Poisson intervals, and backtesting experiments.
- [`docs/INTERNSHIP_PROJECT_REPORT.md`](./docs/INTERNSHIP_PROJECT_REPORT.md) — full web-readable Markdown edition of the supplied internship report, including its sections, methodology, results, tables, conclusion, and references.\n- [`docs/REPORT_OVERVIEW.md`](./docs/REPORT_OVERVIEW.md) — concise summary of the internship report.

## Getting started

### Requirements

- Python 3.9+
- NumPy
- pandas
- Matplotlib
- Seaborn
- Jupyter Notebook or JupyterLab

Install the dependencies:

```bash
python -m pip install numpy pandas matplotlib seaborn jupyter
```

Launch the notebook:

```bash
jupyter notebook Survival_analysis_nowcasting.ipynb
```

Run the notebook cells from top to bottom. The notebook generates synthetic data, so no external epidemiological dataset is required for the included demonstration.

## Important reproducibility note

The report describes a 115-day synthetic data design with weekly seasonality and weekend reporting batching. The committed notebook is a compact synthetic demonstration and its data-generation details and experiment scope are not identical to every specification in the report. Therefore, the notebook's outputs should not be assumed to reproduce every table and numerical result in the report exactly.

## Limitations and future work

The report identifies two useful extensions:

1. Replace the Poisson count simulation with a Negative Binomial model to better accommodate overdispersed daily counts and potentially improve prediction-interval coverage.
2. Include day-of-week effects to represent weekend and administrative reporting patterns explicitly.

A further practical requirement is to use data that captures all relevant cases or an appropriate model for cases not yet present in the line list; censoring only observed rows can bias estimated completeness.

## Project report

The accompanying internship report is titled *A Kaplan-Meier-Based Approach for Nowcasting Incomplete Epidemiological Data Under Reporting Delays*. Its summary is in [`docs/REPORT_OVERVIEW.md`](./docs/REPORT_OVERVIEW.md).

## Acknowledgement

Internship project completed at IDEAS, ISI Kolkata, under the mentorship of **Koustab Ghosh**.

## Author

**Debkanta Ghosh**  
M.Sc. in Data Science, St. Xavier’s College (Autonomous), Kolkata

## References

- Kaplan, E. L., & Meier, P. (1958). Nonparametric estimation from incomplete observations. *Journal of the American Statistical Association*, 53(282), 457–481.
- McGough, S. F., Johansson, M. A., Lipsitch, M., & Menzies, N. A. (2020). Nowcasting by Bayesian smoothing: A flexible, generalizable model for real-time epidemic tracking. *PLOS Computational Biology*, 16(4), e1007735.
- Aalen, O. O., Borgan, Ø., & Gjessing, H. (2008). *Survival and Event History Analysis: A Process Point of View*. Springer.
- Lawless, J. F. (1994). Adjustments for reporting delays and the prediction of occurred but not reported events. *Canadian Journal of Statistics*, 22(1), 15–31.
