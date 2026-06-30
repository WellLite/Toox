---
type: question
status: active
created: 2026-06-30
updated: 2026-06-30
source_count: 14
tags:
  - question
  - tmua
  - mathematics-study
  - sets
  - logic
  - study-plan
---
# 应该如何学习 TMUA 集合与逻辑

## 简短回答

按照以下知识板块顺序学习，具体节奏由学生自己决定：

1. 学习集合符号和元素关系。
2. 练习集合运算和集合语言命题。
3. 把集合与全称命题、反例和 `must` 联系起来。
4. 学习存在性、量词顺序和否定。
5. 把必要条件和充分条件翻译成箭头与集合包含。
6. 集中练习隐藏定义域、条件反例和证明审查。
7. 完成混合训练，并修复每一个错误。

目标不是孤立地背符号。到最后，学生应能在文字、符号、图示、例子和证明负担之间自由翻译。

## 详细回答

### 默认假设

这份默认计划面向正在准备 [[wiki/concepts/TMUA|TMUA]]、尤其是 Paper 2 的初学者或重新学习者。它规定的是知识的先修顺序，而不是日历。每位学生自行决定在每个板块停留多久，并在相应检查点掌握稳固后再继续。

### 达标标准

完成这些板块后，学生应该能够：

- 区分 $\in$ 与 $\subseteq$；
- 计算并描述并集、交集、补集和差集；
- 把 `all`、`some`、`none` 和 `not all` 翻译成集合语言或量词语言；
- 区分 $\forall x\exists y$ 与 $\exists y\forall x$；
- 正确否定带量词的命题；
- 把必要、充分和等价条件翻译成蕴含箭头；
- 在选择例子或反例前识别定义域；
- 不看笔记重做当前学习周期的错题时达到至少 80% 的正确率。

### 每个板块的学习方法

每个板块都使用相同的学习循环，但不规定固定时长：

1. **回忆：**不看笔记写出先修知识的关键定义。
2. **学习：**学习本板块的概念，并至少完成一个例题。
3. **翻译：**在文字、符号、Venn 图和具体例子之间转换。
4. **真题训练：**先独立完成列出的已检查题目，再看 worked answers。
5. **修复：**记录错误、漏看的信号词和正确的第一步。

### 按顺序学习的知识板块

| 顺序 | 知识板块 | 核心任务 | 已检查练习 | 掌握证据 |
|---|---|---|---|---|
| 1 | 集合语言 | 学习元素、集合、空集、全集、有限/无限集、列举法、描述法、$\in$、$\notin$、$\subseteq$ 和真子集。使用小型数集举例。 | 当前尚未收录适合单独检验纯符号的 TMUA 真题。使用第一章讲义的 Problem 1–3。 | 一页符号表；每个符号各写一个正例和一个反例。 |
| 2 | 集合运算与文字命题 | 练习 $A\cup B$、$A\cap B$、$A^c$、$A\setminus B$、不相交集合和德摩根律。翻译 `all`、`some`、`none` 和 `not all`。 | TMUA Early Specimen Paper 2 Q4。 | 写四个文字命题，每个都给出文字、集合关系和图示。 |
| 3 | 全称命题与 `must` | 理解为什么一个合法反例足以推翻全称命题。面对 `must be true`，尝试逐个击破选项。 | TMUA 2023 Paper 2 Q3；TMUA 2019 Paper 2 Q3。 | 建立反例库，包含 0、1、负数、边界值和取等情况。 |
| 4 | 存在性、顺序与否定 | 比较 $\forall$ 与 $\exists$；从左到右读取嵌套量词；先否定量词，再否定谓词。 | TMUA 2022 Paper 2 Q10 和 Q13；TMUA Early Specimen Paper 2 Q9。 | 制作六张卡片：一面写原命题，另一面写正确否定或改变顺序后的命题。 |
| 5 | 必要与充分条件 | 把每句话重写成 $P\Rightarrow Q$。把蕴含连接到包含关系：如果 $P$ 是 $Q$ 的充分条件，那么满足 $P$ 的集合包含在满足 $Q$ 的集合中。区分逆命题、否命题和逆否命题。 | TMUA 2023 Paper 2 Q5 和 Q11。 | 为四组条件制作双箭头表；每个失败箭头旁写一个反例。 |
| 6 | 定义域与证明质量 | 计算前圈出定义域。检查反例是否满足前提。检查证明中是否存在除以零、漏情况和未经证明的全称结论。 | TMUA 2022 Paper 2 Q9；TMUA 2019 Paper 2 Q4；TMUA 2023 Paper 2 Q4。 | 错题日志至少写三条，并归类为定义域、量词、方向或证明步骤错误。 |
| 7 | 综合训练 | 不看笔记，混合重做第 2–6 板块的题目。批改后，从空白页重做所有错题，并口头说明第一步。 | 先使用同一批已检查题目，不要只为了得到分数而消耗一套新试卷。 | 订正解答和下一轮最优先的三个训练点。 |

