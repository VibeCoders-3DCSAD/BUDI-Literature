---
paper_id: I--Hewamalage-2023
first_author: Hewamalage
year: 2023
title: "Forecast evaluation for data scientists: common pitfalls and best practices"
venue: "Data Mining and Knowledge Discovery"
doi: 10.1007/s10618-022-00894-5
type: journal article
designation: international
status: extracted
review_stream: literature
modules: [sarima, model_performance_evaluation]
module_rationale:
  sarima: "The paper is a tutorial on evaluating time-series forecasts, including seasonal series, and sets out the naive and seasonal-naive benchmarks and the treatment of seasonality in evaluation design."
  model_performance_evaluation: "It catalogues error measures and their failure modes, recommends MASE and scaled errors, and sets out data partitioning and significance testing practice that Chapter 3 adopts for MAE, MASE, and MDA reporting."
---

`I--Hewamalage-2023` — Hewamalage, Ackermann, and Bergmeir (2023), *Data Mining and Knowledge Discovery* (37(2), 788–832).

## Summary

Hewamalage, Ackermann, and Bergmeir set out how forecast evaluations are commonly done wrongly and how they should be done. Their central argument is that a new forecasting method should be compared with the naive forecast, and with the seasonal-naive forecast when the series is seasonal, before any claim of improvement is made; they show published machine-learning results that beat these benchmarks only in appearance, and they recommend scaled error measures, a fixed evaluation protocol, and significance testing over confidence in a single error value.

## Problem and Motivation

The evaluation conventions of forecasting were developed in statistics and econometrics, and machine-learning researchers entering the field did not inherit them. The result is a literature in which methods are compared against weak or absent baselines, plotted forecasts are read as evidence, and error measures are chosen without regard to the distribution of the data. The paper documents that this produces spurious conclusions about which methods are competitive.

## Method

**Design.** Tutorial review with worked replications of published results.
**Sample.** Published forecasting studies across finance, energy, and demand series, plus the authors' own replications of the exchange-rate and long-sequence forecasting results they examine.
**Context.** Geography: not applicable; population: not applicable; setting: forecast evaluation practice in machine learning.

- Set out the properties of time series that break evaluation: non-normality, trends, seasonality, and other non-stationarities.
- Argue that the naive forecast is the minimum benchmark, and that a seasonal-naive forecast is required when the series has a seasonal pattern.
- Replicate published results that claim to beat the state of the art without a naive benchmark, and show the naive forecast matching or beating them on the same data.
- Compare scale-dependent measures (MSE, RMSE, MAE) with scaled measures, and show that percentage errors are unstable when the series contains values near zero.
- Set out data-partitioning choices, distinguishing fixed-origin from rolling-origin evaluation and warning about data leakage.
- Recommend statistical testing of differences between methods rather than ranking on a single aggregate error.

## Software

- Not reported.

## Key Findings

- The naive forecast, which repeats the last observation, is competitive on random-walk-like series and is often the method that a proposed model fails to beat.
- On the exchange-rate dataset the naive forecast beats Autoformer at every horizon tested, by a margin the authors call considerable, while Autoformer costs hours of computation.
- The FiLM model was reported with an MSE of 0.727 and an MAE of 0.669 against the naive forecast's 0.817 and 0.694 at horizon 720, but five reruns in this paper produced MSE values from 1.100 to 1.491 and MAE values from 0.798 to 0.940, all worse than the naive forecast.
- A rolling-origin naive forecast looks visually accurate because its errors are small horizontally, while the vertical distance that the error measure uses is not small; forecast plots are therefore unsafe as evidence.
- Percentage errors are unusable when the series contains values near zero, because the denominator drives the value regardless of the forecast.
- The coefficient of determination between forecasts and actuals can be close to one on a random walk with no predictable pattern, so it is not a valid accuracy measure there.
- Scale-dependent measures cannot compare series of different magnitudes, which is why scaled errors are needed.

## Key Figures and Tables

- Fig. 5: naive forecast on a random-walk series → the forecast follows the actuals and is hard to beat.
- Fig. 6: rolling-origin against fixed-origin naive forecasts on a seasonal series → the rolling naive forecast appears visually convincing for the wrong reason.
- Table 3: naive forecast against Autoformer on the exchange-rate dataset → the benchmark matches the published result.
- Table 4: DHR-ARIMA against Informer and other benchmarks on the long-sequence task → a classical model remains competitive against the deep models.

