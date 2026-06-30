---
type: synthesis
status: active
created: 2026-05-08
updated: 2026-05-08
source_count: 6
tags:
  - synthesis
  - mat
  - tmua
  - reasoning
  - proof
  - lecture-notes
---
# 第一章 数学语言与证明推理讲义

## 公理层

本讲义仿照《几何原本》的组织方式：先给出本章的工作公理，再由这些公理推出常用定理，最后进入具体问题。这里的“公理”不是完整的数理逻辑或集合论公理，而是 MAT/TMUA 学生读题、证明、反驳时必须遵守的数学语言规则。

### 原始概念

本章暂不再定义下列词：对象、变量、集合、命题、真、假、条件、证明。它们是本章的原始语言。

### 公理 1：论域公理

任何含变量的数学命题，必须先说明变量所在的论域，才有确定意义。

例如，命题 $x^2>4$ 在 $x\in\mathbb R$、$x\in\mathbb Z$、$x\in\mathbb R_{\ge 0}$ 中会产生不同的解集。

### 公理 2：命题公理

一个数学命题在固定论域和变量取值后，要么为真，要么为假。未固定变量范围的句子只能算作表达式或条件，还不是完整命题。

### 公理 3：量词公理

$\forall x\in U,\ P(x)$ 表示论域 $U$ 中每一个对象都满足 $P$。  
$\exists x\in U,\ P(x)$ 表示论域 $U$ 中至少有一个对象满足 $P$。

### 公理 4：量词顺序公理

量词从左到右依次生效。后出现的变量可以依赖先出现的变量，先出现的变量不能依赖后出现的变量。

因此 $\forall x\exists y,\ R(x,y)$ 与 $\exists y\forall x,\ R(x,y)$ 通常不是同一个命题。

### 公理 5：条件-集合公理

在论域 $U$ 中，每个条件 $P(x)$ 都对应一个集合

$$
\{x\in U:P(x)\}.
$$

判断条件强弱，本质上就是判断这些集合之间的包含关系。

### 公理 6：蕴含公理

$P\Rightarrow Q$ 的意思是：只要 $P$ 为真，$Q$ 必须为真。它唯一失败的情形是 $P$ 真而 $Q$ 假。

### 公理 7：等价公理

$P\Leftrightarrow Q$ 的意思是两个方向同时成立：

$$
P\Rightarrow Q
\quad\text{and}\quad
Q\Rightarrow P.
$$

### 公理 8：证明责任公理

不同命题有不同证明责任：

- 证明 $\forall$：需要一般性理由。
- 反驳 $\forall$：一个反例足够。
- 证明 $\exists$：构造一个例子足够。
- 反驳 $\exists$：需要排除所有可能。
- 证明 $P\Rightarrow Q$：从 $P$ 出发推出 $Q$。
- 反驳 $P\Rightarrow Q$：找出 $P$ 真但 $Q$ 假的例子。

### 公理 9：反例公理

反例必须同时满足原命题的所有假设，并违背原命题的结论。只违背结论但不满足假设的对象不是反例。

### 公理 10：合法推理公理

证明中的每一步都必须保真：在当前假设为真的前提下，下一步也必须为真。计算、代换、分类、反证、归纳都只是保真的不同路线。

### 共同观念

- 同一个数学意思可以在文字、符号、集合图、数轴或函数图像之间转换。
- 条件越强，对应集合通常越小；条件越弱，对应集合通常越大。
- 边界值、零、负数、相等情形、空集、单元素集合，都是论域中的合法对象，除非题目明确排除。
- “看起来经常成立”不是证明；“恰好有一个合法失败例”就是反驳。

## 定理层

### 定理 1.1：全称命题的反例判准

**命题。**

$$
\neg(\forall x\in U,\ P(x))
\quad\Leftrightarrow\quad
\exists x\in U,\ \neg P(x).
$$

**证明。**  
如果“不是每个 $x$ 都满足 $P$”，那么至少有一个 $x$ 不满足 $P$。反过来，如果存在一个 $x$ 不满足 $P$，那么“每个 $x$ 都满足 $P$”必为假。

**考试动作。**  
看到 `must`, `always`, `for all`, `any`, `every`，先问：能否找到一个合法反例？

### 定理 1.2：存在命题的否定判准

**命题。**

$$
\neg(\exists x\in U,\ P(x))
\quad\Leftrightarrow\quad
\forall x\in U,\ \neg P(x).
$$

**证明。**  
“不存在满足 $P$ 的 $x$”意味着论域中的每个对象都不满足 $P$。若每个对象都不满足 $P$，自然不存在满足 $P$ 的对象。

**考试动作。**  
要证明“不可能”，不能只说“我没找到”；要说明所有候选都失败。

### 定理 1.3：蕴含命题的反例判准

**命题。**

