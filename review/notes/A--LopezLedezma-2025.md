---
paper_id: A--LopezLedezma-2025
first_author: Lopez-Ledezma
year: 2025
title: "Cyber Security Data Science: Machine Learning Methods and Their Performance on Imbalanced Datasets"
venue: "Digital Management and Artificial Intelligence. Proceedings of the Fourth International Scientific-Practical Conference (ISPC 2024), 569-578"
doi: 10.1007/978-3-031-88052-0_45
type: conference-paper
designation: algorithm
status: extracted
review_stream: study
modules: [model_performance_evaluation]
module_rationale:
  model_performance_evaluation: "Three experiments compare six classifiers, four sampling techniques and ensemble size on two highly imbalanced datasets using precision, recall and F1 (Section 3, pp. 6-8)."
---

## Summary

The paper evaluates how well common classifiers and imbalance-handling techniques perform when the positive class is rare, using two financial fraud datasets with imbalance ratios near 599:1 and 774:1. XGBoost and Random Forest stay robust with or without resampling, while over-sampling mostly helps recall, under-sampling hurts, and SMOTE degrades F1 for every classifier except GBDT. The best performer differs by dataset, so the authors recommend re-testing the whole set of options on each new imbalanced problem rather than reusing a tuned pipeline.

## Problem and Motivation

Fraud, intrusion and anomaly detection are binary classification problems in which the interesting event is rare, and learning from under-represented samples is hard. Practitioners routinely apply resampling without evidence of its effect on their own data. The paper tests the techniques systematically across two datasets to show which choices generalise and which do not (Section 1, pp. 2-3).

## Method

**Design.** Controlled computational benchmark, three experiments over the same two datasets; the authors call it a systematic evaluation.

**Sample.** Credit Card dataset with 283,726 transactions (31 features, 0.2 percent fraudulent, imbalance ratio 598.84:1) and PaySim dataset with 6,362,620 transactions (11 features, 0.13 percent fraudulent, imbalance ratio 773.70:1) (Abstract, p. 1).

**Context.** geography: not applicable, the data are from two public fraud datasets; population: card transactions and simulated mobile-money transactions; setting: offline experimentation with open-source code.

- Experiment 1 trains six classifiers with no sampling: Random Forest, LightGBM, XGBoost, Logistic Regression, Decision Tree and Gradient Boosting Decision Tree, and compares precision, recall and F1 (Section 3.1, p. 6).
- Experiment 2 applies four resampling regimes (none, over-sampling, under-sampling, SMOTE) and two optimisation orders, tuning on the resampled set versus reusing the unsampled parameters (Section 3.2, pp. 6-7).
- Experiment 3 wraps four base classifiers in Self-Paced Ensembling with 10, 20 and 50 base classifiers (Section 3.3, p. 7).
- Execution time is recorded per configuration and reported in Figure 5 (Section 3, p. 9).

## Software

- Python with scikit-learn-style estimators, XGBoost, LightGBM and the Self-Paced Ensembling implementation; the code is released at the repository named in footnote 1, p. 1.

## Key Findings

- XGBoost and Random Forest are the best-performing individual classifiers on both datasets, with similar F1 and XGBoost training much faster (Section 3.1, p. 6).
- LightGBM is the weakest classifier on both datasets, and GBDT performs poorly on PaySim while Decision Tree performs well there (Section 3.1, p. 6).
- Resampling generally trades precision for recall; Random Forest, XGBoost and Decision Tree are robust to it, while GBDT improves only when tuned on the resampled set (Section 3.2, p. 7).
- Under-sampling has a strongly deteriorating effect, which the authors attribute to information loss, and SMOTE worsens F1 for every classifier except GBDT (Section 4, p. 9).
- With Self-Paced Ensembling, more base classifiers raise precision and lower recall; on the Credit Card data a small number of bases is preferred (Section 3.3, p. 7).
- XGBoost is the fastest classifier overall, and under-sampling is the fastest resampling regime (Section 3, p. 9).

## Key Figures and Tables

- Figure 2 (p. 6): precision, recall and F1 for the six individual classifiers — no single classifier wins across both datasets.
- Figure 3 (pp. 6-7): effect of the four sampling regimes under the two optimisation orders — the precision-recall shift is the main pattern.
- Figure 4 (p. 7): SPE with 10, 20 and 50 base classifiers — precision climbs and recall falls as the ensemble grows.
- Figure 5 (p. 9): execution times by classifier and sampling regime — XGB fastest, GBDT slowest, under-sampling quickest.

