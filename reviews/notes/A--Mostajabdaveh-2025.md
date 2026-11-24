---
paper_id: A--Mostajabdaveh-2025
first_author: Mostajabdaveh
year: 2025
title: "A Branch-and-Price Algorithm for Fast and Equitable Last-Mile Relief Aid Distribution"
venue: "European Journal of Operational Research, 324(2), 522-537"
doi: 10.1016/j.ejor.2025.01.032
type: journal-article
designation: algorithm
status: extracted
review_stream: study
modules: [linear_programming]
module_rationale:
  linear_programming: "The problem is formulated as a mixed-integer program with an epsilon-constraint treatment of a bi-objective function and solved by branch-and-price (Section 3, pp. 11-16; Section 4, p. 17)."
---

## Summary

The paper plans how to route vehicles from a distribution centre to shelters and how much relief aid to hand out at each stop when supplies fall short of demand. Fairness is measured by a Gini-based index of unsatisﬁed demand and efficiency by total travel time, and the two are combined through an epsilon-constraint formulation. The authors derive structural properties of the optimal allocation, add valid inequalities, and solve the resulting mixed-integer program with branch-and-price. On data from the Van earthquake and a projected Istanbul earthquake, branch-and-price closes the optimality gap to under 0.01 percent where a commercial solver stalls at 3.5 to 5.2 percent, and the bi-objective plan lowers distributional inequity by 34 percent without giving up delivery time.

## Problem and Motivation

Pre-positioned relief supplies rarely cover all demand after a major earthquake, so the allocation of what exists across shelters raises an explicit equity question alongside the routing one. Standard vehicle-routing models minimise time or cost and treat fairness as an afterthought, which can leave some shelters systematically under-served. The paper makes the trade-off explicit and provides an exact method that is fast enough for realistic instance sizes (Section 1, pp. 2-4).

## Method

**Design.** Operations-research modelling paper: mixed-integer programming formulation, structural analysis, branch-and-price algorithm, and computational experiments on two case datasets.

**Sample.** Two realistic instances: the Van (Turkey) earthquake case and predicted demand for the Kartal district of Istanbul, each solved across four instance types (Kartal A, Kartal T, Kartal VT, Kartal VTL) (Section 5, p. 24; Table 5, p. 26).

**Context.** geography: Van, Turkey (past earthquake) and Kartal, Istanbul (projected); population: shelters and affected residents; setting: computational study, no field deployment.

- The bi-objective model minimises a weighted sum of average unsatisfied demand per victim and Gini's mean absolute difference of unsatisfied demand across victims, and separately minimises total travel time (Section 3.1, pp. 11-13).
- The epsilon-constraint method traces the Pareto front by fixing one objective as a constraint while optimising the other (Section 3.2, p. 14).
- Structural properties of the optimal allocation are derived so that deliveries can be computed directly once routes are fixed, which shrinks the formulation (Section 3.3, pp. 15-16).
- Branch-and-price places route-deliveries in the master problem and prices new columns with a shortest-path-type subproblem solved in Gurobi 9.5 and accelerated by a GRASP heuristic (Section 4, pp. 17-21).
- Results compare branch-and-price with the same model solved directly in a commercial MIP solver, reporting gap, run time, nodes and columns (Tables 4-5, pp. 25-26).

## Software

- Gurobi 9.5 for the pricing problem (Section 4, p. 20)
- GRASP heuristic for pricing acceleration (Section 4, p. 20)
- Commercial MIP solver as the benchmark (Section 5, p. 24)

## Key Findings

- Branch-and-price reduces the average optimality gap to between 0.003 and 0.007 percent across instance types, against 3.5 to 5.2 percent for the direct MIP solve (Table 5, p. 26).
- Average run time falls from 5,400 to 7,200 seconds for the MIP solver to 251 to 932 seconds for branch-and-price (Table 5, p. 26).
- The bi-objective plan cuts inequity in aid distribution by 34 percent without worsening total travel time (Abstract, p. 2).
- Under very loose or very tight time constraints, a lexicographic rule that maximises demand coverage first and fairness second performs well; under moderately restrictive time limits a balanced plan is needed to avoid inequitable outcomes (Abstract, p. 2; Section 5, p. 23).
- The Gini-based equity measure makes the fairness cost of a time-minimising plan visible: the Pareto front shows how much inequity is bought by each minute of travel time saved (Section 5, pp. 22-24).

## Key Figures and Tables

- Figure 3: Pareto front between inequity and travel time — the shape of the trade-off justifies the epsilon-constraint approach.
- Figure 4 (p. 24): map of Kartal with shelters and the distribution centre — the spatial layout behind the Istanbul instances.
- Table 4: computational results for the Van case — branch-and-price versus the MIP solver.
- Table 5 (p. 26): computational results for the Kartal case — the gap and run-time comparison quoted above.

