---
paper_id: I--Burgi-2025
first_author: Bürgi
year: 2025
title: "Assessing the accuracy of directional forecasts"
venue: "Applied Economics"
doi: 10.1080/00036846.2024.2393902
type: journal article
designation: international
status: extracted
review_stream: study
modules: [model_performance_evaluation]
module_rationale:
  model_performance_evaluation: "The paper reviews and extends tests of directional forecast accuracy, including the Pesaran–Timmermann test Chapter 3 uses to judge whether mean directional accuracy exceeds chance."
---

`I--Burgi-2025` — Bürgi (2025), *Applied Economics* (57(48), 7909–7920).

## Summary

Bürgi reviewed the tests available for judging directional forecasts and proposed two further tests: one that weights errors by the size of the missed movement, for settings where getting large changes wrong is the expensive failure, and one that corrects for serial dependence in small samples by treating it as stratified sampling. Simulations show the new small-sample test holds its size better than the Pesaran–Timmermann test of 2009 while keeping similar power. Applied to euro-dollar forecasts and to professional forecasters' GDP and inflation calls, the tests show predictive accuracy in some cases that a simple time-series rule still beats.

## Problem and Motivation

Point forecasts can be compared with the Diebold–Mariano framework, but directional forecasts had no equivalent general framework, only tests built for particular settings such as market timing. Two problems were unresolved: a test that reflects the cost of missing a large movement, and a test whose size is reliable when the sample is short and the forecast errors are serially dependent.

## Method

**Design.** Test development with Monte Carlo size and power simulations, followed by two applications to survey forecasts.
**Sample.** Simulations of 50 to 500 observations with 10,000 replications; 81 quarterly EUR/USD directional forecasts from the ifo World Economic Survey, Q2 1999 to Q2 2019; about 200 quarterly GDP and 110 CPI forecasts from the Philadelphia Fed Survey of Professional Forecasters, Q4 1968 to Q4 2019.
**Context.** Geography: Germany, the euro area, and the United States; population: professional forecasters; setting: survey-based macroeconomic and exchange-rate forecasting.

- Summarise the existing directional tests: the chi-squared test of independence, the Pesaran–Timmermann test of 1992 and its 2009 extension, Anatolyev and Gerko (2005), and Blaskowitz and Herwartz (2014).
- Introduce a squared-loss test that weights a correct direction by the magnitude of the movement, so that a forecast that misses large movements is penalised.
- Treat serial dependence as stratified sampling and apply the Cochran and Mantel–Haenszel results, giving a corrected contingency table and a logistic regression with a stratum dummy for each period.
- Compare the size and size-adjusted power of the tests in simulation, varying the transition probabilities, the serial dependence, and the number of observations.
- Apply the tests to the World Economic Survey exchange-rate forecasts by country, and to the Survey of Professional Forecasters point forecasts at horizons up to four quarters.
- Compare the forecasts with a simple time-series rule that repeats the previous direction.

## Software

- Not reported.

## Key Findings

- In the simulations the Pesaran–Timmermann 2009 test is oversized up to around 100 observations, the corrected contingency table up to around 50 to 75, and only the logistic regression test is not oversized at 50 observations.
- With no serial dependence the tests have almost the same power; the new tests differ mainly in holding their size in small samples.
- The squared-loss test separates cases where accuracy comes from getting large movements right from cases where it does not.
- For German EUR/USD forecasters most tests identify predictive accuracy at the 5% level, except the two corrected tests that are not oversized.
- Following those forecasts is profitable, but repeating the previous period's direction yields a higher profit, so the survey forecasts do not beat a simple time-series rule.
- For the Survey of Professional Forecasters, extreme values are not the main driver of predictive value up to two quarters ahead.

## Key Figures and Tables

- Table 3: simulation results under different loss functions → the magnitude-weighted tests have more power when large movements drive accuracy.
- Table 4: simulation results under serial dependence → at 50 observations with strong dependence, the Pesaran–Timmermann 2009 test rejects 0.564 of the time, the uncorrected chi-squared 0.511, and the logistic test 0.546.
- Table 5: p-values of seven tests for each country's exchange-rate forecasts → accuracy in most cases, but weaker under the corrected tests.
- Figure 1: rejection shares across significance thresholds → the corrected tests hold size across thresholds, the uncorrected one does not.

