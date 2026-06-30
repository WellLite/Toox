---
type: source
status: active
created: 2026-04-29
updated: 2026-04-29
source_count: 2
tags:
  - source
  - textbook
  - mat
  - tmua
  - mathematics
language: en
paired_with: raw/books/MAT-TMUA-Mathematics-Textbook-ZH.md
---

# Mathematics for MAT and TMUA

## How to Use This Book

This book is a compact, high-level course for students who know school mathematics but need to grow into MAT/TMUA-style mathematical thinking. It is based on the local official archives:

- [[raw/assets/admissions-tests/MAT|MAT papers, solutions, syllabus, and feedback]]
- [[raw/assets/admissions-tests/TMUA|TMUA papers, worked answers, and answer keys]]

For copyright reasons, the examples below are original training versions labelled with the historical paper families they prepare for. Use the local PDFs for the official wording.

> [!important] Big Picture
> MAT and TMUA are not tests of memorising more formulae. They test whether a student can recognise structure, choose a representation, prove small facts, control algebra, and reason under time pressure.

## Contents

1. The Exam Mindset
2. Algebra as Structure
3. Functions and Graphs
4. Coordinate Geometry
5. Sequences, Series, and Recursion
6. Trigonometry and Geometry
7. Calculus for Shape and Change
8. Counting, Probability, and Data
9. Number, Divisibility, and Modular Thinking
10. Logic, Proof, and Mathematical Reasoning
11. Algorithms and Discrete Structures
12. Integrated Past-Paper Training Map

---

# 1. The Exam Mindset

## 1.1 Three Kinds of Knowledge

| Kind | What it means | Exam behaviour |
|---|---|---|
| Facts | Definitions, formulae, standard results | Recall quickly and accurately |
| Methods | Algebraic moves, graphing, substitution, induction, contradiction | Select a useful route |
| Judgement | Seeing invariants, estimating, eliminating options, checking edge cases | Avoid long blind calculation |

> [!tip] Core Habit
> Before calculating, ask: What is fixed? What changes? What representation makes the structure visible?

## 1.2 The MAT/TMUA Problem Cycle

```mermaid
flowchart LR
    A["Read for structure"] --> B["Choose a representation"]
    B --> C["Test small cases"]
    C --> D["Make a plan"]
    D --> E["Execute cleanly"]
    E --> F["Check boundary cases"]
    F --> G["Write or select the answer"]
```

## 1.3 Historical Anchor

**Applies to:** MAT 2007-2025 multiple-choice questions; TMUA 2016-2023 Paper 1 and Paper 2.

**Training question.** A student expands a complicated expression immediately. Give two checks that should be made before expansion.

**Solution.** First check for symmetry or factorisation: expressions such as $a^2-b^2$, $(x-h)^2+k$, or $f(x)-f(y)$ often simplify structurally. Second check boundary values: $x=0$, $x=1$, equality cases, or sign changes can reveal the intended route and eliminate options.

---

# 2. Algebra as Structure

## 2.1 Laws, Identities, and Factorisation

Essential identities:

$$
(a+b)^2=a^2+2ab+b^2,\quad
(a-b)^2=a^2-2ab+b^2,\quad
a^2-b^2=(a-b)(a+b).
$$

$$
a^3-b^3=(a-b)(a^2+ab+b^2),\quad
a^3+b^3=(a+b)(a^2-ab+b^2).
$$

> [!important] Principle
> Factorisation is not decoration. It turns hidden structure into visible choices: zeros, signs, common factors, and inequalities.

## 2.2 Equations and Inequalities

For equations:

1. Preserve equivalence where possible.
2. If squaring or multiplying by a variable expression, record the condition.
3. Substitute back to remove extraneous roots.

For inequalities:

- Multiplying by a negative reverses the sign.
- Squaring requires sign control.
- Quadratics are best read through roots and leading coefficient.

## 2.3 Quadratics

For $ax^2+bx+c$:

$$
\Delta=b^2-4ac,\quad
x=\frac{-b\pm\sqrt{\Delta}}{2a},\quad
\text{sum}=-\frac ba,\quad
\text{product}=\frac ca.
$$

Vertex form:

$$
ax^2+bx+c=a\left(x+\frac b{2a}\right)^2+c-\frac{b^2}{4a}.
$$

## 2.4 Example: Parameter Quadratic

**Historical anchor:** MAT algebra questions; TMUA Paper 1 algebra and functions.

**Training question.** For what values of $k$ does $x^2-2kx+k+3=0$ have two distinct real roots?

**Solution.** Distinct real roots require $\Delta>0$.

