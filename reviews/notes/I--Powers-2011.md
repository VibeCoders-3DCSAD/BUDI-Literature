---
paper_id: I--Powers-2011
first_author: Powers
year: 2011
title: "Evaluation: From precision, recall and F-measure to ROC, informedness, markedness & correlation"
venue: "Journal of Machine Learning Technologies, 2(1), 37-63"
doi: Not reported
type: journal-article
designation: international
status: extracted
review_stream: study
modules: [model_performance_evaluation]
module_rationale:
  model_performance_evaluation: "The article defines, derives and demonstrates Recall, Precision, F-measure, Rand Accuracy, Kappa, Informedness, Markedness and Correlation as evaluation measures for a dichotomous predictor, with worked N = 100 contingency tables and Monte Carlo significance simulations (Table 2, pp. 49-50; Figs 2-7)."
---

# Evaluation: From precision, recall and F-measure to ROC, informedness, markedness & correlation

`I--Powers-2011` — Powers (2011), *Journal of Machine Learning Technologies, 2(1), 37-63*

## Summary

A methodological article that shows why Recall, Precision, F-measure and Rand Accuracy mislead: each is a function of Prevalence (the share of real positives) and Bias (the share of predicted positives), so a system can improve on all of them while its actual discrimination, measured by Informedness, gets worse. Powers recasts the measures as probabilities that a prediction is informed (Informedness) or that a condition is marked (Markedness), shows that their geometric product is the Matthews correlation, and works the algebra through two N = 100 contingency tables where Recall, Precision, F, G, Rand Accuracy and Kappa all move between examples in ways that do not follow the 19.85% to 20.00% change in Informedness. The article closes with significance statistics and Monte Carlo simulations of their behaviour.

## Problem and Motivation

Powers argues that Recall, Precision and F-measure are a poorly motivated way to evaluate machine learning results because they ignore correct handling of negative cases, propagate the marginal prevalences and biases, and take no account of chance-level performance (Introduction, p. 37). Receiver Operating Characteristics analysis, borrowed from signal processing, has the same gap on the precision side, since it ignores the Predicted Positive row (Introduction, p. 37). The paper therefore sets out to define measures that are debiased against Prevalence and Bias and to relate them to the classical measures (Introduction, p. 37).

## Method

**Design.** Analytical derivation of evaluation measures from a binary contingency table, illustrated with arithmetic examples and supported by Monte Carlo simulations of the associated significance statistics (Introduction, p. 37; Figs 2-7).
**Sample.** Two worked contingency tables with N = 100 each, plus simulations of 110 Monte Carlo runs over 11 stepped expected values for each figure (Table 2, pp. 49-50; Fig 2, p. 48).
**Context.** geography: not applicable; population: dichotomous predictions against a gold standard; setting: machine learning and information retrieval evaluation.

- Define the four-cell contingency table with counts and probabilities, using tp, fp, fn, tn and the margins rp, rn, pp, pn (Sect. The Binary Case, pp. 37-38; Table 1, p. 38).
- Express Recall as tp/rp and Precision as tp/pp, noting that each touches one margin only (Equations 1-2, p. 38).
- Show that Prevalence = rp = RP/N is a property of the population while Bias = pp = PP/N is under the modeller's control (Sect. Prevalence, Bias, Cost & Skew, p. 39).
- Expand Recall, Precision, F, G, Rand Accuracy and Kappa as functions of Informedness, Markedness, Prevalence and Bias (Sect. DeltaP, Informedness and Markedness, pp. 40-41).
- Define Informedness as the regression coefficient of the real condition on the prediction and Markedness as its reciprocal (Equations 17-18, p. 42).
- Show that the Matthews correlation equals the geometric mean of Informedness and Markedness (Equation 19, p. 42).
- Present two N = 100 contingency tables that differ in their margins and compute every measure on both (Table 2, pp. 49-50).
- Derive chi-square variants that reference the Bookmaker and Markedness forms and simulate their significance and confidence behaviour (Sects. Significance and Confidence; Figs 2-7).

## Software

- Matlab scripts for the Monte Carlo simulations, with one initialization bug acknowledged and corrected in a footnote (Footnote 3, p. 61).

## Key Findings

