---
paper_id: A--GaudreaultBranco-2024
first_author: Gaudreault
year: 2024
title: "Empirical Analysis of Performance Assessment for Imbalanced Classification"
venue: "Machine Learning, 113(8), 5533-5575"
doi: 10.1007/s10994-023-06497-5
type: journal-article
designation: algorithm
status: extracted
review_stream: study
modules: [model_performance_evaluation]
module_rationale:
  model_performance_evaluation: "Seventeen threshold, ranking and probabilistic metrics are compared on 66 imbalanced KEEL datasets, including how class imbalance and label noise change which metric reports the best model (Section 3, pp. 5544-5552; Section 5, pp. 5565-5566)."
---

## Summary

The paper tests whether the choice of performance metric changes which classifier looks best when one class is rare. Across 66 binary datasets drawn from the KEEL repository, ranked in three imbalance bands, the authors compute seventeen threshold, ranking and probabilistic metrics, correlate them, and then repeat the experiment with misclassification noise and probability noise injected into the labels. The choice of metric does change the ranking of models, F1, G-mean and PR-Gain lose reliability when labels carry noise, and the authors recommend reporting several metrics from different families and preferring MCC and Davis' interpolation of the PR AUC as scalar summaries.

## Problem and Motivation

Imbalanced classification is common and the minority class usually matters most to the end user, yet the field has no agreement on which metric to report. A researcher who reports F1 and a researcher who reports AUC can rank the same models differently, so published comparisons are not commensurable. The paper asks which metric fits which scenario, and how noise in the class labels interacts with imbalance to distort each metric (Section 1, p. 5534).

## Method

**Design.** Empirical benchmarking study: metric correlation analysis, classifier-ranking comparison, and noise-injection experiments, with a decision-tree guide as the output.

**Sample.** 66 binary datasets derived from 20 KEEL base datasets, split equally into slightly (IR < 9), moderately (9 <= IR < 13) and heavily (IR >= 13) imbalanced groups; the noise experiments add 51 further datasets (Section 1, p. 5534; Section 3.1, pp. 5544-5545).

**Context.** geography: not applicable, public benchmark data; population: binary classification datasets from KEEL; setting: offline experiment, no application data.

- Metrics are grouped into three families — threshold metrics (F-beta, G-mean, class-weighted accuracy, kappa, MCC), ranking metrics (ROC AUC, H-measure, PR AUC interpolations, PR-Gain) and probabilistic metrics (Brier score loss, log loss) — and their definitions and inputs are tabulated (Table 3, Section 2, pp. 5536-5542).
- Each of six classifiers is trained on each dataset and the resulting rankings under each metric are compared, so a difference in ranking is attributable to the metric rather than to the learner (Section 3.2, pp. 5544-5549; Table 1, p. 5535).
- Pairwise Spearman and Pearson correlations between metrics are computed per dataset and averaged within each imbalance band, then visualised as hierarchical clusters (Section 3, pp. 5547-5552; Figures 1-5).
- Misclassification noise (flipped labels) and probability noise (distorted predicted probabilities) are injected at controlled rates, and the stability of each metric's ranking is recorded (Section 4, pp. 5553-5564).
- The recommendations are assembled into a decision diagram keyed to the user's question (majority class relevant or not, probabilities meaningful or not) rather than to a single best metric (Section 5, pp. 5565-5566; Figure 15).

## Software

- Classifiers and metric implementations in Python; the classifier hyperparameters are listed in Appendix 1 (p. 5565).

## Key Findings

- Metric choice changes the ranking of classifiers: in the worked example the F1 score ranks Random Forest first and Support Vector last with wide margins, and the H-measure agrees on the leader but not on the ordering below it (Table 1, p. 5535).
- MCC, kappa and F1 are highly correlated with one another, and threshold and ranking metrics are closer to each other than either family is to probabilistic metrics (Section 3, pp. 5547-5549).
- Correlations between metrics differ by imbalance band, so a metric pairing that is redundant on mildly imbalanced data can diverge on heavily imbalanced data (Section 3, pp. 5549-5552).
- F1, G-mean and PR-Gain are the metrics least resilient to misclassification noise on the labels, and sensitivity to that noise rises with the imbalance ratio (Section 5, p. 5566).
- For probability noise, threshold and probabilistic metrics are the most sensitive, so ranking metrics or their AUC are recommended instead (Section 5, p. 5566).
- Davis' interpolation of the PR AUC is the most consistent scalar summary of the precision-recall curve (Section 5, p. 5565).
- The authors' standing recommendation is to report multiple metrics from different families rather than one summary figure (Section 5, p. 5565).

## Key Figures and Tables

