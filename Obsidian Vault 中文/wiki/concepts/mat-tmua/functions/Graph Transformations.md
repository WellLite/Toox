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
  - graphs
---
# 图形变换

## 定义

图形变换描述了当公式改变时，$y=f(x)$ 的图像如何变化。

## 深入理解

关键区别在于输入变化与输出变化。如果变换在函数内部，它改变的是函数作用之前的输入。如果它在外部，它改变的是函数作用之后的输出。

这就是为什么 $f(x-a)$ 将图像向右移动，而不是向左：为了得到旧的输入 $0$，新的 $x$ 必须是 $a$。

## 核心变换

- $y=f(x)+a$：垂直平移。
- $y=f(x-a)$：水平向右平移。
- $y=af(x)$：垂直缩放。
- $y=f(ax)$：由 $1/a$ 进行的水平缩放。
- $y=-f(x)$：关于 $x$ 轴的反射。
- $y=f(-x)$：关于 $y$ 轴的反射。

## 相关页面

- [[wiki/concepts/mat-tmua/functions/Function Language|函数语言]]
- [[wiki/concepts/mat-tmua/algebra/Quadratics|二次函数]]
- [[wiki/concepts/mat-tmua/algebra/Logarithms and Powers|对数和幂]]
- [[wiki/concepts/mat-tmua/geometry/Coordinate Geometry|解析几何]]

## 历年真题出现

- [[raw/assets/admissions-tests/MAT/MAT-syllabus.pdf|MAT syllabus]] 明确列出了涉及 $f(ax)$、$af(x)$、$f(x-a)$ 和 $f(x)+a$ 的变换。
- MAT 图形问题经常测试变换顺序和视觉推理。
- TMUA Paper 1 使用变换来快速解图形方程和比较函数。

## 常见误区

水平变换感觉是反向的，因为它们改变了产生相同输出所需的输入。

## 考试信号

- 问题比较 $f(x)$、$f(x-a)$、$f(ax)$、$af(x)$ 或 $f(x)+a$。
- 图像被平移、拉伸、反射或与方程匹配。
- 根或交点在变换后会以可预测的方式移动。

## 常见陷阱

- 混淆垂直和水平效应。
- 变换顺序错误。
- 正确移动了图像，但忘记了根、截距或定义域的移动方式。

## 练习桥梁

在进行限时的 [[wiki/concepts/TMUA|TMUA]] Paper 1 练习之前，使用图形变换练习。对于每道做错的题目，画出旧图和新图，并写出哪个量发生了变化：输入、输出、尺度、截距或定义域。