- num: In the first N = 100 table Recall is 82.35%, Precision 73.68% and Rand Accuracy 68.00%, with Informedness 19.85%, Markedness 23.68% and Correlation 21.68% (Table 2, p. 49).
- num: In the second N = 100 table Recall falls to 50.00% and Precision rises to 71.43%, Rand Accuracy falls to 58.00% and Kappa falls to 18.60%, while Informedness rises to 20.00% (Table 2, p. 50).
- num: The F-measure moves from 77.78% to 58.82% and the geometric mean from 77.90% to 59.76%, so both surface measures fall even though Informedness is slightly higher in the second table (Table 2, pp. 49-50).
- num: Neither of the two N = 100 contingencies reaches significance at the 0.05 level under chi-square, because Informedness and Markedness are too low at that sample size (Sect. Table 2 commentary, p. 50).
- The Fisher exact test does show significance at 0.05 for both tables, which Powers attributes to its hypergeometric assumption rather than to the data (Sect. Table 2 commentary, p. 50).
- Kappa is non-linear in Prevalence and Bias because of its denominator, unlike Informedness and Markedness which are linear (Sect. Table 2 commentary, p. 50).
- For a fixed relative gain in true positives above expectation, correlation is at a minimum when predictions and outcomes are both evenly distributed at Prevalence = Bias = 0.5, and Bookmaker and Markedness are individually minimal when Bias or Prevalence is 0.5 (Sect. Global Evenness, p. 51).

## Key Figures and Tables

- Table 1 (p. 38): systematic and traditional notation for the binary contingency table → tp, fp, fn, tn map to A, B, C, D.
- Table 2 (pp. 49-50): two N = 100 contingency tables with every measure computed → the surface measures rise while Informedness does not.
- Figure 1 (p. 46): illustration of ROC analysis → the curve and the chance line.
- Figure 2 (p. 48): accuracy of the traditional measures across 110 Monte Carlo simulations with 11 stepped expected values → the measure depends on the margin.
- Figure 4 (p. 56): chi-squared against degrees of freedom isocontours → the significance reference for the new statistics.
- Figure 5 (p. 57): significance and Cramer's V across the same simulation grid.
- Figure 7 (p. 63): illustration of significance and confidence → confidence intervals widen as Informedness approaches chance.

## Limitations and Gaps

- Informedness and Markedness are defined for a single fully specified classifier, so the article says nothing about how to compare systems across thresholds or how to choose a threshold with them, which is the use ROC analysis was developed for.
- The new chi-square family (chi-squared KB, KM, KBM and the X variants) is described by the author as developed heuristically with approximative sketch proofs, and no multi-class experiment compares them with the conventional chi-square or G-squared statistics.
- The empirical support is two N = 100 worked tables and Monte Carlo simulations on toy contingency structures, not evaluations on real classifier outputs, so the claim that the new measures track true system quality is argued rather than demonstrated on field data.
- The article treats Prevalence as a fixed property of the population and Bias as fully under the modeller's control, which does not hold for a learned system whose margins change with the training sample.
- The treatment is dichotomous throughout, and the extension to the multi-class case that the abstract promises is left to future work (Conclusions, p. 61).
- The two worked tables do not show the pattern the text claims: the second table has the higher Informedness (20.00% against 19.85%) while Recall, F, G, Rand Accuracy and Kappa all fall, so the illustration relies on the reader accepting the algebra rather than the printed example (Table 2, pp. 49-50).

## Definitions