### 考试题型地图

| 题型 | 已检查例题 | 考查内容 | 第一步 |
|---|---|---|---|
| 纯集合符号与集合代数 | 当前尚未收录合适的独立已检查例题；Early Specimen Paper 2 Q4 是最接近的集合语言题。 | 准确使用元素关系、包含、并集、交集和补集。 | 用一个具体元素检验符号含义。 |
| 集合语言翻译 | TMUA Early Specimen Paper 2 Q4 | 把 `all`、`some`、`none` 和 `not all` 转换成包含或交集命题。 | 先翻译句子，再画图或计算。 |
| 全称命题与反例 | TMUA 2023 Paper 2 Q3 | 一个合法反例即可推翻 `for all`。 | 同时检查前提成立和结论失败。 |
| `Must be true` | TMUA 2019 Paper 2 Q3 | 一个选项是否在所有合法情况下都成立。 | 尝试构造让选项失败的合法情况。 |
| 存在性 / `can be true` | TMUA 2022 Paper 2 Q13 | 找到一个成功构造就足够。 | 先固定外层变量，再选择内层变量。 |
| 量词顺序 | TMUA 2022 Paper 2 Q10 | 后选择的对象能否依赖先选择的对象。 | 从左到右读取量词。 |
| 否定 | TMUA Early Specimen Paper 2 Q9 | `not every` 变为 `there exists ... not`。 | 先否定量词。 |
| 必要与充分条件 | TMUA 2023 Paper 2 Q5 和 Q11 | 蕴含方向、逆命题、逆否命题和等价。 | 把每句话重写成箭头。 |
| 隐藏定义域 | TMUA 2022 Paper 2 Q9 | 负数、0 或边界值是否合法。 | 圈出定义域。 |
| 条件反例与证明审查 | TMUA 2019 Paper 2 Q4；TMUA 2023 Paper 2 Q4 | 前提是否满足，以及每一步证明是否有效。 | 分开前提与结论，再逐行检查。 |

更完整的 15 类题型目录见 [[wiki/questions/What Are the Set and Logic Question Types|涉及集合和逻辑的题型有哪些]]。

### 阶段检查

#### 完成板块 2 后

不看笔记，解释以下区别：

- $x\in A$ 与 $\{x\}\subseteq A$；
- $A\cap B$ 与 $A\cup B$；
- `all A are B` 与 `some A are B`。

#### 完成板块 4 后

正确否定以下形式：

- $\forall x,\ P(x)$；
- $\exists x,\ P(x)$；
- $\forall x\exists y,\ P(x,y)$。

然后解释为什么几个成功例子不能证明全称命题。

#### 完成板块 7 后

对每道错题说明：

1. 定义域；
2. 量词；
3. 蕴含方向（如有）；
4. 任务需要例子、反例还是证明。

在至少一天后，若不能脱离 worked solution 重新写出正确解答，就不要把这道题标记为已掌握。

### 错题日志模板

| 字段 | 记录内容 |
|---|---|
| 题目 | 试卷、年份、Paper 编号和题号。 |
| 信号 | 本应决定解法的词语或符号。 |
| 我的翻译 | 我当时如何理解这个命题。 |
| 正确翻译 | 精确的集合、量词或蕴含形式。 |
| 第一步 | 下次遇到时应该先做什么。 |
| 重做 | 日期和不看笔记时的结果。 |

### 节奏原则

不要因为日历规定了进度就进入下一板块。学生可以合并已经熟练的板块，也可以在一个板块停留多个学习时段。能够不看笔记给出“掌握证据”时再继续；如果后续学习暴露出先修缺口，就返回前面的板块补足。

