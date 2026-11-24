---
paper_id: A--Denton-1971
first_author: Denton
year: 1971
title: "Adjustment of Monthly or Quarterly Series to Annual Totals: An Approach Based on Quadratic Minimization"
venue: "Journal of the American Statistical Association, 66(333), 99-102"
doi: 10.1080/01621459.1971.10482227
type: journal-article
designation: algorithm
status: extracted
review_stream: study
modules: [model_development]
module_rationale:
  model_development: "Benchmarking a higher-frequency series to independent annual totals by constrained quadratic minimisation, the adjustment step that makes aggregate and survey series comparable before modelling (Sections 2-3, pp. 99-100)."
---

## Summary

Monthly or quarterly values from one source often have to be reconciled with annual totals from another. Distributing each year's discrepancy equally or pro rata introduces an artificial step between the last period of one year and the first of the next. Denton poses the reconciliation as a constrained quadratic minimisation: choose the adjusted series to minimise a quadratic penalty in the differences between the revised and unrevised values, subject to the annual totals being met exactly. The solution is the original series plus a linear combination of the annual discrepancies. Penalising first rather than zero-order differences keeps the intra-year movements of the original series intact, and a triangular structure of the difference matrix lets the large matrix be inverted analytically.

## Problem and Motivation

Two sources of a series disagree at different frequencies: a survey of large establishments gives intra-annual movement, a complete enumeration gives the annual total. A naive pro-rata distribution of the discrepancy removes the disagreement but creates a discontinuity at the year boundary whenever the discrepancies are not uniform from year to year. The paper sets out to adjust the higher-frequency series with the least distortion of its period-to-period movement while matching the annual figures exactly (Introduction, pp. 99-100).

## Method

**Design.** Constrained optimisation: a Lagrangian problem whose solution is stated in closed form, with a set of specific penalty functions and a worked numerical example.

**Sample.** No sample data. The illustrative example adjusts an artificial quarterly series of 5 years, 20 values in all, to 5 artificial annual totals (Section 6, p. 101).

**Context.** geography: not applicable; population: official economic time series; setting: methodological derivation with a synthetic illustration.

- The problem is written as minimising a penalty `p(x, z)` subject to the annual constraints, where `z` is the original and `x` the adjusted vector, with the constraints collected in `B' x = y` for the annual totals `y` (Section 2, p. 99).
- Penalty functions are restricted to the quadratic form `(x - z)' A (x - z)` with `A` a symmetric nonsingular matrix to be specified (Section 2, p. 99).
- Solving the Lagrangian gives `x = z + C r` with `C = A^-1 B (B' A^-1 B)^-1` and `r = y - B' z` the vector of annual discrepancies (Section 2, p. 100).
- Taking `A` as the identity minimises squared simple deviations and distributes each year's discrepancy equally across the k periods, producing the spurious step; the paper calls this specification likely to be a bad one (Section 3, p. 100).
- Taking `A = D'D` for the backward difference operator penalises changes in the first differences, and higher-order forms are obtained by applying `D` repeatedly (Section 3, p. 100).
- For `A = D'D` the inverse is available analytically, `(D'D)^-1 = R'R` with `R` upper triangular of ones, so the only matrix inverted is the m x m `B' A^-1 B` (Section 3, p. 100).
- The procedure generalises the Boot-Feibes-Lisman approach to creating a series from annual data: with a constant original series the first- and second-difference penalties reduce to theirs (Section 4, pp. 100-101).
- Alternative specifications are offered: proportionate rather than arithmetic differences, which shifts the adjustment burden toward larger values and makes the adjustment coefficients depend on the data, and forward rather than backward differences (Section 5, p. 101).

## Software

- Not reported. The paper notes only that the triangular structure removes the need to invert the large matrix.

## Key Findings

- The adjusted series is the original plus a linear combination of the annual discrepancies, `x = z + C r`, so no information beyond the discrepancies and the chosen penalty enters the adjustment (Section 2, p. 100).
- The choice of `A` is the whole modelling decision: `A = I` gives an equal split and a step at the year boundary, while `A = D'D` preserves the intra-year movement (Section 3, p. 100).
- Computational cost is controlled by the algebra rather than by the size of the series: for 25 years of monthly data the matrix `A` would be 300 x 300, but only a 25 x 25 matrix has to be inverted (Section 3, p. 100).
- Creating a series from annual totals is the special case of the adjustment problem in which the original series is constant (Section 4, p. 100).
- The adjustment coefficients under the arithmetic penalties do not depend on the values of the series being adjusted, which the proportionate-difference variant gives up (Section 5, p. 101).

