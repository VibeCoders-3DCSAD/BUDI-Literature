---
paper_id: I--Dastjerdy-2023
first_author: Dastjerdy
year: 2023
title: "Review of Applicable Outlier Detection Methods to Treat Geomechanical Data"
venue: "Geotechnics, 3(2), 375-396"
doi: 10.3390/geotechnics3020022
type: journal-article
designation: international
status: extracted
review_stream: literature
modules: [interquartile_range]
module_rationale:
  interquartile_range: "The review is organised around IQR-based fence rules: it tabulates the suggested formulas, compares Tukey's 1.5, 2.2 and 3.0 IQR fences with the medcouple boxplot, the semi-interquartile range rule and the mixed SIQR-IQR rule, and applies all of them to one dataset (Sect. 3, pp. 378-387; Table 3, pp. 389-390)."
---

# Review of Applicable Outlier Detection Methods to Treat Geomechanical Data

`I--Dastjerdy-2023` — Dastjerdy et al. (2023), *Geotechnics, 3(2), 375-396*

## Summary

A review that sorts outlier detection methods into two families, fence labeling methods and statistical tests, and then applies 22 of them to one real uniaxial compressive strength (UCS) dataset of 157 rock samples from the Westwood Mine in Quebec. The authors judge the methods on four criteria (distribution shape, sensitivity to extreme values, sample size, and skewness) and conclude that statistical tests are less effective because they cannot handle skewness or the sample size of the data. The medcouple boxplot and the semi-interquartile range rule are named the most accurate fence methods for this kind of data, while Tukey's boxplot is called unsuitable because its wider multipliers produce negative UCS bounds.

## Problem and Motivation

Geomechanical models and designs depend on laboratory data, and untreated extreme values propagate into strength and failure estimates (Abstract, p. 375). The paper states that insufficient laboratory data or underestimated data treatment can put unreliable values into the design stage, causing safety hazards, delays, or failures (Abstract, p. 375). Because each outlier method carries its own assumptions, the authors argue that no single method has been justified for geomechanical data (Sect. 1, pp. 375-376).

## Method

**Design.** Literature review with a four-step classification and assessment methodology: review the methods, classify the applicable ones for geomechanics, evaluate applicability on four practical criteria, then compare strengths and weaknesses (Sect. 2, p. 377, Figure 1).
**Sample.** n = 157 uniaxial compressive strength (UCS) measurements of metamorphic rock from the Westwood Mine, Quebec, spanning 32.10 MPa to 371.10 MPa (Sect. 4.1, p. 388).
**Context.** geography: Canada (Quebec, Westwood Mine); population: laboratory UCS measurements on rock samples; setting: geomechanical laboratory data treatment for design.

- Collect existing univariate and multivariate outlier methods from the statistical and engineering literature (Sect. 3, p. 378).
- Separate the methods into fence labeling methods, which set upper and lower thresholds, and statistical tests, which compare a test statistic against a critical value (Sect. 3, pp. 378-379; Sect. 6, p. 392).
- Record the mathematical formulation, the distributional assumptions, and the sample size range of each method (Sect. 3, pp. 379-387).
- Evaluate each method on four elements: ability to handle non-normal distributions, responsiveness to extreme values, appropriateness for large datasets, and recognition of skewness (Sect. 2, p. 377; Sect. 4, pp. 387-388).
- Apply every reviewed method to the UCS dataset and compute its confidence interval and the number of lower and upper observations it labels as outliers (Sect. 4.1, pp. 388-390).
- Judge the intervals against rock mechanics principles, since a negative UCS value is physically meaningless (Sect. 4.1, p. 389).
- Present a flowchart that routes practitioners to a method by data characteristics (Sect. 4, Figure 11, p. 388; Sect. 6, p. 392).

## Software

- Not reported. The authors discuss computer programs with built-in boxplot, Z-score and modified Z-score functions but name no package or version (Sect. 5, p. 391).

## Key Findings