## 打开文件

- [TMUA Early Specimen Paper 2 PDF](</Users/aptx4869/Documents/Obsidian/Obsidian Vault/raw/assets/admissions-tests/TMUA/TMUA-early-specimen-paper-2.pdf>)
- [TMUA Early Specimen Paper 2 worked answers PDF](</Users/aptx4869/Documents/Obsidian/Obsidian Vault/raw/assets/admissions-tests/TMUA/TMUA-early-specimen-paper-2-worked-answers.pdf>)
- [TMUA 2019 Paper 2 PDF](</Users/aptx4869/Documents/Obsidian/Obsidian Vault/raw/assets/admissions-tests/TMUA/TMUA-2019-paper-2.pdf>)
- [TMUA 2019 Paper 2 worked answers PDF](</Users/aptx4869/Documents/Obsidian/Obsidian Vault/raw/assets/admissions-tests/TMUA/TMUA-2019-paper-2-worked-answers.pdf>)
- [TMUA 2022 Paper 2 PDF](</Users/aptx4869/Documents/Obsidian/Obsidian Vault/raw/assets/admissions-tests/TMUA/TMUA-2022-paper-2.pdf>)
- [TMUA 2022 Paper 2 worked answers PDF](</Users/aptx4869/Documents/Obsidian/Obsidian Vault/raw/assets/admissions-tests/TMUA/TMUA-2022-paper-2-worked-answers.pdf>)
- [TMUA 2023 Paper 2 PDF](</Users/aptx4869/Documents/Obsidian/Obsidian Vault/raw/assets/admissions-tests/TMUA/TMUA-2023-paper-2.pdf>)
- [TMUA 2023 Paper 2 worked answers PDF](</Users/aptx4869/Documents/Obsidian/Obsidian Vault/raw/assets/admissions-tests/TMUA/TMUA-2023-paper-2-worked-answers.pdf>)

## 已查阅来源

- [[wiki/concepts/mat-tmua/reasoning/Sets and Quantifiers|集合与量词]]
- [[wiki/concepts/mat-tmua/reasoning/Necessary and Sufficient Conditions|必要与充分条件]]
- [[wiki/concepts/mat-tmua/reasoning/Proof Methods|证明方法]]
- [[wiki/syntheses/MAT TMUA Chapter 01 Mathematical Language and Proof Reasoning Lecture|第一章数学语言与证明推理讲义]]
- [[wiki/questions/How To Understand Quantifiers|如何理解量词]]
- [[wiki/questions/What Are the Set and Logic Question Types|涉及集合和逻辑的题型有哪些]]
- [[raw/assets/admissions-tests/TMUA/TMUA-early-specimen-paper-2.pdf|TMUA Early Specimen Paper 2]]
- [[raw/assets/admissions-tests/TMUA/TMUA-early-specimen-paper-2-worked-answers.pdf|TMUA Early Specimen Paper 2 Worked Answers]]
- [[raw/assets/admissions-tests/TMUA/TMUA-2019-paper-2.pdf|TMUA 2019 Paper 2]]
- [[raw/assets/admissions-tests/TMUA/TMUA-2019-paper-2-worked-answers.pdf|TMUA 2019 Paper 2 Worked Answers]]
- [[raw/assets/admissions-tests/TMUA/TMUA-2022-paper-2.pdf|TMUA 2022 Paper 2]]
- [[raw/assets/admissions-tests/TMUA/TMUA-2022-paper-2-worked-answers.pdf|TMUA 2022 Paper 2 Worked Answers]]
- [[raw/assets/admissions-tests/TMUA/TMUA-2023-paper-2.pdf|TMUA 2023 Paper 2]]
- [[raw/assets/admissions-tests/TMUA/TMUA-2023-paper-2-worked-answers.pdf|TMUA 2023 Paper 2 Worked Answers]]

## 可复用洞见

每道集合与逻辑题都使用以下流程：

```text
domain -> quantifier -> implication direction -> example/counterexample/proof burden
```

第一步通常是语言分析，而不是计算。

## 后续问题

- 板块 7 的哪些错误应该变成下一轮学习的训练内容？
- 学生更需要补纯集合运算，还是逻辑语言？
