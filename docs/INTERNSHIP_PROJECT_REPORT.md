# Autumn Internship Project Report

## A Kaplan-Meier-Based Approach for Nowcasting Incomplete Epidemiological Data Under Reporting Delays

**Author:** Debkanta Ghosh  
**Programme:** M.Sc. in Data Science, St. Xavier’s College (Autonomous), Kolkata  
**Period of internship:** 21 September 2026 – 30 November 2026  
**Submitted to:** IDEAS – Institute of Data Engineering, Analytics and Science Foundation, Indian Statistical Institute (ISI), Kolkata  
**Project mentor:** Koustab Ghosh

> This is a text/Markdown edition of the report supplied for this repository. The original submitted report is a paginated PDF; this Markdown edition preserves its substantive sections, results, and references in a web-readable format.

## Abstract

In public health surveillance, daily disease case counts from recent days often look artificially low because there is a delay between when someone gets sick and when their test result is recorded in the database. If analysts read these raw numbers directly, they might wrongly assume an outbreak is slowing down when cases are simply still waiting to be reported. This project builds a statistical nowcasting pipeline in Python to estimate these missing recent cases using historical reporting-delay patterns.

By organizing line-list records into reporting triangles at specific past cutoff dates, the workflow avoids using any future data that would not have been available at the time. It applies the non-parametric Kaplan–Meier estimator to calculate the probability that a case is reported within a given number of days, and uses this completeness estimate to adjust recent raw counts upward. To capture uncertainty in both delay timing and unseen cases, bootstrap resampling is combined with Poisson simulations to produce 95% prediction intervals.

Testing the model across rolling cutoff dates shows that the Kaplan–Meier method reduces Mean Absolute Error from 32.95 to 8.23 and cuts systematic undercounting bias by nearly 89% compared with raw observed counts. The project also tests how shorter rolling training windows adapt when reporting suddenly slows down, highlighting practical trade-offs for real-time surveillance teams.

## 1. Introduction

During an infectious disease outbreak, health officials depend on daily incidence charts to decide on hospital staffing, testing capacity, and public advisories. However, surveillance databases rarely capture cases on the exact day symptoms begin or a diagnosis is made. Delays happen at multiple stages: patients wait before visiting a clinic, laboratories take time to process samples, and administrative offices often batch reports over weekends. Because of this lag, plotting raw case counts up to the current date almost always produces a sharp downward tail over the last few days.

Statistical nowcasting addresses this gap by estimating the true number of cases that have already occurred on recent dates, even though their paperwork has not yet arrived. The motivation behind this project was to create a transparent, computationally lightweight nowcasting workflow that does not depend on heavy parametric assumptions or slow simulation algorithms. The pipeline was implemented in Python using pandas, NumPy, SciPy, and Matplotlib. The Kaplan–Meier product-limit estimator was written from scratch to retain control over discrete daily delay steps and censoring indicators.

The first two weeks of the internship at IDEAS, ISI Kolkata were dedicated to foundational training in:
- Handling epidemiological line-list datasets, date parsing, and data hygiene protocols.
- Time-to-event analysis fundamentals, including survival functions, hazard rates, and right-censoring.
- Non-parametric estimation using the Kaplan–Meier product-limit method.
- Constructing reporting triangles and managing data vintages to prevent information leakage in time-series backtesting.
- Bootstrap resampling techniques and count-process simulations for constructing prediction intervals.

### 1.1 Background survey

Existing literature on epidemiological nowcasting generally follows three directions. Early methods borrowed the chain-ladder technique from actuarial insurance reserving, where incomplete triangles of delayed claims are projected forward using empirical age-to-age multiplication factors. Although straightforward, chain-ladder ratios can become erratic when early reporting days have very few cases.

A second family of models uses Bayesian hierarchical smoothing, such as NobBS, which jointly estimates the epidemic curve and delay distribution using Negative Binomial likelihoods and random-walk priors. Bayesian models quantify uncertainty well, but require Markov Chain Monte Carlo (MCMC) sampling, which can be slow to tune and run daily.