- Table 1 (p. 5535): rankings of the same classifiers under F1, G-mean and H-measure — the paper's motivating demonstration.
- Table 3 (pp. 5536-5542): every metric classified by family, confusion-matrix inputs and whether it uses probabilities — the reference table for metric selection.
- Table 4 (pp. 5545-5547): the 66 datasets with samples, features and imbalance ratio — shows the spread the conclusions rest on.
- Figure 1 and Figure 2 (p. 5548): Spearman correlation matrix and hierarchical clustering of metrics — which metrics are redundant.
- Figure 15 (p. 5565): the decision diagram that converts the findings into a selection procedure.

## Limitations and Gaps

- The 66 datasets come from only 20 base datasets, so the binarised variants share observations and the conclusions are less independent than the count suggests; the authors raise the point themselves for generalisability.
- Noise is injected synthetically at rates chosen by the authors, so the resilience ordering is conditional on those rates and on the flip mechanism used.
- [unacknowledged] No confidence intervals or significance tests accompany the rank correlations, so the differences between metric families are described but not tested.
- [unacknowledged] All datasets are benchmark data rather than operational detections, so the recommendations are not validated on the kind of rare-event stream that a household-spending detector sees.
- [unacknowledged] The guidance assumes a labelled test set exists, which is exactly what the unlabelled use case motivating this corpus does not have.
- [unacknowledged] The paper's own metric set omits cost-weighted measures, so a user whose false positive and false negative carry different costs has to map the recommendations onto a cost matrix themselves.

## Definitions

- **Threshold metric** — a score computed from the confusion matrix at one chosen decision threshold (F-beta, G-mean, kappa, MCC).
- **Ranking metric** — a score computed from the ordering of predictions across all thresholds (ROC AUC, PR AUC, H-measure).
- **Probabilistic metric** — a score computed from the predicted probabilities themselves (Brier score loss, log loss).
- **Misclassification noise** — errors in the labels, modelled here as flipped class assignments.
- **MCC** — Matthews correlation coefficient, a balanced correlation between observed and predicted classes.

## Key Equations

- `IR = majority class samples / minority class samples` — the imbalance ratio used to band the datasets (Eq. 23, p. 5545).
- `F_beta = (1 + beta^2) * precision * recall / (beta^2 * precision + recall)` — the F-measure family, of which F1 is the beta = 1 case (Section 2.1, p. 5537).

## Statistical Evidence

| Outcome | Metric | Value | CI | p | Locator |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Binary datasets analysed | datasets | 66 | — | — | Section 3.1, p. 5544 |
| Base datasets behind them | datasets | 20 | — | — | Section 3.1, p. 5544 |
| Additional datasets in the noise experiments | datasets | 51 | — | — | Section 1, p. 5534 |
| Imbalance bands | IR thresholds | 9 and 13 | — | — | Section 3.1, p. 5545 |
| Metric families compared | families | 3 | — | — | Table 3, pp. 5536-5542 |
| New metrics added to the earlier study | metrics | 6 | — | — | Section 1, p. 5534 |

## Quotes

| Text | Locator | Module |
| :--- | :--- | :--- |
| "Evaluating the performance of machine learning models in such imbalanced scenarios proves to be difficult and challenging, as one of the classes is poorly represented in the data, and this class is often more relevant to the end-user." | Abstract, p. 5533 | model_performance_evaluation |
| "We highlight the importance of using multiple different metrics which are fundamentally different in imbalanced domains." | Abstract, p. 5533 | model_performance_evaluation |
| "A researcher using the F1 score as their metric of choice would end up choosing a different model than a researcher focused on optimizing the H-measure." | Section 1, p. 5534 | model_performance_evaluation |
| "F1, G-Mean, and PR-Gain are not recommended when the data is likely to have noise on the labels (misclassification noise) since it was demonstrated that they display a lesser resilience to this type of noise." | Section 5, p. 5566 | model_performance_evaluation |
| "Most metrics present a higher sensitivity to misclassification noise on a higher imbalance of the data." | Section 5, p. 5566 | model_performance_evaluation |

## Remember This

- Metric choice changes which classifier wins: F1, H-measure and G-mean can disagree.
- Threshold and ranking metrics cluster; probabilistic metrics are a family apart.
- F1 degrades fastest under label noise, and faster as imbalance grows.
- Report several families; prefer MCC and Davis-interpolated PR AUC as scalars.
- 66 datasets from 20 base datasets limits independence.

## Cited Works

- Gaudreault et al. (2021) (method) — the earlier experiment this study extends [Section 3.1, p. 5544]
- Alcalá-Fdez et al. (2011) (dataset) — the KEEL repository that supplies every dataset [Section 3.1, p. 5544]
- Matthews (1975) (method) — origin of the MCC [Section 2.1.5, p. 5538]
- Saito, Rehmsmeier (2015) (method) — precision-recall curves as the alternative to ROC under imbalance [Section 2, p. 5536]
- Davis, Goadrich (2006) (method) — the PR AUC interpolation the authors recommend [Section 2, p. 5540]

---

Conversion: [`Gaudreault & Branco, 2024_marked.md`](../../literature/markdowns/Gaudreault & Branco, 2024_marked.md)
