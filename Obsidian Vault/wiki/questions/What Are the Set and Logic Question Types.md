---
type: question
status: active
created: 2026-05-09
updated: 2026-05-12
source_count: 12
tags:
  - question
  - tmua
  - mat
  - reasoning
  - logic
  - sets
---
# What Are the Set and Logic Question Types

## Short Answer

In the current MAT/TMUA preparation scope, "sets and logic" mainly appears through wording, not through formal symbolic logic. The recurring question types are:

1. Universal claims and counterexamples.
2. `must be true` / necessarily true statements.
3. Existential or `can be true` statements.
4. Quantifier-order comparisons.
5. Negation of quantified statements.
6. Necessary, sufficient, and if-and-only-if conditions.
7. Converse, contrapositive, inverse, and equivalence.
8. Hidden-domain and boundary-case questions.
9. Conditional counterexamples.
10. Proof critique / first-error questions.
11. Set-language translations: all, some, none, not all.
12. Definitions of special sets or objects.
13. Forced existence / pigeonhole-style questions.
14. Exhaustive case analysis.
15. At least / exactly / all / none counting statements.

## Detailed Answer

Scope: this page refers to the current Vault's MAT/TMUA route, especially [[wiki/concepts/TMUA|TMUA]] Paper 2 and MAT proof-style reasoning. It builds on [[wiki/concepts/mat-tmua/reasoning/Sets and Quantifiers|Sets and Quantifiers]], [[wiki/concepts/mat-tmua/reasoning/Necessary and Sufficient Conditions|Necessary and Sufficient Conditions]], and [[wiki/concepts/mat-tmua/reasoning/Proof Methods|Proof Methods]].

## Question-Type Map

| Type | Exam Signal | What It Tests | Inspected Example | First Move |
|---|---|---|---|---|
| Universal claim and counterexample | `for all`, `every`, `always`, `counterexample` | One legal counterexample refutes a universal claim. | TMUA 2023 Paper 2 Q3 ([[raw/assets/admissions-tests/TMUA/TMUA-2023-paper-2.pdf]]) | Check candidates against both hypothesis and conclusion. |
| `must be true` / necessarily true | `must be true`, `necessarily true` | A statement must hold in every allowed case. | TMUA 2019 Paper 2 Q3 ([[raw/assets/admissions-tests/TMUA/TMUA-2019-paper-2.pdf]]) | Try to construct a legal case where the option fails. |
| Existential / possible | `there exists`, `can`, `possible`, `for some` | One successful construction is enough. | TMUA 2022 Paper 2 Q13 ([[raw/assets/admissions-tests/TMUA/TMUA-2022-paper-2.pdf]]) | Fix outer variables, then see whether the inner variable can be chosen. |
| Quantifier order | `for all x there exists y`, `there exists y for all x` | Later variables may depend on earlier ones, not conversely. | TMUA 2022 Paper 2 Q10 ([[raw/assets/admissions-tests/TMUA/TMUA-2022-paper-2.pdf]]) | Read quantifiers from left to right. |
| Negating quantified statements | `not true`, `false`, `not every` | `not all` becomes `there exists a counterexample`. | TMUA Early Specimen Paper 2 Q9 ([[raw/assets/admissions-tests/TMUA/TMUA-early-specimen-paper-2.pdf]]) | Negate the quantifier first. |
| Necessary/sufficient/iff | `necessary`, `sufficient`, `if and only if` | Direction of implication and set inclusion. | TMUA 2023 Paper 2 Q5 ([[raw/assets/admissions-tests/TMUA/TMUA-2023-paper-2.pdf]]) | Rewrite the statements as arrows. |
| Converse/contrapositive/equivalence | `converse`, `contrapositive`, `equivalent` | Which statements preserve the original implication. | TMUA 2023 Paper 2 Q11 ([[raw/assets/admissions-tests/TMUA/TMUA-2023-paper-2.pdf]]) | Label the original as `P -> Q`, then compare. |
| Hidden domain and boundary cases | `real`, `integer`, `positive`, `non-zero`, `whole` | The allowed domain controls counterexamples. | TMUA 2022 Paper 2 Q9 ([[raw/assets/admissions-tests/TMUA/TMUA-2022-paper-2.pdf]]) | Circle the domain before calculating. |
| Conditional counterexample | `If P, then Q`; `counterexample` | A counterexample must satisfy `P` and violate `Q`. | TMUA 2019 Paper 2 Q4 ([[raw/assets/admissions-tests/TMUA/TMUA-2019-paper-2.pdf]]) | Separate antecedent and consequent. |
| Proof critique / first error | `student's attempt`, `first error`, `proof` | Whether each step preserves truth under the assumptions. | TMUA 2023 Paper 2 Q4 ([[raw/assets/admissions-tests/TMUA/TMUA-2023-paper-2.pdf]]) | Check each line for lost cases, invalid inference, or unproved universality. |
| Set-language translation | `all`, `some`, `none`, `not all`, `subset`, `intersection` | Translating verbal set claims into inclusion or non-empty intersection. | TMUA Early Specimen Paper 2 Q4 ([[raw/assets/admissions-tests/TMUA/TMUA-early-specimen-paper-2.pdf]]) | Convert the sentence into set inclusion, non-empty intersection, or a counterexample. |
| Definitions of special sets/objects | `is called`, `if and only if`, named property | Applying a formal definition and often negating it. | TMUA 2017 Paper 2 Q17 ([[raw/assets/admissions-tests/TMUA/TMUA-2017-paper-2.pdf]]) | Rewrite the definition with quantifiers before negating or applying it. |
| Forced existence / pigeonhole style | `necessarily`, `smallest n`, `there are two distinct` | Conditions force existence once a set is large enough. | TMUA 2022 Paper 2 Q8 ([[raw/assets/admissions-tests/TMUA/TMUA-2022-paper-2.pdf]]) | Identify paired or complementary cases and the threshold. |
| Exhaustive case analysis | `only other possibility`, `in each case`, `which best describes this proof` | Whether the proof covers all possible cases. | TMUA 2023 Paper 2 Q4 ([[raw/assets/admissions-tests/TMUA/TMUA-2023-paper-2.pdf]]) | Check whether the cases are exhaustive and whether edge cases survive. |
| At least / exactly / all / none counting statements | `at least one`, `exactly one`, `all three`, `none` | Logical interpretation of counting words. | TMUA 2019 Paper 2 Q12 ([[raw/assets/admissions-tests/TMUA/TMUA-2019-paper-2.pdf]]) | Translate counting words before doing probability or counting. |

