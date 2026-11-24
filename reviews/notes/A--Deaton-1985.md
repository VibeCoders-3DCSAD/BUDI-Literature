---
paper_id: A--Deaton-1985
first_author: Deaton
year: 1985
title: "Panel Data from Time Series of Cross-Sections"
venue: "Journal of Econometrics, 30(1-2), 109-126"
doi: 10.1016/0304-4076(85)90134-4
type: journal-article
designation: algorithm
status: extracted
review_stream: study
modules: [model_development, data_collection]
module_rationale:
  model_development: "Construction of cohort means from repeated cross-sections and their use as pseudo-panel observations, with errors-in-variables estimators, which is how the FIES waves become a panel-like dataset for modelling (Sections 2-4, pp. 111-122)."
  data_collection: "Use of successive independent household surveys, the British Family Expenditure Survey and the Indian National Sample Survey, as the source of the cohort cells (Section 2, p. 111)."
---

## Summary

Where no genuine panel exists but the same survey is fielded every year with a fresh sample, cohorts can be tracked instead of individuals. A cohort is a group of fixed membership — the paper's example is everyone born in a given age band — whose members show up in each wave with a probability proportional to their number. Averaging each wave over the members of a cohort yields sample cohort means, which are consistent but error-ridden estimates of the unobservable population cohort means. Because the micro data that form each mean also give the sampling variances and covariances, the resulting pseudo-panel can be estimated by errors-in-variables methods: in the levels case with a known or estimated error covariance, in the differenced case with an MA(1) error structure. The constructed panel is immune to attrition and can be extended over long periods.

## Problem and Motivation

Panel data are scarce outside a few countries; even in the United States there is little panel information on the details of consumer expenditure. Many countries, by contrast, run large repeated cross-sections: the British Family Expenditure Survey surveys some 7000 households annually, and India's National Sample Survey Office has run about twenty nationwide household expenditure surveys. Cross-section estimates and time-series estimates of the same elasticity disagree — the Kuznets contradiction, with expenditure elasticities further from unity in cross-sections than in aggregate series — and part of that gap is the absence of individual controls. Tracking cohorts recovers those controls without a panel (Section 2, pp. 111-112).

## Method

**Design.** Econometric theory: cohort aggregation of a micro model, then errors-in-variables estimation of the aggregated model, in levels and in first differences, with and without fixed effects.

**Sample.** No estimation on data. The motivating surveys are the British Family Expenditure Survey, about 7000 households a year, and about twenty Indian National Sample Surveys; no cohort cell counts are reported (Section 2, p. 111).

**Context.** geography: United Kingdom and India, with the United States as the contrast case; population: households in repeated cross-sections; setting: methodological development for consumer demand analysis.

- Cohorts are groups of fixed membership trackable across waves; age bands are the obvious construction, and the band can be broad or narrow (Abstract, p. 109; Section 2, p. 111).
- Corresponding to a micro relationship linear in parameters there is a cohort-level relationship of the same form with cohort means replacing individual observations, and additive individual fixed effects become additive cohort fixed effects (Abstract, p. 109; Section 2, p. 113).
- The cohort model is estimated on sample means, which carry sampling error in every variable except the dummies, so the model is effectively errors-in-variables (Section 2, p. 113).
- The micro data supply the sampling variances and covariances of the sample means, which identify the measurement-error covariance needed by the estimator (Section 2, p. 113; Section 3, p. 117).
- In the levels case the estimator is `beta_hat = (M_xx - Sigma)^-1 (m_xy - sigma)`, consistent as the number of periods grows, and a feasible version replaces the error moments with their sample counterparts (Eqs. 22-24, p. 117).
- Cohorts of unequal size require weighting each observation by the square root of the cohort size (Section 3, p. 117).
- In the differenced case the measurement errors acquire an MA(1) structure relative to the true first differences, and the appropriate estimators and variance formulae are derived for that structure (Section 4, p. 122).
- Instrumental variables are available when explanatory variables are correlated with the error, for example lagged cohort wages or prices drawn from an earlier survey, so that measurement errors are uncorrelated with the instruments (Section 3, p. 121).
- Cohorts should be internally homogeneous and mutually distinct to minimise the errors-in-variables problem; trial cohorts can be used to gauge the effect of combining or splitting them (Section 3, p. 121).

## Software

- Not reported.

## Key Findings

