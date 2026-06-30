---
type: question
status: active
created: 2026-05-09
updated: 2026-05-09
source_count: 5
tags:
  - question
  - mat
  - tmua
  - functions
  - mathematics
---
# What Is Function Language

## Short Answer

[[wiki/concepts/mat-tmua/functions/Function Language|Function Language]] is the habit of treating a function as a complete mathematical object: rule, domain, range, graph, special values, composition, and possible inverse behaviour.

A function is not just a formula like `x^2 - 6x`. It is a machine with allowed inputs and predictable outputs. In MAT/TMUA questions, the main skill is to move between formula, graph, equation, transformation, verbal definition, and composition such as `f(g(x))`.

## Detailed Answer

### 1. Domain Is Part of the Meaning

The same rule can define different functions on different domains. For example, $f(x)=x^2$ is not one-to-one on all real numbers, because $f(2)=f(-2)=4$. But if the domain is restricted to $x\ge 0$, it becomes one-to-one and has an inverse.

So the first question is not "what can I calculate?" but:

```text
Which inputs are allowed?
```

### 2. Outputs Create the Range

The range is the set of values the function can actually produce. For quadratics, square roots, logarithms, exponentials, and trigonometric functions, range restrictions often decide the answer before long calculation begins.

For instance, if $f(x)=(x-3)^2-9$, its minimum output is $-9$, so its range on real inputs is $[-9,\infty)$.

### 3. Equations Are Intersections or Special Outputs

Function equations often have a geometric reading:

- $f(x)=0$ means the graph meets the $x$-axis.
- $f(x)=g(x)$ means the graphs intersect.
- $f(x)=a$ asks which inputs produce the output $a$.

This is why [[wiki/concepts/mat-tmua/functions/Function Language|Function Language]] sits next to [[wiki/concepts/mat-tmua/functions/Graph Transformations|Graph Transformations]] in the course map.

### 4. Composition Means Inputs Must Fit

In $f(g(x))$, first compute $g(x)$, then feed that result into $f$. This only makes sense when $x$ lies in the domain of $g$ and $g(x)$ lies in the domain of $f$.

The common error is to manipulate symbols while forgetting this input chain.

### 5. Inverses Need One-to-One Behaviour

An inverse function reverses inputs and outputs. It can exist as a function only when each output comes from exactly one input on the chosen domain.

That is why domain restriction matters: the graph of $y=x^2$ fails the horizontal-line test on all real numbers but passes it on $x\ge0$.

## Exam Example

An inspected example is [[raw/assets/admissions-tests/TMUA/TMUA-2023-paper-1.pdf|TMUA 2023 Paper 1 Q11]].

Open files:

- [TMUA 2023 Paper 1 PDF](</Users/aptx4869/Documents/Obsidian/Obsidian Vault/raw/assets/admissions-tests/TMUA/TMUA-2023-paper-1.pdf>)
- [TMUA 2023 Paper 1 worked answers PDF](</Users/aptx4869/Documents/Obsidian/Obsidian Vault/raw/assets/admissions-tests/TMUA/TMUA-2023-paper-1-worked-answers.pdf>)

The question gives $f(x)=x^2-6x$ and compares the curves $y=f(kx)$ and $y=f(x-c)$. It asks when those two transformed graphs have the same minimum point.

What it tests:

- Recognise the original function as a quadratic.
- Find or remember that $x^2-6x=(x-3)^2-9$, so the original minimum is at $(3,-9)$.
- Understand that $f(kx)$ horizontally rescales the input, moving the minimum to $x=3/k$.
- Understand that $f(x-c)$ translates the graph, moving the minimum to $x=3+c$.
- Equate the two input locations: $3/k=3+c$.

The worked answer confirms $k=3/(3+c)$. The important point is not the final algebra; it is the function-language move: read `f(kx)` and `f(x-c)` as changes to the input of the same function.

## Reusable Insight

For any function question, write this checklist before calculating:

```text
domain -> range -> graph family -> special outputs -> transformations/composition -> inverse?
```

This prevents the most common MAT/TMUA mistakes: treating `f(x)` as a loose expression, ignoring hidden domain restrictions, and missing that a formula and a graph describe the same object.

## Sources Consulted

- [[wiki/concepts/mat-tmua/functions/Function Language|Function Language]]
- [[wiki/concepts/mat-tmua/functions/Graph Transformations|Graph Transformations]]
- [[wiki/maps/MAT TMUA Knowledge Outline|MAT TMUA Knowledge Outline]]
- [[raw/assets/admissions-tests/TMUA/TMUA-2023-paper-1.pdf|TMUA 2023 Paper 1]]
- [[raw/assets/admissions-tests/TMUA/TMUA-2023-paper-1-worked-answers.pdf|TMUA 2023 Paper 1 Worked Answers]]

## Follow-Up Questions

- How should I recognise function transformations in TMUA Paper 1?
- When does an inverse function exist?
- How do domain restrictions change the range of a function?