## Open Files

- [TMUA 2023 Paper 2 PDF](</Users/aptx4869/Documents/Obsidian/Obsidian Vault/raw/assets/admissions-tests/TMUA/TMUA-2023-paper-2.pdf>)
- [TMUA 2023 Paper 2 worked answers PDF](</Users/aptx4869/Documents/Obsidian/Obsidian Vault/raw/assets/admissions-tests/TMUA/TMUA-2023-paper-2-worked-answers.pdf>)
- [TMUA 2022 Paper 2 PDF](</Users/aptx4869/Documents/Obsidian/Obsidian Vault/raw/assets/admissions-tests/TMUA/TMUA-2022-paper-2.pdf>)
- [TMUA 2022 Paper 2 worked answers PDF](</Users/aptx4869/Documents/Obsidian/Obsidian Vault/raw/assets/admissions-tests/TMUA/TMUA-2022-paper-2-worked-answers.pdf>)
- [TMUA 2019 Paper 2 PDF](</Users/aptx4869/Documents/Obsidian/Obsidian Vault/raw/assets/admissions-tests/TMUA/TMUA-2019-paper-2.pdf>)
- [TMUA 2019 Paper 2 worked answers PDF](</Users/aptx4869/Documents/Obsidian/Obsidian Vault/raw/assets/admissions-tests/TMUA/TMUA-2019-paper-2-worked-answers.pdf>)
- [TMUA 2017 Paper 2 PDF](</Users/aptx4869/Documents/Obsidian/Obsidian Vault/raw/assets/admissions-tests/TMUA/TMUA-2017-paper-2.pdf>)
- [TMUA 2017 Paper 2 worked answers PDF](</Users/aptx4869/Documents/Obsidian/Obsidian Vault/raw/assets/admissions-tests/TMUA/TMUA-2017-paper-2-worked-answers.pdf>)
- [TMUA Early Specimen Paper 2 PDF](</Users/aptx4869/Documents/Obsidian/Obsidian Vault/raw/assets/admissions-tests/TMUA/TMUA-early-specimen-paper-2.pdf>)
- [TMUA Early Specimen Paper 2 worked answers PDF](</Users/aptx4869/Documents/Obsidian/Obsidian Vault/raw/assets/admissions-tests/TMUA/TMUA-early-specimen-paper-2-worked-answers.pdf>)

## Reusable Insight

The safest workflow is:

```text
domain -> quantifier -> implication direction -> example/counterexample/proof burden
```

Most mistakes in set and logic questions happen before calculation: the student starts solving before identifying the domain, the quantifier, or the direction of the implication.

## Sources Consulted

- [[wiki/concepts/mat-tmua/reasoning/Sets and Quantifiers|Sets and Quantifiers]]
- [[wiki/concepts/mat-tmua/reasoning/Necessary and Sufficient Conditions|Necessary and Sufficient Conditions]]
- [[wiki/concepts/mat-tmua/reasoning/Proof Methods|Proof Methods]]
- [[wiki/syntheses/MAT TMUA Chapter 01 Mathematical Language and Proof Reasoning Lecture|Chapter 01 Mathematical Language and Proof Reasoning Lecture]]
- [[wiki/questions/How To Understand Quantifiers|How To Understand Quantifiers]]
- [[raw/assets/admissions-tests/TMUA/TMUA-2023-paper-2.pdf|TMUA 2023 Paper 2]]
- [[raw/assets/admissions-tests/TMUA/TMUA-2023-paper-2-worked-answers.pdf|TMUA 2023 Paper 2 Worked Answers]]
- [[raw/assets/admissions-tests/TMUA/TMUA-2022-paper-2.pdf|TMUA 2022 Paper 2]]
- [[raw/assets/admissions-tests/TMUA/TMUA-2022-paper-2-worked-answers.pdf|TMUA 2022 Paper 2 Worked Answers]]
- [[raw/assets/admissions-tests/TMUA/TMUA-2019-paper-2.pdf|TMUA 2019 Paper 2]]
- [[raw/assets/admissions-tests/TMUA/TMUA-2019-paper-2-worked-answers.pdf|TMUA 2019 Paper 2 Worked Answers]]
- [[raw/assets/admissions-tests/TMUA/TMUA-2017-paper-2.pdf|TMUA 2017 Paper 2]]
- [[raw/assets/admissions-tests/TMUA/TMUA-2017-paper-2-worked-answers.pdf|TMUA 2017 Paper 2 Worked Answers]]
- [[raw/assets/admissions-tests/TMUA/TMUA-early-specimen-paper-2.pdf|TMUA Early Specimen Paper 2]]
- [[raw/assets/admissions-tests/TMUA/TMUA-early-specimen-paper-2-worked-answers.pdf|TMUA Early Specimen Paper 2 Worked Answers]]

## Follow-Up Questions

- Which of these logic question types should be drilled first for TMUA Paper 2?
- Which MAT long questions best train written versions of these same logic patterns?
