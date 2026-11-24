---
paper_id: I--Bhutta-2023
first_author: Bhutta
year: 2023
title: "The Smart Money is in Cash? Financial Literacy and Liquid Savings Among U.S. Families"
venue: "Journal of Accounting and Public Policy, 42(2), 107000"
doi: 10.1016/j.jaccpubpol.2022.107000
type: journal-article
designation: international
status: extracted
review_stream: study
modules: [savings_debt_management, financial_planning]
module_rationale:
  savings_debt_management: "The outcome variable is whether a family holds three months of non-discretionary expenses in liquid savings, an emergency-fund measure (Section 2, p. 8; Table 3, pp. 18-19)."
  financial_planning: "The paper tests the planners' three-to-six-month emergency-fund rule against reported family behaviour and treats the fund as the first step in a financial plan (Section 1, p. 3)."
---

## Summary

Using the 2016 and 2019 waves of the U.S. Survey of Consumer Finances, the paper asks why so many families hold almost no liquid savings. It finds that more than half of U.S. families do not have three months of their own non-discretionary expenses in liquid assets, and that objective financial literacy (the three Lusardi-Mitchell questions) predicts holding three months of expenses after controlling for usual income, income and expense volatility, education, parental education and inheritance. The association survives across the income distribution and inside the top tercile of illiquid wealth, which the authors read as evidence that the "wealthy hand-to-mouth" pattern reflects financial mistakes rather than deliberate portfolio choice.

## Problem and Motivation

Professional planners recommend an emergency fund of three to six months of expenses and often rank it above debt repayment and retirement saving, yet survey evidence suggests a large share of families could not cover an unexpected expense from savings. Competing explanations exist: low income, income volatility, high housing or debt commitments, and pure preference for illiquidity. The paper isolates financial knowledge as a separate predictor of the emergency fund from these alternatives (Section 1, pp. 3-4).

## Method

**Design.** Observational cross-sectional regression on a repeated cross-section; the authors use no design label beyond "analysis".

**Sample.** Families in the 2016 and 2019 SCF waves (unit: family); the body does not print an analytic N, and the SCF's dual-frame design over-samples wealthy families, so tercile counts are unequal (Note 28, p. 22).

**Context.** geography: United States; population: nationally representative sample of U.S. families, mean usual income about $105,000 and median "normal income" $59,000 (Table 1, p. 8); setting: secondary survey data, no intervention.

- Non-discretionary monthly expenses are constructed for each family from SCF records plus CEX-based rule-of-thumb allowances for items the SCF does not probe, for example housing maintenance at 1 percent of home value and vehicle maintenance at $500 per vehicle per year (Section 2, p. 9).
- The outcome is a binary indicator that liquid assets cover at least three months of these expenses; Figure 1 and Figure 2 report the distribution in months of expenses (pp. 28-30).
- Financial literacy is measured by the three questions on interest rates, inflation and diversification that the SCF added in 2016, coded as all three correct versus at least one wrong, with "don't know" scored as wrong (Section 2, p. 10).
- Equation 1 regresses the binary outcome on literacy, self-rated financial knowledge, usual income, income and expense shocks, education, demographics and survey-year fixed effects (Section 4, p. 17).
- Robustness checks drop self-rated knowledge, split the three questions, use the fraction correct, and restrict the sample by illiquid-wealth tercile (Section 5, pp. 22-24).

## Software

- Not reported.

## Key Findings

- More than half of U.S. families do not have three months of non-discretionary expenses in liquid savings (Abstract, p. 1).
- Only 26 percent of families in the first income quartile (incomes below about $30,000) have three months of expenses in liquid savings, against 49 percent of all families (Section 2, p. 14).
- In the sparse specification, answering all three literacy questions correctly is associated with an 18.5 percentage point, or 38 percent at the mean, higher propensity to hold three months of expenses (Table 3, column 1, p. 18).
- With the full control set the estimate falls to 8.1 percentage points, or about 17 percent, and remains significant at the 1 percent level (Table 3, column 6, p. 23).
- A 10 percent increase in usual income is associated with about a 1.7 percentage point higher propensity to hold three months of expenses (Table 3, column 3, p. 18).
- A recent large negative income shock is associated with a 9 percentage point lower likelihood of holding three months of expenses (Table 3, column 4, p. 18).
- Among the wealthiest tercile by illiquid wealth, those answering all three questions correctly are 9 percentage points, or 11 percent, more likely to hold three months of expenses (Section 1, p. 6).

## Key Figures and Tables

- Figure 1 (p. 29): correlation between the literacy measure and other knowledge proxies — the objective measure is not simply self-rated knowledge.
- Figure 2 (p. 30): liquid savings in months of a family's own recurring expenses — the distribution is heavily massed at or near zero.
- Figure 3 (p. 31): liquid, quasi-liquid and housing wealth in months of expenses — the gap between liquid and quasi-liquid holdings is where the "wealthy hand-to-mouth" group sits.
- Table 3 (pp. 18-23): the six-column regression — every control set keeps literacy positive and significant.

