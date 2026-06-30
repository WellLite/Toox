---
type: map
status: active
created: 2026-04-29
updated: 2026-05-08
source_count: 4
tags:
  - map
  - mat
  - tmua
  - learning-sequence
  - mathematics
---
# MAT TMUA 学习序列

## 目的

本页面为尚未理解 MAT/TMUA 知识点的学生提供了一个建议的学习顺序。此顺序并非指考试中出现的主题顺序。它是指概念通常可以被教授的顺序。

如需安排考试，请使用 [[wiki/maps/TMUA MAT Practice Sequence|TMUA MAT 备考流程]]。本页面回答的是“应该在什么之前学习什么”；而练习序列回答的是“何时使用哪些归档材料”。

## 核心原则

从数学语言构建到结构，再从结构构建到运动，最后从运动构建到推理。

```mermaid
flowchart TD
    A["0. Mathematical language"] --> B["1. Algebraic structure"]
    B --> C["2. Functions and graphs"]
    B --> D["3. Geometry and measurement"]
    C --> E["4. Change and accumulation"]
    D --> E
    B --> F["5. Counting and probability"]
    F --> G["6. Discrete structure"]
    C --> H["7. Logic and proof"]
    D --> H
    E --> H
    F --> H
    G --> H
    H --> I["8. MAT/TMUA integrated papers"]
```

## 阶段 0：数学语言

### 先学

- [[wiki/syntheses/MAT TMUA Chapter 01 Mathematical Language and Proof Reasoning Lecture|第一章数学语言与证明推理讲义]]
- [[wiki/concepts/mat-tmua/reasoning/Sets and Quantifiers|集合与量词]]
- [[wiki/concepts/mat-tmua/reasoning/Necessary and Sufficient Conditions|必要和充分条件]]

### 为什么先学

学生常常认为他们的问题是代数问题，但真正的难点在于语言。像“所有”、“一些”、“仅当”、“如果”、“必须”和“可以”这样的词语决定了一个问题的逻辑结构。TMUA Paper 2 特别考验模糊阅读的能力。

### 准备度检查

学生应该能够解释以下三者之间的区别：

- “如果 $P$，那么 $Q$。”
- “$P$ 仅当 $Q$。”
- “$P$ 当且仅当 $Q$。”
- “对于所有 $x$” 与 “存在 $x$”。

## 阶段 1：代数结构

### 接下来学

- [[wiki/concepts/mat-tmua/algebra/Factorisation|因式分解]]
- [[wiki/concepts/mat-tmua/algebra/Quadratics|二次函数]]
- [[wiki/concepts/mat-tmua/algebra/Equations and Inequalities|方程与不等式]]
- [[wiki/concepts/mat-tmua/algebra/Logarithms and Powers|对数和幂]]

### 为什么放在这里

代数是 MAT/TMUA 的语法。没有它，后续的每个主题都会变得缓慢。目标不是机械地扩展和重排；目标是看到结构：乘积、根式、符号、定义域、反函数运算和等价性情况。

### 准备度检查

学生应该能够看一个表达式并问：

- 它能否因式分解？
- 零点情况是什么？
- 哪些值是禁止的？
- 我在求解过程中是否保持了等价性？

## 阶段 2：函数与图形

### 接下来学

- [[wiki/concepts/mat-tmua/functions/Function Language|函数语言]]
- [[wiki/concepts/mat-tmua/functions/Graph Transformations|图形变换]]

### 为什么放在这里

函数将代数转化为对象。一个函数有定义域、值域、图形、零点、交点，有时还有反函数。这是学生开始从多个角度看待一个问题的地方。

### 准备度检查

学生应该能够在以下之间转换：

- 方程；
- 图形；
- 值域表；
- 语言描述；
- 从已知图形的变换。

## 阶段 3：几何与测量

### 接下来学

- [[wiki/concepts/mat-tmua/geometry/Pythagoras and Distance|毕达哥拉斯定理与距离]]
- [[wiki/concepts/mat-tmua/geometry/Coordinate Geometry|解析几何]]
- [[wiki/concepts/mat-tmua/geometry/Circle Geometry|圆几何]]
- [[wiki/concepts/mat-tmua/geometry/Trigonometry|三角学]]
- [[wiki/concepts/mat-tmua/geometry/Vectors|向量]]

### 为什么放在这里

几何教会学生选择表示方法。同一个图形可能可以用相似三角形、坐标、向量、三角学或圆定理来求解。MAT/TMUA 青睐的不是最熟悉的表示法，而是能选择最短表示法的学生。

### 准备度检查

