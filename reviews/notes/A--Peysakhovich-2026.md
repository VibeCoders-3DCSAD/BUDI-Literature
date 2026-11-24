---
paper_id: A--Peysakhovich-2026
first_author: Peysakhovich
year: 2026
title: "How to spot outliers: an Ensemble Anomaly Detection Framework"
venue: "arXiv preprint arXiv:2606.20079"
doi: 10.48550/arXiv.2606.20079
type: preprint
designation: algorithm
status: extracted
review_stream: study
modules: [interquartile_range, model_algorithm_integration, model_performance_evaluation]
module_rationale:
  interquartile_range: "The framework's statistical layer is built from robust scale-based rules — Hampel filter, robust and rolling z-scores — the MAD-based counterparts of the IQR rule, and the paper shows where such rules fail (Section 3, p. 3; Section 5, p. 23)."
  model_algorithm_integration: "Six detectors are combined in a layered architecture with quantile normalisation, weighted aggregation and a qualified-majority vote, plus a deterministic stale-value filter (Section 3, pp. 3-5)."
  model_performance_evaluation: "Detection quality is compared across individual methods and the ensemble using F1, recall, precision and AUC-ROC on four risk-measure datasets (Section 5.2, pp. 23-24; Table 4, p. 24)."
---

## Summary

The paper builds and tests an anomaly-detection framework for investment-bank risk calculations, where a silent data-feed or model error can propagate into reported VaR and sensitivities. Using 183 trades over 129 trading days of proprietary credit-derivatives data, the authors inject eight operationally realistic error types into an out-of-sample period and compare single detectors with a calibrated ensemble. The ensemble reaches F1 scores of 61 to 79 percent against 6 to 66 percent for the best individual method, and gains 4 to 6 AUC points. The paper also reports a structural failure: no purely statistical detector can flag a frozen feed whose values are numerically identical to the previous day, which is why the architecture keeps a deterministic rule layer.

## Problem and Motivation

Risk systems rely on daily valuation outputs, and errors in them can stay hidden for months, as the 2012 London Whale losses showed. Purely statistical outlier rules are cheap but blind to some failure modes, while supervised detection is impossible because labelled production anomalies barely exist. The paper asks whether an unsupervised ensemble of complementary detectors plus deterministic rules can monitor risk-calculation integrity in real time under model-risk rules such as Basel III and FRTB (Section 1, pp. 2-3).

## Method

**Design.** System design plus controlled empirical evaluation with synthetic anomaly injection; the authors describe it as a layered unsupervised architecture, the Ensemble Quality Assessment Framework (EQAF).

**Sample.** 183 trades across 129 trading days of proprietary daily credit-derivatives data, split into four risk-measure datasets; the Credit Delta Single panel carries 232 injected anomalies (Abstract, p. 1; Table 4, p. 24).

**Context.** geography: a major global investment bank, unnamed; population: credit-derivatives trades and their risk-measure outputs; setting: offline replay of production data with injected faults, no live monitoring.

- The injection protocol defines eight scenarios — PointShock, ScaleError, SignFlip, StaleValue, Drift, ClusterShock, TradeTypeWideShock and SuddenZero — calibrated to each series' median absolute deviation and injected only in the out-of-sample period (Table 2, p. 14).
- The statistical layer runs Robust Z-Score, Empirical CDF scoring, a Hampel filter, Rolling Z-Score, Local Outlier Factor and Isolation Forest on the same series (Section 3, p. 3).
- Scores are normalised by empirical quantile ranking, combined with task-specific weights, and passed through a qualified-majority vote, with a deterministic stale-value filter layered on top (Section 3, pp. 4-5).
- Weights and thresholds are calibrated on the training period only, and injected labels are never passed to the framework (Section 4, pp. 13-14).
- Performance is reported per method and per dataset as precision, recall, F1 and AUC-ROC, with the F1 gap between the ensemble and the best single method quantified (Section 5.2, pp. 23-24).

## Software

- Python implementation of the six detectors, the quantile normalisation and the aggregation layer; libraries are named in the implementation section.

## Key Findings

- The calibrated ensemble reaches F1 scores of 61 to 79 percent across the four datasets, against 6 to 66 percent for the best individual method (Abstract, p. 1; Table 4, p. 24).
- The F1 advantage over the best single method ranges from 9 percentage points on Credit Delta Index to 15 percentage points on Credit Delta Single (Section 5.2, pp. 23-24).
- AUC-ROC improves by 4 to 6 percentage points, so the gain is not an artefact of one threshold choice (Abstract, p. 1).
- Gains are synergistic rather than additive: some anomaly types caught by the ensemble are missed by every constituent method (Section 5, p. 23).
- Statistical detectors structurally cannot identify a StaleValue anomaly, because a frozen value is numerically identical to normal data; the deterministic filter is therefore architecturally necessary, not a convenience (Abstract, p. 1; Section 5, p. 23).
- Certain individual detectors dominate on specific anomaly types, which is the stated reason for weighting rather than averaging (Section 5, p. 23).