- **Recall (Sensitivity, tpr)** — the proportion of real positive cases that are correctly predicted positive, tp/rp (Equation 1, p. 38).
- **Precision (Confidence, tpa)** — the proportion of predicted positive cases that are correctly real positives, tp/pp (Equation 2, p. 38).
- **Prevalence** — the share of positive cases in the population of interest, RP/N, not under the experimenter's control (Sect. Prevalence, Bias, Cost & Skew, p. 39).
- **Bias** — the tendency of the model to output positive labels, PP/N, under the experimenter's control (Sect. Prevalence, Bias, Cost & Skew, p. 39).
- **Informedness (Bookmaker, DeltaP')** — the probability that a prediction is informed in relation to the condition, versus chance (Definition 1, p. 40).
- **Markedness (DeltaP)** — the probability that a condition is marked by the predictor, versus chance (Definition 2, p. 40).

## Key Equations

- `Recall = TP/RP = A/(A+C)` — the true positive rate (Equation 1, p. 38).
- `Precision = TP/PP = A/(A+B)` — the positive predictive value (Equation 2, p. 38).
- `Informedness = A/(A+C) - B/(B+D)` — Recall plus Inverse Recall minus one (Equation 18, p. 42).
- `Markedness = A/(A+B) - C/(C+D)` — Precision plus Inverse Precision minus one (Equation 17, p. 42).
- `Correlation = ±sqrt(Informedness x Markedness)` — the Matthews correlation as a geometric mean (Equation 19, p. 42).

## Statistical Evidence

| Outcome | Metric | Value | CI | p | Locator |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Example 1, N = 100 | Recall | 82.35% | — | — | Table 2, p. 49 |
| Example 1, N = 100 | Precision | 73.68% | — | — | Table 2, p. 49 |
| Example 1, N = 100 | F-measure | 77.78% | — | — | Table 2, p. 49 |
| Example 1, N = 100 | Geometric mean of Recall and Precision | 77.90% | — | — | Table 2, p. 49 |
| Example 1, N = 100 | Rand Accuracy | 68.00% | — | — | Table 2, p. 49 |
| Example 1, N = 100 | Cohen Kappa | 21.26% | — | — | Table 2, p. 49 |
| Example 1, N = 100 | Informedness (Bookmaker) | 19.85% | — | — | Table 2, p. 49 |
| Example 1, N = 100 | Markedness | 23.68% | — | — | Table 2, p. 49 |
| Example 1, N = 100 | Correlation (Matthews) | 21.68% | — | — | Table 2, p. 49 |
| Example 2, N = 100 | Recall | 50.00% | — | — | Table 2, p. 50 |
| Example 2, N = 100 | Precision | 71.43% | — | — | Table 2, p. 50 |
| Example 2, N = 100 | F-measure | 58.82% | — | — | Table 2, p. 50 |
| Example 2, N = 100 | Rand Accuracy | 58.00% | — | — | Table 2, p. 50 |
| Example 2, N = 100 | Cohen Kappa | 18.60% | — | — | Table 2, p. 50 |
| Example 2, N = 100 | Informedness (Bookmaker) | 20.00% | — | — | Table 2, p. 50 |
| Example 2, N = 100 | Markedness | 19.70% | — | — | Table 2, p. 50 |
| Example 2, N = 100 | Correlation (Matthews) | 19.85% | — | — | Table 2, p. 50 |

## Quotes

| Text | Locator | Module |
| :--- | :--- | :--- |
| "Commonly used evaluation measures including Recall, Precision, F-Measure and Rand Accuracy are biased and should not be used without clear understanding of the biases, and corresponding identification of chance or base case levels of the statistic." | Abstract, p. 37 | model_performance_evaluation |
| "Recall relates only to the +R column and Precision only to the +P row. Neither of these takes into account the number of True Negatives." | Sect. The Binary Case, p. 38 | model_performance_evaluation |
| "Precision and Recall are thus biased by Prevalence and Bias, and variation of system parameters can make them rise or fall independently of Informedness and Markedness." | Sect. Table 2 commentary, p. 50 | model_performance_evaluation |
| "For the examples in Table 2 (for N=100) all the other measure rise, some quite considerably, but Bookmaker actually falls." | Sect. Table 2 commentary, p. 50 | model_performance_evaluation |
| "Informedness quantifies how informed a predictor is for the specified condition, and specifies the probability that a prediction is informed in relation to the condition (versus chance)." | Definition 1, p. 40 | model_performance_evaluation |
| "Markedness quantifies how marked a condition is for the specified predictor, and specifies the probability that a condition is marked by the predictor (versus chance)." | Definition 2, p. 40 | model_performance_evaluation |
| "Informedness is the probability that a punter is making an informed bet and is explained in terms of the proportion of the time the edge works out versus ends up being pure guesswork." | Sect. DeltaP, Informedness and Markedness, p. 40 | model_performance_evaluation |
| "Accuracy is similarly dependent on Prevalence and Bias" | Sect. Table 2 commentary, p. 50 | model_performance_evaluation |
| "The system of relationships we have discovered is amazingly elegant." | Conclusions, p. 61 | model_performance_evaluation |

## Remember This

- Recall, Precision, F and Rand Accuracy all depend on Prevalence and Bias.
- Informedness = Recall + Inverse Recall - 1; Markedness = Precision + Inverse Precision - 1.
- Correlation (Matthews) is the geometric mean of Informedness and Markedness.
- Table 2: surface measures rise while Informedness falls between the two tables.
- New chi-square variants rest on sketch proofs and toy simulations only.

---

Conversion: [`Powers, 2011_marked.md`](../../literature/markdowns/Powers, 2011_marked.md)
