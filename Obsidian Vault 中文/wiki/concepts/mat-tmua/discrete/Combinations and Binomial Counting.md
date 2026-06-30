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
# 组合与二项计数

## 定义

组合计算的是不考虑顺序的选择：
$$
\binom nr=\frac{n!}{r!(n-r)!}.
$$

二项式定理展开幂次：
$$
(a+b)^n=\sum_{r=0}^n \binom nr a^{n-r}b^r.
$$

## 深入理解

$\binom nr$ 不仅仅是一个公式。它计算了在一个包含 $n$ 个位置的槽中，某一类事件发生 $r$ 次的方式数量。这就是为什么相同的数字出现在代数展开、概率、路径、子集和计数论证中。

## 相关页面

- [[wiki/concepts/mat-tmua/probability/Probability|概率论]]
- [[wiki/concepts/mat-tmua/reasoning/Sets and Quantifiers|集合与量词]]
- [[wiki/concepts/mat-tmua/discrete/Invariants and Recursion|不变式与递归]]
- [[wiki/concepts/mat-tmua/geometry/Circle Geometry|圆几何]]

## 历年真题出现

- [[raw/assets/admissions-tests/MAT/MAT-syllabus.pdf|MAT syllabus]] 包含带正整数指数的二项式定理、组合和二项概率。
- MAT 2025 Q26 X 使用了点图中的线段、完全子图和环的计数。
- [[raw/assets/admissions-tests/TMUA/TMUA-2023-paper-1.pdf|TMUA 2023 Paper 1 Q6]] 询问二项式展开中的非零项。
- MAT 选择题经常包含选择/计数情况。
- TMUA Paper 1 的概率和计数问题使用组合和补集。

## 学习提示

询问顺序是否重要。如果不重要，则怀疑是组合；如果重要，则怀疑是排列或分步乘法。

## 考试信号

- 问题询问有多少种方式、多少项、多少排列，或具有等可能结果的概率。
- 存在“至少一个”的条件，此时补集可能更简便。
- 二项式展开实际上是一个关于项结构的计数问题。

## 常见陷阱

- 双重计算重叠的情况。
- 忘记顺序是否重要。
- 计算了补集但没有从正确的总数中减去。

## 练习桥梁

使用 [[wiki/concepts/TMUA|TMUA]] Paper 1 进行紧凑的计数和概率。当计数与图表或证明结合时，使用 [[wiki/concepts/MAT|MAT]] 的长题。复习时，在检查答案前写出样本空间和情况划分。