## Limitations and Gaps

- The model assumes demand at each shelter is known at planning time, so it does not handle the demand uncertainty that dominates real post-disaster allocation.
- [unacknowledged] Fairness is measured on unsatisfied demand only; the paper does not test whether the Gini-based index produces allocations that victims or relief agencies would judge fair.
- [unacknowledged] The case data are one observed earthquake and one projected scenario, so the algorithm's advantage is not shown to generalise to other geographies or supply configurations.
- [unacknowledged] The epsilon-constraint Pareto front is explored at a fixed epsilon grid; the paper does not report how sensitive the recommended plan is to that grid.
- [unacknowledged] The PDF is the arXiv preprint (2512.19882, December 2025), not the journal version, so the appendix and pagination in this note follow the preprint.

## Definitions

- **Gini's mean absolute difference** — the average absolute difference in unsatisfied demand between all pairs of victims, the inequity component of the objective.
- **Branch-and-price** — branch-and-bound in which columns (route-deliveries) are generated on demand by solving a pricing subproblem.
- **Epsilon-constraint method** — Pareto-front generation by optimising one objective subject to a bound on the other.
- **Lexicographic optimisation** — optimising objectives in strict priority order rather than as a weighted sum.

## Key Equations

- `min (1-lambda) * travel time + lambda * inequity` — weighted bi-objective form used for the epsilon-constraint sweep.
- `Gini = mean absolute difference of unsatisfied demand across victims` — the fairness term.

## Statistical Evidence

| Outcome | Metric | Value | CI | p | Locator |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Inequity reduction from the bi-objective plan | percent | 34 | — | — | Abstract, p. 2 |
| Direct MIP solve, average gap, Kartal A | percent | 0.000 | — | — | Table 5, p. 26 |
| Direct MIP solve, average gap, Kartal T | percent | 5.148 | — | — | Table 5, p. 26 |
| Direct MIP solve, average gap, Kartal VT | percent | 3.834 | — | — | Table 5, p. 26 |
| Direct MIP solve, average gap, Kartal VTL | percent | 5.179 | — | — | Table 5, p. 26 |
| Direct MIP solve, average time, Kartal T | seconds | 7,200.0 | — | — | Table 5, p. 26 |
| Direct MIP solve, average time, Kartal VTL | seconds | 5,400.1 | — | — | Table 5, p. 26 |
| Branch-and-price, average gap, all types | percent | 0.003-0.007 | — | — | Table 5, p. 26 |
| Branch-and-price, average time, Kartal A | seconds | 250.6 | — | — | Table 5, p. 26 |
| Branch-and-price, average time, Kartal T | seconds | 931.6 | — | — | Table 5, p. 26 |
| Branch-and-price, average nodes, Kartal T | nodes | 308 | — | — | Table 5, p. 26 |

## Quotes

| Text | Locator | Module |
| :--- | :--- | :--- |
| "In major disasters, prepositioned supplies often fall short of meeting all demands." | Abstract, p. 2 | linear_programming |
| "To balance efficiency and equity, we formulate a bi-objective problem: minimizing a Gini-index-based measure of inequity in unsatisfied demand for fair distribution and minimizing total travel time for timely delivery." | Abstract, p. 2 | linear_programming |
| "Our bi-objective approach reduces aid distribution inequity by 34% without compromising efficiency." | Abstract, p. 2 | linear_programming |
| "Computational tests on realistic datasets ... show that the B&P algorithm significantly outperforms commercial MIP solvers." | Abstract, p. 2 | linear_programming |
| "When time constraints are very loose or tight, lexicographic optimization prioritizing demand coverage over fairness is effective." | Abstract, p. 2 | linear_programming |

## Remember This

- Bi-objective routing and allocation for relief aid, equity measured by a Gini index.
- Branch-and-price reaches under 0.01 percent gap in hundreds of seconds.
- A commercial MIP solver stalls at 3.5 to 5.2 percent gap after 1.5 to 2 hours.
- Fairness costs almost nothing: 34 percent less inequity at equal travel time.
- Demand is treated as known, not stochastic.

## Cited Works

- Karsu, Morton (2015) (theory) — social welfare functions as the frame for fairness measures [Section 1, p. 3]
- Adler (2019) (theory) — equity measures for resource allocation [Section 1, p. 3]
- Chen, Hooker (2021) (theory) — social welfare functions in optimisation [Section 1, p. 3]
- Pecin et al. (2017) (method) — pricing as the bottleneck in branch-and-price [Section 4, p. 20]
- Resende, Ribeiro (2010) (method) — GRASP construction and local search [Section 4, p. 20]

---

Conversion: [`Mostajabdaveh et al., 2025_marked.md`](../../literature/mds/Mostajabdaveh et al., 2025_marked.md)
