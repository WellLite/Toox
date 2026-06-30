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
  - knowledge-network
---
# MAT TMUA 知识网络

## 目的

这是将历史 [[wiki/concepts/MAT|MAT]] 和 [[wiki/concepts/TMUA|TMUA]] 档案转化为可重用 Obsidian 学习系统的主要知识网络。它用链接的概念页面取代了单一大型教科书的想法。

## 学习路径

- [[wiki/maps/MAT TMUA Learning Sequence|MAT TMUA 学习序列]] 为从零开始学习这些主题的学生提供了推荐的学习顺序。
- [[wiki/syntheses/MAT TMUA Chapter 01 Mathematical Language and Proof Reasoning Lecture|第一章数学语言与证明推理讲义]] 是第一章的公理化课程讲义。

## 资料基础

- [[raw/assets/admissions-tests/MAT/MAT-syllabus.pdf|MAT syllabus]]
- [[raw/assets/admissions-tests/MAT-download-manifest.tsv|MAT download manifest]]
- [[raw/assets/admissions-tests/TMUA-download-manifest.tsv|TMUA download manifest]]
- [[wiki/sources/Oxford Mathematical Institute TMUA|牛津数学学院 TMUA]]
- [[wiki/maps/MAT Practice Materials Map|MAT 练习材料地图]]
- [[wiki/maps/TMUA Practice Materials Map|TMUA 模拟材料地图]]
- [[wiki/maps/TMUA MAT Practice Sequence|TMUA MAT 备考流程]]

## 网络结构

```mermaid
flowchart TD
    A["MAT/TMUA Mathematical Thinking"] --> B["Algebraic Structure"]
    A --> C["Functions and Graphs"]
    A --> D["Geometry and Space"]
    A --> E["Change and Accumulation"]
    A --> F["Discrete and Counting"]
    A --> G["Logic and Proof"]

    B --> B1["Factorisation"]
    B --> B2["Quadratics"]
    B --> B3["Equations and Inequalities"]
    B --> B4["Logarithms and Powers"]

    C --> C1["Function Language"]
    C --> C2["Graph Transformations"]

    D --> D1["Coordinate Geometry"]
    D --> D2["Pythagoras and Distance"]
    D --> D3["Circle Geometry"]
    D --> D4["Trigonometry"]
    D --> D5["Vectors"]

    E --> E1["Differentiation"]
    E --> E2["Integration"]
    E --> E3["Sequences and Series"]

    F --> F1["Combinations and Binomial Counting"]
    F --> F2["Probability"]
    F --> F3["Modular Arithmetic"]
    F --> F4["Invariants and Recursion"]

    G --> G1["Necessary and Sufficient Conditions"]
    G --> G2["Proof Methods"]
    G --> G3["Sets and Quantifiers"]
```

## 核心知识页面

### 代数结构

- [[wiki/concepts/mat-tmua/algebra/Factorisation|因式分解]]
- [[wiki/concepts/mat-tmua/algebra/Quadratics|二次函数]]
- [[wiki/concepts/mat-tmua/algebra/Equations and Inequalities|方程与不等式]]
- [[wiki/concepts/mat-tmua/algebra/Logarithms and Powers|对数和幂]]

### 函数与图表

- [[wiki/concepts/mat-tmua/functions/Function Language|函数语言]]
- [[wiki/concepts/mat-tmua/functions/Graph Transformations|图形变换]]

### 几何与空间

- [[wiki/concepts/mat-tmua/geometry/Coordinate Geometry|解析几何]]
- [[wiki/concepts/mat-tmua/geometry/Pythagoras and Distance|毕达哥拉斯定理与距离]]
- [[wiki/concepts/mat-tmua/geometry/Circle Geometry|圆几何]]
- [[wiki/concepts/mat-tmua/geometry/Trigonometry|三角学]]
- [[wiki/concepts/mat-tmua/geometry/Vectors|向量]]

### 变化与累积

- [[wiki/concepts/mat-tmua/calculus/Differentiation|微分]]
- [[wiki/concepts/mat-tmua/calculus/Integration|积分]]
- [[wiki/concepts/mat-tmua/calculus/Sequences and Series|数列与级数]]

### 离散、计数与概率

- [[wiki/concepts/mat-tmua/discrete/Combinations and Binomial Counting|组合与二项计数]]
- [[wiki/concepts/mat-tmua/probability/Probability|概率论]]
- [[wiki/concepts/mat-tmua/discrete/Modular Arithmetic|模算术]]
- [[wiki/concepts/mat-tmua/discrete/Invariants and Recursion|不变式与递归]]

### 逻辑与证明

- [[wiki/syntheses/MAT TMUA Chapter 01 Mathematical Language and Proof Reasoning Lecture|第一章数学语言与证明推理讲义]]
- [[wiki/concepts/mat-tmua/reasoning/Necessary and Sufficient Conditions|必要和充分条件]]
- [[wiki/concepts/mat-tmua/reasoning/Proof Methods|证明方法]]
- [[wiki/concepts/mat-tmua/reasoning/Sets and Quantifiers|集合与量词]]

## 覆盖范围说明

MAT 课程大纲明确提到了 [[wiki/concepts/mat-tmua/algebra/Quadratics|二次函数]], [[wiki/concepts/mat-tmua/algebra/Factorisation|因式分解]], [[wiki/concepts/mat-tmua/algebra/Equations and Inequalities|方程与不等式]], [[wiki/concepts/mat-tmua/discrete/Combinations and Binomial Counting|组合与二项计数]], [[wiki/concepts/mat-tmua/calculus/Differentiation|微分]], [[wiki/concepts/mat-tmua/calculus/Integration|积分]], [[wiki/concepts/mat-tmua/functions/Graph Transformations|图形变换]], [[wiki/concepts/mat-tmua/geometry/Coordinate Geometry|解析几何]], [[wiki/concepts/mat-tmua/geometry/Circle Geometry|圆几何]], [[wiki/concepts/mat-tmua/geometry/Trigonometry|三角学]], 和 [[wiki/concepts/mat-tmua/calculus/Sequences and Series|数列与级数]]。

TMUA Paper 1 与这些数学内容页面有大量重叠。TMUA Paper 2 特别强调 [[wiki/concepts/mat-tmua/reasoning/Necessary and Sufficient Conditions|必要和充分条件]], [[wiki/concepts/mat-tmua/reasoning/Proof Methods|证明方法]], [[wiki/concepts/mat-tmua/reasoning/Sets and Quantifiers|集合与量词]]、反例和假设的精确使用。

## 历年真题索引标准

每个概念页面使用以下格式：

- `MAT YYYY Qn` 用于已发布的 MAT 题目。
- `TMUA YYYY Paper m Qn` 用于 TMUA 题目。
- `TMUA early specimen Paper m Qn` 用于模拟题。
- 如果需要官方措辞，请打开本地档案中的链接 PDF（参见 [[raw/assets/admissions-tests/MAT-download-manifest.tsv|MAT download manifest]] / [[raw/assets/admissions-tests/TMUA-download-manifest.tsv|TMUA download manifest]]）。

题目文本不会被完整复制。该页面记录的是概念、它所起的作用以及在哪里可以查阅官方题目。
