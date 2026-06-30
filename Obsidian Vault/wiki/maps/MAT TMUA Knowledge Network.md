---
type: map
status: active
created: 2026-04-29
updated: 2026-05-08
source_count: 4
tags:
  - map
  - mat
  - tmua
  - knowledge-network
---
# MAT TMUA Knowledge Network

## Purpose

This is the main knowledge network for turning the historical [[wiki/concepts/MAT|MAT]] and [[wiki/concepts/TMUA|TMUA]] archives into a reusable Obsidian learning system. It replaces the idea of one large textbook with linked concept pages.

## Learning Route

- [[wiki/maps/MAT TMUA Learning Sequence|MAT TMUA Learning Sequence]] gives the recommended order for students who are learning these topics from the ground up.
- [[wiki/syntheses/MAT TMUA Chapter 01 Mathematical Language and Proof Reasoning Lecture|Chapter 01 Mathematical Language and Proof Reasoning Lecture]] gives the first Euclidean-style chapter lecture.

## Source Base

- [[raw/assets/admissions-tests/MAT/MAT-syllabus.pdf|MAT syllabus]]
- [[raw/assets/admissions-tests/MAT-download-manifest.tsv|MAT download manifest]]
- [[raw/assets/admissions-tests/TMUA-download-manifest.tsv|TMUA download manifest]]
- [[wiki/sources/Oxford Mathematical Institute TMUA|Oxford Mathematical Institute TMUA]]
- [[wiki/maps/MAT Practice Materials Map|MAT Practice Materials Map]]
- [[wiki/maps/TMUA Practice Materials Map|TMUA Practice Materials Map]]
- [[wiki/maps/TMUA MAT Practice Sequence|TMUA MAT Practice Sequence]]

## Network Shape

```mermaid
flowchart TD
    A["MAT/TMUA Mathematical Thinking"] --> B["Algebraic Structure"]
    A --> C["Functions and Graphs"]
    A --> D["Geometry and Space"]
    A --> E["Change and Accumulation"]
    A --> F["Discrete and Counting"]
    A --> G["Logic and Proof"]

    B --> B1["Factorisation"]
    B --> B2["Quadratics"]
    B --> B3["Equations and Inequalities"]
    B --> B4["Logarithms and Powers"]

    C --> C1["Function Language"]
    C --> C2["Graph Transformations"]

    D --> D1["Coordinate Geometry"]
    D --> D2["Pythagoras and Distance"]
    D --> D3["Circle Geometry"]
    D --> D4["Trigonometry"]
    D --> D5["Vectors"]

    E --> E1["Differentiation"]
    E --> E2["Integration"]
    E --> E3["Sequences and Series"]

    F --> F1["Combinations and Binomial Counting"]
    F --> F2["Probability"]
    F --> F3["Modular Arithmetic"]
    F --> F4["Invariants and Recursion"]

    G --> G1["Necessary and Sufficient Conditions"]
    G --> G2["Proof Methods"]
    G --> G3["Sets and Quantifiers"]
```

## Core Knowledge Pages

### Algebraic Structure

- [[wiki/concepts/mat-tmua/algebra/Factorisation|Factorisation]]
- [[wiki/concepts/mat-tmua/algebra/Quadratics|Quadratics]]
- [[wiki/concepts/mat-tmua/algebra/Equations and Inequalities|Equations and Inequalities]]
- [[wiki/concepts/mat-tmua/algebra/Logarithms and Powers|Logarithms and Powers]]

### Functions and Graphs

- [[wiki/concepts/mat-tmua/functions/Function Language|Function Language]]
- [[wiki/concepts/mat-tmua/functions/Graph Transformations|Graph Transformations]]

### Geometry and Space

