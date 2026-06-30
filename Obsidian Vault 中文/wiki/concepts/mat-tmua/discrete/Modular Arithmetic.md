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
  - number-theory
---
# 模算术

## 定义

$$
a\equiv b\pmod m
$$ 意味着 $a$ 和 $b$ 除以 $m$ 余数相同，或者等价于 $m\mid(a-b)$。

## 深入理解

模算术是一种受控信息丢失的算术。它不跟踪精确的值，而是跟踪与可除性或余数相关的信息。当精确数字非常大但其余数模式很小时，这一点非常有用。

## 核心思想

- 奇偶性是模 2。
- 余数以周期重复。
- 同余关系保持加法和乘法。
- 反例通常来自于检查小的余数。

## 相关页面

- [[wiki/concepts/mat-tmua/algebra/Factorisation|因式分解]]
- [[wiki/concepts/mat-tmua/reasoning/Proof Methods|证明方法]]
- [[wiki/concepts/mat-tmua/discrete/Invariants and Recursion|不变式与递归]]

## 历年真题出现

- MAT 数学和离散问题使用奇偶性、可除性和余数论证。
- TMUA Paper 2 在测试关于整数的命题时使用模算式推理。
- MAT 计算机科学风格的问题通常使用余数和不变量。

## 学习提示

如果精确算术很大，请问实际上需要哪些余数信息。

## 考试信号

- 问题询问可除性、奇偶性、末位数字、余数或重复操作。
- 反例可以通过检查余数类来找到。
- 精确值很大，但只关心余数。

## 常见陷阱

- 将同余视为相等。
- 忘记正在使用哪个模数。
- 检查了例子但没有覆盖所有余数类。

## 练习桥梁

使用 [[wiki/concepts/TMUA|TMUA]] Paper 2 来测试关于整数的命题。使用 [[wiki/concepts/MAT|MAT]] 离散问题来处理更长的余数或不变量论证。复习时，写出模数和考虑的完整余数集合。