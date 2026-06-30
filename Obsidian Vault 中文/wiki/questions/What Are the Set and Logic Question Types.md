---
type: question
status: active
created: 2026-05-09
updated: 2026-05-09
source_count: 12
tags:
  - question
  - tmua
  - mat
  - reasoning
  - logic
  - sets
---
# 涉及集合和逻辑的题型有哪些

## 简短回答

在当前 MAT/TMUA 备考范围里，“集合和逻辑”通常不是以形式逻辑符号出现，而是藏在题干措辞里。高频题型包括：

1. 全称命题与反例。
2. `must be true` / necessarily true。
3. 存在性或 `can be true`。
4. 量词顺序比较。
5. 否定量词命题。
6. 必要、充分、充要条件。
7. 逆命题、逆否命题、等价命题。
8. 隐藏定义域与边界情况。
9. 条件命题的反例。
10. 证明审查 / first-error 题。
11. 集合语言翻译：all、some、none、not all。
12. 特殊集合或对象的定义题。
13. 强制存在 / 鸽巢风格题。
14. 穷尽分类讨论。
15. at least / exactly / all / none 计数语言题。

## 题型地图

| 题型 | 题面信号 | 考什么 | 已检查真题 | 第一步 |
|---|---|---|---|---|
| 全称命题与反例 | `for all`, `every`, `always`, `counterexample` | 一个合法反例就能推翻全称命题。 | [[raw/assets/admissions-tests/TMUA/TMUA-2023-paper-2.pdf|TMUA 2023 Paper 2 Q3]] | 检查候选对象是否同时满足前提并破坏结论。 |
| `must be true` / necessarily true | `must be true`, `necessarily true` | 一个说法是否在所有允许情况里都成立。 | [[raw/assets/admissions-tests/TMUA/TMUA-2019-paper-2.pdf|TMUA 2019 Paper 2 Q3]] | 尝试构造合法情况让选项失败。 |
| 存在性 / possible | `there exists`, `can`, `possible`, `for some` | 找到一个成功例子就够。 | [[raw/assets/admissions-tests/TMUA/TMUA-2022-paper-2.pdf|TMUA 2022 Paper 2 Q13]] | 先固定外层变量，再看内层变量能不能被选择。 |
| 量词顺序 | `for all x there exists y`, `there exists y for all x` | 后面的变量可以依赖前面的变量，反过来不行。 | [[raw/assets/admissions-tests/TMUA/TMUA-2022-paper-2.pdf|TMUA 2022 Paper 2 Q10]] | 从左到右读量词。 |
| 否定量词命题 | `not true`, `false`, `not every` | `not all` 变成 `there exists a counterexample`。 | [[raw/assets/admissions-tests/TMUA/TMUA-early-specimen-paper-2.pdf|TMUA Early Specimen Paper 2 Q9]] | 先否定量词。 |
| 必要/充分/充要 | `necessary`, `sufficient`, `if and only if` | 蕴含方向和集合包含关系。 | [[raw/assets/admissions-tests/TMUA/TMUA-2023-paper-2.pdf|TMUA 2023 Paper 2 Q5]] | 把句子改写成箭头。 |
| 逆命题/逆否命题/等价 | `converse`, `contrapositive`, `equivalent` | 哪些说法保留原命题含义。 | [[raw/assets/admissions-tests/TMUA/TMUA-2023-paper-2.pdf|TMUA 2023 Paper 2 Q11]] | 把原命题标成 `P -> Q`，再比较。 |
| 隐藏定义域与边界 | `real`, `integer`, `positive`, `non-zero`, `whole` | 变量范围决定能不能找反例。 | [[raw/assets/admissions-tests/TMUA/TMUA-2022-paper-2.pdf|TMUA 2022 Paper 2 Q9]] | 先圈出定义域。 |
| 条件命题的反例 | `If P, then Q`; `counterexample` | 反例必须满足 `P` 并破坏 `Q`。 | [[raw/assets/admissions-tests/TMUA/TMUA-2019-paper-2.pdf|TMUA 2019 Paper 2 Q4]] | 分清前件和后件。 |
| 证明审查 / first error | `student's attempt`, `first error`, `proof` | 每一步是否在当前假设下保真。 | [[raw/assets/admissions-tests/TMUA/TMUA-2023-paper-2.pdf|TMUA 2023 Paper 2 Q4]] | 检查是否丢情况、错误推出、或没有证明全称结论。 |
| 集合语言翻译 | `all`, `some`, `none`, `not all`, `subset`, `intersection` | 把文字命题翻译成包含或交集非空。 | [[raw/assets/admissions-tests/TMUA/TMUA-early-specimen-paper-2.pdf|TMUA Early Specimen Paper 2 Q4]] | 改写成集合包含、交集非空或反例。 |
| 特殊集合/对象定义 | `is called`, `if and only if`, 命名性质 | 应用并可能否定一个形式定义。 | [[raw/assets/admissions-tests/TMUA/TMUA-2017-paper-2.pdf|TMUA 2017 Paper 2 Q17]] | 先用量词重写定义。 |
| 强制存在 / 鸽巢风格 | `necessarily`, `smallest n`, `there are two distinct` | 集合足够大时，某种对象被迫存在。 | [[raw/assets/admissions-tests/TMUA/TMUA-2022-paper-2.pdf|TMUA 2022 Paper 2 Q8]] | 找配对、互补或阈值。 |
| 穷尽分类讨论 | `only other possibility`, `in each case`, `which best describes this proof` | 分类是否覆盖所有可能。 | [[raw/assets/admissions-tests/TMUA/TMUA-2023-paper-2.pdf|TMUA 2023 Paper 2 Q4]] | 检查分类是否穷尽，边界情况是否保留。 |
| at least / exactly / all / none 计数语言 | `at least one`, `exactly one`, `all three`, `none` | 计数词的逻辑含义。 | [[raw/assets/admissions-tests/TMUA/TMUA-2019-paper-2.pdf|TMUA 2019 Paper 2 Q12]] | 先翻译计数词，再做概率或计数。 |

## 可复用洞见

最稳的流程是：

```text
定义域 -> 量词 -> 蕴含方向 -> 例子/反例/证明负担
```

集合和逻辑题大多数错误发生在计算之前：学生还没识别定义域、量词或蕴含方向，就已经开始算了。

## 已查阅来源

- [[wiki/concepts/mat-tmua/reasoning/Sets and Quantifiers|集合与量词]]
- [[wiki/concepts/mat-tmua/reasoning/Necessary and Sufficient Conditions|必要与充分条件]]
- [[wiki/concepts/mat-tmua/reasoning/Proof Methods|证明方法]]
- [[wiki/syntheses/MAT TMUA Chapter 01 Mathematical Language and Proof Reasoning Lecture|第一章数学语言与证明推理讲义]]
- [[wiki/questions/How To Understand Quantifiers|如何理解量词]]

## 后续问题

- 这些逻辑题型里，哪些应该优先用于 TMUA Paper 2 训练？
- 哪些 MAT 长题最适合训练这些逻辑模式的书面表达？
