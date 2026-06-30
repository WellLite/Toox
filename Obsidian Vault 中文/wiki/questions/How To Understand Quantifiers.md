---
type: question
status: active
created: 2026-05-08
updated: 2026-05-08
source_count: 11
tags:
  - question
  - tmua
  - reasoning
  - quantifiers
  - mathematics
---
# 如何理解量词

## 简短回答

量词就是说明“一句话管多少对象”的词。

最重要的两个量词是：

- `∀`：对所有、任意、每一个。
- `∃`：存在、至少有一个、可以找到一个。

在 [[wiki/concepts/mat-tmua/reasoning/Sets and Quantifiers|集合与量词]] 里，量词不是装饰词。它决定一道题到底要求你证明一个普遍规律，还是只要找到一个例子。

## 详细回答

### 1. `∀`：全称量词

`∀` 读作“对所有”。

例如：

```text
∀x ∈ R, x² ≥ 0
```

意思是：对所有实数 `x`，都有 `x² ≥ 0`。

这种句子很严格，因为它说的是“每一个都行”。所以：

- 要证明它，你需要一个通用理由，不能只举几个例子。
- 要推翻它，只需要找到一个反例。

比如“所有质数都是奇数”是假的，因为 `2` 是质数但不是奇数。一个反例就够了。

### 2. `∃`：存在量词

`∃` 读作“存在”。

例如：

```text
∃x ∈ Z, x² = 9
```

意思是：存在一个整数 `x`，使得 `x² = 9`。

这种句子说的是“至少有一个”。所以：

- 要证明它，只需要找到一个例子，比如 `x = 3` 或 `x = -3`。
- 要推翻它，你必须说明所有可能的 `x` 都不行。

### 3. 量词最容易错在顺序

量词一换顺序，意思会完全变。

比如：

```text
∀x, ∃y, y > x
```

意思是：对每个 `x`，都能找到一个比它大的 `y`。这是真的。

但如果换成：

```text
∃y, ∀x, y > x
```

意思就变成：存在一个 `y`，它比所有 `x` 都大。若 `x,y` 都在实数里，这就是假的。

所以读题时要特别慢一点：先问“这个题是先固定谁，再找谁？”

### 4. 英文题里的量词信号

TMUA/MAT 题目里不一定直接写 `∀` 或 `∃`，但会用英文藏起来。

常见信号：

- `all`, `any`, `every`：通常是 `∀`。
- `some`, `there exists`, `at least one`：通常是 `∃`。
- `must`, `always`：常常接近 `∀`。
- `can`, `possible`, `sometimes`：常常接近 `∃`。

所以看到 “must be true”，不要急着算；它通常在问“是不是所有情况都成立”。看到 “can be true”，通常是在问“能不能找到一个情况成立”。

### 5. 做题时的检查方法

你可以每次问自己四个问题：

- 这句话是在说“所有”，还是“存在”？
- 变量属于哪个集合？整数、实数、正数、非零数，还是别的？
- 我要证明它，需要通用证明还是一个例子？
- 我要反驳它，是找一个反例，还是排除所有可能？

这就是 [[wiki/concepts/mat-tmua/reasoning/Sets and Quantifiers|集合与量词]] 为什么放在最前面：它不是一个孤立知识点，而是读懂题目的语法。

## 考试一般怎么考

量词在考试里很少单独问“什么是 `∀`、什么是 `∃`”。它更常见的考法是把量词藏在题干措辞里，让你判断一个说法到底是“总成立”，还是“有时成立”。

### 带已检查真题的考法地图

| 考法 | 考什么 | 已检查真题 |
|---|---|---|
| 全称命题与反例 | 识别一个反例就能推翻 `for all` 命题。 | [[raw/assets/admissions-tests/TMUA/TMUA-2023-paper-2.pdf|TMUA 2023 Paper 2 Q3]] |
| `must be true` | 判断某个选项是否在所有允许情况里都成立。 | [[raw/assets/admissions-tests/TMUA/TMUA-2019-paper-2.pdf|TMUA 2019 Paper 2 Q3]] |
| 存在性 / `can be true` | 判断是否至少能选出一个对象满足条件。 | [[raw/assets/admissions-tests/TMUA/TMUA-2022-paper-2.pdf|TMUA 2022 Paper 2 Q13]] |
| 量词顺序 | 区分 `∀x∀n`、`∀x∃n`、`∃x∀n`。 | [[raw/assets/admissions-tests/TMUA/TMUA-2022-paper-2.pdf|TMUA 2022 Paper 2 Q10]] |
| 否定全称命题 | 把“不是每一个……”翻译成“存在一个……不……”。 | [[raw/assets/admissions-tests/TMUA/TMUA-early-specimen-paper-2.pdf|TMUA Early Specimen Paper 2 Q9]] |
| 必要/充分条件语言 | 翻译 sufficient condition、only if、converse、contrapositive。 | [[raw/assets/admissions-tests/TMUA/TMUA-2023-paper-2.pdf|TMUA 2023 Paper 2 Q11]] |
| `for all` 中的隐藏定义域 | 在选例子或找反例前，先确认变量范围。 | [[raw/assets/admissions-tests/TMUA/TMUA-2022-paper-2.pdf|TMUA 2022 Paper 2 Q9]] |