- [[wiki/concepts/mat-tmua/geometry/Coordinate Geometry|Coordinate Geometry]]
- [[wiki/concepts/mat-tmua/geometry/Pythagoras and Distance|Pythagoras and Distance]]
- [[wiki/concepts/mat-tmua/geometry/Circle Geometry|Circle Geometry]]
- [[wiki/concepts/mat-tmua/geometry/Trigonometry|Trigonometry]]
- [[wiki/concepts/mat-tmua/geometry/Vectors|Vectors]]

### Change and Accumulation

- [[wiki/concepts/mat-tmua/calculus/Differentiation|Differentiation]]
- [[wiki/concepts/mat-tmua/calculus/Integration|Integration]]
- [[wiki/concepts/mat-tmua/calculus/Sequences and Series|Sequences and Series]]

### Discrete, Counting, and Probability

- [[wiki/concepts/mat-tmua/discrete/Combinations and Binomial Counting|Combinations and Binomial Counting]]
- [[wiki/concepts/mat-tmua/probability/Probability|Probability]]
- [[wiki/concepts/mat-tmua/discrete/Modular Arithmetic|Modular Arithmetic]]
- [[wiki/concepts/mat-tmua/discrete/Invariants and Recursion|Invariants and Recursion]]

### Logic and Proof

- [[wiki/syntheses/MAT TMUA Chapter 01 Mathematical Language and Proof Reasoning Lecture|Chapter 01 Mathematical Language and Proof Reasoning Lecture]]
- [[wiki/concepts/mat-tmua/reasoning/Necessary and Sufficient Conditions|Necessary and Sufficient Conditions]]
- [[wiki/concepts/mat-tmua/reasoning/Proof Methods|Proof Methods]]
- [[wiki/concepts/mat-tmua/reasoning/Sets and Quantifiers|Sets and Quantifiers]]

## Coverage Notes

The MAT syllabus explicitly names [[wiki/concepts/mat-tmua/algebra/Quadratics|Quadratics]], [[wiki/concepts/mat-tmua/algebra/Factorisation|Factorisation]], [[wiki/concepts/mat-tmua/algebra/Equations and Inequalities|Equations and Inequalities]], [[wiki/concepts/mat-tmua/discrete/Combinations and Binomial Counting|Combinations and Binomial Counting]], [[wiki/concepts/mat-tmua/calculus/Differentiation|Differentiation]], [[wiki/concepts/mat-tmua/calculus/Integration|Integration]], [[wiki/concepts/mat-tmua/functions/Graph Transformations|Graph Transformations]], [[wiki/concepts/mat-tmua/geometry/Coordinate Geometry|Coordinate Geometry]], [[wiki/concepts/mat-tmua/geometry/Circle Geometry|Circle Geometry]], [[wiki/concepts/mat-tmua/geometry/Trigonometry|Trigonometry]], and [[wiki/concepts/mat-tmua/calculus/Sequences and Series|Sequences and Series]].

TMUA Paper 1 heavily overlaps with these mathematical-content pages. TMUA Paper 2 gives special weight to [[wiki/concepts/mat-tmua/reasoning/Necessary and Sufficient Conditions|Necessary and Sufficient Conditions]], [[wiki/concepts/mat-tmua/reasoning/Proof Methods|Proof Methods]], [[wiki/concepts/mat-tmua/reasoning/Sets and Quantifiers|Sets and Quantifiers]], counterexamples, and precise use of assumptions.

## Past-Paper Indexing Standard

Each concept page uses this style:

- `MAT YYYY Qn` for released MAT questions.
- `TMUA YYYY Paper m Qn` for TMUA questions.
- `TMUA early specimen Paper m Qn` for specimen questions.
- If the official wording is needed, open the linked PDF from the local archive (see [[raw/assets/admissions-tests/MAT-download-manifest.tsv|MAT download manifest]] / [[raw/assets/admissions-tests/TMUA-download-manifest.tsv|TMUA download manifest]]).

Question text is not duplicated wholesale. The page records the concept, the role it plays, and where to inspect the official question.
