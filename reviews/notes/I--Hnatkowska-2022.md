---
paper_id: I--Hnatkowska-2022
first_author: Hnatkowska
year: 2022
title: "Compatibility checking of compound business rules expressed in natural language against domain specification"
venue: "Proceedings of the 46th IEEE Annual Computers, Software, and Applications Conference (COMPSAC 2022)"
doi: 10.1109/COMPSAC54236.2022.00146
type: conference paper
designation: algorithm
status: extracted
review_stream: study
modules: [rule_based_classification]
module_rationale:
  rule_based_classification: "Checks whether a natural-language business rule agrees with a domain specification given as a class diagram, which is the agreement problem behind a rule-based classifier's expected-output test (Sections 4 to 5, pp. 945-949)."
---

## Summary

The paper extends the authors' earlier compatibility-checking method from simple sentences to compound ones. A business rule is a free-form English sentence, and the method decides whether it can be mapped onto a domain given as a UML class diagram, working at the syntax level: the sentence is split into propositions by an open information-extraction tool, each proposition is mapped onto diagram categories, and a proposition counts as compatible when at least one mapping satisfies a verification rule. The method is implemented in Java over PlantUML diagrams and tested on two case studies, the authors' earlier ATM case extended with compound rules and a set of EU-Rent rules with errors injected. Across both cases precision was 0.96, recall 0.93, F1 0.95 and balanced accuracy 0.93, with perfect results on simple rules, and the residual errors were traced to the extraction tool's decomposition rather than to the verification logic.

## Problem and Motivation

Business rules are usually written in free-form natural language by experts who are not constrained by a controlled vocabulary, so a rule can refer to a term that the domain does not contain, or place a term in a context where it cannot appear (Section 3, p. 945). Controlled natural languages such as SBVR SE avoid that ambiguity but restrict how rules may be phrased, and existing rule editors leave the compatibility judgment to a human analyst rather than answering it directly (Section 1, p. 944). The authors report that comparing informally described constraints with a UML diagram remains an open problem that no prior work treats holistically (Section 2, p. 945). The paper therefore asks how to decide automatically whether a sentence, including a compound sentence with more than one verb, is compatible with a class diagram.

## Method

**Design.** Method design with a formal description of the procedure, an activity model in four steps, a prototype implementation, and verification on two case studies with manually checked expected results.

**Sample.** Two case studies. The first extends the authors' earlier ATM case, whose list of 15 valid and 10 invalid simple rules was extended with 5 valid and 2 invalid compound rules (Section 5, p. 948). The second uses EU-Rent business rules supplied by KDM Analytics, whose class diagram holds 16 classes, 5 generalizations and 24 associations; 18 valid compound and 5 valid simple rules were selected at random, and an uninvolved co-author then injected errors into 8 compound and 4 simple rules (Section 5, p. 948).

**Context.** geography: Poland, Wroclaw University of Science and Technology; population: business rules for a bank ATM domain and for a car-rental domain; setting: offline evaluation of a prototype tool, with the rule text and its extraction supplied as a file (Section 5, p. 948).

- The domain is assumed to be given, and only the rules are written in natural language: class names, attributes, roles and associations must already exist in the diagram, so the method checks use rather than construction (Section 4.A, p. 945).
- Compound sentences are handled by decomposition: an off-the-shelf open information extraction tool produces propositions, in the experiments ClausIE, and any tool that emits subject-verb-object clauses can be used (Section 4.C, p. 946; Listing 1, p. 946).
- Propositions that are substrings of other propositions are dropped, and propositions that remain compound are removed because the verification algorithm handles simple sentences only (Section 4.C, pp. 947-948; Listing 2, p. 947).
- Each token is assigned one of the categories class, attribute, association, possession verb, "of", condition, error or empty, using the Stanford tagger and a domain glossary of synonyms and stop words (Section 4.C, p. 947).
- For a possession verb the method also builds an alternative mapping in which the verb becomes "of" and the two sides swap, so that both readings of possession are tested (Section 4.C, p. 947).
- Entry criteria reject mappings with an out-of-glossary term, with both a condition and an association, with two associations, with two classes in sequence, with two attributes in sequence, or with more than two attributes (Section 4.C, p. 948).
- Four verification rules then apply: one attribute, two attributes, an association, and a navigation-expression rule added in this version that checks whether the chains on either side of a condition reach the same class (Section 4.C, pp. 947-948; Listing 3, p. 948).
- The implementation was rewritten in Java because the tool is intended as a Visual Paradigm plug-in, and it now reads PlantUML class diagrams instead of the earlier CSV form, with multiplicity, attribute types and reverse association names required (Section 5, p. 948).

## Software

- Prototype in Java, with source code and an executable jar published by the authors, reading PlantUML class diagrams and rule files that pair each rule with its ClausIE extraction (Section 5, p. 948).
- Simplifications imposed on the input: every association needs a multiplicity, every attribute needs a type, and reverse association names are written after a hash character (Section 5, p. 948).

