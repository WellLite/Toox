# LLM Wiki Vault

这是一个用 Obsidian 管理、由 LLM 长期维护的个人知识库。

它不是普通的文件夹，也不只是把资料丢进去等以后搜索。这个 Vault 的目标是把资料持续整理成一个会累积、会更新、会互相链接的 Markdown wiki。每加入一份有价值的资料，LLM 都会阅读、总结、提取概念、更新相关页面，并把新的理解并入已有知识结构。

## 当前主题

这个 Vault 当前服务于一个明确目标：帮助准备申请 2027 entry 牛津大学本科数学、计算机科学及相关 joint honours 专业中需要 TMUA 的学生。

重点包括：

- 申请流程和关键日期
- UCAS、材料、面试、入学考试等申请组件
- 数学学习与备考路径
- TMUA 当前考试信息
- MAT 历史真题与练习价值
- Computer Science / Computer Science and Philosophy 的相邻申请要求
- 牛津官网信息的持续追踪与整合

## 如何阅读

建议不要先从文件夹里翻。先按身份和任务进入：

- [[wiki/maps/Home Map|首页地图]]：最短入口。
- [[wiki/maps/Teacher and Student Navigation Map|教师与学生导航图]]：老师和学生的任务导航。
- [[index|索引]]：全库目录。
- [[wiki/overview|概述]]：当前总览。

常用查找路径：

- 学生查日期：[[wiki/timelines/2027 Entry Oxford Application Timeline|2027入学牛津申请时间线]]
- 学生比较课程要求：[[wiki/comparisons/Oxford TMUA Course Requirements Comparison|牛津 TMUA 课程要求比较]]
- 学生安排真题训练：[[wiki/maps/TMUA MAT Practice Sequence|TMUA MAT 备考流程]]
- 学生找 TMUA 练习：[[wiki/maps/TMUA Practice Materials Map|TMUA 模拟材料地图]]
- 学生找 MAT 旧题：[[wiki/maps/MAT Practice Materials Map|MAT 练习材料地图]]
- 学生/老师按知识点学习 MAT 和 TMUA：[[wiki/maps/MAT TMUA Knowledge Network|MAT TMUA 知识网络]]
- 学生/老师查看推荐学习顺序：[[wiki/maps/MAT TMUA Learning Sequence|MAT TMUA 学习序列]]
- 老师核对来源：[[wiki/maps/Source Map|源地图]]
- 老师看知识结构：[[wiki/maps/Concept Map|概念图]]
- 老师确认最新事实基线：[[wiki/syntheses/2027 Entry Oxford TMUA Fact Baseline|2027入学牛津TMUA事实基线]]

## 如何用它学习 MAT/TMUA

这个 Vault 不是按“刷题册”设计的，而是按“知识网络 + 真题证据 + 学习路线”设计的。推荐这样用：

### 学生路线

1. 先打开 [[wiki/maps/MAT TMUA Learning Sequence|MAT TMUA 学习序列]]。
   - 这页告诉你学习顺序：先学数学语言，再学代数、函数、几何、微积分、计数概率、离散结构、证明推理，最后进入综合真题。
   - 不要一开始就乱刷历年卷。MAT/TMUA 的难点常常不是某个公式，而是你是否看懂了问题的逻辑结构。

2. 每到一个阶段，打开对应的知识点页面。
   - 例如学代数时，依次读 [[wiki/concepts/mat-tmua/algebra/Factorisation|因式分解]]、[[wiki/concepts/mat-tmua/algebra/Quadratics|二次函数]]、[[wiki/concepts/mat-tmua/algebra/Equations and Inequalities|方程与不等式]]。
   - 每个知识点页面都包含：定义、深层理解、关联知识点、真题出现位置。

3. 读知识点时不要只背公式。
   - 先看这个知识点“为什么重要”。
   - 再看它和哪些知识点相连。
   - 最后看“Past-Paper Appearances”，去对应 PDF 里找真题。

