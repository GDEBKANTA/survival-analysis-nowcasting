# Internship Project Report — Overview

## A Kaplan-Meier-Based Approach for Nowcasting Incomplete Epidemiological Data Under Reporting Delays

**Author:** Debkanta Ghosh  
**Programme:** M.Sc. in Data Science, St. Xavier’s College (Autonomous), Kolkata  
**Internship:** 21 September 2026 – 30 November 2026  
**Host:** IDEAS – Institute of Data Engineering, Analytics and Science Foundation, Indian Statistical Institute (ISI), Kolkata  
**Project mentor:** Koustab Ghosh

> This Markdown file is a repository-friendly overview of the submitted PDF report. It is not a replacement for the original paginated PDF.

## Abstract

Recent epidemiological case counts are often incomplete because the time between an event and its recording in a surveillance database is not zero. Treating provisional counts as final can create a misleading downward tail in an epidemic curve. This project develops a Python nowcasting workflow that estimates missing recent reports from historical reporting-delay patterns.

The workflow reconstructs historical data vintages at past cutoff dates, creates reporting triangles, estimates reporting completeness using a non-parametric Kaplan–Meier estimator, and inflates incomplete recent counts accordingly. Bootstrap resampling and Poisson simulation are combined to quantify uncertainty through prediction intervals.

The report's rolling-origin evaluation states that the Kaplan–Meier correction reduces MAE from 32.95 to 8.23 and reduces downward bias by nearly 89% relative to raw observed counts. A simulated reporting-delay slowdown is used to study the trade-off between shorter and longer rolling training windows.

## 1. Problem and motivation

Surveillance reports can arrive days after symptom onset, diagnosis, testing, or administrative processing. As a result, the latest event dates have had less time to accumulate reports than older dates. Raw daily counts therefore underestimate recent incidence.

The project's goal is to estimate the number of cases that have already occurred but have not yet appeared in the database, using a method that is transparent, computationally lightweight, and suitable for time-ordered evaluation.

## 2. Objectives

1. Reconstruct historical database snapshots (data vintages) without using reports that arrived after the historical cutoff.
2. Format line-list records as event-date-by-delay reporting triangles.
3. Implement a discrete-time Kaplan–Meier estimator of delay survival and cumulative reporting completeness.
4. Compare naive counts, simple empirical delay correction, and Kaplan–Meier nowcasts using MAE, RMSE, and bias.
5. Quantify uncertainty with bootstrap resampling and Poisson count simulation, and evaluate empirical prediction-interval coverage.
6. Compare 14-day and 56-day rolling training windows under a simulated reporting-delay slowdown, while examining right-censoring and truncation bias.

## 3. Data and preprocessing

The report describes a controlled synthetic line-list dataset spanning 115 days from 1 January 2026. Daily incidence is described as a baseline with a Gaussian epidemic wave and weekly seasonality. Reporting delays are drawn from a Gamma distribution with shape 2.0 and scale 1.8 (mean approximately 3.6 days), with a weekend batching rule that holds 65% of Saturday and Sunday reports until Monday.

The reported preprocessing steps are:

- Parse event and report dates into consistent datetime formats and remove rows with missing timestamps.
- Deduplicate records using the unique case identifier.
- Calculate whole-day reporting delay and remove invalid negative delays.
- At each cutoff date (T), retain only records with report date no later than (T).

This last step creates a historical data vintage and prevents the backtest from seeing future reports.

## 4. Reporting triangle and Kaplan–Meier estimator

At cutoff (T), rows of the reporting triangle represent event dates and columns represent reporting delays. Cells corresponding to delays that have not elapsed by the cutoff are masked as missing, not set to zero.

Let (D) denote reporting delay. The delay survival function is (S(d)=P(D>d)), and cumulative reporting completeness is (F(d)=1-S(d)). The discrete Kaplan–Meier estimator is computed as a product over delay days, using the number of reports occurring at a delay and the number of cases still at risk immediately before that delay.

The report describes training on mature historical cohorts, excluding the most recent 14 days in the principal setup to reduce distortion from incomplete cohorts.