## Limitations and Gaps

- The exchange-rate application uses 81 quarterly observations and the survey forecasts are aggregated to country averages with ties broken by a coin toss, so the effective sample is small and the test's power is limited.
- The paper is explicit that no single test should stand alone, but it does not give a rule for combining them or an interpretation threshold for applied work.
- The simulations cover two-category and three-category tables with Markov dependence; other forms of dependence, such as heteroskedasticity or structural breaks, are not examined.

## Definitions

- **Directional accuracy** — the share of periods in which the sign of the forecast matches the sign of the realised change.
- **Size** — the probability of rejecting the null of no accuracy when it is true.
- **Power** — the probability of rejecting the null when the forecast does have accuracy.
- **Serial dependence** — correlation between consecutive forecast errors, which makes the effective sample smaller than the count of observations.

## Key Equations

- `S_n = sum_i (pi_ii) - sum_i (pi_i. * pi_.i)` — the difference between observed agreement and agreement expected under independence.
- `logit(Pr(y_t correct)) = beta_0 + beta_1 * x_t + stratum dummies` — logistic test with a dummy for each period to absorb serial dependence.

## Statistical Evidence

| Outcome | Metric | Value | CI | p | Locator |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Simulation, N = 50, no serial dependence, 5% level | rejection share, Pesaran–Timmermann 2009 | 0.060 | — | — | Table 4, p. 7915 |
| Simulation, N = 50, no serial dependence, 5% level | rejection share, corrected contingency table | 0.048 | — | — | Table 4, p. 7915 |
| Simulation, N = 50, no serial dependence, 5% level | rejection share, logistic regression | 0.048 | — | — | Table 4, p. 7915 |
| Simulation, N = 100, rho = 0.3, 5% level | rejection share, uncorrected chi-squared | 0.868 | — | — | Table 4, p. 7915 |
| Simulation, N = 100, rho = 0.3, 5% level | rejection share, Pesaran–Timmermann 2009 | 0.889 | — | — | Table 4, p. 7915 |
| Simulation, N = 100, rho = 0.3, 5% level | rejection share, logistic regression | 0.883 | — | — | Table 4, p. 7915 |

## Quotes

| Text | Locator | Module |
| :--- | :--- | :--- |
| "For directional predictions, a similar framework does not exist. Instead, there are a number of specialized tests available that are able to assess the accuracy for specific cases." | Sect. I, p. 7909 | model_performance_evaluation |
| "Rejecting the null of independence can be interpreted as the forecast being different from randomly guessing." | Sect. II, p. 7910 | model_performance_evaluation |
| "the Pesaran and Timmermann (1992) test has a higher variance in finite samples" | Sect. II, p. 7910 | model_performance_evaluation |
| "while following the predictions of German forecasters is profitable, just picking the same direction as last period will lead to a higher profit" | Sect. VI, p. 7916 | model_performance_evaluation |

## Remember This

- Directional tests check accuracy against random guessing, not against a naive rule.
- The 1992 test is oversized in small samples.
- A simple persistence rule can beat professional directional forecasts.
- Report more than one directional test before claiming accuracy.

## Cited Works

- Pesaran and Timmermann (1992) (benchmark test) — the test this paper extends and compares against [Sect. I, p. 7909].
- Pesaran and Timmermann (2009) (serial-dependence correction) — superseded in small samples by the logistic test here [Sect. I, p. 7909].
- Anatolyev and Gerko (2005) (magnitude-sensitive test) — the prior test for profitability of directional calls [Sect. I, p. 7909].
- Blaskowitz and Herwartz (2014) (bootstrap test) — less oversized but less powerful than the alternatives [Sect. I, p. 7909].

---

Conversion: [Bürgi, 2025_marked.md](../../literature/mds/Bürgi, 2025_marked.md)
