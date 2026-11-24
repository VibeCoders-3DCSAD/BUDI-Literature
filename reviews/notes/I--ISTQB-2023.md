---
paper_id: I--ISTQB-2023
first_author: "International Software Testing Qualifications Board"
year: 2023
title: "Certified Tester Foundation Level Syllabus (Version 4.0)"
venue: "ISTQB Certified Tester Foundation Level Syllabus, Version 4.0, 2023"
doi: Not reported
type: report
designation: international
status: extracted
review_stream: literature
modules: [rule_based_classification]
module_rationale:
  rule_based_classification: "The syllabus defines coverage as the share of identified coverage items exercised by at least one test case and defines a test as passing when the actual result matches the expected result, which are the two definitions behind the Rule Coverage and Expected-Output Agreement metrics used to test a rule-based classifier (Sect. 4.1-4.2, pp. 36-38; Chapter 1.4, p. 19)."
---

# Certified Tester Foundation Level Syllabus (Version 4.0)

`I--ISTQB-2023` — International Software Testing Qualifications Board (2023), *ISTQB Certified Tester Foundation Level Syllabus, Version 4.0, 2023*

## Summary

The Version 4.0 syllabus of the ISTQB Certified Tester Foundation Level, a 74-page standards document that sets the vocabulary and the learning objectives for entry-level software testing. It defines testing and debugging as distinct activities, states seven testing principles, and sets out test activities, testware and roles, static and dynamic testing, four black-box and two white-box techniques, and test management. It prints no results of its own; its role in the corpus is definitional, supplying the terms coverage, coverage item, expected result and test condition in the sense the certification exam uses them.

## Problem and Motivation

The syllabus exists to give training providers, certification bodies and examiners a common syllabus for the Foundation Level certificate, and to define the learning objectives a candidate must meet at the K1, K2 and K3 levels (Sect. 0.5, pp. 10-11). It presents testing as a quality activity whose purpose is to find defects and to reduce the risk of undetected ones, not to prove correctness (Sect. 1.3, p. 17).

## Method

**Design.** Normative syllabus with chapter-level learning objectives, keyword lists and a question-allocation table, maintained by the ISTQB working group and written for examinable knowledge rather than for reporting new evidence (Sect. 0.1-0.5, pp. 7-11).
**Sample.** Not applicable: the document is a syllabus, not an empirical study; it allocates the exam across the six content chapters and states that all contents of chapters 1-6 are examinable at K1 level (Sect. 0.5, p. 11).
**Context.** geography: international (ISTQB member boards); population: candidates for the Foundation Level certificate and the training providers accredited for it; setting: software testing education and certification.

- State the purpose, the target audience and the business outcomes of the syllabus (Sect. 0.1-0.2, pp. 7-8).
- Fix the K1, K2 and K3 cognitive levels and require every learning objective to carry one (Sect. 0.5, pp. 10-11).
- Define testing, debugging, quality assurance, root cause, error, defect and failure (Sect. 1.1-1.2, pp. 15-17).
- List the seven testing principles with the source each is attributed to (Sect. 1.3, pp. 17-18).
- Describe the test process, its activities, testware and roles, including the traceability between them (Sect. 1.4, pp. 18-22).
- Separate static testing, with its review types, from dynamic testing (Chapter 3, pp. 31-36).
- Present black-box techniques (equivalence partitioning, boundary value analysis, decision tables, state transition) and white-box techniques (statement and branch testing) with their coverage measures (Chapter 4, pp. 37-45).
- Add test planning, risk management and defect management for the management chapter (Chapter 5, pp. 46-56).

## Software

- Not reported (a syllabus; no tool is prescribed).

## Key Findings

- The syllabus states seven testing principles, each attributed to a named source: presence not absence of defects, impossibility of exhaustive testing, early testing, defect clustering, tests wearing out, context dependence, and the absence-of-defects fallacy (Sect. 1.3, pp. 17-18).
- Testing and debugging are separated: testing shows failures caused by defects, while debugging finds, analyses and fixes the defects themselves (Sect. 1.1.2, p. 16).
- Coverage is defined as the number of coverage items exercised by at least one test case divided by the total number of identified coverage items, expressed as a percentage (Sect. 4.2.1, p. 38).
- In equivalence partitioning the coverage items are the equivalence partitions, and 100% coverage requires every partition, including invalid ones, to be exercised at least once (Sect. 4.2.1, p. 38).
- Boundary value analysis applies only to ordered partitions, because its coverage items are the minimum and maximum values of a partition (Sect. 4.2.2, p. 38).
- Test levels and test types are treated separately: a test level groups activities by objective and responsibility, while a test type groups them by quality characteristic (Sect. 2.2, p. 27).

