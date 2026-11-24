---
paper_id: A--Arumugam-2023
first_author: Arumugam
year: 2023
title: "Time Series Modeling and Forecasting Using Autoregressive Integrated Moving Average and Seasonal Autoregressive Integrated Moving Average Models"
venue: "Instrumentation Mesure Métrologie"
doi: 10.18280/i2m.220404
type: journal article
designation: algorithm
status: extracted
review_stream: study
modules: [sarima, model_performance_evaluation]
module_rationale:
  sarima: "The paper fits and compares ARIMA and SARIMA models on six time series and reports the model selection procedure, making it a direct source for SARIMA specification and use."
  model_performance_evaluation: "It reports MSE, RMSE, MAPE, a bias measure, and Theil's U for every fitted model, and defines Theil's U as the comparison against the naive forecast that Chapter 3 uses."
---

`A--Arumugam-2023` — Arumugam and Natarajan (2023), *Instrumentation Mesure Métrologie* (22(4), 161–168).

## Summary

Arumugam and Natarajan fitted ARIMA and SARIMA models to six time series from different domains and compared them on five error measures, including Theil's U. SARIMA produced lower errors than ARIMA on every dataset they tabulated, and Theil's U values of 0.210 to 0.341 for SARIMA against 0.260 to 0.437 for ARIMA, all below one, so both model families beat the naive forecast and the seasonal form does better.

## Problem and Motivation

Time-series modelling has three recurring difficulties: whether the series is stationary, how many parameters to keep, and how to avoid overfitting. Applied studies often select a model without stating these choices, and compare models without a naive baseline, so the reported accuracy cannot be read as evidence that the model adds anything. The paper sets out a repeatable selection and evaluation procedure and applies it across domains.

## Method

**Design.** Comparative empirical study of ARIMA and SARIMA on six continuous-sequence datasets, with a stated model-selection procedure.
**Sample.** Six real datasets, of which four are reported in the results table: sales, temperature, stock prices, and energy consumption.
**Context.** Geography: not reported; population: not reported; setting: applied forecasting across business and engineering domains.

- Select six continuous-sequence datasets covering different domains, and check their stationarity with the augmented Dickey–Fuller test and by inspection of the series plot.
- Preprocess the series for missing values and transform where the variance is unstable.
- Fit candidate ARIMA and SARIMA models, comparing orders on the autocorrelation and partial autocorrelation functions.
- Select the most parsimonious model that is stationary and not overfitted.
- Evaluate every fitted model on MSE, MAPE, RMSE, a bias measure the authors call Frantic, and Theil's U.
- Forecast the held-out period and compare the forecast plot against the actual series.

## Software

- Not reported.

## Key Findings

- SARIMA has lower MSE and RMSE than ARIMA on all four datasets reported in Table 1.
- On the sales dataset SARIMA attains an MSE of 0.018 and an RMSE of 0.134 against 0.025 and 0.158 for ARIMA.
- On the energy dataset SARIMA attains a MAPE of 3.92% and an RMSE of 0.118 against 4.57% and 0.138 for ARIMA.
- Theil's U ranges from 0.210 to 0.341 for SARIMA and from 0.260 to 0.437 for ARIMA, all below one, which the authors read as both models beating the naive forecast.
- The Frantic values are negative for every model, from −0.015 to −0.065, which the authors interpret as a slight tendency to overestimate.
- The authors conclude that the seasonal form is preferable where the data show a seasonal pattern, and that parsimony and stationarity testing keep the models from overfitting.

## Key Figures and Tables

- Table 1: evaluation measures for ARIMA and SARIMA across four datasets → SARIMA lower on MSE, MAPE, and RMSE in every row.
- Figure 2: comparison plots of ARIMA and SARIMA fits → the fitted series tracks the actual series closely in both cases.

## Limitations and Gaps

- Only four of the six datasets appear in the results table, and no confidence intervals or significance tests are reported, so the differences between ARIMA and SARIMA are stated without a test of whether they are distinguishable from noise.
- Theil's U is defined in the methods section with a formula that does not match the standard U2 statistic, and the paper does not give the naive forecasts it compares against, so the values cannot be reproduced from the paper alone.
- The conversion of this PDF misaligns Table 1's columns; the values recorded in this note were read from the printed table on page 6 of the PDF, not from the converted table.

## Definitions

- **ARIMA** — an autoregressive integrated moving average model for a series made stationary by differencing.
- **SARIMA** — an ARIMA model with an additional seasonal autoregressive, differencing, and moving average structure at a stated seasonal period.
- **Theil's U-statistic** — in this paper, a measure of forecast error relative to a naive forecast, where a lower value indicates better relative accuracy.
- **Frantic** — the mean of the relative error, used here as a signed measure of forecast bias.

## Key Equations

- `MAPE = (1/n) * sum(|(y - y_hat)/y|) * 100` — mean absolute percentage error.
- `RMSE = sqrt((1/n) * sum((y - y_hat)^2))` — root mean squared error.
- `Theil's U = sqrt((1/n)*sum((y-y_hat)^2)) / sqrt((1/n)*sum(y^2))` — as printed, in the form the paper calls Theil's U.

## Statistical Evidence

| Outcome | Metric | Value | CI | p | Locator |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Sales dataset, ARIMA | MSE | 0.025 | — | — | Table 1, p. 6 |
| Sales dataset, SARIMA | MSE | 0.018 | — | — | Table 1, p. 6 |
| Sales dataset, ARIMA | Theil's U | 0.354 | — | — | Table 1, p. 6 |
| Sales dataset, SARIMA | Theil's U | 0.254 | — | — | Table 1, p. 6 |
| Energy dataset, ARIMA | MAPE | 4.57% | — | — | Table 1, p. 6 |
| Energy dataset, SARIMA | MAPE | 3.92% | — | — | Table 1, p. 6 |
| Energy dataset, ARIMA | Theil's U | 0.260 | — | — | Table 1, p. 6 |
| Energy dataset, SARIMA | Theil's U | 0.210 | — | — | Table 1, p. 6 |
| Temperature dataset, SARIMA | MAPE | 5.62% | — | — | Table 1, p. 6 |
| Stock prices dataset, SARIMA | MAPE | 7.32% | — | — | Table 1, p. 6 |

## Quotes

| Text | Locator | Module |
| :--- | :--- | :--- |
| "Theil's U-statistics provides a measure of forecast accuracy relative to a naive forecast model. Lower values of Theil's U-statistics indicate better forecast accuracy." | Sect. 4, p. 6 | model_performance_evaluation |
| "The most parsimonious ARIMA or SARIMA model was selected for each dataset" | Abstract, p. 1 | sarima |
| "Negative values of the Frantic measure suggest an overestimation of the time series" | Sect. 4, p. 6 | model_performance_evaluation |

## Remember This

- SARIMA beat ARIMA on all four datasets reported.
- Theil's U below one means the model beats the naive forecast.
- Theil's U values for SARIMA ran from 0.210 to 0.341.
- Model selection checked stationarity, parsimony, and overfitting.

## Cited Works

- Hyndman (2014) (measuring forecast accuracy) — the reference behind the error-measure set, and the only methodological citation in the paper [ref. 1, p. 167].

The paper uses Theil's U and the augmented Dickey–Fuller test without citing their originals, so neither Theil (1966) nor Dickey and Fuller (1979) appears in its reference list. For the Theil definition, cite Theil (1966) from this corpus' wider list, not this paper.

---

Conversion: [Arumugam & Natarajan, 2023_marked.md](../../literature/mds/Arumugam & Natarajan, 2023_marked.md)
