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
  - calculus
---
# Differentiation

## Definition

Differentiation measures instantaneous rate of change. Geometrically, it gives the gradient of a tangent.

## Deep Understanding

The derivative is a local linear approximation. Near $x=a$, a differentiable function behaves roughly like
$$
f(a)+f'(a)(x-a).
$$
This is why derivatives detect increasing/decreasing behaviour, stationary points, tangents, normals, and optimisation.

## Core Results

$$
\frac{d}{dx}x^n=nx^{n-1},\qquad \frac{d}{dx}e^{kx}=ke^{kx}.
$$

Stationary points satisfy $f'(x)=0$. The second derivative helps describe curvature.

## Connected Pages

- [[wiki/concepts/mat-tmua/calculus/Integration|Integration]]
- [[wiki/concepts/mat-tmua/functions/Function Language|Function Language]]
- [[wiki/concepts/mat-tmua/algebra/Quadratics|Quadratics]]
- [[wiki/concepts/mat-tmua/geometry/Coordinate Geometry|Coordinate Geometry]]

## Past-Paper Appearances

- [[raw/assets/admissions-tests/MAT/MAT-syllabus.pdf|MAT syllabus]] includes derivatives of powers and exponentials, tangents/normals, turning points, second derivatives, maxima/minima, monotonicity, and first principles.
- MAT longer questions frequently use differentiation for optimisation or curve behaviour.
- TMUA 2023 Paper 1 Q1 uses definite integrals with linear functions, linking calculus to algebra.
- TMUA Paper 1 across years includes rate, gradient, and optimisation questions.

## Study Prompt

When differentiating, ask what the derivative means in the problem, not only what expression it produces.

## Exam Signals

- The problem asks for tangent, normal, gradient, maximum, minimum, increasing, decreasing, or rate.
- A parameter must be chosen so that a curve touches another curve.
- The quickest route is to interpret shape rather than compute every value.

## Common Traps

- Differentiating correctly but not answering the geometric question.
- Forgetting to test whether a stationary point is maximum, minimum, or neither.
- Ignoring endpoint cases in optimisation.

## Practice Bridge

Use [[wiki/concepts/TMUA|TMUA]] Paper 1 for compact gradient and optimisation questions. Use [[wiki/concepts/MAT|MAT]] long questions when differentiation is part of a larger argument about shape. Log whether each miss was technique, interpretation, or boundary checking.