## 5. Nowcasting and uncertainty

For event date (t) and cutoff (T), elapsed age is (a=T-t). The estimated completeness is floored at 0.15 to avoid unstable scaling for very recent dates. The point estimate is

[
\widehat N_t(T)=\frac{C_t(T)}{\max(1-\widehat S(a),0.15)},
]

where (C_t(T)) is the count observed by cutoff (T).

The report uses 500 bootstrap samples of training delays. For each sample, it recomputes completeness and simulates unreported cases using a Poisson count model. The resulting distribution is used to form 95% prediction intervals.

## 6. Validation design

The report uses rolling-origin backtesting rather than random train-test splitting. Cutoffs move forward every two days from 5 February 2026 to 20 March 2026. At each cutoff, the historical vintage is reconstructed from scratch, and the preceding eight event dates (ages 0 through 7) are nowcast against finalized counts.

## 7. Results reported

### Model comparison

| Model | MAE | RMSE | Mean bias | 95% PI coverage |
|---|---:|---:|---:|---:|
| Naive observed count | 32.95 | 42.47 | -32.95 | — |
| Simple empirical delay correction | 8.23 | 14.71 | -3.65 | — |
| Kaplan–Meier nowcast | 8.23 | 14.71 | -3.65 | 0.830 |

The report explains that the simple empirical correction and Kaplan–Meier point estimate match algebraically when fitted to fully mature historical cohorts. The Kaplan–Meier bootstrap-Poisson framework additionally provides prediction intervals.

The reported 83.0% interval coverage is below the nominal 95%. The report notes that the most recent dates can fall above the upper interval bound because the 0.15 completeness floor limits the amount of upward scaling for same-day counts.

### Sensitivity to reporting-delay slowdown

The report injects an additional Poisson(4) delay for cases occurring on or after 25 February 2026 and compares two censoring-aware rolling windows:

| Model configuration | MAE | RMSE | Mean bias |
|---|---:|---:|---:|
| 14-day censoring-aware KM | 34.72 | 39.44 | -33.72 |
| 56-day censoring-aware KM | 44.83 | 47.11 | -44.83 |

In this experiment, the 14-day window performs better than the 56-day window because it adapts more quickly to the delay slowdown. Both methods remain negatively biased. The report attributes this to a limitation of the available line list: cases not yet reported are absent from the database, so treating only observed recent rows as right-censored truncates long delays and overestimates completeness.

## 8. Conclusion and future work

The report concludes that Kaplan–Meier completeness correction is a transparent and computationally lightweight approach to reporting-delay nowcasting. In the reported rolling-origin experiment, it substantially improves error and downward bias relative to raw observed counts. The delay-shift experiment also highlights the value of shorter rolling windows for adapting to changing reporting processes, while emphasizing the need to handle unobserved cases correctly.

Suggested extensions:

- Use a Negative Binomial count model instead of Poisson simulation to account for overdispersion and potentially improve interval coverage.
- Add day-of-week effects to model weekend and administrative batching explicitly.
- Improve the treatment of cases absent from the line list at a cutoff so that censoring assumptions are valid.

## 9. References

1. Kaplan, E. L., & Meier, P. (1958). Nonparametric estimation from incomplete observations. *Journal of the American Statistical Association*, 53(282), 457–481.
2. McGough, S. F., Johansson, M. A., Lipsitch, M., & Menzies, N. A. (2020). Nowcasting by Bayesian Smoothing: A flexible, generalizable model for real-time epidemic tracking. *PLOS Computational Biology*, 16(4), e1007735.
3. Aalen, O. O., Borgan, Ø., & Gjessing, H. K. (2008). *Survival and Event History Analysis: A Process Point of View*. Springer.
4. Lawless, J. F. (1994). Adjustments for reporting delays and the prediction of occurred but not reported events. *Canadian Journal of Statistics*, 22(1), 15–31.

## Appendix: Project links

- Code repository: https://github.com/GDEBKANTA/survival-analysis-nowcasting
- Results/documentation folder referenced in the report: https://github.com/GDEBKANTA/survival-analysis-nowcasting/tree/main/results
