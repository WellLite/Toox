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
  - probability
---
# 概率论

## 定义

概率衡量的是一个从 0 到 1 的不确定性程度。

## 深入理解

良好的概率思维始于样本空间：哪些结果是可能的，它们是否等可能？许多错误发生的原因是学生计算了看起来相似但并非等可能的事件。

## 核心结果

$$
P(A^c)=1-P(A).
$$

$$
P(A\cap B)=P(A)P(B\mid A).
$$

如果 $A$ 和 $B$ 是相互独立的：
$$
P(A\cap B)=P(A)P(B).
$$

## 相关页面

- [[wiki/concepts/mat-tmua/discrete/Combinations and Binomial Counting|组合与二项计数]]
- [[wiki/concepts/mat-tmua/reasoning/Sets and Quantifiers|集合与量词]]
- [[wiki/concepts/mat-tmua/algebra/Equations and Inequalities|方程与不等式]]

## 历年真题出现情况

- [[raw/assets/admissions-tests/MAT/MAT-syllabus.pdf|MAT syllabus]] 包含二项式概率。
- TMUA Paper 1 所有年份都可能包含概率、计数、期望结构和补集。
- MAT 的选择题在可以通过仔细计数情况来解决时会包含概率。

## 学习提示

计算之前，用文字说明样本空间。

## 考试信号

- 问题询问了概率、期望结构、至少一个事件、条件语言或重复试验。
- 计数隐藏在概率符号之下。
- 补集比直接枚举更简便。

## 常见陷阱

- 假设结果是等可能的，但实际上不是。
- 将“与”混淆为“或”。
- 正确计算了有利情况数，但使用了错误的总体数。

## 练习桥梁

使用 [[wiki/concepts/TMUA|TMUA]] Paper 1 在时间压力下练习概率。当概率与计数交织在一起时，使用 [[wiki/concepts/MAT|MAT]] 选择题。通过写出事件、补集和总样本空间来复习，然后再进行算术计算。