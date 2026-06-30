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
  - algebra
---
# Logarithms and Powers

## Definition

Powers describe repeated multiplicative scaling. Logarithms answer the inverse question: what exponent produces a given number?

$$
a^x=b \quad\Longleftrightarrow\quad x=\log_a b.
$$

## Deep Understanding

A logarithm turns multiplication into addition because exponents already turn addition into multiplication:

$$
a^{m+n}=a^m a^n.
$$

This is the structural reason behind log laws. Logs are not a separate trick; they are the language of exponents read backwards.

## Core Laws

$$
\log_a(xy)=\log_a x+\log_a y,\quad
\log_a(x^k)=k\log_a x,\quad
\log_a x=\frac{\log_b x}{\log_b a}.
$$

## Connected Pages

- [[wiki/concepts/mat-tmua/functions/Function Language|Function Language]]
- [[wiki/concepts/mat-tmua/functions/Graph Transformations|Graph Transformations]]
- [[wiki/concepts/mat-tmua/calculus/Differentiation|Differentiation]]

## Past-Paper Appearances

- [[raw/assets/admissions-tests/MAT/MAT-syllabus.pdf|MAT syllabus]] explicitly includes logarithms, powers, exponentials, and solving $a^x=b$.
- MAT multiple-choice and graph questions often test exponential/logarithmic shape and inverse relationships.
- TMUA Paper 1 uses exponent laws and logarithm laws in algebraic simplification and equation solving.

## Common Misunderstanding

$\log(x+y)\ne\log x+\log y$. Logs respect multiplication, not addition.

## Exam Signals

- The question has repeated multiplication, repeated growth, or an unknown in an exponent.
- A graph or inverse-function question uses exponential or logarithmic shape.
- A base or argument could be invalid, so domain restrictions matter.

## Common Traps

- Applying log laws across addition.
- Forgetting that logarithm arguments must be positive.
- Treating a change of base or inverse operation as valid without checking restrictions.

## Practice Bridge

Use [[wiki/concepts/TMUA|TMUA]] Paper 1 for exponent-law speed and [[wiki/concepts/MAT|MAT]] graph questions for inverse-shape reasoning. Record mistakes as either law misuse, domain oversight, or graph/inverse confusion.