### 考法 1：全称命题与反例

[[raw/assets/admissions-tests/TMUA/TMUA-2023-paper-2.pdf|TMUA 2023 Paper 2 Q3]] 是很典型的量词题。

打开文件：

- [TMUA 2023 Paper 2 PDF](</Users/aptx4869/Documents/Obsidian/Obsidian Vault 中文/raw/assets/admissions-tests/TMUA/TMUA-2023-paper-2.pdf>)
- [TMUA 2023 Paper 2 worked answers PDF](</Users/aptx4869/Documents/Obsidian/Obsidian Vault 中文/raw/assets/admissions-tests/TMUA/TMUA-2023-paper-2-worked-answers.pdf>)

题目给出一个 “for all positive real numbers `x` and `y`” 的等式型 claim，大意是说：

```text
对所有正实数 x 和 y，√(x^y) = x^(√y)。
```

然后它没有让你写证明，而是给出三组候选数值，问哪些是 counterexample。

这里真正考的不是复杂计算，而是这一步翻译：

```text
for all positive real numbers
→ 这是 ∀ 命题
→ 要推翻它，只需要找到一个反例
```

根据 [[raw/assets/admissions-tests/TMUA/TMUA-2023-paper-2-worked-answers.pdf|TMUA 2023 Paper 2 worked answers]]，三组候选里只有 `(x, y) = (2, 8)` 会让等式失败，所以它就是反例。另两组虽然看起来也有指数和根号，但代入后两边相等，因此不是反例。

这道题的重点是：看到 “for all”，你不要只想“证明它”；在选择题里，更常见的动作是“找一个能打破它的例子”。这就是量词在 TMUA Paper 2 里的典型考法。

### 考法 2：`must be true`

[[raw/assets/admissions-tests/TMUA/TMUA-2019-paper-2.pdf|TMUA 2019 Paper 2 Q3]] 从实数 `a`、`b`、`c` 满足 `ab = ac` 出发，问哪些结论 must be true。

打开文件：

- [TMUA 2019 Paper 2 PDF](</Users/aptx4869/Documents/Obsidian/Obsidian Vault 中文/raw/assets/admissions-tests/TMUA/TMUA-2019-paper-2.pdf>)
- [TMUA 2019 Paper 2 worked answers PDF](</Users/aptx4869/Documents/Obsidian/Obsidian Vault 中文/raw/assets/admissions-tests/TMUA/TMUA-2019-paper-2-worked-answers.pdf>)

这里背后的量词是：

```text
对所有满足 ab = ac 的实数三元组 (a, b, c)，哪些结论被迫成立？
```

陷阱是直接除以 `a`。worked answer 把式子写成 `a(b - c) = 0`，所以只能推出 `a = 0` 或 `b = c`；单独列出的那些说法并不在所有情况里都必然成立。第一步应该问：“我能不能构造一个满足条件、但让这个选项失败的例子？”

### 考法 3：存在性 / `can be true`

[[raw/assets/admissions-tests/TMUA/TMUA-2022-paper-2.pdf|TMUA 2022 Paper 2 Q13]] 问对多少个实数 `x`，存在一个实数 `y`，使某个表达式为负。

打开文件：

- [TMUA 2022 Paper 2 PDF](</Users/aptx4869/Documents/Obsidian/Obsidian Vault 中文/raw/assets/admissions-tests/TMUA/TMUA-2022-paper-2.pdf>)
- [TMUA 2022 Paper 2 worked answers PDF](</Users/aptx4869/Documents/Obsidian/Obsidian Vault 中文/raw/assets/admissions-tests/TMUA/TMUA-2022-paper-2-worked-answers.pdf>)

结构是：

```text
固定一个 x 后，是否存在 y 让表达式为负？
```

worked answer 把表达式改写成 `(1 - x)y + x`。如果 `x ≠ 1`，它是关于 `y` 的非恒定一次函数，可以通过选择合适的 `y` 让它为负；如果 `x = 1`，表达式恒等于 `1`，无论怎么选 `y` 都不行。第一步是先固定外层变量，再看内层变量有没有足够自由度。

