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
# 不变式与递归

## 定义

不变式是指在某个过程中保持不变的事物。递归是通过引用先前对象来定义对象的。

## 深入理解

许多高级 MAT/TMUA 问题不是通过计算每一步来解决的。它们是通过找出每一步保留了什么来解决的。不变式将一个动态问题转化为一个固定问题。

递归是互补的思想：它不是一次性描述所有内容，而是描述了下一个状态如何从当前状态推导而来。

## 相关页面

- [[wiki/concepts/mat-tmua/calculus/Sequences and Series|数列与级数]]
- [[wiki/concepts/mat-tmua/discrete/Modular Arithmetic|模算术]]
- [[wiki/concepts/mat-tmua/reasoning/Proof Methods|证明方法]]
- [[wiki/concepts/mat-tmua/discrete/Combinations and Binomial Counting|组合与二项计数]]

## 历年真题出处

- MAT 的数学和计算机科学的长期问题经常使用递归定义的过程、图表、游戏或运算。
- MAT 2025 Q26 X 使用了图状结构和图中的计数。
- MAT 2025 Q26 Y 定义了一个作用于线性多项式上的运算，并询问了关于交换律、反例和结合律等代数性质。
- [[raw/assets/admissions-tests/MAT/MAT-2024.pdf|MAT 2024 Q27]] 使用了彩色立方体和移动的蚂蚁，这是状态、对称性和不变式推理的自然场景。
- TMUA Paper 2 在逻辑性强的题目中使用了递归和不变式推理。

## 学习提示

对于任何重复的操作，问自己：移动一次后，什么是绝对不变的？

## 考试信号

- 一个过程是重复的：移动、运算、递推、游戏、图表或状态变化。
- 问题询问最终状态是否可达。
- 小案例揭示了一个守恒量、奇偶性、余数或单调量。

## 常见陷阱

- 盲目模拟而不命名状态。
- 只寻找变化的部分而忽略了保持不变的部分。
- 假设一个模式会持续下去而没有证明递推关系或不变式。

## 练习桥梁

使用 [[wiki/concepts/MAT|MAT]] 计算机科学风格的长期问题来练习状态、递归和不变式。使用 [[wiki/concepts/TMUA|TMUA]] Paper 2 来练习较短的逻辑版本。在错误日志中，用一句话命名状态和不变式。