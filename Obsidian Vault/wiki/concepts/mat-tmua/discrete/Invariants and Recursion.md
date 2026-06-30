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
  - discrete
---
# Invariants and Recursion

## Definition

An invariant is something that remains unchanged through a process. Recursion defines objects by referring to previous objects.

## Deep Understanding

Many advanced MAT/TMUA problems are not solved by calculating every step. They are solved by finding what each step preserves. Invariants turn a moving problem into a fixed one.

Recursion is the complementary idea: instead of describing everything at once, it describes how the next state follows from the current state.

## Connected Pages

- [[wiki/concepts/mat-tmua/calculus/Sequences and Series|Sequences and Series]]
- [[wiki/concepts/mat-tmua/discrete/Modular Arithmetic|Modular Arithmetic]]
- [[wiki/concepts/mat-tmua/reasoning/Proof Methods|Proof Methods]]
- [[wiki/concepts/mat-tmua/discrete/Combinations and Binomial Counting|Combinations and Binomial Counting]]

## Past-Paper Appearances

- MAT long questions for mathematics and computer science often use recursively defined processes, diagrams, games, or operations.
- MAT 2025 Q26 X uses graph-like structures and counting in diagrams.
- MAT 2025 Q26 Y defines an operation on linear polynomials and asks about algebraic properties such as commutativity, counterexamples, and associativity.
- [[raw/assets/admissions-tests/MAT/MAT-2024.pdf|MAT 2024 Q27]] uses a coloured cube and moving ants, a natural setting for state, symmetry, and invariant-style reasoning.
- TMUA Paper 2 uses recursive and invariant-style reasoning in logic-heavy questions.

## Study Prompt

For any repeated operation, ask: what is definitely unchanged after one move?

## Exam Signals

- A process repeats: moves, operations, recurrences, games, diagrams, or state changes.
- The problem asks whether a final state is reachable.
- Small cases reveal a conserved quantity, parity, residue, or monotonic measure.

## Common Traps

- Simulating blindly without naming the state.
- Looking only for what changes and missing what stays fixed.
- Assuming a pattern continues without proving the recurrence or invariant.

## Practice Bridge

Use [[wiki/concepts/MAT|MAT]] computer-science-style long questions for state, recursion, and invariants. Use [[wiki/concepts/TMUA|TMUA]] Paper 2 for shorter logical versions. In the error log, name the state and invariant in one sentence.
