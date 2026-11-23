---
paper_id: I--Machfud-2023
first_author: Machfud
year: 2023
title: "Optimalisasi Konsumsi Pangan pada Rumah Tangga Berpendapatan Rendah di DKI Jakarta (Optimization of Food Consumption Among Low Income Households in DKI Jakarta)"
venue: "Jurnal Ilmu Gizi dan Dietetik, 2(1), 37-44"
doi: 10.25182/jigd.2023.2.1.37-44
type: journal-article
designation: international
status: extracted
review_stream: study
modules: [budgeting, linear_programming]
module_rationale:
  budgeting: "The paper starts from what the lowest-income quintile actually spends on food and rebuilds a daily food basket within that same expenditure ceiling (Recommendation section, p. 41)."
  linear_programming: "Four least-cost food-composition models are solved with linear programming against energy, protein and dietary-diversity constraints (Recommendation section, p. 41; Table 5, p. 42)."
---

## Summary

The paper describes food consumption in the poorest 20 percent of households in DKI Jakarta and then uses linear programming to build cheaper food baskets that still meet Indonesian dietary targets. Using the 2021 Susenas of the province (5,890 households), it shows that quintile 1 households are energy-deficient (79.1 percent of recommended intake) with a low dietary diversity score of 67.2, and that food takes the largest share of their spending. Four LP models reach 90 to 110 percent of the energy and protein reference intakes and lift the Desirable Dietary Pattern score to between 80 and 97 at a daily cost of Rp10,649 to Rp15,756 per capita, which is below what those households currently spend.

## Problem and Motivation

