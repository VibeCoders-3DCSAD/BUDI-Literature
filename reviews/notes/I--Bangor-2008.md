---
paper_id: I--Bangor-2008
first_author: Bangor
year: 2008
title: "An empirical evaluation of the system usability scale"
venue: "International Journal of Human-Computer Interaction"
doi: 10.1080/10447310802205776
type: journal article
designation: international
status: extracted
review_stream: literature
modules: [software_quality_evaluation]
module_rationale:
  software_quality_evaluation: "Benchmarks the System Usability Scale over 2,324 surveys from 206 studies and sets the score bands and adjective labels a SUS result is read against (pp. 576-592)."
---

## Summary

The article reports nearly a decade of System Usability Scale (SUS) data collected by one usability group on products at every stage of development. Across 2,324 surveys from 206 studies the mean score is 70.14 (s = 21.71) with a median of 75, and study means are tightly clustered between 30.00 and 93.93, which the authors read as evidence that the scale behaves consistently and that a single score can be benchmarked. The paper then supplies two interpretive devices: a seven-point adjective rating appended as an eleventh item, which correlates with the SUS score at r = .806, and acceptability ranges that call scores below 50 unacceptable, scores between 50 and 70 marginal, and scores above 70 acceptable. It closes with cautions that the score should not be read in isolation and that the usable range of study means is roughly half the nominal scale.

## Problem and Motivation

The SUS gives practitioners a single number, but not a way to say what the number means. The authors describe the common situation in which a researcher has run a test, has a SUS score, and cannot tell whether it is good, and they report that this question recurs on usability newsgroups (Section 1, p. 575). Practitioners had already invented an answer, the "university grade analog" that treats 90 to 100 as an A and 80 to 89 as a B, but the paper notes that this rule has no basis in the original instrument development and had never been validated (Section 3, p. 586). The paper therefore sets out to turn the accumulated data into a benchmark, to test whether the scale is stable across interfaces and users, and to attach an absolute reading to a score.

## Method

**Design.** Archival analysis of a single organisation's SUS results, reported as distributional statistics, statement-level and factor analysis, reliability analysis, comparisons by interface type and by participant age and gender, a pilot adjective scale, and one longitudinal case study.

**Sample.** 2,324 completed surveys collected over 206 studies since 1996, with a mean of 11.3 surveys per study; an age- and gender-coded subset of 213 surveys; and a pilot subset of 212 participants who also answered the adjective item (Section 2.2, p. 576; Section 2.7, p. 584; Section 3, p. 587).

**Context.** geography: United States, AT&T Labs usability testing with a participant pool the authors describe as spanning socioeconomic demographics; population: users of consumer and enterprise products, including phones, network equipment, IVR systems and web applications; setting: laboratory and field usability tests across the development lifecycle (Section 2.6, p. 583; Section 5, p. 591).

- About 90 percent of the data was collected with a modified form of the instrument: "cumbersome" in Statement 8 became "awkward" and "system" became "product" throughout, on the grounds that participants asked what "cumbersome" meant (Section 2.1, p. 576; Figure 1, p. 577).
- Aggregate statistics are reported at both levels, the individual survey and the study mean, because a practitioner interprets a single test against the distribution of study means rather than of individual responses (Section 2.2, p. 576; Table 2, p. 577).
- Each of the ten statements is described by its raw mean and standard deviation, by an absolute score that reverses the five negatively worded items, and by a score standardized within each respondent, so that statement effects can be separated from respondent severity (Section 2.3, p. 579; Table 4, p. 580).
- A factor analysis tests whether the ten items measure one dimension, and a Cronbach's alpha computed on the reversed absolute ratings tests internal consistency (Sections 2.4 and 2.5, p. 581).
- Surveys are grouped into six interface classes, each requiring at least 50 surveys, and compared by one-way analysis of variance with a Tukey post hoc test (Section 2.6, p. 583; Table 6, p. 583).
- The 213-survey subset coded for age and gender is used for a correlation between age and score and a two-tailed t test between women and men (Section 2.7, pp. 584-585).
- A seven-point adjective item, adapted from subjective image-quality scales, is appended to the ten statements and correlated with the SUS score (Section 3, pp. 586-587; Figure 10, p. 586).
- One product, a broadband self-installation kit, is tracked across 12 laboratory tests between 1999 and 2001 to show the score following design changes (Section 4, pp. 588-589; Figure 12, p. 589).

