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
# 二次函数

## 定义

二次函数是指形如 $ax^2+bx+c$ 的表达式或函数，其中 $a\ne0$。

## 深入理解

二次函数是代数、几何和逻辑相交的第一个点。同一个对象可以被理解为：

- 一个公式，$ax^2+bx+c$；
- 一个图，一个抛物线；
- 一个乘积，$a(x-r_1)(x-r_2)$；
- 一个配方，$a(x-h)^2+k$；
- 一个判别式故事，$\Delta=b^2-4ac$。

每种表示方式回答了不同的问题。根在因式分解形式中最容易求出；最大值或最小值在配方形式中最容易求出；实根个数则最容易通过判别式确定。

## 核心结果

$$
x=\frac{-b\pm\sqrt{b^2-4ac}}{2a}.
$$

$$
\text{sum of roots}=-\frac ba,\qquad \text{product of roots}=\frac ca.
$$

$$
ax^2+bx+c=a\left(x+\frac b{2a}\right)^2+c-\frac{b^2}{4a}.
$$

## 相关页面

- [[wiki/concepts/mat-tmua/algebra/Factorisation|因式分解]]
- [[wiki/concepts/mat-tmua/algebra/Equations and Inequalities|方程与不等式]]
- [[wiki/concepts/mat-tmua/functions/Function Language|函数语言]]
- [[wiki/concepts/mat-tmua/calculus/Differentiation|微分]]

## 历年真题考察

- [[raw/assets/admissions-tests/MAT/MAT-syllabus.pdf|MAT syllabus]] 提到了二次公式、配方法、判别式和因式分解。
- [[raw/assets/admissions-tests/TMUA/TMUA-2023-paper-1.pdf|TMUA 2023 Paper 1 Q2]] 使用了二次函数图像与直线不相交的情况，这属于判别式/图像位置问题。
- MAT 2007-2024 题 1 经常包含二次根、符号或图像解读。
- MAT 的较长题目经常使用二次函数作为推广的切入点。
- TMUA Paper 1 题目定期考察判别式、交点和不等式。
- TMUA Paper 2 题目可能会在关于条件的逻辑命题中使用二次函数。

## 常见误区

学生常常将判别式当作需要死记硬背的公式。事实上，它衡量的是抛物线是否达到 $x$ 轴：两个交点、一个切点，还是没有交点。

## 考试信号

- 一条直线或曲线与抛物线相切。
- 一个参数控制着实根的数量。
- 最大值/最小值或符号问题可以通过顶点式看出。

## 常见陷阱

- 在不与图像联系的情况下使用判别式。
- 在读符号时丢失了首项系数。
- 忘记了“无实根”、“恒正”和“不相交”是相关但并不等价的。

## 练习桥梁

使用 [[wiki/concepts/TMUA|TMUA]] Paper 1 练习判别式和交点速度。当二次函数是推广的第一步时，使用 [[wiki/concepts/MAT|MAT]] 的长题。在错误日志中，记录最佳的表示形式是因式分解形式、配方、判别式还是图像。