## Key Figures and Tables

- Table of contents (pp. 3-6): chapter durations in minutes alongside each chapter → the exam weighting is visible at the chapter level.
- Section 4.2: coverage items listed under each black-box technique.
- Chapter 7 (p. 60): the standards and books the syllabus references, which are not themselves examinable.

## Limitations and Gaps

- The syllabus carries no evidence about testing effectiveness: it states principles and definitions without data on defect detection rates, coverage levels achieved in practice or the cost of defects found early, so it cannot be cited for a quantitative claim.
- It defines coverage as a ratio of coverage items without saying how to choose coverage items for a system whose rules are implemented as code, which is the question a rule-based classifier raises.
- The content is scoped to certification at the Foundation Level, so techniques that a small team would actually use for a mobile application, such as exploratory testing charters or automated regression, are named but not specified.
- The seven principles are attributed to sources from 1970 to 2011 and presented without any evidence for their relative importance, so a reader cannot tell which principle drives which practice.
- The syllabus was revised in 2023 and the exam structure it refers to lives in a separate document, so the number of questions per chapter cannot be checked from this file alone.

## Definitions

- **Testing** — a set of activities to discover defects and evaluate the quality of software artefacts (Sect. 1.1.1, p. 15).
- **Debugging** — the activity of finding, analysing and removing the causes of failures in software (Sect. 1.1.2, p. 16).
- **Error, defect, failure** — a human action that produces an incorrect result, the resulting imperfection in a work product, and the event in which a component does not perform its required function (Sect. 1.2.3, p. 17).
- **Coverage** — the degree to which specified coverage items are exercised by a test suite, expressed as a percentage (Sect. 4.2.1, p. 38).
- **Coverage item** — an attribute or entity of the test object that a test case must exercise (Sect. 4.2.1, p. 38).
- **Test condition** — a testable aspect of a component or system identified as a basis for testing (Glossary).
- **Test case** — a set of preconditions, inputs, actions and expected results developed to verify a test condition (Sect. 1.4.3, p. 19).

## Statistical Evidence

Not reported. The syllabus is a normative certification document: it allocates exam questions to chapters and prints learning objectives, but reports no outcome statistics about software or test processes, and this note does not treat the question allocation as an empirical result.

## Quotes

| Text | Locator | Module |
| :--- | :--- | :--- |
| "Testing shows the presence, not the absence of defects." | Sect. 1.3, p. 17 | rule_based_classification |
| "Exhaustive testing is impossible." | Sect. 1.3, p. 17 | rule_based_classification |
| "Early testing saves time and money." | Sect. 1.3, p. 17 | rule_based_classification |
| "Defects cluster together." | Sect. 1.3, p. 17 | rule_based_classification |
| "Tests wear out." | Sect. 1.3, p. 18 | rule_based_classification |
| "Testing is context dependent." | Sect. 1.3, p. 18 | rule_based_classification |
| "If the same tests are repeated many times, they become increasingly ineffective in detecting new defects." | Sect. 1.3, p. 18 | rule_based_classification |
| "It is a fallacy (i.e., a misconception) to expect that software verification will ensure the success of a system." | Sect. 1.3, p. 18 | rule_based_classification |
| "Coverage is measured as the number of partitions exercised by at least one test case, divided by the total number of identified partitions, and is expressed as a percentage." | Sect. 4.2.1, p. 38 | rule_based_classification |
| "Boundary Value Analysis (BVA) is a technique based on exercising the boundaries of equivalence partitions." | Sect. 4.2.2, p. 38 | rule_based_classification |

## Remember This

- Seven testing principles, each with a named source (1970-2011).
- Testing shows presence of defects; it cannot prove absence.
- Coverage = exercised coverage items / identified coverage items.
- Equivalence partitioning: one test per partition, invalid partitions included.
- BVA applies only to ordered partitions.

---

Conversion: [`International Software Testing Qualifications Board, 2023_marked.md`](../../literature/markdowns/International Software Testing Qualifications Board, 2023_marked.md)
