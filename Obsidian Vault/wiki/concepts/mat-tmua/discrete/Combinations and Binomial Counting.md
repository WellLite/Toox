---
type: concept
status: active
created: 2026-04-29
updated: 2026-05-08
source_count: 2
tags:
  - concept
  - mat
  - tmua
  - counting
---
# Combinations and Binomial Counting

## Definition

Combinations count selections where order does not matter:
$$
\binom nr=\frac{n!}{r!(n-r)!}.
$$

The binomial theorem expands powers:
$$
(a+b)^n=\sum_{r=0}^n \binom nr a^{n-r}b^r.
$$

## Deep Understanding

$\binom nr$ is not just a formula. It counts the number of ways to choose the $r$ positions at which one kind of event happens among $n$ slots. That is why the same number appears in algebraic expansion, probability, paths, subsets, and counting arguments.

## Connected Pages

- [[wiki/concepts/mat-tmua/probability/Probability|Probability]]
- [[wiki/concepts/mat-tmua/reasoning/Sets and Quantifiers|Sets and Quantifiers]]
- [[wiki/concepts/mat-tmua/discrete/Invariants and Recursion|Invariants and Recursion]]
- [[wiki/concepts/mat-tmua/geometry/Circle Geometry|Circle Geometry]]

## Past-Paper Appearances

- [[raw/assets/admissions-tests/MAT/MAT-syllabus.pdf|MAT syllabus]] includes the binomial theorem with positive whole exponent, combinations, and binomial probabilities.
- MAT 2025 Q26 X uses counting of line segments, complete subgraphs, and loops in diagrams of points.
- [[raw/assets/admissions-tests/TMUA/TMUA-2023-paper-1.pdf|TMUA 2023 Paper 1 Q6]] asks about non-zero terms in a binomial expansion.
- MAT multiple-choice questions often include selection/counting cases.
- TMUA Paper 1 probability and counting questions use combinations and complements.

## Study Prompt

Ask whether order matters. If not, suspect combinations; if yes, suspect permutations or staged multiplication.

## Exam Signals

- The problem asks how many ways, how many terms, how many arrangements, or a probability with equally likely outcomes.
- There is an "at least one" condition where the complement may be shorter.
- A binomial expansion is really a counting question about term structure.

## Common Traps

- Double-counting overlapping cases.
- Forgetting whether order matters.
- Counting the complement but not subtracting from the correct total.

## Practice Bridge

Use [[wiki/concepts/TMUA|TMUA]] Paper 1 for compact counting and probability. Use [[wiki/concepts/MAT|MAT]] long questions when counting combines with diagrams or proof. In review, write the sample space and case split before checking the answer.