### 考法 4：量词顺序

[[raw/assets/admissions-tests/TMUA/TMUA-2022-paper-2.pdf|TMUA 2022 Paper 2 Q10]] 直接考：

```text
对所有 x 和所有 n
对所有 x，存在 n
存在 x，使得对所有 n
```

打开文件：

- [TMUA 2022 Paper 2 PDF](</Users/aptx4869/Documents/Obsidian/Obsidian Vault 中文/raw/assets/admissions-tests/TMUA/TMUA-2022-paper-2.pdf>)
- [TMUA 2022 Paper 2 worked answers PDF](</Users/aptx4869/Documents/Obsidian/Obsidian Vault 中文/raw/assets/admissions-tests/TMUA/TMUA-2022-paper-2-worked-answers.pdf>)

worked answer 说明第一句可以被反例打掉，而第二句和第三句为真。这题很清楚地提醒你：`∀` 和 `∃` 的顺序一换，句子的真假和难度都会变。第一步是从左到右读量词，先问“谁先被固定，谁后被选择？”

### 考法 5：否定全称命题

[[raw/assets/admissions-tests/TMUA/TMUA-early-specimen-paper-2.pdf|TMUA Early Specimen Paper 2 Q9]] 给出类似 “Every day next week, Fred will do at least one maths problem” 的说法，然后问如果它不是真的，什么一定是真的。

打开文件：

- [TMUA Early Specimen Paper 2 PDF](</Users/aptx4869/Documents/Obsidian/Obsidian Vault 中文/raw/assets/admissions-tests/TMUA/TMUA-early-specimen-paper-2.pdf>)
- [TMUA Early Specimen Paper 2 worked answers PDF](</Users/aptx4869/Documents/Obsidian/Obsidian Vault 中文/raw/assets/admissions-tests/TMUA/TMUA-early-specimen-paper-2-worked-answers.pdf>)

结构是：

```text
并非每天都至少做一道题
→ 存在某一天，一道题也没做
```

worked answer 把正确否定识别为 “some day next week, Fred will do no maths problems”。第一步不是机械地逐词取反，而是先取反量词。

### 考法 6：必要/充分条件语言

[[raw/assets/admissions-tests/TMUA/TMUA-2023-paper-2.pdf|TMUA 2023 Paper 2 Q11]] 问哪些说法与下面这个定理等价：

```text
If 2^k + 1 is prime, then k is a power of 2.
```

打开文件：

- [TMUA 2023 Paper 2 PDF](</Users/aptx4869/Documents/Obsidian/Obsidian Vault 中文/raw/assets/admissions-tests/TMUA/TMUA-2023-paper-2.pdf>)
- [TMUA 2023 Paper 2 worked answers PDF](</Users/aptx4869/Documents/Obsidian/Obsidian Vault 中文/raw/assets/admissions-tests/TMUA/TMUA-2023-paper-2-worked-answers.pdf>)

worked answer 区分了 converse、inverse 和 sufficient-condition 的改写。Statement III 等价，因为 “A is sufficient for B” 就是 `A → B`；Statement I 和 II 不等价于原命题。第一步是把每句英文先改写成箭头，再判断是否等价。

### 考法 7：`for all` 中的隐藏定义域

[[raw/assets/admissions-tests/TMUA/TMUA-2022-paper-2.pdf|TMUA 2022 Paper 2 Q9]] 问什么样的 `k` 能让 “对所有实数 `x`，若 `x < k`，则 `x² < k`” 成立。

打开文件：

- [TMUA 2022 Paper 2 PDF](</Users/aptx4869/Documents/Obsidian/Obsidian Vault 中文/raw/assets/admissions-tests/TMUA/TMUA-2022-paper-2.pdf>)
- [TMUA 2022 Paper 2 worked answers PDF](</Users/aptx4869/Documents/Obsidian/Obsidian Vault 中文/raw/assets/admissions-tests/TMUA/TMUA-2022-paper-2-worked-answers.pdf>)

陷阱是 `x` 是任意实数，不只是正数。worked answer 指出，可以取很大的负数，让 `x < k` 成立，同时 `x²` 又太大。因此没有任何实数 `k` 满足条件。第一步是圈出定义域：real、integer、positive、non-zero 等。

### 1. 判断 `must be true`

如果题目问 “Which statement must be true?”，它通常是在问：

```text
在所有符合条件的情况里，这句话都成立吗？
```

这就是 `∀` 的味道。你不能只找一个例子支持它；你要相信它在所有允许情况里都成立。

做这种题时，先试着找反例。如果一个选项被一个反例打掉，它就不可能是 `must be true`。