$$
\Delta=(-2k)^2-4(k+3)=4k^2-4k-12=4(k-3)(k+1).
$$

So $(k-3)(k+1)>0$, hence $k<-1$ or $k>3$.

## 2.5 Example: Hidden Factor

**Historical anchor:** MAT multiple-choice algebra; TMUA fast algebra elimination.

**Training question.** Simplify
$$
\frac{x^2-1}{x^2+2x+1}
$$
and state the excluded values.

**Solution.**
$$
\frac{x^2-1}{x^2+2x+1}
=\frac{(x-1)(x+1)}{(x+1)^2}
=\frac{x-1}{x+1}.
$$
The original denominator is zero at $x=-1$, so $x=-1$ remains excluded.

---

# 3. Functions and Graphs

## 3.1 Function Language

A function is a rule with a domain and codomain. MAT/TMUA questions often hide difficulty in the domain.

Key ideas:

- $f(x)=0$: roots/intersections with the $x$-axis.
- $f(a)=f(b)$: repeated output, symmetry, or non-injectivity.
- $f(g(x))$: composition; track the domain of $g$ and then of $f$.
- $f^{-1}$: inverse exists on intervals where the function is one-to-one.

## 3.2 Transformations

| Expression | Graph effect |
|---|---|
| $f(x)+a$ | shift up by $a$ |
| $f(x-a)$ | shift right by $a$ |
| $af(x)$ | vertical scale by $a$ |
| $f(ax)$ | horizontal scale by $1/a$ |
| $-f(x)$ | reflect in $x$-axis |
| $f(-x)$ | reflect in $y$-axis |

> [!tip] Visual Test
> Ask whether the change happens to the input before the function acts, or to the output after the function acts.

## 3.3 Common Function Families

| Family | Shape information | Common exam use |
|---|---|---|
| Linear | constant gradient | modelling and intersections |
| Quadratic | symmetry, vertex, roots | optimisation, inequalities |
| Polynomial | end behaviour, factors | sign charts, roots |
| Rational | asymptotes, excluded values | domains and limits |
| Exponential | multiplicative growth | equations and modelling |
| Logarithmic | inverse of exponential | solving powers |
| Trigonometric | periodicity and symmetry | identities, geometry |

## 3.4 Example: Composition

**Historical anchor:** TMUA Paper 1 functions; MAT short algebra questions.

**Training question.** Let $f(x)=x^2+1$ and $g(x)=2x-3$. Find $f(g(x))$ and solve $f(g(x))=10$.

**Solution.**
$$
f(g(x))=(2x-3)^2+1.
$$
Set this equal to 10:
$$
(2x-3)^2=9,
\quad 2x-3=\pm3.
$$
So $x=0$ or $x=3$.

---

# 4. Coordinate Geometry

## 4.1 Lines

Gradient between two points:

$$
m=\frac{y_2-y_1}{x_2-x_1}.
$$

Equation forms:

$$
y-y_1=m(x-x_1),\quad y=mx+c,\quad ax+by+c=0.
$$

Parallel lines have equal gradients. Perpendicular non-vertical lines have gradients whose product is $-1$.

## 4.2 Circles

$$
(x-a)^2+(y-b)^2=r^2
$$
has centre $(a,b)$ and radius $r$.

## 4.3 Example: Tangency Through Algebra

**Historical anchor:** MAT coordinate geometry; TMUA Paper 1 intersections.

**Training question.** For what $c$ is the line $y=x+c$ tangent to the circle $x^2+y^2=8$?

**Solution.** Substitute $y=x+c$:
$$
x^2+(x+c)^2=8
\Rightarrow 2x^2+2cx+c^2-8=0.
$$
Tangency means one repeated solution, so discriminant $0$:
$$
(2c)^2-4(2)(c^2-8)=0
\Rightarrow 4c^2-8c^2+64=0
\Rightarrow c^2=16.
$$
Thus $c=\pm4$.

---

# 5. Sequences, Series, and Recursion

## 5.1 Arithmetic and Geometric Sequences

Arithmetic:
$$
u_n=a+(n-1)d,\quad S_n=\frac n2(2a+(n-1)d).
$$

Geometric:
$$
u_n=ar^{n-1},\quad S_n=a\frac{1-r^n}{1-r}\quad(r\ne1).
$$

Infinite geometric series:
$$
S_\infty=\frac a{1-r},\quad |r|<1.
$$

## 5.2 Recursion

Recursive definitions require initial values. Look for:

- fixed points;
- monotonicity;
- invariants;
- small cases;
- closed forms.

## 5.3 Example: Recursive Pattern

**Historical anchor:** TMUA Paper 1 sequences; MAT recurrence-style problems.