## Key Findings

- Across the two case studies 54 of the 58 valid rules and 22 of the 24 invalid rules were classified as the authors expected, and the tool's responses were checked by hand rather than against a pre-registered key (Section 5, p. 949; Table I, p. 949).
- Precision was 0.96, recall 0.93, F1 0.95 and balanced accuracy 0.93 over both cases (Section 5, p. 949).
- Simple rules were classified perfectly in both cases, at 15 of 15 and 5 of 5 valid and 10 of 10 and 4 of 4 invalid, with every metric equal to 1.0 (Section 5, p. 949; Table I, p. 949).
- Compound rules carried the errors: 4 of 5 valid compound rules in the first case and 15 of 18 in the second, against 2 of 2 and 6 of 8 invalid compound rules (Table I, p. 949).
- Table I's total row for valid simple rules reads 35 of 35, which is not the 20 of 20 its two case rows sum to, so one of the three figures is misprinted and the note relies on the per-case rows (Table I, p. 949).
- The misses were traced to the extraction step rather than to the verification rules, with one example cited where the pronoun "that" was dropped from a proposition and the meaning changed (Section 6, p. 949).
- The method is stated to be sensitive to pronouns such as "his" and "its" and to conjunctions such as "and" when they abbreviate a phrase, because those tokens change what a proposition asserts (Section 6, p. 949).
- Balanced accuracy was reported because invalid rules are fewer than valid ones in both cases, so raw accuracy would flatter the method (Section 5, p. 949).

## Limitations and Gaps

- The check is syntactic: the method tests whether terms and their contexts exist in the diagram, not whether the rule states a true or sensible constraint, and the authors list semantic verification as future work (Section 6, p. 949).
- Accuracy for compound sentences depends on the external extraction tool, so the method inherits its decomposition errors and the reported figures describe the ClausIE pairing rather than the verification logic alone (Section 6, p. 949).
- Both case studies are small, 58 compound rules and 24 simple ones in total, and the second pair was drawn at random from a larger set without a reported sampling procedure (Section 5, p. 948).
- The expected results were established by the authors' own manual review, so the criterion is expert judgment and no inter-rater agreement is reported (Section 5, p. 949).
- The erroneous rules were injected by a co-author under stated conditions, at least 40 percent of compound and of simple rules, rather than drawn from a production rule base with known faults (Section 5, p. 948).
- Only binary relationships are processed, and each association must carry a multiplicity and each attribute a type, so the method's coverage of diagram features is narrower than UML allows (Section 4.A, p. 945; Section 5, p. 948).
- [unacknowledged] No comparison is made against a manual review of the same rules or against another tool, so the practical saving over expert checking is not measured.
- [unacknowledged] The paper does not cover equivalence partitioning, boundary value analysis or any test-case construction, so it is evidence about rule-to-specification agreement rather than about how test inputs are chosen.

## Definitions

- **Business rule** — a sentence in English, syntactically correct and in a style that may resemble RuleSpeak or SBVR SE, that constrains the facts of a domain (Section 4.B, p. 946).
- **Domain specification** — a UML class diagram whose classes, attributes, roles and associations already name the terms and facts a rule may use (Section 4.A, p. 945).
- **Proposition** — a subject-verb-object clause produced from a compound sentence by an open information extraction tool; the unit the method verifies (Section 4.C, p. 946).
- **Mapping** — an assignment of each proposition token to a diagram category: class, attribute, association, possession verb, "of", condition, error or empty (Section 4.C, p. 947).
- **Entry criteria** — structural conditions a mapping must meet before a verification rule runs, such as not containing two classes in sequence or more than two attributes (Section 4.C, p. 948).
- **Verification rule** — one of four checks applied to an accepted mapping, named for what it validates: one attribute, two attributes, an association, or class navigation (Section 4.C, pp. 947-948).
- **Navigation expression** — a chain of classes and roles through which a proposition reaches a target class, which the added rule checks against the class diagram (Section 4.C, p. 948).
- **Balanced accuracy** — accuracy adjusted for the unequal numbers of valid and invalid rules, reported alongside precision, recall and F1 (Section 5, p. 949).

## Key Equations

- The method states no formula. Its result is a boolean per rule: a rule is compatible when at least one mapping of each of its propositions satisfies a verification rule (Section 4.C, p. 947).
- Results are reported as correctly classified rules over rules in each category, written for example as 4/5 for five valid compound rules of which four were classified as expected (Section 5, p. 949).
- Precision, recall, F1 and balanced accuracy are reported without their definitions, so the note does not restate formulas the paper does not give (Section 5, p. 949).

## Statistical Evidence