4. 做题时使用两个真题地图：
   - 当前考试练习：[[wiki/maps/TMUA Practice Materials Map|TMUA 模拟材料地图]]
   - 历史深度练习：[[wiki/maps/MAT Practice Materials Map|MAT 练习材料地图]]

5. 每做完一题或一组题，回到知识点页面复盘。
   - 我漏掉了哪个结构？
   - 我是公式不会，还是问题读错？
   - 这题对应哪个知识点？
   - 这个知识点还连着哪些页面？

6. 每做完一份卷子，写三行总结。
   - 漏看的结构：
   - 不熟的知识点：
   - 下次要回看的页面：

### 老师路线

1. 先用 [[wiki/maps/MAT TMUA Learning Sequence|MAT TMUA 学习序列]] 规划教学顺序。
2. 用 [[wiki/maps/MAT TMUA Knowledge Network|MAT TMUA 知识网络]] 查看知识点之间的包含、前置和联动关系。
3. 每节课围绕一个或一组知识点，而不是围绕一套卷子。
4. 用知识点页里的 “Past-Paper Appearances” 找对应真题。
5. 用 [[wiki/maps/TMUA MAT Practice Sequence|TMUA MAT 备考流程]] 安排诊断、专题修补、限时卷和 MAT 深度题。
6. 课后把学生常错点补回对应知识点页，或者让 LLM 帮你整理成新的 [[wiki/questions/index|问题索引]] 或 [[wiki/syntheses/index|合成索引]] 页面。

### 一次学习循环

```text
学习顺序页
→ 知识点页
→ 关联知识点
→ 对应真题 PDF
→ 做题
→ 复盘
→ 回到知识点页补理解
```

如果不知道下一步学什么，就回到 [[wiki/maps/MAT TMUA Learning Sequence|MAT TMUA 学习序列]]。如果知道题目错在哪里，就回到对应知识点页。这个来回跳转，就是 Obsidian 知识网络的用法。

## 目录分工

- `raw/` 保存原始资料，是事实来源。除非明确要求，LLM 不修改这里。
- `wiki/` 保存整理后的知识，包括来源页、概念页、实体页、时间线、问题页和地图。
- `maintenance/` 保存维护记录，例如坏链、缺页、孤立页、lint 报告。
- `outputs/` 保存之后导出的报告、图表、幻灯片等成品。
- `AGENTS.md` 是 LLM 维护这个 Vault 的工作规范。

## Wiki 子目录逻辑

- `wiki/maps/` 是入口和导航，适合快速查找。
- `wiki/concepts/` 是可复用知识点，例如 TMUA、MAT、申请流程。
- `wiki/sources/` 是来源笔记，用来核对官网和原始资料。
- `wiki/timelines/` 放时间线。
- `wiki/questions/` 放可复用问答。
- `wiki/comparisons/` 放课程、要求和备考路径之间的对照。
- `wiki/entities/` 放机构和组织。

优先从 `wiki/maps/` 进入，再跳到具体概念、时间线、来源页。

## 使用方式

如果要加入新资料，把文件放进 `raw/` 下合适的文件夹，例如：

- `raw/articles/`
- `raw/papers/`
- `raw/books/`
- `raw/transcripts/`
- `raw/images/`
- `raw/datasets/`
- `raw/assets/`

然后对 LLM 说：

```text
Ingest raw/articles/example.md into the wiki.
```

或者：

```text
把这份资料整理进我的 Vault。
```

LLM 应该先读 [[AGENTS|LLM Wiki Agent 规则]]，再按规则更新 `wiki/`、`index.md`、地图页和 `log.md`。

## 维护原则

这个 Vault 的价值来自持续维护，而不是一次性总结。

- 新资料要进入已有结构，而不是变成孤立笔记。
- 重要概念要建立页面，并用 `[[...]]` 连接。
- 发现旧信息和新信息冲突时，要记录矛盾，不要静默覆盖。
- 每次有意义的整理都要更新 [[log|日志]]。
- 能从官网或原始资料确认的内容，不凭记忆下结论。