$$
\neg(\forall x\in U,\ P(x)\Rightarrow Q(x))
\quad\Leftrightarrow\quad
\exists x\in U,\ P(x)\land \neg Q(x).
$$

**证明。**  
由公理 6，$P\Rightarrow Q$ 唯一失败的情形是 $P$ 真而 $Q$ 假。再由定理 1.1，若“所有 $x$ 都满足这个蕴含”失败，就存在一个 $x$ 使这个蕴含失败。

**考试动作。**  
要反驳“满足 $P$ 的对象一定满足 $Q$”，反例必须同时满足 $P$ 并违反 $Q$。

### 定理 1.4：量词顺序不可随意交换

**命题。**  
$\forall x\exists y,\ R(x,y)$ 与 $\exists y\forall x,\ R(x,y)$ 一般不等价。

**证明。**  
取实数论域，令 $R(x,y)$ 表示 $y>x$。

命题 $\forall x\in\mathbb R,\exists y\in\mathbb R,\ y>x$ 为真，因为对任意 $x$ 可取 $y=x+1$。  
命题 $\exists y\in\mathbb R,\forall x\in\mathbb R,\ y>x$ 为假，因为不存在一个实数大于所有实数。

所以二者不等价。

**考试动作。**  
读到两个变量时，先问：“是先固定谁，再允许谁变化？”

### 定理 1.5：充分条件与集合包含

**命题。**  
在同一论域 $U$ 中，令

$$
A=\{x\in U:P(x)\},\qquad B=\{x\in U:Q(x)\}.
$$

则 $P$ 是 $Q$ 的充分条件，当且仅当 $A\subseteq B$。

**证明。**  
$P$ 是 $Q$ 的充分条件，意思是所有满足 $P$ 的对象都满足 $Q$，即 $\forall x,\ P(x)\Rightarrow Q(x)$。这正是 $A$ 中每个元素都在 $B$ 中，也就是 $A\subseteq B$。

**考试动作。**  
充分条件是“够用的条件”。判断时画箭头 $P\Rightarrow Q$，或画集合 $A\subseteq B$。

### 定理 1.6：必要条件与集合包含

**命题。**  
在定理 1.5 的记号下，$P$ 是 $Q$ 的必要条件，当且仅当 $B\subseteq A$。

**证明。**  
$P$ 是 $Q$ 的必要条件，意思是只要 $Q$ 成立，$P$ 就不能缺少，即 $Q\Rightarrow P$。这正是所有满足 $Q$ 的对象也满足 $P$，所以 $B\subseteq A$。

**考试动作。**  
必要条件是“不能少的条件”。判断时画箭头 $Q\Rightarrow P$。

### 定理 1.7：逆命题不自动成立

**命题。**  
$P\Rightarrow Q$ 不推出 $Q\Rightarrow P$。

**证明。**  
设 $P$ 为“整数 $n$ 能被 4 整除”，$Q$ 为“整数 $n$ 是偶数”。若 $P$ 成立，则 $Q$ 成立，所以 $P\Rightarrow Q$。但 $n=2$ 是偶数，却不能被 4 整除，所以 $Q\Rightarrow P$ 失败。

**考试动作。**  
证明了一个方向后，不要自动把箭头倒过来。

### 定理 1.8：逆否命题等价

**命题。**

$$
P\Rightarrow Q
\quad\Leftrightarrow\quad
\neg Q\Rightarrow \neg P.
$$

**证明。**  
若 $P\Rightarrow Q$ 成立，而 $\neg Q$ 也成立，则 $P$ 不可能成立；否则 $P$ 会推出 $Q$，与 $\neg Q$ 矛盾。因此 $\neg P$ 成立。  
反过来，若 $\neg Q\Rightarrow\neg P$ 成立，而 $P$ 成立，则 $\neg Q$ 不可能成立；否则会推出 $\neg P$，与 $P$ 矛盾。因此 $Q$ 成立。

**考试动作。**  
当 $P$ 难以直接推出 $Q$，但 $\neg Q$ 很有信息量时，用逆否命题。

### 定理 1.9：等价命题需要两个方向

**命题。**  
要证明 $P\Leftrightarrow Q$，必须证明 $P\Rightarrow Q$ 和 $Q\Rightarrow P$。

**证明。**  
这正是公理 7 的展开。少证明一个方向，只能得到必要或充分，不能得到等价。

**考试动作。**  
看到 `if and only if`, `exactly when`, `necessary and sufficient`，立刻拆成两个箭头。

### 定理 1.10：分类讨论的完备性

**命题。**  
若 $U$ 被分成若干互不遗漏的情形 $U_1,U_2,\dots,U_k$，并且每个情形中命题 $P$ 都成立，则 $P$ 在整个 $U$ 中成立。

**证明。**  
任取 $x\in U$。由于分类不遗漏，$x$ 属于某个 $U_i$。该情形下 $P(x)$ 成立，所以任意 $x$ 都满足 $P$。

