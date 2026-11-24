---
paper_id: I--PesaranTimmermann-1992
first_author: Pesaran
year: 1992
title: "A simple nonparametric test of predictive performance"
venue: "Journal of Business & Economic Statistics"
doi: 10.1080/07350015.1992.10509922
type: journal article
designation: international
status: extracted
review_stream: literature
modules: [model_performance_evaluation]
module_rationale:
  model_performance_evaluation: "The paper derives a distribution-free test of whether forecasts predict the direction of change better than chance, which is the significance test Chapter 3 applies to mean directional accuracy."
---

`I--PesaranTimmermann-1992` — Pesaran and Timmermann (1992), *Journal of Business & Economic Statistics* (10(4), 461–465).

## Summary

Pesaran and Timmermann developed a distribution-free test of whether a forecast predicts the direction of change in a variable more often than independent guessing would. The test compares the observed proportion of correctly predicted directions with the proportion expected if forecasts and outcomes were independent, standardises the difference, and refers it to the standard normal distribution; it extends from the two-by-two case to any number of ordered categories.

## Problem and Motivation

Forecasters are often judged on whether they call the direction of change, not on the size of the error. Existing tests required the forecast distribution or treated the two-by-two case as a general test of independence, which does not answer the directional question. The setting also arises with qualitative survey data, where only "up", "same", and "down" are observed and no quantitative forecast exists.

## Method

**Design.** Econometric derivation of a test statistic, with two empirical applications.
**Sample.** CBI Industrial Trends Surveys, 1959(1) to 1985(4); INSEE French manufacturing demand survey for January, March, June, and October 1985.
**Context.** Geography: United Kingdom and France; population: manufacturing firms and their price and demand expectations; setting: survey-based expectation data.

- Define indicator variables for a correct directional prediction and build the two-by-two contingency table of realised against predicted directions.
- Let P be the observed proportion of correct predictions and P* the proportion expected under independence, estimated from the marginal frequencies.
- Base the test on S_n = P − P*, a Hausman-type difference between the observed proportion and its expectation under the null.
- Derive the asymptotic variance of S_n and standardise it, so that the statistic is asymptotically standard normal under the null of no predictive accuracy.
- Extend the statistic to an m-by-m contingency table for more than two categories, where the null is a weaker predictive-failure hypothesis rather than full independence.
- Compare the test's local power with the chi-squared goodness-of-fit test in an appendix.

## Software

- Not reported.

## Key Findings

- The test rejects the null when the observed directional hit rate differs from the rate implied by independent guessing, and it needs only the signs of the forecast and the outcome.
- In the CBI application the statistic is 5.44, well above the 95% critical value, so survey price expectations carry predictive power for the direction of price change.
- The squared statistic, 29.6, is close to the chi-squared goodness-of-fit value of 29.3, consistent with the two tests being asymptotically equivalent in the two-by-two case.
- In the INSEE three-category application the predictive-failure statistics for the four survey months are 285.6, 194.6, 182.8, and 175.6, against a 5% critical value of 3.84, and the chi-squared values are 410.7, 254.1, 276.1, and 294.5 against 9.49.
- For more than two categories the predictive-failure and independence hypotheses diverge, so the chi-squared test is generally conservative as a test of predictive performance.
- The statistic measures association between expected and realised changes and does not test the rationality of expectations.

## Key Figures and Tables

- Table 1: contingency table of actual against expected demand changes, INSEE, January 1985 → the three-category layout the general statistic operates on.
- Table 2: predictive-failure and goodness-of-fit statistics for four 1985 survey months → both reject independence, with the statistic exceeding its critical value by two orders of magnitude.

## Limitations and Gaps

- The derivation assumes the probability of directional change is time-invariant and neither zero nor one, and the paper warns that the test says nothing about the rationality of the expectations it evaluates.
- Both applications reject the null so decisively that they do not discriminate between the competing tests; the authors say they would have preferred a less clear-cut application.
- The test uses only the signs of the forecast and outcome, so it ignores the size of a correct or incorrect call, which matters when large misses are more costly than small ones.

## Definitions

- **Directional accuracy** — the proportion of periods in which the sign of the forecast matches the sign of the realised change.
- **Predictive failure** — the null hypothesis that forecasts and outcomes are independent, so the forecast has no directional information.
- **S_n** — the difference between the observed proportion of correct directional predictions and the proportion expected under independence.

## Key Equations

- `S_n = P - P*` — observed directional hit rate minus its expectation under independence.
- `S_n = sqrt(n) * S_n / sqrt(var(S_n)) -> N(0,1)` — standardised statistic referred to the normal distribution.

## Statistical Evidence

| Outcome | Metric | Value | CI | p | Locator |
| :--- | :--- | :--- | :--- | :--- | :--- |
| CBI price expectations, 1959(1)–1985(4) | predictive-failure statistic S_n | 5.44 | — | < 0.05 | Sect. 3, p. 464 |
| CBI price expectations, 1959(1)–1985(4) | squared statistic | 29.6 | — | — | Sect. 3, p. 464 |
| CBI price expectations, 1959(1)–1985(4) | chi-squared goodness of fit | 29.3 | — | — | Sect. 3, p. 464 |
| INSEE demand expectations, January 1985 | predictive-failure statistic | 285.6 | — | < 0.05 | Table 2, p. 464 |
| INSEE demand expectations, January 1985 | chi-squared statistic | 410.7 | — | < 0.05 | Table 2, p. 464 |

## Quotes

| Text | Locator | Module |
| :--- | :--- | :--- |
| "This article develops a distribution-free procedure for testing the accuracy of forecasts when the focus of the analysis is on the correct prediction of the direction of change" | Abstract, p. 461 | model_performance_evaluation |
| "the test does not require quantitative information on y and uses only information on the signs of y_t and x_t" | Sect. 1, p. 461 | model_performance_evaluation |
| "it is possible to imagine cases in which the rational-expectations hypothesis is not rejected, and yet expectations have little predictive power" | Sect. 3, p. 464 | model_performance_evaluation |

## Remember This

- The test asks whether directional hit rate exceeds independent guessing.
- It needs only the signs of forecast and outcome.
- The statistic is asymptotically standard normal under the null.
- It can be extended from two to any number of categories.

## Cited Works

- Henriksson and Merton (1981) (market-timing test) — earlier test that assumes known row and column frequencies [Sect. 2, p. 462].
- Hausman (1978) (specification test result) — supplies the variance comparison the statistic relies on [Sect. 1, p. 462].
- Pesaran (1987) (survey expectations review) — describes the CBI and INSEE survey instruments [Sect. 3, p. 463].

---

Conversion: [Pesaran & Timmermann, 1992_marked.md](../../literature/mds/Pesaran & Timmermann, 1992_marked.md)
