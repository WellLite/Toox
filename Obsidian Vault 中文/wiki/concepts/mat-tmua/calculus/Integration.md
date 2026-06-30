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
# 积分

## 定义

积分是微分的逆过程，对于定积分，它衡量的是有符号面积。

## 深入理解

必须将以下两个含义结合起来理解：

- 原函数：找到一个导数是被积函数的函数。
- 累积：将无限多个小部分相加，以衡量总变化量或面积。

第二个含义解释了为什么定积分有上下限，以及为什么除非要求绝对面积，否则低于坐标轴的面积会被计为负值。

## 核心结果

$$
\int x^n\,dx=\frac{x^{n+1}}{n+1}+C,\qquad n\ne-1.
$$

## 相关页面

- [[wiki/concepts/mat-tmua/calculus/Differentiation|微分]]
- [[wiki/concepts/mat-tmua/functions/Function Language|函数语言]]
- [[wiki/concepts/mat-tmua/algebra/Equations and Inequalities|方程与不等式]]

## 历年真题出现

- [[raw/assets/admissions-tests/MAT/MAT-syllabus.pdf|MAT syllabus]] 包含了不定积分、定积分和有符号面积。
- 数学微积分题目使用积分来计算面积和进行逆微分。
- TMUA 2023 Paper 1 Q1 使用积分来确定线性表达式中的参数。
- [[raw/assets/admissions-tests/TMUA/TMUA-2023-paper-2.pdf|TMUA 2023 Paper 2 Q2]] 在代数评估问题中使用定积分。
- TMUA Paper 1 在紧凑的代数设置中使用定积分。

## 学习提示

询问题目是要求有符号面积、总面积还是原函数。

## 考试信号

- 题目提到了面积、累积、平均值或定积分内部的参数。
- 图形穿过坐标轴，因此有符号面积和总面积可能不同。
- 出现了逆向的微分过程。

## 常见陷阱

- 需要不定积分时忘记了积分常数。
- 将有符号面积当作总几何面积处理。
- 在求出原函数后，代入上下限时出错。

## 练习桥梁

使用 [[wiki/concepts/TMUA|TMUA]] Paper 1 来提高定积分的速度，使用 [[wiki/concepts/MAT|MAT]] 题目来处理需要解释的面积论证。复习时，标记出错误是代数错误、几何错误还是关于积分代表意义的理解错误。