## Limitations and Gaps

- The paper is a tutorial and a set of replications rather than a new empirical study, so its conclusions rest on the studies it re-examines and on datasets those studies published.
- It gives principled guidance on which measures to use but no acceptance thresholds for a specific application, and it does not cover decision-making metrics such as directional accuracy or the economic value of a forecast.
- Seasonal period selection and the treatment of multiple seasonalities are mentioned as evaluation concerns but not resolved.

## Definitions

- **Naive forecast** — the forecast that repeats the most recent observation; also called the persistence or no-change model.
- **Seasonal-naive forecast** — the forecast that repeats the observation from the same period one season earlier.
- **Scaled error** — an error divided by a scale estimate from the series, so values are comparable across series.
- **Data leakage** — use of information in training that would not have been available at the forecast origin.

## Key Equations

- `y_hat_{t+h} = y_t` — naive forecast for any horizon, using the last observed value.
- `MASE = mean(|e_t|) / mean(|y_t - y_{t-1}|)` — scaled error relative to the in-sample naive forecast.
- `sMAPE = (2/n) * sum(|F_t - A_t| / (|A_t| + |F_t|))` — symmetric percentage error in common use.

## Statistical Evidence

| Outcome | Metric | Value | CI | p | Locator |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Exchange-rate dataset, naive forecast | MSE | 0.817 | — | — | Sect. 3.1.1, p. 796 |
| Exchange-rate dataset, naive forecast | MAE | 0.669 | — | — | Sect. 3.1.1, p. 796 |
| Exchange-rate dataset, horizon 720 | MSE, naive forecast | 0.817 | — | — | Sect. 3.1.1, p. 797 |
| Exchange-rate dataset, horizon 720 | MAE, naive forecast | 0.694 | — | — | Sect. 3.1.1, p. 797 |
| Exchange-rate dataset, horizon 720 | MSE, FiLM as published | 0.727 | — | — | Sect. 3.1.1, p. 797 |
| Exchange-rate dataset, horizon 720 | MAE, FiLM as published | 0.669 | — | — | Sect. 3.1.1, p. 797 |
| Exchange-rate dataset, five reruns | MSE, FiLM | 1.100 to 1.491 | — | — | Table 2, p. 798 |
| Exchange-rate dataset, five reruns | MAE, FiLM | 0.798 to 0.940 | — | — | Table 2, p. 798 |

## Quotes

| Text | Locator | Module |
| :--- | :--- | :--- |
| "Arguably the simplest benchmark that is commonly employed in forecasting is the naive forecast ... that simply uses the last known observation as the forecast." | Sect. 3.1.1, p. 795 | sarima |
| "On series that have clear seasonal patterns, models should accordingly be benchmarked against the seasonal naive model as the most simplistic benchmark" | Sect. 3.1.2, p. 799 | sarima |
| "on series having values close to 0, MAPE gives excessively large values irrespective of the actual prediction" | Sect. 3.3, p. 802 | model_performance_evaluation |
| "The visual appeal of a generated forecast ... are not good criteria to judge forecasts." | Sect. 3.4, p. 802 | model_performance_evaluation |

## Remember This

- Compare against naive, and seasonal-naive when the series is seasonal.
- MAPE breaks on series containing values near zero.
- Rolling-origin naive forecasts look better than they are.
- Scale-dependent errors cannot compare series of different size.
- Test the difference between methods, do not rank one number.

## Cited Works

- Armstrong (2001) (forecasting principles) — the naive forecast's competitive record and the limits of squared loss [Sect. 3.1.1, p. 795].
- Makridakis and Hibon (2000) (M3 competition) — evidence that simple methods remain competitive [References, p. 826].
- Zhou et al. (2021) (Informer) — the long-sequence result the authors re-benchmark [Sect. 3.1.2, p. 799].
- Petropoulos (2022) and Kolassa (2020) (evaluation practice) — arguments against scoring one forecast with many measures [Sect. 3.3, p. 813].

---

Conversion: [Hewamalage et al., 2023_marked.md](../../literature/mds/Hewamalage et al., 2023_marked.md)
