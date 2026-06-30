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
# 对数和幂

## 定义

幂描述了重复的乘法缩放。对数回答了相反的问题：哪个指数会产生给定的数字？

$$
a^x=b \quad\Longleftrightarrow\quad x=\log_a b.
$$

## 深入理解

对数将乘法转化为加法，因为指数本身已经将加法转化为乘法：

$$
a^{m+n}=a^m a^n.
$$

这是对数定律背后的结构性原因。对数不是一个单独的技巧；它们是反向阅读的指数的语言。

## 核心定律

$$
\log_a(xy)=\log_a x+\log_a y,\quad
\log_a(x^k)=k\log_a x,\quad
\log_a x=\frac{\log_b x}{\log_b a}.
$$

## 相关页面

- [[wiki/concepts/mat-tmua/functions/Function Language|函数语言]]
- [[wiki/concepts/mat-tmua/functions/Graph Transformations|图形变换]]
- [[wiki/concepts/mat-tmua/calculus/Differentiation|微分]]

## 历年真题出现

- [[raw/assets/admissions-tests/MAT/MAT-syllabus.pdf|MAT syllabus]] 明确包含了对数、幂、指数和求解 $a^x=b$。
- MAT 的选择题和图表题经常考察指数/对数形状和反函数关系。
- TMUA Paper 1 在代数简化和方程求解中使用了指数定律和对数定律。

## 常见误区

$\log(x+y)\ne\log x+\log y$。对数遵循乘法，而不是加法。

## 考试信号

- 问题包含重复乘法、重复增长或指数中的未知数。
- 图形或反函数问题使用指数或对数形状。
- 底数或参数可能无效，因此域限制很重要。

## 常见陷阱

- 将对数定律应用于加法。
- 忘记对数参数必须为正。
- 在不检查限制的情况下，将换底或反运算视为有效。

## 练习桥梁

使用 [[wiki/concepts/TMUA|TMUA]] Paper 1 练习指数定律的速度，使用 [[wiki/concepts/MAT|MAT]] 图形题练习反函数形状的推理。将错误记录为定律误用、域遗漏或图/反函数混淆。