学生应该能够说出：

- 直角三角形在哪里？
- 对称性在哪里？
- 我应该使用坐标、向量还是纯几何？
- 当图表改变时，什么保持不变？

## 阶段 4：变化与累积

### 接下来学

- [[wiki/concepts/mat-tmua/calculus/Differentiation|微分]]
- [[wiki/concepts/mat-tmua/calculus/Integration|积分]]
- [[wiki/concepts/mat-tmua/calculus/Sequences and Series|数列与级数]]

### 为什么放在这里

微积分和数列都研究变化。微分研究局部变化；积分研究累积变化；数列研究逐步变化。这种共同的理念比将其视为独立的公式列表更重要。

### 准备度检查

学生应该能够解释：

- 导数作为梯度或速率；
- 积分作为有符号面积或累积量；
- 数列作为随时间变化的规则；
- 递推关系作为下一步的机制。

## 阶段 5：计数与概率

### 接下来学

- [[wiki/concepts/mat-tmua/discrete/Combinations and Binomial Counting|组合与二项计数]]
- [[wiki/concepts/mat-tmua/probability/Probability|概率论]]

### 为什么放在这里

计数是一种结构化的想象力。学生必须学会定义样本空间、判断顺序是否重要、拆分成若干情况，以及使用补集。概率随后就变成了带权重的计数。

### 准备度检查

学生应该能够问：

- 我到底在数什么？
- 顺序重要吗？
- 情况之间是否有重叠？
- 使用补集是否更简单？
- 结果是否等可能？

## 阶段 6：离散结构

### 接下来学

- [[wiki/concepts/mat-tmua/discrete/Modular Arithmetic|模算术]]
- [[wiki/concepts/mat-tmua/discrete/Invariants and Recursion|不变式与递归]]

### 为什么放在这里

这是学生开始像问题解决者而不是课程内容跟随者思考的地方。模算术只追踪重要的信息。不变量揭示了过程不能改变什么。递归描述了系统如何增长。

### 准备度检查

学生应该能够问：

- 我可以安全忽略什么信息？
- 移动一步后什么保持不变？
- 什么会重复？
- 哪些小情况揭示了规律？

## 阶段 7：证明与推理

### 接下来学

- [[wiki/concepts/mat-tmua/reasoning/Proof Methods|证明方法]]
- 复习 [[wiki/concepts/mat-tmua/reasoning/Sets and Quantifiers|集合与量词]]
- 复习 [[wiki/concepts/mat-tmua/reasoning/Necessary and Sufficient Conditions|必要和充分条件]]

### 为什么放在最后阶段

证明应该尽早作为语言引入，但成熟的证明需要代数、函数、几何、计数和离散结构中的例子。在这个阶段，学生学会了在直接证明、反证法、逆否命题、归纳法、穷举法和反例之间进行选择。

### 准备度检查

学生应该能够判断一个问题是要求：

- 一个例子；
- 一个反例；
- 一个一般性证明；
- 一个必要性证明；
- 一个充分性证明；
- 一种情况的分类。

## 阶段 8：综合 MAT/TMUA 训练

### 使用这些路径- [[wiki/maps/TMUA Practice Materials Map|TMUA 模拟材料地图]]
- [[wiki/maps/MAT Practice Materials Map|MAT 练习材料地图]]
- [[wiki/maps/MAT TMUA Knowledge Network|MAT TMUA 知识网络]]
- [[wiki/maps/TMUA MAT Practice Sequence|TMUA MAT 备考流程]]

### 建议顺序

1. TMUA 早期真题 Paper 1：内容流畅性。
2. TMUA 早期真题 Paper 2：推理语言。
3. TMUA 2016-2018 Paper 1：代数/函数/几何/微积分速度。
4. TMUA 2016-2018 Paper 2：逻辑、证明、反例的学科性。
5. MAT 真题和更早的 MAT 试卷：更深入的多步骤问题。
6. TMUA 2019-2023 限时练习。
7. MAT 2020-2025 发布的长问，用于综合和书面解释。

## 如何使用此序列

对于每个阶段：

1. 阅读链接的概念页面。
2. 写一份一页的个人总结。
3. 完成这些页面上标记的一小部分题目。
4. 将遗漏的想法补充到概念页面或个人笔记中。
5. 只有当准备度检查感觉自然时，才进入下一阶段。

## 教师笔记

不要将此作为一系列技巧列表来教授。预期的进阶顺序是：

- 语言先于操作；
- 结构先于速度；
- 表征先于技巧；
- 证明先于追答案；
- 每套试卷后进行反思。