The third approach—and the one used in this work—frames reporting delay as a survival-analysis problem, applying the Kaplan–Meier estimator (Kaplan & Meier, 1958) to model the time until a case enters the database without assuming a rigid bell-curve or exponential shape for the delay.

## 2. Project objective

The primary goal of this internship project is to evaluate whether a non-parametric survival-analysis model of reporting delays can reliably estimate incomplete recent disease incidence compared with simpler baseline rules. The five core objectives are:

1. Build a leakage-safe data-preprocessing workflow that reconstructs exact historical database snapshots (data vintages) and formats line-list records into event-date-by-delay reporting triangles.
2. Implement a discrete-time Kaplan–Meier survival model to estimate reporting-delay survival probabilities, \(\widehat S(d)\), and cumulative reporting completeness, \(\widehat F(d)\).
3. Test whether Kaplan–Meier completeness correction reduces estimation error (MAE and RMSE) and downward bias compared with naive observed counts and simple empirical delay adjustments.
4. Quantify prediction uncertainty by combining non-parametric delay bootstrapping with Poisson count simulation, and evaluate whether empirical coverage approaches the nominal 95% level.
5. Investigate how rolling training-window lengths (14 days versus 56 days) respond when reporting delays suddenly slow down, and examine the truncation bias caused by treating unrecorded recent cases as right-censored observations.

## 3. Methodology

### 3.1 Data generation and preprocessing

Since public real-time surveillance databases rarely release daily historical snapshots alongside finalized ground-truth counts, a controlled synthetic line-list dataset spanning 115 days (starting 1 January 2026) was generated. Daily case counts follow a baseline incidence overlaid with a Gaussian epidemic wave and weekly seasonality. Reporting delays were drawn from a Gamma distribution (shape = 2.0, scale = 1.8, mean approximately 3.6 days), with an added weekend batching rule where 65% of Saturday and Sunday reports are held until Monday.

Every record passes through four cleaning steps:
1. Parse `event_date` and `report_date` into uniform datetime formats and remove rows with missing timestamps.
2. Deduplicate records using the unique `case_id` field.
3. Calculate whole-day reporting delay \(D_i=r_i-t_i\) and filter out invalid negative delays (\(D_i<0\)).
4. Slice exact historical data vintages \(V_T=\{i:r_i\leq T\}\) at each evaluation cutoff date \(T\).

Using only \(V_T\) guarantees that when the model is tested on a past date \(T\), it never sees cases that arrived on \(T+1\) or later.

### 3.2 Reporting triangle and Kaplan–Meier estimation

At cutoff \(T\), records in \(V_T\) are pivoted into a reporting triangle where rows correspond to event dates \(t\) and columns correspond to delay days \(d\). Cells where \(t+d>T\) represent future delays that have not yet occurred; these are masked as missing (NaN) rather than zeros.

Let \(D\) be the reporting delay in days. The survival function is \(S(d)=P(D>d)\), the probability that a case remains unreported after \(d\) days. Reporting completeness is \(F(d)=1-S(d)\). Using mature historical cohorts within a rolling window of \(W\) days, excluding the most recent 14 days so incomplete cohorts do not skew the curve toward artificially short delays, the Kaplan–Meier estimator is computed sequentially:

$$
\widehat S(d)=\prod_{j\leq d}\left(1-\frac{e_j}{n_j}\right),
$$

where \(e_j\) is the number of cases reported at exact delay \(j\), and \(n_j\) is the number of cases still awaiting reporting just before day \(j\).

### 3.3 Nowcasting, uncertainty, and validation design

For a recent event date \(t\leq T\) with elapsed age \(a=T-t\), estimated completeness is

$$
\widehat p_a=\max\left(1-\widehat S(a),\,0.15\right).
$$

The 0.15 floor prevents extreme division instability on same-day (\(a=0\)) counts. The point nowcast is

$$
\widehat N_t(T)=\frac{C_t(T)}{\widehat p_a},
$$

where \(C_t(T)\) is the count observed by cutoff \(T\).

To build 95% prediction intervals, 500 bootstrap samples of the training delays are drawn, completeness is recomputed for each sample, and unseen cases are simulated from a Poisson distribution with mean

$$
C_t(T)\frac{1-\widehat p_a^{(b)}}{\widehat p_a^{(b)}}.
$$