### 2. 判断 `can be true`

如果题目问 “Which statement can be true?” 或 “is possible”，它通常是在问：

```text
能不能找到至少一个情况让它成立？
```

这就是 `∃` 的味道。你不需要证明它永远成立，只要构造一个符合条件的例子。

### 3. 找反例

很多量词题的核心动作是找反例。

比如题目暗示：

```text
对所有 x，都有某个结论。
```

你就可以问：有没有一个特别小、特别大、等于 0、等于 1、边界、负数、非整数的例子能让它失败？

[[wiki/concepts/mat-tmua/reasoning/Sets and Quantifiers|Sets and Quantifiers]] 里记录过，[[raw/assets/admissions-tests/TMUA/TMUA-2023-paper-2.pdf|TMUA 2023 Paper 2 Q3]] 就把一个 “for all positive real numbers” 型说法转成了反例搜索。

### 4. 量词顺序陷阱

考试也会考这种差别：

```text
对每个 x，都能找到一个 y
```

和：

```text
能找到一个 y，对每个 x 都有效
```

这两句话看起来都在说 `x` 和 `y`，但难度和真假完全不同。前一句允许 `y` 跟着 `x` 变；后一句要求同一个 `y` 管住所有 `x`。

### 5. 和必要/充分条件混在一起考

量词经常和 [[wiki/concepts/mat-tmua/reasoning/Necessary and Sufficient Conditions|必要条件与充分条件]] 混在一起。

比如题目可能给你一个条件 `P`，再问某个结论 `Q` 是否一定成立。这里其实是在问：

```text
所有满足 P 的对象，是否也满足 Q？
```

也就是：

```text
∀x, P(x) → Q(x)
```

如果你能找到一个满足 `P` 但不满足 `Q` 的例子，这个说法就被推翻了。

### 6. 放在集合语言里考

量词还会和集合关系放在一起：

- “所有 A 都是 B” 对应 `A ⊆ B`。
- “有些 A 是 B” 对应 `A ∩ B ≠ ∅`。
- “没有 A 是 B” 对应 `A ∩ B = ∅`。
- “不是所有 A 都是 B” 对应存在一个 `A` 里的对象不在 `B` 里。

所以遇到集合题，不要只画圈；还要把 “all / some / none / not all” 翻译成量词。

### 7. 最常见的错法

量词题最常见的失误是：

- 把 “can” 看成 “must”。
- 用几个例子误以为证明了 “所有”。
- 忘记变量范围，比如正整数、实数、非零数。
- 忘记 `∀x∃y` 和 `∃y∀x` 不是一回事。
- 看到一个选项好像“经常对”，就以为它“一定对”。

做题时可以记一句话：`must` 找反例，`can` 找例子。

## 已查阅来源

- [[wiki/concepts/mat-tmua/reasoning/Sets and Quantifiers|集合与量词]]
- [[wiki/maps/MAT TMUA Knowledge Outline|MAT/TMUA 知识大纲]]
- [[wiki/maps/TMUA MAT Practice Sequence|TMUA MAT 备考流程]]
- [[raw/assets/admissions-tests/TMUA/TMUA-2023-paper-2.pdf|TMUA 2023 Paper 2]]
- [[raw/assets/admissions-tests/TMUA/TMUA-2023-paper-2-worked-answers.pdf|TMUA 2023 Paper 2 Worked Answers]]
- [[raw/assets/admissions-tests/TMUA/TMUA-2022-paper-2.pdf|TMUA 2022 Paper 2]]
- [[raw/assets/admissions-tests/TMUA/TMUA-2022-paper-2-worked-answers.pdf|TMUA 2022 Paper 2 Worked Answers]]
- [[raw/assets/admissions-tests/TMUA/TMUA-2019-paper-2.pdf|TMUA 2019 Paper 2]]
- [[raw/assets/admissions-tests/TMUA/TMUA-2019-paper-2-worked-answers.pdf|TMUA 2019 Paper 2 Worked Answers]]
- [[raw/assets/admissions-tests/TMUA/TMUA-early-specimen-paper-2.pdf|TMUA Early Specimen Paper 2]]
- [[raw/assets/admissions-tests/TMUA/TMUA-early-specimen-paper-2-worked-answers.pdf|TMUA Early Specimen Paper 2 Worked Answers]]

## 可复用洞见

量词的本质不是符号，而是“证明负担”：`∀` 要管全部，`∃` 只要找到一个。TMUA Paper 2 很多陷阱都来自把“所有”和“存在”读反，或者忘记变量所在的集合。

## 后续问题

- 如何区分 `if`、`only if` 和 `if and only if`？
- 为什么一个反例可以推翻“所有”型命题？
