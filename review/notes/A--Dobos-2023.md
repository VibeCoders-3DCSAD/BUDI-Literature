---
paper_id: A--Dobos-2023
first_author: Dobos
year: 2023
title: "A comparative study of anomaly detection methods for gross error detection problems"
venue: "Computers & Chemical Engineering"
doi: 10.1016/j.compchemeng.2023.108263
type: journal article
designation: algorithm
status: extracted
review_stream: study
modules: [interquartile_range, model_performance_evaluation]
module_rationale:
  interquartile_range: "The paper treats the interquartile-range rule as one of five statistical detectors and reports its precision on every test system, making it the comparison the IQR method in BUDGIE is placed against."
  model_performance_evaluation: "It evaluates every detector on accuracy, precision, recall, and F1, and defines those measures on an explicit confusion matrix, which is the reporting scheme Chapter 3 uses for the IQR test."
---

`A--Dobos-2023` — Dobos, Nguyen, Dang, Wilson, Corbett, McCall, and Stockton (2023), *Computers & Chemical Engineering* (175, 108263).

## Summary

Dobos and colleagues benchmarked nineteen unsupervised anomaly-detection methods against five established statistical gross-error detectors, including the interquartile range, on sixteen synthetic flow systems with five and ten percent gross errors. One-class support vector machine led on accuracy, F1, and overall power, while the interquartile-range rule was the most selective detector, with a precision of 98.1% on the five-percent datasets and 99.15% on the ten-percent datasets. The trade-off is the one that matters for alerting: the best overall detectors also raised more false alarms.

## Problem and Motivation

Measured process data contain both random and gross errors, and reconciliation removes only the random ones, so gross errors must be detected before reconciled estimates are trusted. The established detectors are statistical tests that need uncertainty estimates for every stream and work on a single snapshot of data, while machine-learning anomaly detectors can use patterns over time and need no labelled training data. The question the paper asks is whether the machine-learning detectors actually outperform the statistical ones.

## Method

**Design.** Comparative benchmark of nineteen unsupervised anomaly detectors and five statistical detectors on synthetic data, with nonparametric significance testing of the ranking.
**Sample.** Sixteen synthetic flow systems generated with linear mass-balance relations, each tested with five percent and with ten percent gross errors on every stream; test sets of 1000 no-error plus 1000 error samples per stream.
**Context.** Geography: not applicable; population: simulated process measurement streams; setting: chemical-process gross error detection.

- Generate synthetic flow systems with known mass balances, then inject gross errors into one stream at a time at a stated percentage.
- Establish a baseline of statistical detectors: the global test, measurement test, nodal test, interquartile range, and generalized likelihood ratio, each at a 0.05 significance level.
- Define the interquartile-range rule as flagging an observation outside the range between the first and third quartile, following Laurikkala et al. (2000).
- Run nineteen unsupervised anomaly detectors, including one-class SVM, isolation forest, local outlier factor, elliptic envelope, PCA, autoencoder, VAE, and COPOD.
- Score every detector on accuracy, overall power (recall), selectivity (precision), and F1, computed from the confusion matrix.
- Compare the detectors with a Friedman test and Nemenyi post-hoc pairwise tests.
- Repeat the comparison after PCA and random-projection transformation of the inputs, and with two training-set sizes.

## Software

- Python implementations of the anomaly detectors, as reported in the paper's experiment section; specific library versions are not stated.

## Key Findings

- One-class SVM ranked first on accuracy, F1 score, and overall power, with average F1 of 85.9% on the five-percent datasets and 91.3% on the ten-percent datasets.
- The interquartile-range rule had the best selectivity of the ten methods compared in the final experiment, at 98.1% on the five-percent datasets and 99.15% on the ten-percent datasets.
- Elliptic envelope was second on selectivity at 97.6% and 98.7%, and second or third on the other measures.
- The difference in selectivity between one-class SVM and the interquartile-range rule is about five percentage points, and it comes from one-class SVM flagging more non-error samples.
- The measurement test and generalized likelihood ratio were statistically indistinguishable from the interquartile range on F1, accuracy, and overall power, and all three were close behind one-class SVM.
- Global test, isolation forest, and PCA were the three weakest methods on accuracy, F1, and overall power.
- Data transformation did not improve the best detectors and only partly helped the weakest ones; training-set size affected the weaker detectors more than the strong ones.

## Key Figures and Tables

- Table A1: dimensions and sizes of the sixteen test systems → systems range from 3 to 50 streams and 4000 to 51,000 samples.
- Fig. 5: Nemenyi results on F1 across the nineteen detectors → one-class SVM ahead of most, COPOD and SOD at the bottom.
- Fig. 13: Nemenyi results on selectivity, detectors against statistical tests → the interquartile range and elliptic envelope ahead on precision.
- Tables 10 to 13: F1 and selectivity for the six best detectors and the five statistical tests → the interquartile-range row carries the highest precision column.