## Limitations and Gaps

- The paper is observational: literacy is not randomly assigned, so the estimates are associations and the authors do not claim a causal effect (Section 1, p. 4).
- [unacknowledged] The emergency-fund outcome depends on a constructed non-discretionary expense measure, and the paper does not test how sensitive the headline shares are to the CEX-based allowances for items the SCF does not record.
- [unacknowledged] No analytic N and no sampling weights or standard errors adjusted for the SCF's multiple imputation are reported in the body; the note cannot state the effective sample size.
- [unacknowledged] The PDF is the 2021 FEDS working paper (2021-076), not the 2023 journal article, so page numbers and any copy-edited wording in the journal version will differ.
- [unacknowledged] The measure of financial literacy rests on three questions asked in only two survey waves, so the design cannot separate literacy from cohort or wave effects.

## Definitions

- **Non-discretionary expenses** — the recurring expenses a family cannot easily cut, used as the denominator of the three-month rule.
- **Usual income** — an SCF variable approximating permanent income, used instead of current income.
- **Wealthy hand-to-mouth** — families with substantial illiquid wealth but little liquid savings, previously read as portfolio optimisation.

## Statistical Evidence

| Outcome | Metric | Value | CI | p | Locator |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Families with three months of expenses in liquid savings, all families | percent | 49 | — | — | Section 2, p. 14 |
| Families with three months of expenses, first income quartile | percent | 26 | — | — | Section 2, p. 14 |
| Literacy (all three correct) and three-month fund, sparse specification | percentage points | 18.5 | — | <0.01 | Table 3, column 1, p. 18 |
| Literacy and three-month fund, sparse specification | percent at the mean | 38 | — | — | Section 4, p. 18 |
| Literacy and three-month fund, full controls | percentage points | 8.1 | — | <0.01 | Table 3, column 6, p. 23 |
| Literacy and three-month fund, full controls | percent increase | 17 | — | — | Section 1, p. 5 |
| Usual income (10 percent higher) and three-month fund | percentage points | 1.7 | — | — | Table 3, column 3, p. 18 |
| Recent large negative income shock and three-month fund | percentage points | -9 | — | — | Table 3, column 4, p. 18 |
| Literacy and three-month fund, top illiquid-wealth tercile | percentage points | 9 | — | — | Section 1, p. 6 |
| Literacy and three-month fund, top illiquid-wealth tercile | percent | 11 | — | — | Section 1, p. 6 |
| Mean usual annual income in sample | USD | 105,000 | — | — | Table 1, p. 8 |
| Median "normal" annual income in sample | USD | 59,000 | — | — | Note 15, p. 8 |

## Quotes

| Text | Locator | Module |
| :--- | :--- | :--- |
| "Most financial advisors recommend storing three to six months of expenses in liquid assets in case of an emergency." | Abstract, p. 1 | financial_planning |
| "Yet we estimate that more than half of U.S. families do not have at least three months of their non-discretionary expenses in liquid savings." | Abstract, p. 1 | savings_debt_management |
| "We find that financial literacy is strongly predictive of having three months of liquid savings, controlling for income, income variability, and even parental resources." | Abstract, p. 1 | savings_debt_management |
| "These results indicate that accumulation of an emergency fund is not simply a function of income." | Abstract, p. 1 | savings_debt_management |
| "This suggests that the phenomenon of 'wealthy hand-to-mouth' families may reflect financial mistakes rather than portfolio optimization." | Abstract, p. 1 | financial_planning |
| "Many financial planners indicate that establishing these funds should be the very first step in a families' financial plan." | Section 1, p. 3 | financial_planning |

## Remember This

- Over half of U.S. families hold under three months of expenses in liquid savings.
- Literacy raises the three-month fund by 8.1 points with full controls, 18.5 points without them.
- The effect holds across income and even in the wealthiest illiquid tercile.
- Income shocks deplete the emergency fund by about 9 points on their own.
- Observational design: associations, not causal effects.

## Cited Works

- Lusardi, Mitchell (2011) (measure) — the three financial literacy questions used as the treatment variable [Section 2, p. 10]
- Lusardi et al. (2011) (evidence) — nearly half of families could not manage a $2,000 expense [Section 1, p. 4]
- Larrimore et al. (2017) (evidence) — about 40 percent would not cover a $400 expense from cash or equivalent [Section 1, p. 4]
- Bricker et al. (2016) (method) — SCF sampling design with its wealth over-sample [Note 13, p. 8]
- Allgood, Walstad (2016) (evidence) — self-rated knowledge acts independently of objective literacy [Section 4, p. 18]

---

Conversion: [`Bhutta et al., 2023_marked.md`](../../literature/mds/Bhutta et al., 2023_marked.md)