Low purchasing power limits both the quantity and the variety of food a household can buy, and in Indonesia the share of spending on food falls as income rises (Engel's law). If the cheapest acceptable basket costs less than current spending, then the deficit is a choice problem as much as an income problem. The paper tests that by optimising a basket under the households' own budget (Introduction and Results, pp. 37-40).

## Method

**Design.** Descriptive secondary-data study followed by a linear-programming optimisation; the authors label the design descriptive.

**Sample.** 5,890 households, all households in the 2021 Susenas of DKI Jakarta (unit: household), analysed by income quintile with quintile 1 as the target group (Abstract, p. 37).

**Context.** geography: DKI Jakarta, Indonesia; population: households in the lowest 20 percent of the income distribution; setting: national socioeconomic survey, no intervention.

- Households are grouped into income quintiles and food and non-food expenditure shares are compared across them (Results, pp. 37-39).
- Energy and protein adequacy are computed against the 2,100 kcal and 57 g per capita per day references, and diet quality is scored with the Desirable Dietary Pattern (PPH) instrument (Table 2 and Table 3, Results section).
- The optimisation minimises cost subject to four constraint sets: energy within 90 to 110 percent of 2,100 kcal, protein at least 57 g, eight food groups represented, and only foods habitually eaten in Jakarta (Recommendation section, p. 41).
- Four models are generated with different food-group and weight combinations, and each is compared with actual intake on energy, protein, PPH score and cost (Table 4, p. 41; Table 5, p. 42).
- Model 3 is then checked against a spending ceiling of about half of quintile 1 food expenditure (Recommendation section, p. 41).

## Software

- Linear programming solver not named; the model specification and food list are printed.

## Key Findings

- The food share of total household expenditure falls as income rises, and quintile 1 spends on average Rp479,419 per capita per month on food against Rp309,500 on non-food (Results, p. 38).
- Prepared food and beverages take 33.9 percent of quintile 1 food spending, animal foods 20.1 percent and cereals 11.7 percent (Results, p. 39).
- Quintile 1 intake is 1,662 kcal per capita per day, 79.1 percent of the reference, classified as a moderate deficit, while protein at 55.1 g reaches 96.7 percent (Table 2).
- The PPH score rises with income and quintile 1 reaches only 67.2 against an ideal of 100 (Table 3).
- Model 1 reaches 2,240 kcal (106.7 percent), 61.5 g protein and a PPH score of 97.0 at Rp15,756 per capita per day, below the Rp15,981 spent on actual intake (Table 5, p. 42).
- Model 4 is the cheapest at Rp10,649 and still reaches 2,124 kcal and a PPH score of 80.0, though protein falls to 51.9 g or 91.1 percent of the reference (Table 5, p. 42).
- Model 3 costs Rp11,787, meets 101.9 percent of energy and 100.2 percent of protein, and raises the PPH score from 67.2 to 85.2 (Table 5, p. 42).

## Key Figures and Tables

- Table 1: expenditure shares by income quintile — food share declines with income, in line with Engel's law.
- Table 2: energy and protein intake by income class — only quintile 1 is energy-deficient.
- Table 3: PPH score by income class — diversity improves with income but stays below 100 everywhere.
- Table 4 (p. 41): the four recommended daily food baskets with gram weights by food group — models trade variety against cost.
- Table 5 (p. 42): energy, protein, PPH score and cost of actual intake against the four models — the core comparison of the paper.

## Limitations and Gaps

- The optimisation minimises cost only: it does not model household preferences, cooking time, or the intra-household distribution of food, so a cheaper basket is not shown to be an acceptable one.
- [unacknowledged] The models are built from average consumption of the quintile rather than from individual households, so no statement is possible about how many households could actually adopt each basket.
- [unacknowledged] Only energy, protein and the PPH score constrain the models; fat, micronutrients and food safety are not constrained despite being named as objectives in the introduction.
- [unacknowledged] No sensitivity analysis is reported for food prices, which are the dominant input to a cost-minimising model in an urban market.
- [unacknowledged] The paper reports no behavioural test: whether households would buy the recommended basket is not investigated.

## Definitions

- **PPH (Pola Pangan Harapan)** — Desirable Dietary Pattern, an Indonesian score for diet diversity and balance with an ideal value of 100.
- **TKE** — energy adequacy level, intake as a percentage of the energy reference.
- **TKP** — protein adequacy level, intake as a percentage of the protein reference.
- **Quintile 1** — the lowest 20 percent of households by expenditure.

## Key Equations

- `Minimise total cost = sum of unit price times grams` — objective of the food-composition LP.
- `0.9 x 2100 <= energy <= 1.1 x 2100` — energy constraint band for each model.
- `protein >= 57 g` — protein constraint at the reference intake.

## Statistical Evidence

| Outcome | Metric | Value | CI | p | Locator |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Households in the 2021 DKI Jakarta Susenas | households | 5,890 | — | — | Abstract, p. 37 |
| Quintile 1 monthly food expenditure | Rp per capita | 479,419 | — | — | Results, p. 38 |
| Quintile 1 monthly non-food expenditure | Rp per capita | 309,500 | — | — | Results, p. 38 |
| Quintile 1 share of food spending on prepared food and drink | percent | 33.9 | — | — | Results, p. 39 |
| Quintile 1 share of food spending on animal foods | percent | 20.1 | — | — | Results, p. 39 |
| Quintile 1 share of food spending on cereals | percent | 11.7 | — | — | Results, p. 39 |
| Actual intake, quintile 1: energy | kcal per capita per day | 1,662 | — | — | Table 2 |
| Actual intake, quintile 1: energy adequacy | percent of reference | 79.1 | — | — | Table 2 |
| Actual intake, quintile 1: protein | g per capita per day | 55.1 | — | — | Table 2 |
| Actual intake, quintile 1: protein adequacy | percent of reference | 96.7 | — | — | Table 2 |
| Actual intake, quintile 1: PPH score | score | 67.2 | — | — | Table 3 |
| Actual intake: daily cost | Rp per capita | 15,981 | — | — | Table 5, p. 42 |
| Model 1: energy | kcal per capita per day | 2,240 | — | — | Table 5, p. 42 |
| Model 1: energy adequacy | percent of reference | 106.7 | — | — | Table 5, p. 42 |
| Model 1: protein | g per capita per day | 61.5 | — | — | Table 5, p. 42 |
| Model 1: protein adequacy | percent of reference | 108.0 | — | — | Table 5, p. 42 |
| Model 1: PPH score | score | 97.0 | — | — | Table 5, p. 42 |
| Model 1: daily cost | Rp per capita | 15,756 | — | — | Table 5, p. 42 |
| Model 2: energy | kcal per capita per day | 2,165 | — | — | Table 5, p. 42 |
| Model 2: energy adequacy | percent of reference | 103.1 | — | — | Table 5, p. 42 |
| Model 2: protein | g per capita per day | 61.4 | — | — | Table 5, p. 42 |
| Model 2: protein adequacy | percent of reference | 107.7 | — | — | Table 5, p. 42 |
| Model 2: PPH score | score | 94.4 | — | — | Table 5, p. 42 |
| Model 2: daily cost | Rp per capita | 13,145 | — | — | Table 5, p. 42 |
| Model 3: energy | kcal per capita per day | 2,139 | — | — | Table 5, p. 42 |
| Model 3: energy adequacy | percent of reference | 101.9 | — | — | Table 5, p. 42 |
| Model 3: protein | g per capita per day | 57.1 | — | — | Table 5, p. 42 |
| Model 3: protein adequacy | percent of reference | 100.2 | — | — | Table 5, p. 42 |
| Model 3: PPH score | score | 85.2 | — | — | Table 5, p. 42 |
| Model 3: daily cost | Rp per capita | 11,787 | — | — | Table 5, p. 42 |
| Model 4: energy | kcal per capita per day | 2,124 | — | — | Table 5, p. 42 |
| Model 4: energy adequacy | percent of reference | 101.1 | — | — | Table 5, p. 42 |
| Model 4: protein | g per capita per day | 51.9 | — | — | Table 5, p. 42 |
| Model 4: protein adequacy | percent of reference | 91.1 | — | — | Table 5, p. 42 |
| Model 4: PPH score | score | 80.0 | — | — | Table 5, p. 42 |
| Model 4: daily cost | Rp per capita | 10,649 | — | — | Table 5, p. 42 |

## Quotes

| Text | Locator | Module |
| :--- | :--- | :--- |
| "The share of household food expenditure decreased along with the increase in income class." | Abstract, p. 37 | budgeting |
| "Households in quintile 1 were food insecure, had moderate energy deficits, and had less diverse consumption patterns." | Abstract, p. 37 | budgeting |
| "The food consumption optimization model used linear programming and generated 4 models." | Abstract, p. 37 | linear_programming |
| "Each model could fulfill the energy and protein needs of 90-110% RDA and increase the DDP score 80-97 with costs of Rp10,649-Rp15,756, which was below the actual expenditure." | Abstract, p. 37 | linear_programming |
| "By selecting the right food and using the expenditure allocation maximum equal to quintile 1 household food expenditure, energy, and protein adequacy can still be fulfilled and the DDP score can still be increased." | Abstract, p. 37 | budgeting |

## Remember This

- 5,890 Jakarta households; quintile 1 eats 1,662 kcal, 79.1 percent of the reference.
- Food takes the dominant share of quintile 1 spending, led by prepared food and drink.
- Four least-cost LP baskets beat actual intake on energy, protein and diversity.
- Costs run Rp10,649 to Rp15,756 per capita per day, under current spending.
- The model constrains nutrition only, not preference or acceptability.

## Cited Works

- Gevisioner et al. (2015) (method) — definition of the PPH score used to grade diets [Results, p. 40]
- Dewi, Utami (2017) (evidence) — income and food expenditure relate significantly to PPH score [Results, p. 40]
- Hanum (2017) (evidence) — expenditure allocation between food and non-food differs by income [Results, p. 38]
- Clements, Si (2017) (theory) — Engel's law as the frame for the food-share result [Results, p. 38]
- Iyan et al. (2016) (evidence) — prepared food leads per capita food spending in Indonesia [Results, p. 39]

---

Conversion: [`Machfud & Martianto, 2023_marked.md`](../../literature/mds/Machfud & Martianto, 2023_marked.md)
