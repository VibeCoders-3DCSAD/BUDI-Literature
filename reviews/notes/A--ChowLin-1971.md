---
paper_id: A--ChowLin-1971
first_author: Chow
year: 1971
title: "Best Linear Unbiased Interpolation, Distribution, and Extrapolation of Time Series by Related Series"
venue: "The Review of Economics and Statistics, 53(4), 372-375"
doi: 10.2307/1928739
type: journal-article
designation: algorithm
status: extracted
review_stream: study
modules: [model_development]
module_rationale:
  model_development: "Temporal disaggregation of an annual or quarterly series into a higher-frequency series, the step that converts aggregate data into a model-ready series (Section II, pp. 372-374)."
---

## Summary

The paper gives one regression-based solution to three related problems: interpolation (filling in missing within-period values of a stock), distribution (splitting a period's flow total across its sub-periods), and extrapolation (estimating values beyond the sample). The series of interest is modelled as a multiple regression on related series observed at the higher frequency, the lower-frequency observations are expressed as a linear aggregate of the higher-frequency ones, and the resulting generalized least squares estimator is best linear unbiased. Under the flow version the estimated sub-period values sum exactly to the observed quarterly totals. Because the residual covariance has to be assumed, the paper also sets out the two simplest cases, serially uncorrelated errors and first-order autoregressive errors.

## Problem and Motivation

Statistical agencies and researchers frequently observe a series quarterly but need monthly figures, or observe the annual total while an indicator series exists monthly. Friedman (1962) treated interpolation and extrapolation and noted that he had been unable to encompass them in one analysis, and the prevailing practice of regressing quarterly components on related series and applying the coefficients to monthly data gave no guarantee that the monthly estimates would add up to the observed quarterly totals. The paper supplies a single estimator that resolves all three problems and restores the adding-up property (Introduction, pp. 372-373).

## Method

**Design.** Econometric theory: derivation of a best linear unbiased estimator, with the covariance estimation problem treated separately.

**Sample.** No data; the paper is analytic. Its illustrative discussion is set in terms of n quarters and 3n months, that is, a quarterly-to-monthly expansion (Section II, p. 373).

**Context.** geography: not applicable; population: economic time series measured at two frequencies; setting: methodological derivation.

- The high-frequency series is assumed to follow a multiple regression on p related series, written `y = X beta + u` at the monthly level, with related series permitted to include leads, lags, trends and dummy variables, and with optional transformation such as logarithms (Section II, p. 373).
- A matrix C converts 3n monthly observations into n quarterly ones, with one form for interpolation of a stock and another for distribution of a flow; the quarterly observations then satisfy `y. = C X beta + C u` with covariance `V. = C V C'` (Eqs. 2-4, p. 373).
- The linear unbiased estimator is found by minimizing the trace of `cov(z_hat - z)` subject to unbiasedness, which yields the estimator `z_hat = X_z beta_hat + (V_z V.^-1) u_hat.` (Eqs. 9-14, p. 373).
- The estimator splits into a regression prediction for the target period and a correction that carries the estimated quarterly residuals to the sub-periods, with the correction weights set by the covariance between the target residuals and the observed ones (Eqs. 15-16, p. 373).
- Two covariance structures are worked out: serially uncorrelated monthly residuals, where `V = C C' sigma^2`, and first-order autoregressive residuals, where the autocovariance matrix is written out explicitly (Eqs. 19-20, p. 374).
- For the uncorrelated case the correction puts the whole quarterly residual in the first month for interpolation, and one third of it in each month for distribution (Section III, p. 374).

## Software

- Not reported. The computation is a generalized least squares solve.

## Key Findings

- The three problems share one estimator: `z_hat = X_z beta_hat + (V_z V.^-1) u_hat`, where the first term predicts from the related series and the second distributes the observed residual (Eq. 14, p. 373).
- For flows, the estimator reproduces the observed quarterly totals exactly, `C z_hat = y.`, which the earlier practice could not guarantee (Eq. 17, p. 374).
- Interpolation and distribution are the same estimation problem with different aggregation matrices; the paper argues the conventional distinction between them is unjustified from an estimation standpoint (Section II, p. 374).
- The estimator requires the covariance matrix of the monthly residuals; the paper shows that assuming serial independence or an AR(1) structure each gives a closed-form covariance for the quarterly data (Section III, p. 374).
- Under serial independence the residual correction is a simple allocation rule: the full quarterly residual to the first month when interpolating a stock, one third to each month when distributing a flow (Section III, p. 374).

## Key Figures and Tables

- Equation 2 (p. 373): the two aggregation matrices C for interpolation and distribution — the only difference between the two problems.
- Equations 13-14 (p. 373): the estimator and its two components.
- Equation 17 (p. 374): the adding-up result for flows.
- Equations 19-20 (p. 374): the AR(1) residual covariance and the resulting quarterly covariance.

## Limitations and Gaps

- The related series must be observed at the higher frequency and must be genuinely related to the target; the estimator inherits any misspecification of that regression, and the paper assumes the related series are fixed rather than stochastic.
- The result depends on a known residual covariance, which in practice is estimated; the paper treats only two simple structures and does not analyse the effect of estimating the covariance on the estimator's sampling properties.
- [unacknowledged] No empirical application or standard-error comparison is reported, so the gain over the naively regressed monthly estimates is demonstrated algebraically rather than measured.
- [unacknowledged] The temporal aggregation matrix assumes that the quarterly figure is the exact sum or the exact end-of-period value of the monthly series; measurement error in the quarterly totals is not modelled.
- [unacknowledged] Serial correlation beyond AR(1), and cross-correlation between related series, are not covered.

## Definitions

- **Interpolation** — estimating missing within-period values of a stock series from values observed at period boundaries.
- **Distribution** — splitting a period's observed flow total across its sub-periods so that the parts sum to the total.
- **Extrapolation** — estimating values beyond the sample period before the lower-frequency observation exists.
- **BLUE** — best linear unbiased estimator: minimum variance among linear unbiased estimators.

## Key Equations

- `y. = C X beta + C u`, `V. = C V C'` — the quarterly model implied by the monthly one (Eqs. 3-4).
- `z_hat = X_z beta_hat + (V_z V.^-1) u_hat` — the BLUE of the target values (Eq. 14).
- `V = C C' sigma^2` — the quarterly covariance under serially uncorrelated monthly residuals.

## Statistical Evidence

| Outcome | Metric | Value | CI | p | Locator |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Months per quarter in the derivation | count | 3 | — | — | Section II, p. 373 |
| Coverage of the unified estimator | problems | 3 | — | — | Introduction, p. 372 |
| Covariance structures treated in detail | cases | 2 | — | — | Section III, p. 374 |
| Share of a quarterly residual assigned to each month, distribution case | fraction | 1/3 | — | — | Section III, p. 374 |
| Columns of the aggregation matrix | columns | 3n | — | — | Eq. 2, p. 373 |

## Quotes

| Text | Locator | Module |
| :--- | :--- | :--- |
| "Given the value of a series of flows during each quarter for n quarters, and the value of a related series for each month, the problem of distribution is to estimate the first series for the 3n months - presumably the sum of the three monthly estimates for each quarter ought to equal the observed value for the quarter." | Introduction, p. 372 | model_development |
| "It has now appeared, as will be shown in this paper, that a unified treatment of the three problems can be obtained by using explicitly a regression model which has remained implicit in Friedman's analysis of the problem of interpolation." | Introduction, p. 372 | model_development |
| "As a consequence of best linear unbiasedness, our method of estimation does produce monthly estimates whose quarterly totals equal the observed" | Section II, p. 374 | model_development |
| "For distribution, the corresponding term assigns a third of the quarterly residual to each of the three months." | Section III, p. 374 | model_development |

## Remember This

- One regression estimator covers interpolation, distribution and extrapolation.
- The flow version adds up exactly to the observed quarterly totals.
- The estimator needs a residual covariance; the paper treats two simple cases.
- Under serial independence the residual is split evenly across the months.
- No empirical application: the gain is shown algebraically.

## Cited Works

- Friedman (1962) (theory) — the interpolation problem this paper unifies [Introduction, p. 372]
- Chang and Liu (method) — the quarterly-regression practice the paper improves on [Introduction, p. 372]
- Liu (method) — earlier monthly estimates of GNP components without an adding-up guarantee [Introduction, p. 372]

---

Conversion: [`Chow & Lin, 1971_marked.md`](../../literature/markdowns/Chow & Lin, 1971_marked.md)