**考试动作。**  
分类前先确认：分类是否覆盖全部对象？情形之间是否需要互斥？边界是否被某一类接住？

### 定理 1.11：数学归纳法

**命题。**  
若命题 $P(n)$ 对正整数 $n$ 满足：

1. $P(1)$ 成立；
2. 对每个 $k\ge 1$，若 $P(k)$ 成立，则 $P(k+1)$ 成立；

则 $\forall n\in\mathbb Z_{>0}, P(n)$ 成立。

**证明思路。**  
基础步给出第一个真命题。归纳步说明真命题可以从 $k$ 推到 $k+1$。于是从 $1$ 开始，依次推出 $2,3,4,\dots$。

**考试动作。**  
当命题按正整数编号，且相邻项之间有递推结构时，优先考虑归纳。

## 问题层

### 问题 1：把文字翻译成量词

在整数论域中，把下列句子写成符号形式。

1. 每个偶数的平方都是偶数。
2. 存在一个整数，它的平方等于它自己。
3. 不是所有质数都是奇数。

**解答。**

1. $\forall n\in\mathbb Z,\ n\text{ even}\Rightarrow n^2\text{ even}$。
2. $\exists n\in\mathbb Z,\ n^2=n$。例如 $n=0$ 或 $n=1$。
3. $\neg(\forall p,\ p\text{ prime}\Rightarrow p\text{ odd})$，等价于 $\exists p,\ p\text{ prime}\land p\text{ not odd}$。反例是 $p=2$。

### 问题 2：判断必要与充分

在整数论域中，令：

- $P$：$n$ 能被 6 整除。
- $Q$：$n$ 能被 3 整除。

判断 $P$ 对 $Q$ 是必要、充分、二者都是，还是二者都不是。

**解答。**  
若 $n$ 能被 6 整除，则 $n$ 一定能被 3 整除，所以 $P\Rightarrow Q$，$P$ 是 $Q$ 的充分条件。  
但 $n=3$ 能被 3 整除，不能被 6 整除，所以 $Q\Rightarrow P$ 失败，$P$ 不是 $Q$ 的必要条件。

结论：$P$ 对 $Q$ 是充分但不必要。

### 问题 3：论域会改变真假

判断命题 $x^2>4\Rightarrow x>2$ 在下列论域中是否成立。

1. $x\in\mathbb R$。
2. $x\in\mathbb R_{\ge 0}$。

**解答。**  
在 $\mathbb R$ 中命题为假，因为 $x=-3$ 满足 $x^2>4$，但不满足 $x>2$。  
在 $\mathbb R_{\ge 0}$ 中命题为真，因为 $x^2>4$ 且 $x\ge 0$ 推出 $x>2$。

这说明先读论域，再判断命题。

### 问题 4：用反例推翻全称命题

判断命题是否为真：

$$
\forall x>0,\quad x+\frac1x>2.
$$

**解答。**  
该命题为假。取 $x=1$，则

$$
x+\frac1x=2,
$$

不满足 $>2$。注意 $x=1$ 满足假设 $x>0$，所以它是合法反例。

### 问题 5：量词顺序

在实数论域中，判断下列命题真假。

1. $\forall x,\exists y,\ y>x$。
2. $\exists y,\forall x,\ y>x$。

**解答。**  
第一个为真。给定任意 $x$，取 $y=x+1$。  
第二个为假。若存在一个实数 $y$ 大于所有实数，则取 $x=y+1$，得到 $y>y+1$，矛盾。

### 问题 6：证明而不是列举

有学生说：“$1^2,3^2,5^2$ 都是奇数，所以所有奇数的平方都是奇数。”指出问题，并给出证明。

**解答。**  
问题在于列举例子不能证明全称命题。

证明：设 $n$ 是奇数，则存在整数 $k$ 使 $n=2k+1$。于是

$$
n^2=(2k+1)^2=4k^2+4k+1=2(2k^2+2k)+1,
$$

所以 $n^2$ 是奇数。

### 问题 7：使用逆否命题

证明：若整数 $n^2$ 是偶数，则 $n$ 是偶数。

**解答。**  
用逆否命题。原命题等价于：若 $n$ 不是偶数，则 $n^2$ 不是偶数。

若 $n$ 不是偶数，则 $n$ 是奇数，存在整数 $k$ 使 $n=2k+1$。由问题 6 的计算，$n^2$ 是奇数，因此不是偶数。故原命题成立。

### 问题 8：证明等价

证明：整数 $n$ 为奇数，当且仅当 $n^2$ 为奇数。

**解答。**  
需要两个方向。

若 $n$ 为奇数，由问题 6，$n^2$ 为奇数。  
若 $n^2$ 为奇数，则 $n^2$ 不是偶数。由问题 7 的逆否形式，若 $n$ 是偶数，则 $n^2$ 是偶数。因此 $n$ 不能是偶数，只能是奇数。