- num: Tukey's boxplot at 1.5 IQR places the UCS confidence interval at 26.10 < UCS < 266.10 MPa and labels 10 upper outliers and no lower ones (Table 3, p. 389).
- num: The medcouple boxplot places the interval at 32.29 < UCS < 271.04 MPa with 8 upper outliers, and the SIQR rule places it at 15.00 < UCS < 255.00 MPa with 11 upper outliers (Table 3, pp. 389-390).
- num: The mixed SIQR and IQR rule gives the narrowest sensible lower bound, 0.78 < UCS < 246.34 MPa, and labels 13 upper outliers (Table 3, p. 390).
- num: Tukey's boxplot at 3.0 IQR, at 2.2 IQR, the 3MADe method and the 3SD method all produce negative lower bounds (-63.90, -15.90, -0.13 and -16.50 MPa), so they cannot detect outliers below the threshold in a quantity that cannot be negative (Table 3, pp. 389-390; Sect. 4.1, p. 389).
- num: Peirce's test and sequential fences could not be applied to the 157-sample dataset, and the Dixon tests are limited to 60 samples (Table 3, p. 390; Sect. 3, p. 384).
- num: The 2MADe method is the only fence method that labels more lower outliers than upper ones in this dataset, with 3 and 12 respectively (Table 3, p. 390).

## Key Figures and Tables

- Figure 1 (p. 377): the four-step methodology → review, classify, evaluate, discuss.
- Figure 11 (p. 388): decision flowchart for choosing an outlier method for geomechanical data.
- Figure 12 (p. 388): the UCS test sequence and the sampled rock.
- Figure 13 (p. 389): estimated confidence ranges of all methods on the UCS data → the negative bounds of the wider fences are visible.
- Figure 14 (p. 390): fitted cumulative distribution functions of the UCS data → normal and logistic fits compared.
- Table 1 (p. 379): suggested IQR-based formulas with lower and upper fences.
- Table 2 (p. 385): relationships for the upper and lower bounds of Dixon's test.
- Table 3 (pp. 389-390): confidence interval and outlier count for all 22 methods on the UCS data.

## Limitations and Gaps

- The applicability judgement rests on one dataset of 157 UCS values from a single mine, so the ranking of methods is not tested on other geomechanical variables or other rock types, and no independent sample is used to check whether the labelled outliers are genuine measurement errors.
- The paper compares methods by the interval they produce and by the number of points they flag, but never by whether a flagged point is actually erroneous, so "accurate" here means producing a physically plausible interval rather than recovering a known ground truth.
- Statistical tests are dismissed partly on sample size grounds, yet the recommended fence methods are not calibrated against a sample-size-aware criterion; the paper offers no fence multiplier that changes with n.
- The review is limited to univariate methods applied to single variables and does not evaluate the multivariate methods it describes (Sect. 3, p. 378).
- Skewness is handled by the shape of the fences rather than by a distributional model, so no goodness-of-fit test decides whether a skew-adjusted fence is appropriate for a given dataset.

## Definitions

- **Fence labeling method** — a method that defines upper and lower thresholds and treats any data point outside that range as an outlier (Sect. 6, p. 392).
- **Statistical test** — a method that compares a test statistic with a critical value under a hypothesis (Sect. 6, p. 392).
- **SIQR rule** — a fence rule built on the semi-interquartile ranges of the left and right halves of the data, so each side of the box gets its own multiplier (Sect. 3, p. 379).
- **Medcouple (MC) boxplot** — a boxplot whose fences are adjusted by the medcouple, a robust measure of skewness (Sect. 3, p. 379).
- **Confidence interval (of a method)** — the range between the method's lower and upper fences, outside which values are labelled outliers (Sect. 4.1, p. 388).

## Key Equations

- `LF = Q1 - k x IQR`, `UF = Q3 + k x IQR` — Tukey's fences with multiplier k, 1.5 for inner and 3.0 for outer fences (Sect. 3, p. 379).
- `MAD = median(|x - median(x)|)` — median absolute deviation, the scale used by the MADe variants (Sect. 3, p. 385).
- `Z = (x - mean) / SD` — the standard score behind the Z-score and modified Z-score tests (Sect. 3, p. 386).

## Statistical Evidence