## Key Findings

- Study means concentrate in a narrow band: the study-level mean is 69.69 (s = 11.87) with a median of 70.91 and a range from 30.00 to 93.93, and fewer than 6 percent of study means fall below 50 (Section 2.2, p. 576; Table 2, p. 577).
- The individual surveys are negatively skewed, with a mean of 70.14 and a median of 75, while the distribution of study means is closer to normal (Section 2.2, pp. 576-577; Figures 2 and 3, pp. 578-579).
- The ten statements behave as one dimension rather than several: every pairwise correlation is significant at alpha = .01, one factor accounts for the common variance, and Cronbach's alpha is 0.911 (Sections 2.3 to 2.5, pp. 579-581; Table 5, p. 581).
- Interface type is associated with the score, with graphical interfaces highest at 75.24 and combined web and IVR interfaces lowest at 59.45, but most statements do not differ by interface and the authors keep the scale as a single overall score (Section 2.6, pp. 583-584; Table 6, p. 583).
- The only participant attribute with a detectable association is age, at r = -.203 (p = .003) on the 213-survey subset, and the authors treat that slope as too weak to interpret (Section 2.7, p. 585).
- Women and men do not differ in mean score, 71.6 against 70.2, on the same subset (Section 2.7, p. 585).
- The adjective item tracks the score closely, at r = .806 with a regression slope of 15.62, and the adjective means reproduce the acceptability bands: OK at 52.01, Good at 72.75, Excellent at 85.58 (Section 3, p. 587; Table 7, p. 587).
- Acceptability is stated in bands rather than a point: above 70 is acceptable, 70 and below is marginal and split into low and high, and below 50 is unacceptable (Section 5.1, pp. 591-592; Figure 13, p. 592).
- The score moves with product changes in the longitudinal case, from 62 in the first test, up after the first round of fixes, down when untested equipment or new software entered, and up again once the product stabilized (Section 4, p. 589; Figure 12, p. 589).

## Key Figures and Tables

- Table 2 (p. 577): survey-level and study-level summary statistics, the numbers most often quoted from this article.
- Table 3 (p. 579): quartile breakdown of survey means and study means, which sits behind the acceptability bands.
- Table 4 (p. 580): each statement's raw mean, absolute score and within-respondent standardized score.
- Table 6 (p. 583): mean SUS score by interface type with counts, the evidence behind the interface comparison.
- Table 7 (p. 587): mean score for each adjective rating, the calibration table for the eleventh item.
- Figure 13 (p. 592): the single chart that aligns quartiles, acceptability ranges and adjective ratings against the score axis.

## Limitations and Gaps

- The corpus is one organisation's usability tests rather than a probability sample of products or users, so the benchmark describes the work of a single lab even when the participant pool is broad (Section 5, p. 591).
- The range of study means is restricted to roughly half the nominal scale, which means the instrument discriminates within a narrow band and a mid-scale score reads worse than its number suggests (Section 5.1, p. 592).
- No model connects SUS scores to task success: the authors report that they have insufficient paired SUS and success data, so the relationship between the score and objective performance remains anecdotal (Section 2.2, p. 577; Section 5.1, p. 592).
- The adjective scale is validated on 212 participants, under 10 percent of the corpus, and had not been used across all six interface modalities when the paper was written (Section 3, p. 588).
- The age and gender analysis rests on 213 coded surveys, a subset the authors say is too small to support definitive claims (Section 2.7, p. 585).
- About 90 percent of the data comes from a modified instrument, so the benchmark describes the modified SUS rather than Brooke's original wording, and the paper does not separate the two (Section 2.1, p. 576).
- [unacknowledged] Variation between statements may reflect the mix of positively and negatively worded items or a left-side response bias rather than the construct, a possibility the authors raise but do not test (Section 2.3, p. 580).
- [unacknowledged] No confidence intervals accompany the study-mean statistics, so the precision of the benchmark itself is not reported.