Because surveillance data is strictly time-ordered, random train-test splitting would cause temporal leakage. Instead, rolling-origin backtesting is used: the cutoff moves forward every two days from 5 February 2026 to 20 March 2026. At each step, \(V_T\) is reconstructed from scratch, the preceding eight days (\(a\in\{0,\ldots,7\}\)) are predicted, and estimates are compared against finalized ground-truth counts.

## 4. Data analysis and results

### 4.1 Descriptive analysis of the reporting triangle

Figure 1 and Table 1 in the submitted report present the reporting triangle reconstructed at the mid-epidemic cutoff \(T=22\) February 2026, for event dates 10–22 February 2026.

| Event date | D0 | D1 | D2 | D3 | D4 | D5 | D6 | D7 | D8 | D9 | D10 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 2026-02-10 | 6 | 21 | 15 | 16 | 11 | 5 | 4 | 4 | 1 | 0 | 2 |
| 2026-02-11 | 10 | 27 | 16 | 14 | 10 | 3 | 8 | 4 | 2 | 1 | 3 |
| 2026-02-12 | 8 | 17 | 20 | 15 | 9 | 8 | 3 | 2 | 2 | 1 | 1 |
| 2026-02-13 | 8 | 26 | 20 | 23 | 11 | 10 | 2 | 2 | 3 | 2 | — |
| 2026-02-14 | 12 | 16 | 21 | 16 | 11 | 11 | 6 | 2 | 1 | — | — |
| 2026-02-15 | 12 | 23 | 20 | 15 | 11 | 6 | 7 | 3 | — | — | — |
| 2026-02-16 | 12 | 23 | 21 | 18 | 14 | 11 | 5 | — | — | — | — |
| 2026-02-17 | 8 | 23 | 17 | 16 | 13 | 15 | — | — | — | — | — |
| 2026-02-18 | 7 | 17 | 20 | 19 | 20 | — | — | — | — | — | — |
| 2026-02-19 | 7 | 16 | 20 | 16 | — | — | — | — | — | — | — |
| 2026-02-20 | 9 | 15 | 16 | — | — | — | — | — | — | — | — |
| 2026-02-21 | 8 | 19 | — | — | — | — | — | — | — | — | — |
| 2026-02-22 | 10 | — | — | — | — | — | — | — | — | — | — |

Rows from 10–12 February have completed all 11 delay columns shown, revealing that reporting volume peaks between Delay 1 and Delay 3 (typically 15 to 27 cases per day) before tapering off by Delay 8–10. Moving down toward 22 February, the unelapsed region forms a staircase along the lower right, leaving only same-day arrivals (Delay 0: 10 cases) visible on the cutoff date itself.

### 4.2 Inferential analysis and model comparison

Three approaches were evaluated across all rolling-origin backtest cutoffs:
1. **Naive Observed Count:** takes raw arrivals at face value.
2. **Simple Empirical Delay Correction:** divides observed counts by the raw empirical cumulative proportion of mature delays.
3. **Kaplan–Meier Nowcast.**

| Model | MAE | RMSE | Mean bias | 95% PI coverage |
|---|---:|---:|---:|---:|
| Naive Observed Count | 32.95 | 42.47 | -32.95 | — |
| Simple Empirical Delay | 8.23 | 14.71 | -3.65 | — |
| Kaplan–Meier Nowcast | 8.23 | 14.71 | -3.65 | 0.830 |

The naive approach severely underpredicts recent incidence, missing true counts by an average of −32.95 cases per day (MAE = 32.95, RMSE = 42.47). Applying the Kaplan–Meier completeness correction cuts MAE by 75.0% (to 8.23), reduces RMSE by 65.4% (to 14.71), and removes 88.9% of the downward bias (mean bias = −3.65).

When trained strictly on mature historical cohorts where every case has completed reporting (\(\delta_i=1\)), the point estimates of the Simple Empirical Delay rule and the Kaplan–Meier estimator match algebraically. The Kaplan–Meier bootstrap-Poisson framework additionally provides uncertainty intervals that capture 83.0% of true final counts.

