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
# 因式分解

## 定义

因式分解将一个表达式重写为更简单表达式的乘积。在 MAT/TMUA 中，这通常是一种揭示零点、符号、对称性、可除性或隐藏约简的方法。

## 深入理解

重要的思维转变是：和隐藏了行为，而积暴露了行为。如果
$$
f(x)=(x-a)(x-b),
$$
那么根、符号和等式情况是可见的。这就是为什么许多看起来很复杂的代数问题，一旦将其视为结构而非展开的墨迹，就会变得很简单。

## 核心形式

- 平方差：$a^2-b^2=(a-b)(a+b)$。
- 完全平方：$a^2\pm2ab+b^2=(a\pm b)^2$。
- 立方：$a^3-b^3=(a-b)(a^2+ab+b^2)$。
- 提取公因式。
- 因式定理：如果 $f(a)=0$，那么 $x-a$ 是 $f(x)$ 的因式。

## 相关页面

- [[wiki/concepts/mat-tmua/algebra/Quadratics|二次函数]]
- [[wiki/concepts/mat-tmua/algebra/Equations and Inequalities|方程与不等式]]
- [[wiki/concepts/mat-tmua/functions/Function Language|函数语言]]
- [[wiki/concepts/mat-tmua/discrete/Modular Arithmetic|模算术]]

## 历年真题出现

- [[raw/assets/admissions-tests/MAT/MAT-syllabus.pdf|MAT syllabus]] 明确提到了因式分解和因式定理。
- 2007-2024 年间的 MAT 试题 1 的多项选择部分经常使用因式分解进行快速排除。
- TMUA Paper 1 所有年份的题目都在代数简化、根、不等式和函数问题中使用因式分解。
- TMUA Paper 2 在检查代数命题是否恒真、有时真或假时使用因式分解。

## 学习问题

1. 该表达式能否被写成一个乘积？
2. 如果它是乘积，零点是什么？
3. 展开是否会销毁因式分解会保留的信息？

## 考试信号

- 多项式有一个可疑的根，例如 $0$, $1$, $-1$, $2$，或一个参数值。
- 分子和分母共享隐藏的结构。
- 找到根之后，关于符号或不等式的题目会更容易。

## 常见陷阱

- 过早展开而隐藏了预期的解题路径。
- 在不记录排除值的情况下进行约分。
- 将因式分解视为一种机械技能，而不是一种揭示零点、符号和等式情况的方法。

## 练习桥梁

使用 [[wiki/concepts/MAT|MAT]] 的多项选择部分进行快速识别，然后使用 [[wiki/concepts/TMUA|TMUA]] Paper 1 进行限时代数计算。当出现错误时，记录问题是“没有看到因式”还是“看到了因式但丢失了定义域/等式情况”。