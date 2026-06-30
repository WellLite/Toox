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
  - sequences
---
# Sequences and Series

## Definition

A sequence is an ordered list of terms. A series is the sum of sequence terms.

## Deep Understanding

Sequences test whether you can recognise a rule over time. Formula definitions show the term directly; recurrence definitions show how the term grows from previous terms. Many exam questions are really asking for the invariant or hidden fixed point of a recurrence.

## Core Results

Arithmetic:
$$
u_n=a+(n-1)d,\qquad S_n=\frac n2(2a+(n-1)d).
$$

Geometric:
$$
u_n=ar^{n-1},\qquad S_n=a\frac{1-r^n}{1-r}.
$$

Infinite geometric series:
$$
S_\infty=\frac a{1-r},\qquad |r|<1.
$$

## Connected Pages

- [[wiki/concepts/mat-tmua/discrete/Invariants and Recursion|Invariants and Recursion]]
- [[wiki/concepts/mat-tmua/algebra/Logarithms and Powers|Logarithms and Powers]]
- [[wiki/concepts/mat-tmua/reasoning/Proof Methods|Proof Methods]]

## Past-Paper Appearances

- [[raw/assets/admissions-tests/MAT/MAT-syllabus.pdf|MAT syllabus]] includes iterative and formula-defined sequences, arithmetic and geometric progressions, sums, and convergence condition for infinite geometric progressions.
- MAT questions often use sequences as a bridge into proof or generalisation.
- TMUA Paper 1 tests arithmetic/geometric patterns and sums.
- TMUA Paper 2 tests reasoning about recursively defined statements.

## Study Prompt

For a recurrence, compute small cases, then ask what quantity changes predictably or stays fixed.

## Exam Signals

- A sequence is defined by a formula, recurrence, diagram, or iterative rule.
- A sum can be rewritten as arithmetic, geometric, telescoping, or a finite pattern.
- The problem asks what happens after many steps.

## Common Traps

- Guessing a pattern from too few cases.
- Confusing $u_n$ with $u_{n+1}$.
- Applying an infinite geometric sum without checking convergence.

## Practice Bridge

Use [[wiki/concepts/TMUA|TMUA]] Paper 1 for arithmetic/geometric fluency, then use [[wiki/concepts/MAT|MAT]] long questions for recurrence and proof. In the error log, record the first three terms and the invariant or recurrence relation you should have noticed.
