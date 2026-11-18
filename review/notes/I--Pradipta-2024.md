---
paper_id: I--Pradipta-2024
first_author: Pradipta
year: 2024
title: "SARIMA with sliding window implementation for forecasting seasonal demand data"
venue: "Jurnal Nasional Pendidikan Teknik Informatika (JANAPATI)"
doi: 10.23887/janapati.v13i1.59971
type: journal article
designation: international
status: extracted
review_stream: study
modules: [sarima, model_performance_evaluation]
module_rationale:
  sarima: "The paper specifies, identifies, and fits a SARIMA model with a 12-month seasonal period to monthly demand data, and compares it with seasonal decomposition."
  model_performance_evaluation: "It evaluates the models with MAPE, sweeps three window sizes, and interprets the result against a four-band MAPE scale whose bands match Lewis's, which makes it the recent-use citation for the SMAPE interpretation in Chapter 3."
---

`I--Pradipta-2024` — Pradipta, Sasmita, and Susila (2024), *Jurnal Nasional Pendidikan Teknik Informatika (JANAPATI)* (13(1), 22–33).

## Summary

Pradipta, Sasmita, and Susila forecast monthly demand for a fruit-juice supplier by comparing SARIMA with additive seasonal decomposition under a sliding-window evaluation. SARIMA with a window of 56 months produced the lowest error, a MAPE of 3.91%, against 5.82% for the best decomposition model, and the authors interpret the value as an excellent forecast because it falls below 10% on the scale they adopt.

## Problem and Motivation

The company studied holds ten fruit products and supplies hotels, and it cannot meet demand when orders rise because it has no stock recommendation to work from. Comparing forecasting methods before committing to one is the standard remedy, and the choice matters because the series has a clear 12-month seasonal pattern that a non-seasonal model would miss.

## Method

**Design.** Comparative case study of SARIMA and additive decomposition under a sliding-window protocol, evaluated by MAPE.
**Sample.** Monthly demand data for ten fruit products at CV. ABCD, with an example year of monthly figures and a 9:1 train-test split.
**Context.** Geography: Indonesia; population: a fruit-processing supplier selling to hotels; setting: operational demand forecasting.

- Plot each product's series and test stationarity in variance with a Box–Cox transformation and in level by differencing.
- Identify the model order from the autocorrelation and partial autocorrelation functions, with a seasonal period of 12 established from significant spikes at lags 12 and 24.
- Fit candidate SARIMA specifications and retain the one whose parameters are significant and whose residuals pass the Box–Pierce test.
- Compare that model with additive and multiplicative seasonal decomposition.
- Apply a sliding window of 49, 50, and 56 months, refitting as the window moves, and compute MAPE for each window size.
- Translate the resulting MAPE into the four-band interpretation scale and use the best model to recommend minimum, safety, and maximum stock.

## Software

- Not reported.

## Key Findings

- SARIMA with a window size of 56 months produced the lowest MAPE at 3.91%, against 4.14% at window 49 and 3.97% at window 50.
- The best additive decomposition model, also at window 56, produced a MAPE of 5.82% and was therefore worse than SARIMA at every window size tested.
- Every window size left both methods below the 10% band, which the paper labels very good forecasting results.
- The selected specification is SARIMA(1,1,1)(1,1,1) with a 12-month seasonal period, chosen after the Box–Cox transformation and first and seasonal differencing.
- The 2022 forecast tracked the actual series closely, which the authors take as support for using the model's 2023 and 2024 forecasts as a stock reference.

## Key Figures and Tables

- Table 4: MAPE interpretation bands, with below 10% as very good and above 50% as bad → the scale against which the 3.91% result is read.
- Table 11: MAPE by month for the SARIMA model at windows 49, 50, and 56 → the 56-month window gives the lowest total.
- Table 12: MAPE by month for additive decomposition at the same windows → 5.82% at window 56.
- Figure 3: sliding-window diagram → months 1 to 50 predict month 51, and the window advances one month at a time.

## Limitations and Gaps

- The four-band MAPE scale is not attributed to Lewis (1982) in this paper; it is cited to Apriyanti et al. (2020), a support-vector-regression study of traffic accidents. The bands match Lewis's, but the paper is evidence that the scale is in current use, not independent corroboration of its origin.
- Applying the scale to a single 12-month holdout of one company's demand data gives no confidence interval, so the 3.91% figure is a point estimate from a small test set.
- The window sizes compared are only 49, 50, and 56, and the paper does not say how 56 was chosen beyond being the smallest error among the three, so the selection is not independent of the reported result.
- Ten products are forecast but the tables report the aggregate or the apple series, and the paper does not report the per-product errors that the stock recommendation depends on.

## Definitions

- **SARIMA** — a seasonal ARIMA model with non-seasonal and seasonal autoregressive, differencing, and moving-average terms, written (p,d,q)(P,D,Q)[m].
- **Sliding window** — a moving block of the most recent observations used for each refit, so the model is updated as new data arrive.
- **MAPE** — mean absolute percentage error, the average absolute error as a percentage of the actual value.
- **Additive decomposition** — separation of a series into trend, seasonal, and remainder components that are added together.

## Key Equations

- `MAPE = (1/n) * sum(|X_i - F_i| / X_i) * 100%` — the accuracy test the paper applies to each window.
- `SARIMA(p,d,q)(P,D,Q)[12]` — the model form, with a 12-month seasonal period.

## Statistical Evidence

| Outcome | Metric | Value | CI | p | Locator |
| :--- | :--- | :--- | :--- | :--- | :--- |
| SARIMA, window 49 | MAPE | 4.14% | — | — | Table 11, p. 30 |
| SARIMA, window 50 | MAPE | 3.97% | — | — | Table 11, p. 30 |
| SARIMA, window 56 | MAPE | 3.91% | — | — | Table 11, p. 30 |
| Additive decomposition, window 56 | MAPE | 5.82% | — | — | Sect. F, p. 29 |
| SARIMA, seasonal lag 12 | t-statistic | 1.75 | — | — | Sect. A, p. 26 |

## Quotes

| Text | Locator | Module |
| :--- | :--- | :--- |
| "SARIMA with a windowing size of 56, indicating the smallest MAPE value of 3,91%. The value <10%, so it can be said to produce an excellent forecasting value." | Abstract, p. 22 | sarima |
| "In the windowing process, changing a window's size produces the lowest error value" | Sect. D, p. 26 | model_performance_evaluation |
| "If the results of the MAPE value are < 10%, then it can be said that the forecasting results are excellent." | Sect. E, p. 26 | model_performance_evaluation |
| "the MAPE value of the SARIMA model with windowing size 56 has the smallest value of 3.91%" | Sect. F, p. 29 | sarima |

## Remember This

- SARIMA with a 56-month window reached a MAPE of 3.91%.
- Additive decomposition at the same window reached 5.82%.
- The series had a 12-month seasonal period.
- A MAPE below 10% is read as very good on Lewis's scale.

## Cited Works

- Apriyanti et al. (2020) (MAPE interpretation scale) — the source the paper cites for the four bands in Table 4, not Lewis [ref. 25, p. 32].
- Prianda and Widodo (2021) and Parviz (2020) (SARIMA applications) — cited for the seasonal ARIMA form and for comparing seasonal models with alternatives [refs. 3 and 4, p. 31].
- Merkuryeva et al. (2019) (demand forecasting) — the case for demand forecasting in supply chains [ref. 1, p. 31].

---

Conversion: [Pradipta et al., 2024_marked.md](../../literature/mds/Pradipta et al., 2024_marked.md)
