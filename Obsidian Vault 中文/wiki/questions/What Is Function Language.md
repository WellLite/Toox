---
type: question
status: active
created: 2026-05-09
updated: 2026-05-09
source_count: 5
tags:
  - question
  - mat
  - tmua
  - functions
  - mathematics
---
# 什么是函数语言

## 简短回答

[[wiki/concepts/mat-tmua/functions/Function Language|函数语言]] 是把函数当成一个完整数学对象的习惯：规则、定义域、值域、图像、特殊函数值、复合关系，以及可能的反函数行为。

函数不只是 `x^2 - 6x` 这样的公式。它是一台有允许输入和确定输出的机器。MAT/TMUA 里的主要能力，是能在公式、图像、方程、变换、文字定义和 `f(g(x))` 这类复合函数之间来回切换。

## 详细回答

### 1. 定义域是函数意义的一部分

同一个规则，在不同定义域上可以定义出不同函数。例如，$f(x)=x^2$ 在全体实数上不是一一对应，因为 $f(2)=f(-2)=4$。但如果把定义域限制为 $x\ge 0$，它就变成一一对应，并且有反函数。

所以第一问不是“我能怎么算”，而是：

```text
哪些输入是允许的？
```

### 2. 输出形成值域

值域是函数实际能产生的输出集合。对二次函数、平方根、对数、指数和三角函数来说，值域限制常常在长计算之前就决定答案。

例如，若 $f(x)=(x-3)^2-9$，它的最小输出是 $-9$，所以在实数输入上的值域是 $[-9,\infty)$。

### 3. 方程是交点或特殊输出

函数方程常常可以从几何上理解：

- $f(x)=0$ 表示图像与 $x$ 轴相交。
- $f(x)=g(x)$ 表示两条图像相交。
- $f(x)=a$ 是在问哪些输入会产生输出 $a$。

这就是为什么 [[wiki/concepts/mat-tmua/functions/Function Language|函数语言]] 在课程地图里紧挨着 [[wiki/concepts/mat-tmua/functions/Graph Transformations|图像变换]]。

### 4. 复合函数要求输入能接上

在 $f(g(x))$ 中，要先计算 $g(x)$，再把这个结果输入到 $f$ 里。这只有在 $x$ 属于 $g$ 的定义域，并且 $g(x)$ 属于 $f$ 的定义域时才有意义。

常见错误是只操作符号，却忘记这条输入链。

### 5. 反函数需要一一对应

反函数会把输入和输出反过来。它要作为一个函数存在，必须保证在选定定义域上，每个输出只来自一个输入。

所以定义域限制很重要：$y=x^2$ 的图像在全体实数上不能通过水平线测试，但在 $x\ge0$ 上可以。

## 考试例子

一个已检查例子是 [[raw/assets/admissions-tests/TMUA/TMUA-2023-paper-1.pdf|TMUA 2023 Paper 1 Q11]]。

打开文件：

- [TMUA 2023 Paper 1 PDF](</Users/aptx4869/Documents/Obsidian/Obsidian Vault 中文/raw/assets/admissions-tests/TMUA/TMUA-2023-paper-1.pdf>)
- [TMUA 2023 Paper 1 worked answers PDF](</Users/aptx4869/Documents/Obsidian/Obsidian Vault 中文/raw/assets/admissions-tests/TMUA/TMUA-2023-paper-1-worked-answers.pdf>)

题目给出 $f(x)=x^2-6x$，并比较曲线 $y=f(kx)$ 和 $y=f(x-c)$，要求判断这两个变换后图像在什么时候有相同的最小点。

它考的是：

- 识别原函数是二次函数。
- 找到或看出 $x^2-6x=(x-3)^2-9$，所以原图像最小点是 $(3,-9)$。
- 理解 $f(kx)$ 是对输入做水平缩放，因此最小点的横坐标变为 $3/k$。
- 理解 $f(x-c)$ 是对图像做水平平移，因此最小点的横坐标变为 $3+c$。
- 令两个输入位置相同：$3/k=3+c$。

官方 worked answer 确认 $k=3/(3+c)$。重点不是最后这一步代数，而是函数语言动作：把 `f(kx)` 和 `f(x-c)` 看成对同一个函数输入的改变。

## 可复用见解

遇到任何函数题，先写这个检查表，再开始计算：

```text
定义域 -> 值域 -> 图像族 -> 特殊输出 -> 变换/复合 -> 是否有反函数？
```

这样可以避免 MAT/TMUA 中最常见的错误：把 `f(x)` 当成散装表达式、忽略隐藏定义域、看不出公式和图像描述的是同一个对象。

## 查阅来源

- [[wiki/concepts/mat-tmua/functions/Function Language|函数语言]]
- [[wiki/concepts/mat-tmua/functions/Graph Transformations|图像变换]]
- [[wiki/maps/MAT TMUA Knowledge Outline|MAT TMUA 知识大纲]]
- [[raw/assets/admissions-tests/TMUA/TMUA-2023-paper-1.pdf|TMUA 2023 Paper 1]]
- [[raw/assets/admissions-tests/TMUA/TMUA-2023-paper-1-worked-answers.pdf|TMUA 2023 Paper 1 Worked Answers]]

## 后续问题

- 如何识别 TMUA Paper 1 里的函数变换？
- 反函数什么时候存在？
- 定义域限制如何改变函数值域？