**Training question.** $u_1=2$ and $u_{n+1}=3u_n+1$. Find a closed form for $u_n$.

**Solution.** Add $\frac12$ to both sides:
$$
u_{n+1}+\frac12=3\left(u_n+\frac12\right).
$$
Since $u_1+\frac12=\frac52$,
$$
u_n+\frac12=\frac52\cdot 3^{n-1}.
$$
Therefore
$$
u_n=\frac52\cdot 3^{n-1}-\frac12.
$$

---

# 6. Trigonometry and Geometry

## 6.1 Core Trigonometry

$$
\sin^2x+\cos^2x=1,\quad
\tan x=\frac{\sin x}{\cos x}.
$$

Special values:

| Angle | $\sin$ | $\cos$ | $\tan$ |
|---|---:|---:|---:|
| $0^\circ$ | 0 | 1 | 0 |
| $30^\circ$ | $1/2$ | $\sqrt3/2$ | $1/\sqrt3$ |
| $45^\circ$ | $\sqrt2/2$ | $\sqrt2/2$ | 1 |
| $60^\circ$ | $\sqrt3/2$ | $1/2$ | $\sqrt3$ |
| $90^\circ$ | 1 | 0 | undefined |

## 6.2 Geometry Toolkit

- Similar triangles preserve ratios.
- Circle theorems turn angle information into structure.
- Area can be computed in multiple ways.
- Coordinate methods can replace synthetic geometry when angles are difficult.

## 6.3 Example: Similarity

**Historical anchor:** MAT geometry; TMUA Paper 1 geometry.

**Training question.** Two similar triangles have corresponding side lengths $3$ and $12$. The smaller area is $5$. Find the larger area.

**Solution.** The scale factor is $12/3=4$. Areas scale by the square of the length factor, so the larger area is
$$
5\cdot4^2=80.
$$

---

# 7. Calculus for Shape and Change

## 7.1 Differentiation

$$
\frac{d}{dx}x^n=nx^{n-1},\quad
\frac{d}{dx}(f+g)=f'+g',\quad
\frac{d}{dx}(cf)=cf'.
$$

Interpretations:

- derivative = gradient of tangent;
- derivative = instantaneous rate of change;
- stationary point when $f'(x)=0$.

## 7.2 Optimisation

1. Define the variable.
2. Build the function.
3. Differentiate.
4. Solve $f'(x)=0$.
5. Check maximum/minimum by sign, second derivative, or context.

## 7.3 Integration

$$
\int x^n\,dx=\frac{x^{n+1}}{n+1}+C\quad(n\ne-1).
$$

Definite integrals measure signed area.

## 7.4 Example: Maximum Area

**Historical anchor:** MAT calculus and optimisation; TMUA Paper 1 calculus.

**Training question.** A rectangle has perimeter $20$. What dimensions maximise its area?

**Solution.** Let sides be $x$ and $10-x$. Area:
$$
A=x(10-x)=10x-x^2.
$$
$$
A'=10-2x.
$$
Set $A'=0$, giving $x=5$. The rectangle is $5$ by $5$, with area $25$.

---

# 8. Counting, Probability, and Data

## 8.1 Counting Principles

- Product rule: if choices are independent stages, multiply.
- Sum rule: if cases are disjoint, add.
- Complement: count total minus unwanted.

$$
n!=n(n-1)\cdots1,\quad
\binom nr=\frac{n!}{r!(n-r)!}.
$$

## 8.2 Probability

$$
P(A^c)=1-P(A),\quad
P(A\cap B)=P(A)P(B\mid A).
$$

For independent events:
$$
P(A\cap B)=P(A)P(B).
$$

## 8.3 Example: Complement Counting

**Historical anchor:** TMUA Paper 1 probability and counting; MAT multiple-choice counting.

**Training question.** A four-digit code uses digits $0$ to $9$. Repetition is allowed. How many codes contain at least one $7$?

**Solution.** Total codes: $10^4$. Codes with no $7$: $9^4$. Therefore:
$$
10^4-9^4=10000-6561=3439.
$$

---

# 9. Number, Divisibility, and Modular Thinking

## 9.1 Divisibility

If $a\mid b$, then $b=ak$ for some integer $k$.

Common tools:

- parity: even/odd;
- prime factorisation;
- greatest common divisor;
- modular arithmetic;
- contradiction.

## 9.2 Modular Arithmetic

$$
a\equiv b\pmod m
$$
means $m\mid(a-b)$. Congruences preserve addition and multiplication.

## 9.3 Example: Remainders

**Historical anchor:** MAT number questions; TMUA Paper 2 reasoning with integers.