## Definitions

- **System Usability Scale (SUS)** — a ten-item questionnaire scored on a five-point strength-of-agreement scale, producing a single score from 0 to 100 where a higher value means better perceived usability (Section 2.1, p. 576).
- **Study mean** — the average SUS score within one usability test; the paper's unit of analysis for benchmarking, with 206 such means in the corpus (Section 2.2, p. 576).
- **Absolute score** — a statement score after the five negatively worded items are reversed, so that a larger number always means a more positive response (Section 2.3, p. 579).
- **Range restriction** — the observed concentration of study means in a band narrower than the nominal 0 to 100 scale (Section 2.2, p. 576).
- **Acceptability range** — the band into which a score falls: not acceptable below 50, marginal in two halves between 50 and 70, acceptable above 70 (Section 5.1, p. 592).
- **Adjective rating** — a seven-point item from worst imaginable to best imaginable, appended to the ten statements so that a number carries a verbal label (Section 3, p. 586).
- **University grade analog** — the practitioners' rule of thumb that maps 90 to 100 onto an A and 80 to 89 onto a B, which the paper treats as unvalidated but broadly consistent with its data (Section 3, p. 586; Section 5.1, p. 591).

## Key Equations

- No scoring formula is stated: the paper defers the arithmetic to Brooke (1996) and reports only that the resulting score runs from 0 to 100 (Section 2.1, p. 576).
- The adjective calibration is a linear fit with slope m = 15.62 and correlation r = .806 between the SUS score and the seven-point rating; no intercept is reported (Section 3, p. 587).
- Internal consistency is Cronbach's alpha computed on the absolute ratings of the ten statements, reported as 0.911 (Section 2.5, p. 581).

## Statistical Evidence

| Outcome | Metric | Value | CI | p | Locator |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Completed SUS surveys | surveys | 2,324 | — | — | Section 2.2, p. 576 |
| Studies contributing them | studies | 206 | — | — | Section 2.2, p. 576 |
| Surveys per study | surveys | 11.3 (mean) | — | — | Section 2.2, p. 576 |
| Mean SUS, all surveys | score | 70.14 (s = 21.71) | — | — | Section 2.2, p. 576 |
| Median SUS, all surveys | score | 75 | — | — | Section 2.2, p. 576 |
| Mean of study means | score | 69.69 (s = 11.87) | — | — | Table 2, p. 577 |
| Median of study means | score | 70.91 | — | — | Table 2, p. 577 |
| Range of study means | score | 30.00 to 93.93 | — | — | Table 2, p. 577 |
| Mean of within-study standard deviations | score | 18.00 | — | — | Section 2.2, p. 576 |
| Study means below 50 | proportion | under 6% | — | — | Section 2.2, p. 576 |
| Cronbach's alpha, ten statements | alpha | 0.911 | — | — | Section 2.5, p. 581 |
| Highest-scoring interface type | score | 75.24 (GUI, n = 208) | — | — | Table 6, p. 583 |
| Lowest-scoring interface type | score | 59.45 (Web/IVR, n = 50) | — | — | Table 6, p. 583 |
| Interface-type comparison | F test | — | — | < .001 | Section 2.6, p. 583 |
| Homogeneity of variance | Levene | 1.02 | — | .405 | Section 2.6, p. 583 |
| Surveys coded for age and gender | surveys | 213 | — | — | Section 2.7, p. 584 |
| Age and SUS score | r | -.203 | — | .003 | Section 2.7, p. 585 |
| Mean score, men versus women | score | 70.2 (s = 19.2) vs 71.6 (s = 17.4) | — | .586 | Section 2.7, p. 585 |
| Participants answering the adjective item | participants | 212 | — | — | Section 3, p. 587 |
| Adjective rating and SUS score | r | .806 | — | — | Section 3, p. 587 |
| Adjective rating regression slope | slope | 15.62 | — | — | Section 3, p. 587 |
| Case-study usability tests | tests | 12 | — | — | Section 4, p. 588 |