## Limitations and Gaps

- Every performance result is reported only as a bar chart: the paper prints no table of precision, recall or F1 values, so no exact metric can be quoted from it (Figures 2-4, pp. 6-7).
- [unacknowledged] Both datasets are financial-transaction data, so the claim that the findings transfer to intrusion, spam or malware detection is asserted rather than tested.
- [unacknowledged] No confidence intervals, repeated runs or seeds are reported, so the stability of the ranking between classifiers is unknown.
- [unacknowledged] The paper does not report the train-test split ratio, the hyperparameter search space, or the threshold used for the reported precision and recall.
- [unacknowledged] The conclusion recommends per-dataset testing but gives no decision rule for choosing among the tested configurations.

## Definitions

- **Imbalance learning** — the set of techniques for learning when the positive class is far rarer than the negative class.
- **Imbalance ratio** — the ratio of negative to positive samples, printed as 598.84:1 and 773.70:1 here.
- **SPE** — Self-Paced Ensembling, an ensemble that adds base classifiers progressively.
- **SMOTE** — Synthetic Minority Over-sampling Technique, which generates synthetic minority samples.

## Statistical Evidence

| Outcome | Metric | Value | CI | p | Locator |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Credit Card dataset size | transactions | 283,726 | — | — | Abstract, p. 1 |
| Credit Card features | features | 31 | — | — | Abstract, p. 1 |
| Credit Card fraudulent share | percent | 0.2 | — | — | Abstract, p. 1 |
| Credit Card imbalance ratio | negative:positive | 598.84:1 | — | — | Abstract, p. 1 |
| PaySim dataset size | transactions | 6,362,620 | — | — | Abstract, p. 1 |
| PaySim features | features | 11 | — | — | Abstract, p. 1 |
| PaySim fraudulent share | percent | 0.13 | — | — | Abstract, p. 1 |
| PaySim imbalance ratio | negative:positive | 773.70:1 | — | — | Abstract, p. 1 |
| Self-Paced Ensembling base classifiers tested | count | 10, 20, 50 | — | — | Section 3.3, p. 7 |

## Quotes

| Text | Locator | Module |
| :--- | :--- | :--- |
| "In many cases, the positive class samples, those that represent a problem, occur at a much lower frequency than negative samples, and this poses a challenge for machine learning algorithms." | Abstract, p. 1 | model_performance_evaluation |
| "We found that imbalance learning techniques had positive and negative effects, as reported in related studies. Thus, these techniques should be applied with caution." | Abstract, p. 1 | model_performance_evaluation |
| "Besides, we found different best performers for each dataset." | Abstract, p. 1 | model_performance_evaluation |
| "XGB and RF proved to be robust classifiers and performed well with or without sampling on both datasets in terms of classification accuracy, with XGB being faster than RF." | Section 4, p. 9 | model_performance_evaluation |
| "Sampling helped improve recall at the expense of deteriorating precision." | Section 4, p. 9 | model_performance_evaluation |
| "Except for GBDT, SMOTE had deteriorating effects, possibly because the generation of synthetic minority samples might introduce noise." | Section 4, p. 9 | model_performance_evaluation |

## Remember This

- Two fraud datasets at roughly 599:1 and 774:1 imbalance.
- XGBoost and Random Forest are the robust choices; XGBoost is faster.
- Resampling buys recall with precision; under-sampling and SMOTE usually hurt.
- No single configuration wins on both datasets.
- Results appear only in figures, no metric table.

## Cited Works

- Wolpert, Macready (1997) (theory) — no-free-lunch framing of the per-dataset result [Section 3, p. 9]
- Kim, Hwang (2022) (evidence) — prior mixed effects of sampling techniques [Section 4, p. 9]
- Hajek et al. (2022) (evidence) — XGBoost-based fraud detection on mobile payments [Section 4, p. 9]
- Chawla et al. (2002) (method) — the SMOTE procedure used in Experiment 2 [References, p. 9]
- Chen, Guestrin (2016) (method) — XGBoost [References, p. 10]

---

Conversion: [`Lopez-Ledezma & Velarde, 2025_marked.md`](../../literature/mds/Lopez-Ledezma & Velarde, 2025_marked.md)
