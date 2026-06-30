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
# 微分

## 定义

微分衡量瞬时变化率。几何上，它给出切线的梯度。

## 深入理解

导数是一个局部线性近似。在 $x=a$ 附近，一个可微函数大致表现为
$$
f(a)+f'(a)(x-a).
$$
这就是导数能够检测增减行为、驻点、切线、法线和优化等的原因。

## 核心结果

$$
\frac{d}{dx}x^n=nx^{n-1},\qquad \frac{d}{dx}e^{kx}=ke^{kx}.
$$

驻点满足 $f'(x)=0$。二阶导数有助于描述曲率。

## 相关页面

- [[wiki/concepts/mat-tmua/calculus/Integration|积分]]
- [[wiki/concepts/mat-tmua/functions/Function Language|函数语言]]
- [[wiki/concepts/mat-tmua/algebra/Quadratics|二次函数]]
- [[wiki/concepts/mat-tmua/geometry/Coordinate Geometry|解析几何]]

## 历年真题出现

- [[raw/assets/admissions-tests/MAT/MAT-syllabus.pdf|MAT syllabus]] 包括幂函数和指数函数的导数、切线/法线、拐点、二阶导数、最大/最小值、单调性和基本原理。
- MAT 的大题经常使用微分来处理优化或曲线行为。
- TMUA 2023 Paper 1 Q1 使用了与线性函数相关的定积分，将微积分与代数联系起来。
- TMUA Paper 1 历年题目包含关于速率、梯度和优化的题目。

## 学习提示

在求导时，要问导数在问题中代表什么，而不仅仅是它产生的表达式。

## 考试信号

- 问题要求切线、法线、梯度、最大值、最小值、增/减或速率。
- 必须选择一个参数，使得一条曲线与另一条曲线相切。
- 最快的途径是解释形状，而不是计算每一个值。

## 常见陷阱

- 求导正确但没有回答几何问题。
- 忘记检验驻点是最大值、最小值还是都不是。
- 在优化问题中忽略端点情况。

## 练习桥梁

使用 [[wiki/concepts/TMUA|TMUA]] Paper 1 来练习紧凑的梯度和优化问题。当微分是关于形状的更大论证的一部分时，使用 [[wiki/concepts/MAT|MAT]] 的大题。记录每次失分是由于技术、理解还是边界检查造成的。