## Quotes

| Text | Locator | Module |
| :--- | :--- | :--- |
| "This article presents nearly 10 year's worth of System Usability Scale (SUS) data collected on numerous products in all phases of the development lifecycle." | Abstract, p. 574 | software_quality_evaluation |
| "Since we began collecting data with the SUS in 1996, 2,324 surveys have been completed over the course of 206 studies." | Section 2.2, p. 576 | software_quality_evaluation |
| "One interesting characteristic of the SUS scores that has been observed is a rather robust range restriction for study means." | Section 2.2, p. 576 | software_quality_evaluation |
| "Brooke (1996, p. 194) cautioned that “scores for individual items are not meaningful on their own.”" | Section 2.3, p. 579 | software_quality_evaluation |
| "the SUS score should not be used in isolation to make absolute judgments about the “goodness” of a given product" | Section 5.1, p. 591 | software_quality_evaluation |
| "Products with scores of less than 50 should be cause for significant concern and are judged to be unacceptable." | Section 5.1, p. 592 | software_quality_evaluation |
| "a score of 50 does not represent a product that is “half as good” as a product that scores 100 but rather is likely an indication of a serious usability failure for that product" | Section 5.1, p. 592 | software_quality_evaluation |
| "At this point, the data used to validate the adjective rating scale represent less than 10% of all of the surveys discussed in this study." | Section 3, p. 588 | software_quality_evaluation |
| "approximately 90% of the SUS data presented in this article was collected using a slightly modified form of the original SUS" | Section 2.1, p. 576 | software_quality_evaluation |

## Remember This

- One score is meant to be read against the distribution of study means, not against the 0 to 100 scale.
- Study means sit between 30 and 94, so the usable band is about half the nominal scale.
- Below 50 is unacceptable, 50 to 70 is marginal in two halves, above 70 is acceptable.
- The adjective label is calibrated, not decorative: OK 52, Good 73, Excellent 86.
- The benchmark comes from one lab's tests and is unconnected to task success.

## Cited Works

- Brooke (1996) (method) — the original SUS instrument and its scoring, which this paper benchmarks [p. 574; p. 576]
- Lewis (1995, 2002) (method) — psychometric evaluation of the SUS and of the post-study system usability questionnaire [Table 1, p. 575]
- Kirakowski (1994); Kirakowski and Corbett (1993); Kirakowski, Claridge, and Whitehand (1998) (method) — the SUMI and WAMMI instruments used as comparators [Table 1, p. 575]
- Igbaria and Nachman (1991); Lund (2001) (method) — further usability questionnaires in the comparison table [Table 1, p. 575]
- Finstad (2006) (method) — independent evidence that respondents struggled with "cumbersome" in Statement 8 [Section 2.1, p. 576]
- Friedman and Amoo (1999) (method) — the left-side response bias the paper considers as an explanation for statement differences [Section 2.3, p. 580]
- Bangor (2000); Olacsi (1998) (method) — the subjective image-quality scale the adjective item was adapted from [Section 3, p. 586]
- Everett, Byrne, and Greene (2006); Kostov, Ozawa, and Matsuura (2004) (context) — later applications of the SUS to voting and wearable interfaces [Section 5, p. 591]
- ISO (1998) (method) — the guidance that a usability judgment should combine the score with success and failure evidence [Section 5.1, p. 591]

---

Conversion: [`2008-Bangor_et_al.md`](../../literature/markdowns/2008-Bangor_et_al.md)