## Key Figures and Tables

- Figure 3: the eight injection scenarios plotted against normal series — shows the severity range the detectors face.
- Table 2 (p. 14): scenario definitions, scope and selection rule — the fault taxonomy used for evaluation.
- Table 4 (p. 24): precision, recall, F1 and AUC for every method and dataset — the core comparison table.
- Figure 5: per-scenario recall by detector — the source of the "complementary coverage" claim.

## Limitations and Gaps

- All anomalies are synthetic: the paper evaluates detection of injected faults, and no verified production incident is used as a positive case.
- [unacknowledged] The data come from one bank's credit-derivatives book over 129 trading days, so the transfer of the weights and thresholds to other desks or asset classes is untested.
- [unacknowledged] The injection scenarios are calibrated to a MAD multiple chosen by the authors, so detection rates are conditional on that severity assumption and no sensitivity sweep over severity is reported.
- [unacknowledged] The qualified-majority vote and the weighting scheme add parameters that are tuned on the same period used for the reported F1 scores, without a separate held-out calibration set.
- [unacknowledged] The paper is a preprint with no journal peer review at the time of intake.
- [unacknowledged] The framework is not evaluated for false-positive cost, although alert fatigue is the practical constraint in a live monitoring desk.

## Definitions

- **EQAF** — Ensemble Quality Assessment Framework, the layered detector architecture the paper proposes.
- **StaleValue** — a fault in which the reported value is identical to the previous observation, so it carries no statistical signal.
- **MAD** — median absolute deviation, the robust scale used to calibrate injection severity and the Hampel filter.
- **Qualified-majority vote** — the aggregation rule that flags a point only when enough weighted detectors agree.
- **FRTB** — Fundamental Review of the Trading Book, the Basel framework whose model-risk expectations motivate the work.

## Statistical Evidence

| Outcome | Metric | Value | CI | p | Locator |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Trades in the dataset | count | 183 | — | — | Abstract, p. 1 |
| Trading days covered | days | 129 | — | — | Abstract, p. 1 |
| Injected anomalies, Credit Delta Single panel | count | 232 | — | — | Table 4, p. 24 |
| Calibrated ensemble F1, all datasets | percent | 61-79 | — | — | Abstract, p. 1 |
| Best individual method F1, all datasets | percent | 6-66 | — | — | Abstract, p. 1 |
| Ensemble advantage in F1, Credit Delta Index | percentage points | 9 | — | — | Section 5.2, p. 24 |
| Ensemble advantage in F1, Credit Delta Single | percentage points | 15 | — | — | Section 5.2, p. 24 |
| Ensemble advantage in AUC-ROC | percentage points | 4-6 | — | — | Abstract, p. 1 |

## Quotes

| Text | Locator | Module |
| :--- | :--- | :--- |
| "Errors in risk valuation outputs – arising from data-feed failures, model misconfiguration, or system malfunctions – can propagate undetected through an investment bank's risk infrastructure and generate material operational losses." | Abstract, p. 1 | model_algorithm_integration |
| "We design, implement, and empirically evaluate the Ensemble Quality Assessment Framework (EQAF): a layered, unsupervised architecture that combines complementary outlier-detection methods." | Abstract, p. 1 | model_algorithm_integration |
| "The calibrated ensemble achieves F1-scores of 61–79% – substantially outperforming the best individual method (6–66%) across four distinct risk-measure datasets." | Abstract, p. 1 | model_performance_evaluation |
| "AUC-ROC improvements of 4–6 percentage points confirm the advantage is robust to threshold selection." | Abstract, p. 1 | model_performance_evaluation |
| "Purely statistical detection methods structurally fail to identify stale-value anomalies." | Abstract, p. 1 | interquartile_range |

## Remember This

- Anomalies are injected, not observed: eight fault scenarios over 129 days.
- Ensemble F1 61-79 percent versus 6-66 for the best single detector.
- Frozen-feed errors defeat every statistical rule; a deterministic filter is required.
- Robust scale rules (Hampel, robust z) are the MAD cousins of the IQR test, not the IQR test itself.

## Cited Works

- Aggarwal (2013, 2015) (theory) — independent ensembles reduce variance and widen anomaly coverage [Section 2, p. 3]
- Zeissler et al. (2013) (evidence) — London Whale as the motivating undetected model error [Section 1, p. 2]

---

Conversion: [`Peysakhovich & Sieradzki, 2026_marked.md`](../../literature/mds/Peysakhovich & Sieradzki, 2026_marked.md)
