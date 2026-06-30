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
  - number-theory
---
# Modular Arithmetic

## Definition

$$
a\equiv b\pmod m
$$
means $a$ and $b$ leave the same remainder when divided by $m$, or equivalently $m\mid(a-b)$.

## Deep Understanding

Modular arithmetic is arithmetic with a controlled loss of information. Instead of tracking exact values, it tracks the information relevant to divisibility or remainders. This is powerful when exact numbers are huge but their remainder pattern is small.

## Core Ideas

- Parity is modulo 2.
- Remainders repeat in cycles.
- Congruence respects addition and multiplication.
- Counterexamples often come from checking small residues.

## Connected Pages

- [[wiki/concepts/mat-tmua/algebra/Factorisation|Factorisation]]
- [[wiki/concepts/mat-tmua/reasoning/Proof Methods|Proof Methods]]
- [[wiki/concepts/mat-tmua/discrete/Invariants and Recursion|Invariants and Recursion]]

## Past-Paper Appearances

- MAT number and discrete questions use parity, divisibility, and remainder arguments.
- TMUA Paper 2 uses modular-style reasoning when testing statements about integers.
- MAT computer-science-style questions often use residues and invariants.

## Study Prompt

If exact arithmetic is large, ask which remainder information is actually needed.

## Exam Signals

- The problem asks about divisibility, parity, last digits, residues, or repeated operations.
- A counterexample may be found by checking residue classes.
- Exact values are large but only a remainder matters.

## Common Traps

- Treating congruence as equality.
- Forgetting which modulus is being used.
- Checking examples but not covering all residue classes.

## Practice Bridge

Use [[wiki/concepts/TMUA|TMUA]] Paper 2 for statement testing about integers. Use [[wiki/concepts/MAT|MAT]] discrete questions for longer residue or invariant arguments. In review, write the modulus and the complete set of residues considered.