The submitted report's single-cutoff reconstruction at \(T=22\) February 2026 describes the following pattern:
- **Mature dates (13–16 February, \(a\geq6\)):** most reports have entered the system, so observed counts, Kaplan–Meier estimates, and final truth sit closely together around 100–115 cases inside a tight 95% interval (±5–8 cases).
- **Mid-horizon dates (17–20 February, \(2\leq a\leq5\)):** raw observed counts fall sharply from 92 to 40 cases, while the Kaplan–Meier adjustment lifts the curve toward the true trajectory (estimating 83.8 cases against 82 true cases on 20 February); the report states that all true values fall inside the shaded interval.
- **Most recent dates (21–22 February, \(a\in\{0,1\}\)):** only 27 and 10 cases were visible on the cutoff date. The 95% prediction band widens (53–82 cases on 22 February), while true final counts (121 and 122 cases) lie above the upper bound. The report attributes this to the 0.15 completeness floor, which caps extreme upward scaling on same-day counts and helps explain empirical coverage of 83.0% rather than 95%.

### 4.3 Sensitivity to delay regime shifts and right-censoring

To test adaptation to sudden laboratory backlogs, an extra Poisson(4) delay was injected for all cases occurring on or after 25 February 2026. A short 14-day rolling training window was compared with a longer 56-day window, directly including recent incomplete cohorts as right-censored observations:

$$
u_i=\min(D_i,T-t_i),\qquad
\delta_i=I(D_i\leq T-t_i).
$$

| Model configuration | MAE | RMSE | Mean bias |
|---|---:|---:|---:|
| 14-Day Censoring-Aware KM | 34.72 | 39.44 | -33.72 |
| 56-Day Censoring-Aware KM | 44.83 | 47.11 | -44.83 |

The 14-day window reduces MAE by 22.6% compared with the 56-day window (34.72 versus 44.83) because it forgets pre-shift fast delays sooner. Both configurations exhibit strong negative bias (−33.72 and −44.83). Cases that have not yet been reported have no row in the line-list database at cutoff \(T\); treating only already-observed recent rows as right-censored truncates long delays and overestimates completeness \(\widehat F(a)\).

## 5. Conclusion

This internship project demonstrates that non-parametric Kaplan–Meier completeness correction offers a transparent method for correcting reporting delays in daily disease surveillance. Under strict leakage-safe rolling-origin evaluation, the pipeline reduced MAE by 75.0% and eliminated nearly 89% of the downward bias present in raw daily counts. Sensitivity testing showed that shorter rolling training windows (14 days) adapt faster during sudden reporting bottlenecks, while confirming that survival estimation should rely on mature cohorts rather than naively censoring incomplete line-list rows.

Two future extensions are recommended:
1. Replace the Poisson count simulation with a Negative Binomial model to account for overdispersion in daily case arrivals and bring 95% interval coverage closer to nominal levels.
2. Add day-of-week indicators to explicitly model weekend administrative batching effects.

## Appendix A. References

1. Kaplan, E. L., & Meier, P. (1958). Nonparametric estimation from incomplete observations. *Journal of the American Statistical Association*, 53(282), 457–481.
2. McGough, S. F., Johansson, M. A., Lipsitch, M., & Menzies, N. A. (2020). Nowcasting by Bayesian Smoothing: A flexible, generalizable model for real-time epidemic tracking. *PLOS Computational Biology*, 16(4), e1007735.
3. Aalen, O. O., Borgan, Ø., & Gjessing, H. K. (2008). *Survival and Event History Analysis: A Process Point of View*. Springer.
4. Lawless, J. F. (1994). Adjustments for reporting delays and the prediction of occurred but not reported events. *Canadian Journal of Statistics*, 22(1), 15–31.

## Appendix B. GitHub repository for developed code

All modular Python source code, synthetic data generation scripts, and rolling-origin evaluation notebooks are available at:

https://github.com/GDEBKANTA/survival-analysis-nowcasting

## Appendix C. Additional project documents

The submitted report refers to a project documentation folder for the compiled PDF report, exported evaluation tables (CSV), and presentation slides:

https://github.com/GDEBKANTA/survival-analysis-nowcasting/tree/main/results