| Outcome | Metric | Value | CI | p | Locator |
| :--- | :--- | :--- | :--- | :--- | :--- |
| First case, valid compound rules classified correctly | rules | 4 of 5 | — | — | Table I, p. 949 |
| First case, valid simple rules classified correctly | rules | 15 of 15 | — | — | Table I, p. 949 |
| First case, invalid compound rules classified correctly | rules | 2 of 2 | — | — | Table I, p. 949 |
| First case, invalid simple rules classified correctly | rules | 10 of 10 | — | — | Table I, p. 949 |
| Second case, valid compound rules classified correctly | rules | 15 of 18 | — | — | Table I, p. 949 |
| Second case, valid simple rules classified correctly | rules | 5 of 5 | — | — | Table I, p. 949 |
| Second case, invalid compound rules classified correctly | rules | 6 of 8 | — | — | Table I, p. 949 |
| Second case, invalid simple rules classified correctly | rules | 4 of 4 | — | — | Table I, p. 949 |
| Valid rules classified correctly, both cases | rules | 54 of 58 | — | — | Table I, p. 949 |
| Invalid rules classified correctly, both cases | rules | 22 of 24 | — | — | Table I, p. 949 |
| Precision | ratio | 0.96 | — | — | Section 5, p. 949 |
| Recall | ratio | 0.93 | — | — | Section 5, p. 949 |
| F1 | ratio | 0.95 | — | — | Section 5, p. 949 |
| Balanced accuracy | ratio | 0.93 | — | — | Section 5, p. 949 |
| Second case, classes in the diagram | classes | 16 | — | — | Section 5, p. 948 |
| Second case, generalizations in the diagram | relationships | 5 | — | — | Section 5, p. 948 |
| Second case, associations in the diagram | relationships | 24 | — | — | Section 5, p. 948 |
| Injection floor for compound rules | share | 40% | — | — | Section 5, p. 948 |
| Injection floor for simple rules | share | 40% | — | — | Section 5, p. 948 |
| First case, compound rules added to the earlier list | rules | 5 valid and 2 invalid | — | — | Section 5, p. 948 |

## Quotes

| Text | Locator | Module |
| :--- | :--- | :--- |
| "The purpose of the paper is to propose a method for verifying the compatibility of business rules with a domain specification in the form of a UML class diagram." | Abstract, p. 944 | rule_based_classification |
| "While our previous research has focused on processing only simple sentences, this paper presents a method for analyzing compound sentences." | Abstract, p. 944 | rule_based_classification |
| "The goal of the research is to define a method which checks the compatibility of a sentence (representing a business rule) with a domain represented by a class diagram." | Section 1, p. 944 | rule_based_classification |
| "To the best of our knowledge, the compatibility checking of UML diagrams with informally described constraints, addressed in the following article remains an open issue." | Section 2, p. 945 | rule_based_classification |
| "A business rule is considered to be correct if for each proposition that belongs to it at least one mapping is assessed as correct, otherwise the business rule is incorrect." | Section 4.C, p. 947 | rule_based_classification |
| "The method performance is particularly good." | Section 6, p. 949 | rule_based_classification |
| "For simple rules, the performance is perfect with all metrics equal 1.0." | Section 6, p. 949 | rule_based_classification |
| "For compound sentences, the result strongly depends on the results provided by the OIE tool." | Section 6, p. 949 | rule_based_classification |
| "The method is sensitive to pronouns (e.g., his, its), and conjunctions (e.g., and) if they are used as a kind of abbreviation." | Section 6, p. 949 | rule_based_classification |

## Remember This

- The method checks a rule against the model, not the model against the rule, and only at the level of terms and their permitted contexts.
- Compound sentences are broken into propositions by an external extractor, so its errors become the method's errors.
- Simple rules came out perfect; compound rules did not, and the misses trace to decomposition.
- Precision 0.96 and recall 0.93 rest on two small case studies checked by hand.
- It says nothing about choosing test inputs, so it is not a source for partitioning or boundary methods.

## Cited Works

- Hnatkowska (2021) (method) — the earlier simple-sentence method this paper extends and refines [Section 1, p. 944; Section 4.C, p. 947]
- SBVR and SBVR SE (method) — the controlled natural language the method deliberately avoids requiring [Section 1, p. 944; Section 4.B, p. 946]
- RuleSpeak (method) — the rule-writing style the sentence style may resemble [Section 4.B, p. 946]
- KDM Analytics, EU-Rent rule set (dataset) — the business rules and class diagram of the second case study [Section 5, p. 948]
- ClausIE (method) — the open information extraction tool that decomposed the rules in the experiments [Section 4.C, p. 946; Section 5, p. 948]
- Stanford tagger (method) — the part-of-speech tagger used to lemmatize diagram names and rule tokens [Section 4.C, pp. 946-947]
- Evans, Domain-Driven Design (method) — the ubiquitous-language idea behind the synonym and verb glossaries [Section 4.C, p. 947]

---

Conversion: [`2022-Hnatkowska_et_al.md`](../../studies/markdowns/2022-Hnatkowska_et_al.md)
