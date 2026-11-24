---
paper_id: I--HyndmanKoehler-2006
first_author: Hyndman
year: 2006
title: "Another look at measures of forecast accuracy"
venue: "International Journal of Forecasting"
doi: 10.1016/j.ijforecast.2006.03.001
type: journal article
designation: international
status: extracted
review_stream: literature
modules: [model_performance_evaluation]
module_rationale:
  model_performance_evaluation: "The paper defines and compares forecast accuracy measures and proposes the Mean Absolute Scaled Error (MASE) as the standard, which is the definition Chapter 3 uses to set its accuracy threshold."
---

`I--HyndmanKoehler-2006` — Hyndman and Koehler (2006), *International Journal of Forecasting* (22(4), 679–688).

## Summary

Hyndman and Koehler compared the forecast accuracy measures used in the M- and M3-competitions and found that most of them are undefined, infinite, or misleading on ordinary series that contain zeros, negative values, or repeated observations. They proposed the mean absolute scaled error (MASE) instead, which compares a forecast's error with the error of the in-sample naive forecast, so that a value below one means the method beats the naive benchmark.

## Problem and Motivation

Practitioners compare forecasting methods across series measured in different units, and the common measures are not safe for that task. Percentage errors divide by the actual value, so a series with zeros or values near zero produces infinite or meaningless error values. Relative errors have an undefined mean and infinite variance, and they cannot be computed when only one forecast horizon is evaluated. A measure was needed that works on any single series, on any scale.

## Method

**Design.** Methodological review with worked counterexamples and a demonstration on M3-competition data.
**Sample.** Three illustrative series: M3 series N0472 (quarterly), monthly log stock returns for the Walt Disney Corporation, and monthly sales of a lubricant product. The MASE demonstration uses the M3-competition series set.
**Context.** Geography: not applicable; population: not applicable; setting: forecast evaluation methodology.

- Define the common accuracy measures algebraically: MAPE, median absolute percentage error, symmetric MAPE, median relative absolute error, geometric mean relative absolute error, and MASE.
- Show on the three example series that the percentage and relative measures return infinite or undefined values, and identify the cause: exact zeros, negative values, and consecutive observations of the same value.
- Define a scaled error as the forecast error divided by the in-sample mean absolute error of the naive (random walk) forecast, which makes the measure independent of the data's scale.
- Define MASE as the mean of the absolute scaled errors, and note that a value below one means the method beats the average in-sample one-step naive forecast.
- Recommend scaled errors as the standard for comparing accuracy across series and state a preference for MASE over its root-mean-square and median variants.
- Demonstrate MASE on the M3-competition data by horizon and by method.

## Software

- Not reported.

## Key Findings

- Of the measures tabulated for the three example series, only MASE could be computed for all of them; the percentage and relative measures returned infinite or undefined values.
- The percentage measures failed because the Disney series contains zeros and negative values, and the M3 series N0472 contains consecutive observations of the same value, both of which are ordinary in real data.
- A scaled error below one means the forecast is better than the average one-step in-sample naive forecast; above one means it is worse.
- MASE is preferred over the scaled-error variants because it is less sensitive to outliers than RMSSE and less variable on small samples than the median absolute scaled error.
- The scaled-error family is infinite or undefined only when every historical observation is equal.

## Key Figures and Tables

- Table 1: error measures for M3 series N0472 → MAPE is infinite, most relative measures undefined, MASE computable.
- Table 2: error measures for Disney stock returns → percentage measures collapse on zeros and negative values, MASE computable.
- Table 3: error measures for lubricant sales → the same pattern on intermittent demand with zeros.
- Table 4: MASE by method for the M3 competition → the best method per category is marked, showing the measure ranks methods coherently.
- Figure 2: MASE at each forecast horizon for four methods on M3 data → multi-step scaled errors are typically above one when scaling uses one-step naive errors.

## Limitations and Gaps

- The paper defines and recommends the measure but does not set a numerical acceptance threshold; the "MASE below one beats the seasonal-naive benchmark" reading used in Chapter 3 comes from the scaling rule, not from a stated cut-off in this paper.
- The single-unit-root assumption behind scaling by the in-sample naive MAE is stated but not tested on series with more than one unit root.
- The empirical demonstration is confined to the M3-competition data and three example series; no confidence intervals or significance tests are reported for the differences between methods.

## Definitions

- **Scaled error** — the forecast error divided by the in-sample mean absolute error of the naive forecast, so the value is independent of the series' scale.
- **MASE** — the mean of the absolute scaled errors; below one beats the in-sample one-step naive forecast.
- **Naive forecast** — the random-walk forecast that repeats the most recent observation.

## Key Equations

- `q_t = e_t / ( (1/(n-1)) * sum_{i=2..n} |Y_i - Y_{i-1}| )` — forecast error scaled by in-sample naive MAE.
- `MASE = mean(|q_t|)` — average absolute scaled error across the evaluated forecasts.

## Statistical Evidence

| Outcome | Metric | Value | CI | p | Locator |
| :--- | :--- | :--- | :--- | :--- | :--- |
| M3 series N0472, historical mean, in-sample | MAPE | 14.09 | — | — | Table 1, p. 681 |
| M3 series N0472, historical mean, in-sample | MASE | 7.88 | — | — | Table 1, p. 681 |
| M3 series N0472, historical mean, out-of-sample | MAPE | 25.57 | — | — | Table 1, p. 681 |
| M3 series N0472, historical mean, out-of-sample | MASE | 17.23 | — | — | Table 1, p. 681 |
| Disney stock returns, historical mean, in-sample | MAPE | infinite | — | — | Table 2, p. 681 |
| Disney stock returns, historical mean, in-sample | MASE | 0.72 | — | — | Table 2, p. 681 |

## Quotes

| Text | Locator | Module |
| :--- | :--- | :--- |
| "A scaled error is less than one if it arises from a better forecast than the average one-step naive forecast computed in-sample." | Sect. 3, p. 685 | model_performance_evaluation |
| "When MASE < 1, the proposed method gives, on average, smaller errors than the one-step errors from the naive method." | Sect. 3, p. 685 | model_performance_evaluation |
| "many of these proposed measures of forecast accuracy are not generally applicable, can be infinite or undefined, and can produce misleading results" | Sect. 1, p. 679 | model_performance_evaluation |

## Remember This

- MASE divides the forecast error by the in-sample naive forecast error.
- MASE below one means the model beats the naive benchmark.
- Percentage errors fail on zeros, negatives, and repeated values.
- Scaled errors work across series with different units.

## Cited Works

- Makridakis and Hibon (2000) (M3-competition results) — the data used for the demonstration [Sect. 4, p. 686].
- Billah, King, Snyder, and Koehler (2006) (prior scaling approach) — scaled by in-sample standard deviation, which grows with sample size under a unit root [Sect. 3, p. 685].
- Diebold (2001) (asymmetric loss functions) — examples of asymmetric loss functions for scaled errors [Sect. 3, p. 686].

---

Conversion: [Hyndman & Koehler, 2006_marked.md](../../literature/mds/Hyndman & Koehler, 2006_marked.md)