## Limitations and Gaps

- The datasets are synthetic flow systems with linear stream relations, so the advantage the paper reports for kernel and boundary-based detectors reflects that structure and does not establish how the ranking transfers to transaction data.
- The interquartile-range rule is defined as the raw interval between the first and third quartile, which flags roughly half of a normal sample by construction; the widely used 1.5-times-interquartile-range fences are not the rule tested here, so its 98.1% selectivity should not be quoted as evidence for a 1.5-times rule without checking which fence the implementation used.
- Only two gross-error magnitudes, five and ten percent, are tested, and the detectors are evaluated per stream rather than on multivariate transaction records, so the precision figures depend on a detection problem easier than flagging an unusual personal expense.

## Definitions

- **Gross error** — a non-random measurement error caused by instrument bias, failure, or a process leak.
- **Overall power** — the share of true gross errors detected, equivalent to recall.
- **Selectivity** — the share of flagged samples that are true gross errors, equivalent to precision.
- **Interquartile range rule** — flag an observation outside the interval between the first and third quartile of the reference data.

## Key Equations

- `Accuracy = (TP + TN) / (TP + TN + FP + FN)` — share of all samples classified correctly.
- `OP = Recall = TP / (TP + FN)` — share of gross errors detected.
- `Selectivity = Precision = TP / (TP + FP)` — share of alerts that are true gross errors.
- `F1 = 2 * (Precision * Recall) / (Precision + Recall)` — harmonic mean of the two.

## Statistical Evidence

| Outcome | Metric | Value | CI | p | Locator |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Interquartile range, 5% gross errors, 16 systems | selectivity (precision) | 98.1% | — | — | Sect. 4.5, p. 21 |
| Interquartile range, 10% gross errors, 16 systems | selectivity (precision) | 99.15% | — | — | Sect. 4.5, p. 21 |
| Elliptic envelope, 5% gross errors | selectivity | 97.6% | — | — | Sect. 4.5, p. 21 |
| Elliptic envelope, 10% gross errors | selectivity | 98.7% | — | — | Sect. 4.5, p. 21 |
| One-class SVM, 5% gross errors | F1 | 85.9% | — | — | Sect. 4.5, p. 22 |
| One-class SVM, 10% gross errors | F1 | 91.3% | — | — | Sect. 4.5, p. 22 |
| Isolation forest, 5% gross errors | F1 | 38.1% | — | — | Sect. 4.5, p. 22 |
| Global test, 5% gross errors | F1 | 41.7% | — | — | Sect. 4.5, p. 22 |

## Quotes

| Text | Locator | Module |
| :--- | :--- | :--- |
| "another approach which is used for gross error detection is Inter Quartile Range (IQR), in which an instance outside of the range between the first and third quartile is considered anomalous" | Sect. 2, p. 3 | interquartile_range |
| "IQR is the confident method in which its Selectivity is 98.1% and 99.15% on average on 5% and 10% GE datasets" | Sect. 4.5, p. 22 | interquartile_range |
| "The OP is intuitively the ability of a GE detector to find all the positive samples ... the Selectivity is intuitively the ability of a GE detector not to label as positive a sample that is negative" | Sect. 4, p. 11 | model_performance_evaluation |
| "Although OCSVM outperforms the others on F1 Score, Accuracy, and OP, this method outputted a higher value of false positive than the others" | Sect. 4.5, p. 22 | model_performance_evaluation |

## Remember This

- The interquartile-range rule was the most precise detector tested.
- Precision was 98.1% at 5% errors and 99.15% at 10%.
- One-class SVM led on F1 but raised more false alarms.
- The rule tested is Q1 to Q3, not the 1.5-times fence.

## Cited Works

- Laurikkala, Juhola, and Kentala (2000) (outlier rule) — the source given for the interquartile-range definition [Sect. 2, p. 3].
- Crowe and Garcia Campos (1983) (measurement test) — one of the statistical baselines [Sect. 2, p. 3].
- Mah et al. (1976) (nodal test) — one of the statistical baselines [Sect. 2, p. 3].
- Narasimhan and Mah (1987) (generalized likelihood ratio) — one of the statistical baselines [Sect. 2, p. 4].
- Liu, Ting, and Zhou (2009) (isolation forest) — one of the anomaly detectors compared [Sect. 3, p. 9].

---

Conversion: [Dobos et al., 2023_marked.md](../../literature/mds/Dobos et al., 2023_marked.md)