**Training question.** Find the remainder when $7^{2026}$ is divided by $5$.

**Solution.** Since $7\equiv2\pmod5$, compute powers of 2:
$$
2^1\equiv2,\quad
2^2\equiv4,\quad
2^3\equiv3,\quad
2^4\equiv1\pmod5.
$$
The cycle length is 4. Since $2026\equiv2\pmod4$,
$$
7^{2026}\equiv2^2\equiv4\pmod5.
$$

---

# 10. Logic, Proof, and Mathematical Reasoning

## 10.1 Statements

Know the difference between:

- converse: if $Q$, then $P$;
- inverse: if not $P$, then not $Q$;
- contrapositive: if not $Q$, then not $P$.

Only the contrapositive is logically equivalent to the original implication.

## 10.2 Proof Methods

| Method | Use when |
|---|---|
| Direct proof | definitions lead forward |
| Contradiction | assuming the opposite creates impossibility |
| Contrapositive | the negated conclusion is easier |
| Exhaustion | finitely many cases |
| Induction | integer sequence of statements |

## 10.3 Example: Contrapositive

**Historical anchor:** TMUA Paper 2 logic; MAT proof-style questions.

**Training question.** Prove: if $n^2$ is even, then $n$ is even.

**Solution.** Prove the contrapositive. If $n$ is odd, $n=2k+1$. Then
$$
n^2=(2k+1)^2=4k^2+4k+1=2(2k^2+2k)+1,
$$
which is odd. Therefore if $n^2$ is even, $n$ cannot be odd, so $n$ is even.

---

# 11. Algorithms and Discrete Structures

## 11.1 Why This Matters

MAT has historically included mathematics for computer science applicants. Even for non-computer-science routes, algorithmic thinking strengthens TMUA reasoning.

Key topics:

- sequences generated by rules;
- graph/network ideas;
- truth tables;
- binary choices;
- invariants in games;
- complexity of repeated procedures.

## 11.2 Example: Invariant

**Historical anchor:** MAT computer-science-style discrete questions; TMUA Paper 2 reasoning.

**Training question.** A move replaces two numbers $a,b$ on a board by $a+b$. Starting with $1,2,3,4$, can the final number depend on the order of moves?

**Solution.** The invariant is the sum of all numbers on the board. Each move replaces $a+b$ by the same total $a+b$, so the board sum stays fixed. The final number is $1+2+3+4=10$, independent of the order.

---

# 12. Integrated Past-Paper Training Map

## 12.1 Knowledge Coverage Checklist

| Area | MAT relevance | TMUA relevance | Core mastery target |
|---|---|---|---|
| Algebraic manipulation | high | high | factor, simplify, solve, control domains |
| Quadratics and inequalities | high | high | discriminant, roots, signs, vertex |
| Functions and graphs | high | high | transformations, intersections, inverses |
| Coordinate geometry | high | medium-high | lines, circles, tangency, distance |
| Sequences and series | medium-high | high | arithmetic, geometric, recursion |
| Trigonometry | medium-high | medium | identities, graphs, geometry |
| Calculus | high | medium-high | differentiation, optimisation, area |
| Counting and probability | medium | high | cases, complement, conditional probability |
| Number theory | medium | medium-high | parity, divisibility, modular arithmetic |
| Logic and proof | high | very high | implication, contradiction, induction |
| Discrete/algorithmic thinking | course-dependent | medium | invariants, cases, procedures |

## 12.2 Paper Route

Use the local PDFs in this order:

1. TMUA early specimen Paper 1 and Paper 2.
2. TMUA 2016-2018 papers with worked answers.
3. MAT specimen papers and MAT 2007-2012.
4. TMUA 2019-2023 under timed conditions.
5. MAT 2013-2025 selected questions by topic.

## 12.3 Topic-to-Paper Index

| Topic | Use these archived materials first |
|---|---|
| Fast algebra | TMUA Paper 1 all years; MAT Question 1 multiple choice all years |
| Graphs and functions | TMUA Paper 1; MAT algebra/graph questions |
| Proof and logic | TMUA Paper 2 all years; MAT longer reasoning questions |
| Calculus and optimisation | MAT main papers; TMUA Paper 1 calculus questions |
| Counting and probability | TMUA Paper 1; MAT multiple-choice counting questions |
| Number theory | TMUA Paper 2 integer reasoning; MAT discrete questions |
| Computer-science style reasoning | MAT papers for CS/joint-school questions |

## 12.4 Final Study Rule

After every past-paper attempt, write a three-line review:

1. What structure did I miss?
2. What calculation was avoidable?
3. What theorem or representation would have made the problem shorter?

That review is the bridge from practice to mathematical maturity.