| Outcome | Metric | Value | CI | p | Locator |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Tukey's boxplot (1.5 IQR), UCS data | upper confidence bound | 266.10 MPa | — | — | Table 3, p. 389 |
| Tukey's boxplot (1.5 IQR), UCS data | upper outliers labelled | 10 | — | — | Table 3, p. 389 |
| Tukey's boxplot (3.0 IQR), UCS data | lower confidence bound | -63.90 MPa | — | — | Table 3, p. 389 |
| Tukey's boxplot (2.2 IQR), UCS data | lower confidence bound | -15.90 MPa | — | — | Table 3, p. 389 |
| MC boxplot, UCS data | upper confidence bound | 271.04 MPa | — | — | Table 3, p. 389 |
| MC boxplot, UCS data | upper outliers labelled | 8 | — | — | Table 3, p. 389 |
| SIQR rule, UCS data | lower confidence bound | 15.00 MPa | — | — | Table 3, p. 390 |
| SIQR rule, UCS data | upper outliers labelled | 11 | — | — | Table 3, p. 390 |
| Mix of SIQR and IQR, UCS data | lower confidence bound | 0.78 MPa | — | — | Table 3, p. 390 |
| Mix of SIQR and IQR, UCS data | upper outliers labelled | 13 | — | — | Table 3, p. 390 |
| 2MADe method, UCS data | lower outliers labelled | 3 | — | — | Table 3, p. 390 |
| 2MADe method, UCS data | upper outliers labelled | 12 | — | — | Table 3, p. 390 |
| 2SD method, UCS data | upper outliers labelled | 8 | — | — | Table 3, p. 390 |
| 3SD method, UCS data | lower confidence bound | -16.50 MPa | — | — | Table 3, p. 390 |
| Grubbs' test, UCS data | outliers labelled | Not applicable: the test could not be applied to this dataset | — | — | Table 3, p. 390 |

## Quotes

| Text | Locator | Module |
| :--- | :--- | :--- |
| "Using real geomechanical data, the applicability of these methods was examined based on four elements: data distribution, sensitivity to extreme values, sample size, and data skewness." | Abstract, p. 375 | interquartile_range |
| "The results indicated that statistical tests were less effective than fence labeling methods in detecting outliers in geomechanical data due to limitations in handling skewed data and small sample sizes." | Abstract, p. 375 | interquartile_range |
| "Fence labeling methods, specifically, the medcouple boxplot and semi-interquartile range rule, were identified as the most accurate outlier detection methods for geomechanical data" | Abstract, p. 375 | interquartile_range |
| "Moreover, Tukey's boxplot was found unsuitable for geomechanical data due to negative confidence intervals that conflicted with geomechanical principles." | Abstract, p. 375 | interquartile_range |
| "Geomechanical data are generally assumed to be normally distributed." | Sect. 4, p. 387 | interquartile_range |
| "Certain outlier detection methods, such as Doerffel, Chauvenet, and Grubbs, are suitable for symmetrically distributed data only." | Sect. 4, p. 387 | interquartile_range |
| "The dataset comprised 157 samples with a wide range of values, spanning from 32.10 MPa to 371.10 MPa." | Sect. 4.1, p. 388 | interquartile_range |
| "Fence labeling methods identify outliers by defining upper and lower thresholds and by considering any data point outside this range as an outlier." | Sect. 6, p. 392 | interquartile_range |
| "However, modified IQR-based methods, such as the MC boxplot and SIQR rule, appear to be the most accurate outlier detection methods in geomechanical data because they take into account the significant impact of skewness in outlier detection." | Sect. 6, p. 392 | interquartile_range |

## Remember This

- 22 methods, two families: fence labeling and statistical tests.
- One dataset: 157 UCS values, 32.10-371.10 MPa, Westwood Mine, Quebec.
- MC boxplot and SIQR rule labelled most accurate for skewed geomechanical data.
- Tukey's 2.2 and 3.0 IQR fences give negative UCS bounds, so they miss lower outliers.
- Peirce's test and sequential fences fail on 157 samples.

## Cited Works

- Tukey (1977) (method source) — the 1.5 and 3.0 IQR fences and the boxplot outlier labels [Sect. 3, p. 379].
- Grubbs (1950) (method source) — sample criteria for testing outlying observations, listed as reference 79 [Reference list, p. 395].
- Chauvenet's criterion (method source) — the criterion the review classifies as a statistical test [Sect. 3.2.3].
- Peirce's criterion (method source) — the pioneering outlier criterion the review cannot apply beyond 60 samples [Sect. 3.2.2].

---

Conversion: [`Dastjerdy et al., 2023_marked.md`](../../literature/markdowns/Dastjerdy et al., 2023_marked.md)
