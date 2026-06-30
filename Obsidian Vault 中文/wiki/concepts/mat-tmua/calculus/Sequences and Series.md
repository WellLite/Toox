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
# 数列与级数

## 定义

数列是按顺序排列的项的列表。级数是数列各项的和。

## 深入理解

数列考察的是你是否能识别出随时间变化的规律。公式定义直接给出项的值；递推定义则展示了项如何从前几项发展而来。许多考试题实际上是在考察递推关系的不变式或隐藏的固定点。

## 核心结果

等差数列：
$$
u_n=a+(n-1)d,\qquad S_n=\frac n2(2a+(n-1)d).
$$

等比数列：
$$
u_n=ar^{n-1},\qquad S_n=a\frac{1-r^n}{1-r}.
$$

无穷等比级数：
$$
S_\infty=\frac a{1-r},\qquad |r|<1.
$$

## 相关页面

- [[wiki/concepts/mat-tmua/discrete/Invariants and Recursion|不变式与递归]]
- [[wiki/concepts/mat-tmua/algebra/Logarithms and Powers|对数和幂]]
- [[wiki/concepts/mat-tmua/reasoning/Proof Methods|证明方法]]

## 历年真题考察点

- [[raw/assets/admissions-tests/MAT/MAT-syllabus.pdf|MAT syllabus]] 涵盖了迭代和公式定义的数列、等差和等比数列、求和以及无穷等比数列的收敛条件。
- 数学（MAT）题目经常使用数列作为进入证明或推广的桥梁。
- TMUA Paper 1 考察等差/等比规律和求和。
- TMUA Paper 2 考察对递归定义命题的推理。

## 学习提示

对于一个递推关系，先计算几个小例，然后思考哪些量是可预测变化的或保持不变的。

## 考试信号

- 数列的定义可以是公式、递推关系、图表或迭代规则。
- 和可以重写为等差、等比、望远镜（telescoping）或有限的规律。
- 问题询问的是经过很多步之后会发生什么。

## 常见陷阱

- 从过少的案例中猜测规律。
- 将 $u_n$ 与 $u_{n+1}$ 混淆。
- 在不检查收敛性的情况下应用无穷等比和。

## 练习桥梁

使用 [[wiki/concepts/TMUA|TMUA]] Paper 1 巩固等差/等比的熟练度，然后使用 [[wiki/concepts/MAT|MAT]] 的长题来练习递推关系和证明。在错误日志中，记录前三项以及本应注意到的不变式或递推关系。