- Repeated independent cross-sections can substitute for a panel if the unit of observation is a cohort rather than a household (Abstract, p. 109).
- Sample cohort means are consistent but error-ridden, so consistent estimation requires errors-in-variables methods rather than ordinary least squares on the means (Abstract, p. 109; Section 2, p. 113).
- The error covariance can be estimated from the same micro data, and pooling all periods makes that estimate more precise than the cohort means themselves (Section 3, p. 117).
- Pseudo-panels are immune to attrition bias and can be extended for long time periods, unlike genuine panels (Abstract, p. 109).
- There is evidence that errors-in-variables problems may be as severe for genuine panel data, and in a constructed panel the problem is at least controllable (Abstract, p. 109).
- Cohort size is a dial between micro and macro: the all-inclusive cohort reproduces the aggregate time-series model, which allows the micro-macro contradiction to be traced (Section 2, p. 113).
- Differencing, needed in the life-cycle model under uncertainty, changes the measurement-error structure to MA(1) and requires its own estimators (Section 4, p. 122).

## Key Figures and Tables

- Equation 5 (p. 113): the cohort-averaged budget-share model, the object estimated on pseudo-panel data.
- Equations 22-24 (p. 117): the levels estimator with known and with estimated measurement-error moments.
- Equation 43 (p. 121): the instrumental-variable estimator for the case of correlated measurement errors.

## Limitations and Gaps

- The method requires cohorts whose membership is fixed and identifiable in every wave, so it cannot follow households that change cohort-defining characteristics, and it estimates cohort behaviour rather than individual behaviour.
- Identification depends on the measurement-error covariance, which is estimated; the paper derives large-sample formulae and does not examine small-sample behaviour.
- [unacknowledged] No empirical application is reported, so the size of the errors-in-variables correction in real survey data is not demonstrated.
- [unacknowledged] Within-cohort heterogeneity is assumed away: the cohort model is exact for cohort means, so any distributional change inside a cohort is absorbed into the error.
- [unacknowledged] Survey design effects such as clustering and stratification are not modelled in the sampling variances.
- [unacknowledged] Cohorts large enough for the asymptotics may be too coarse to identify the behaviour of interest, and the paper gives guidance rather than a rule for the trade-off.

## Definitions

- **Cohort** — a group of fixed membership whose members can be identified as they appear in successive surveys.
- **Pseudo-panel** — a time series of cohort means constructed from repeated cross-sections.
- **Errors in variables** — estimation when regressors are measured with sampling error, requiring correction for inconsistency.

## Key Equations

- `w*_ct = alpha_i + beta_i (log x_ct)* + sum gamma_ij a*_jct + e*_ct` — the cohort-averaged model (Eq. 5).
- `beta_hat = (M_xx - Sigma)^-1 (m_xy - sigma)` — levels errors-in-variables estimator (Eq. 22).
- `beta_hat_IV` — instrumental-variable estimator for correlated measurement error (Eq. 43).

## Statistical Evidence

| Outcome | Metric | Value | CI | p | Locator |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Households surveyed annually by the British FES | households | 7000 | — | — | Section 2, p. 111 |
| Nationwide Indian household expenditure surveys | surveys | 20 | — | — | Section 2, p. 111 |
| Age-band width illustrated for cohort construction | years | 5 | — | — | Section 3, p. 121 |
| Narrower age-band width illustrated | years | 1 | — | — | Section 3, p. 121 |
| Decay rate of the sample variance of the error moments | rate | (T n_c)^-1 | — | — | Section 3, p. 117 |

## Quotes

| Text | Locator | Module |
| :--- | :--- | :--- |
| "A 'cohort' is defined as a group with fixed membership, individuals of which can be identified as they show up in the surveys." | Abstract, p. 109 | data_collection |
| "Such data are immune to attrition bias and can be extended for long time periods." | Abstract, p. 109 | model_development |
| "It is therefore possible to use errors-in-variable estimators to estimate consistently the population relationships." | Section 1, p. 110 | model_development |
| "the British Family Expenditure Survey is in continuous operation and surveys some 7000 households annually" | Section 2, p. 111 | data_collection |
| "selection of cohort size allows us to move by degrees from micro to macro data" | Section 2, p. 113 | model_development |
| "the construction of cohorts with members that are distinct from one another and internally homogeneous will minimize the errors in variable problem and enhance precision" | Section 3, p. 121 | model_development |

## Remember This

- Cohorts, not households, are the unit that survives repeated cross-sections.
- Sample cohort means are consistent but noisy, so errors-in-variables estimation is mandatory.
- The micro data supply the error covariance; pooling over periods sharpens it.
- Cohort width trades micro detail against sampling precision.
- No empirical application: the correction is derived, not measured.

## Cited Works

- Fuller (1975, 1981) (method) — the errors-in-variables formulae reproduced here in the cohort context [Section 3, p. 117]
- Deaton and Muellbauer (1980) (theory) — aggregation of the Engel curve used in the example [Section 2, p. 112]
- Browning, Deaton and Irish (1985) (model) — the life-cycle model whose cohort version motivates differencing [Section 2, p. 114]
- Kuznets (1962) (evidence) — the cross-section versus time-series elasticity contradiction [Section 2, p. 112]

---

Conversion: [`Deaton, 1985_marked.md`](../../literature/markdowns/Deaton, 1985_marked.md)