## Key Figures and Tables

- Table 1 (p. 101): an artificial quarterly series of 5 years adjusted to annual totals of 500, 400, 300, 400 and 500, shown for several penalty specifications (zero-, first-, second- and third-order differences, and proportional).
- Equation 2.1 (p. 99) and its solution (p. 100): the Lagrangian and the closed-form `x = z + C r`.

## Limitations and Gaps

- The choice of penalty function is left to the analyst and no criterion is given for selecting among the specifications; the differences between the columns of the example are shown but not ranked.
- [unacknowledged] The annual totals are treated as exact. Measurement error in the benchmark, which is the usual reason the two sources disagree, is not modelled.
- [unacknowledged] No empirical application beyond the artificial example, so the practical size of the distortion avoided is not quantified.
- [unacknowledged] Seasonality is not addressed; the artificial example has a fixed seasonal pattern by construction, so the interaction between adjustment and seasonal structure is untested.
- [unacknowledged] Uncertainty in the adjusted values is not derived; no standard errors accompany the reconciled series.
- [unacknowledged] Only a single series is adjusted; simultaneous reconciliation of several related series with adding-up constraints across them is not treated.

## Definitions

- **Benchmarking / adjustment** — reconciling a higher-frequency series to independent lower-frequency totals.
- **Penalty function** — the quadratic measure of distortion between original and adjusted series that the procedure minimises.
- **Discrepancy vector r** — the difference between the independent annual totals and the annual sums of the original series.

## Key Equations

- `min (x - z)' A (x - z)` subject to `B' x = y` — the adjustment problem.
- `x = z + A^-1 B (B' A^-1 B)^-1 (y - B' z)` — the closed-form solution.
- `A = D'D`, `(D'D)^-1 = R'R` — first-difference penalty and its triangular inverse.

## Statistical Evidence

| Outcome | Metric | Value | CI | p | Locator |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Periods per year in the formulation | count | 4 | — | — | Section 2, p. 99 |
| Years in the illustrative series | count | 5 | — | — | Section 6, p. 101 |
| Annual sum of the artificial original series | total | 400 | — | — | Section 6, p. 102 |
| Matrix inverted in the 25-year monthly case | dimension | 25 | — | — | Section 3, p. 100 |
| Full penalty matrix avoided in the 25-year monthly case | dimension | 300 | — | — | Section 3, p. 100 |
| First-quarter value of the artificial series | value | 50 | — | — | Table 1, p. 101 |

## Quotes

| Text | Locator | Module |
| :--- | :--- | :--- |
| "The purpose of the present article is to pose the adjustment problem as one of constrained quadratic minimization and to suggest some specific procedures which avoid the difficulty just noted." | Introduction, p. 99 | model_development |
| "A more appealing possibility is to employ a penalty function based on the differences between the first differences of the original and adjusted series" | Section 3, p. 100 | model_development |
| "Clearly, A = I is likely to be a bad specification." | Section 3, p. 100 | model_development |
| "This makes it unnecessary to invert A, which is an n X n matrix and may be very large." | Section 3, p. 100 | model_development |

## Remember This

- Reconciliation as constrained quadratic minimisation: minimise distortion, meet annual totals exactly.
- The penalty on first differences is what prevents a step at the year boundary.
- The adjusted series is the original plus a weighted share of the annual discrepancies.
- Triangular inverse keeps the computation small: 25 x 25 rather than 300 x 300.
- Annual totals are assumed exact and no uncertainty is reported for the adjusted values.

## Cited Works

- Boot, Feibes and Lisman (1967) (method) — creating quarterly figures from annual data, the special case recovered here [Section 4, p. 100]
- Bassie (1939) (method) — an earlier interpolation approach to the same problem [Introduction, p. 99, note 1]
- Friedman (1962) (theory) — interpolation of a series by related series, a related but different problem [Introduction, p. 99, note 1]

---

Conversion: [`Denton, 1971_marked.md`](../../literature/markdowns/Denton, 1971_marked.md)