所以 $n$ 为奇数当且仅当 $n^2$ 为奇数。

### 问题 9：分类讨论

证明：任意整数 $n$，$n^2+n$ 是偶数。

**解答。**  
按 $n$ 的奇偶分类。

若 $n$ 是偶数，设 $n=2k$，则

$$
n^2+n=4k^2+2k=2(2k^2+k),
$$

是偶数。

若 $n$ 是奇数，设 $n=2k+1$，则

$$
n^2+n=(2k+1)^2+(2k+1)=4k^2+6k+2=2(2k^2+3k+1),
$$

是偶数。

奇数和偶数覆盖全部整数，所以命题成立。

### 问题 10：归纳法

证明：

$$
1+3+5+\cdots+(2n-1)=n^2
$$

对所有正整数 $n$ 成立。

**解答。**  
基础步：$n=1$ 时，左边为 $1$，右边为 $1^2=1$，成立。

归纳步：假设

$$
1+3+\cdots+(2k-1)=k^2.
$$

则

$$
1+3+\cdots+(2k-1)+(2k+1)=k^2+2k+1=(k+1)^2.
$$

所以命题对 $k+1$ 成立。由数学归纳法，命题对所有正整数成立。

## 章节地图

本章对应三个核心概念页：

- [[wiki/concepts/mat-tmua/reasoning/Sets and Quantifiers|集合与量词]]
- [[wiki/concepts/mat-tmua/reasoning/Necessary and Sufficient Conditions|必要条件与充分条件]]
- [[wiki/concepts/mat-tmua/reasoning/Proof Methods|证明方法]]

学习顺序建议：

1. 先学 [[wiki/concepts/mat-tmua/reasoning/Sets and Quantifiers|集合与量词]]，把题目读成可判断的命题。
2. 再学 [[wiki/concepts/mat-tmua/reasoning/Necessary and Sufficient Conditions|必要条件与充分条件]]，把条件关系读成箭头。
3. 最后学 [[wiki/concepts/mat-tmua/reasoning/Proof Methods|证明方法]]，根据命题形状选择证明路线。

## Evidence Base

- [[wiki/maps/MAT TMUA Knowledge Outline|MAT TMUA Knowledge Outline]]
- [[wiki/maps/MAT TMUA Knowledge Network|MAT TMUA Knowledge Network]]
- [[wiki/concepts/mat-tmua/reasoning/Sets and Quantifiers|Sets and Quantifiers]]
- [[wiki/concepts/mat-tmua/reasoning/Necessary and Sufficient Conditions|Necessary and Sufficient Conditions]]
- [[wiki/concepts/mat-tmua/reasoning/Proof Methods|Proof Methods]]
- [[wiki/questions/How To Understand Quantifiers|如何理解量词]]

## Tensions

暂无已记录矛盾。本讲义把“公理”作为教学用工作公理，而不是正式集合论或形式逻辑系统中的公理。

## Implications

后续章节可以沿用同一结构：先声明本章工作公理，再给出可复用定理，最后用 MAT/TMUA 风格问题训练这些定理的调用。

## Open Questions

- 后续每章是否都保留“共同观念”小节？
- 每章讲义应配多少道基础题、MAT 风格题、TMUA Paper 2 风格题？
- 是否需要单独维护一套“公理与定理编号总表”作为全课程地图？

## 中英术语对照

| 简体中文 | English |
|---|---|
| 数学语言 | mathematical language |
| 证明推理 | proof reasoning |
| 公理 | axiom |
| 工作公理 | working axiom |
| 原始概念 | primitive notion |
| 论域 | universe of discourse |
| 变量 | variable |
| 集合 | set |
| 命题 | proposition |
| 真值 | truth value |
| 条件 | condition |
| 量词 | quantifier |
| 全称量词 | universal quantifier |
| 存在量词 | existential quantifier |
| 蕴含 | implication |
| 等价 | equivalence |
| 必要条件 | necessary condition |
| 充分条件 | sufficient condition |
| 充要条件 | necessary and sufficient condition |
| 逆命题 | converse |
| 逆否命题 | contrapositive |
| 矛盾 | contradiction |
| 反证法 | proof by contradiction |
| 反例 | counterexample |
| 直接证明 | direct proof |
| 分类讨论 | proof by cases |
| 穷举法 | exhaustive proof |
| 数学归纳法 | mathematical induction |
| 基础步 | base case |
| 归纳步 | inductive step |
| 假设 | assumption |
| 结论 | conclusion |
| 定理 | theorem |
| 问题 | problem |
| 解答 | solution |
| 边界情形 | boundary case |
| 空集 | empty set |
| 单元素集合 | singleton set |
| 子集 | subset |
