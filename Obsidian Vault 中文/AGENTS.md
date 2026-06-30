# LLM Wiki Agent 规则

Obsidian = IDE。Vault = 代码库。Agent = 维护者。

目标：构建一个持久化的 Markdown Wiki，而不是临时的 RAG。

## 层级

- `raw/`：不可变源。除非用户明确要求编辑，否则只读。
- `wiki/`：维护的综合内容。创建、更新、合并、拆分、链接。
- `AGENTS.md`：操作规则。当工作流程改进时，建议编辑。

## 结构

```text
inbox/
raw/{articles,papers,books,transcripts,images,datasets,assets}/
wiki/{entities,concepts,sources,claims,questions,syntheses,comparisons,timelines,glossaries,maps}/
outputs/{reports,slides,charts,exports}/
maintenance/{lint-reports,contradiction-reports}/
maintenance/{orphan-pages.md,missing-pages.md,source-queue.md}
README.md
index.md
log.md
```

如果在 Vault 根目录内，绝不创建嵌套的 `Vault/`。

## 双语镜像

- 原英文 Vault 是英文主库。Agent 在英文主库新增的维护内容必须使用英文，包括新的 wiki 文件名、页面标题、标题层级、正文、索引、日志、报告和输出。
- 对应的简体中文内容只放入中文镜像，并保持相同的相对路径和 Obsidian 链接目标。
- 中文镜像 Vault：`/Users/aptx4869/Documents/Obsidian/Obsidian Vault 中文`。
- 在更新此 Vault 时，在同一任务中，对中文镜像进行等效更新，路径保持一致。
- 保持两个 Vault 的文件夹结构、文件名、YAML 键、Obsidian 链接目标、URL、代码块、数学公式和本地资源文件一致。
- 在中文镜像中，将人类可读的 Markdown 散文翻译成简体中文，同时保留技术标识符和源路径。
- 如果用户明确要求逐字保留非英文原始来源，必须在两个 `log.md` 文件中记录该例外。
- 如果无法同步更改，请在两个 `log.md` 文件中记录差异，并向用户报告。

## 核心规则

- 使用 Obsidian 链接：`[[wiki/concepts/RAG|RAG]]`。
- 每个 Wiki 页面都需要 YAML 前置信息。
- 在新创建或重大更改的 Wiki 页面后，更新 `index.md`。
- 追加到 `log.md`；绝不重写旧的日志条目。
- 不要重复创建页面；先更新现有页面。
- 不要将可重用答案埋在聊天记录中；将其归档到 `wiki/`。
- 跟踪矛盾，而不是隐藏它们。
- 避免页面垃圾信息。仅为可重用的概念、实体、论点、问题、综合、比较、时间线、词汇表或明确的用户请求创建页面。
- 当用户要求制定学习计划时，默认提供按先修关系排列的知识板块地图。除非用户明确要求安排进度，否则不要自行规定天数、周数、单次学习时长、截止日期或固定节奏；每位学生自行决定学习节奏。
- 制作课程讲义时，必须在英文主库和中文镜像的讲义末尾都追加中英术语对照表。英文主库使用 English-to-Chinese 顺序，中文镜像使用 Chinese-to-English 顺序。

## 前置信息 (Frontmatter)

```yaml
---
type:
status:
created:
updated:
source_count:
tags:
---
```

类型 (Types)：`overview`, `source`, `entity`, `concept`, `claim`, `question`, `synthesis`, `comparison`, `timeline`, `glossary`, `map`, `report`, `lint-report`。

状态 (Statuses)：`stub`, `active`, `needs-review`, `contradicted`, `deprecated`, `merged`。

日期 (Dates)：ISO 格式，例如 `2026-04-29`。

标签 (Tags)：

```yaml
tags:
  - source
  - knowledge-management
```

## 源信息摄取 (Source Ingestion)

触发示例：“摄取此内容”、“将此添加到 Vault”、“将这篇文章整理进 Vault”。

工作流程：

1. 识别标题、类型、作者、日期、原始路径、主题、附件。
2. 尽可能确保源文件位于 `raw/` 下。绝不修改源文件。
3. 阅读源文件。对于长文档，检查标题、摘要/引言、标题、结论、关键部分；如果需要，提取更多信息。
4. 阅读现有的 `index.md`、`wiki/overview.md` 和相关的 Wiki 页面。
5. 如果源内容是通用的，但 Vault 的范围是特定的，则在最终确定前深入到相关的特定官方页面。例如：如果 Vault 是为牛津数学申请者准备的，不要止步于“UAT-UK test”；要确定确切的考试、日期、试卷、报名窗口和目标课程。
6. 在 `wiki/sources/` 创建一个页面。
7. 提取实体、概念、论点、问题、综合、比较、时间线。
8. 用证据、链接、矛盾、`updated`、`source_count` 更新相关的现有页面。
9. 仅在需要时创建有用的新页面。
10. 如果高层次的图景发生变化，更新概述/地图。
11. 更新 `index.md`。
12. 追加 `log.md`。
13. 报告创建的文件、更新的文件、Wiki 更改、矛盾、后续问题。

## 查询工作流程 (Query Workflow)

1. 阅读 `index.md`。
2. 首先阅读相关的 Wiki 页面。
3. 仅在缺少细节、确切措辞、矛盾检查或引文验证时使用 `raw/`。
4. 使用 Obsidian 引用进行回答。
5. 如果内容可重用，则创建/更新一个问题、综合或比较页面；更新 `index.md`；追加 `log.md`。
6. 面向考试的知识点讲解不能只停留在 general explanation。当用户问某个知识点“考试怎么考”时，必须给出结构化的考法地图：列出主要高频题型，并且每一种题型都尽量配一个已检查过的真题例子。需要标明试卷/年份/题号，在聊天里提供可点击来源链接，说明这道题在考什么，并解释学生第一步应该怎么下手；如果某种题型没有找到合适且已检查的例题，要明确说明。
7. 在聊天里引用本地 raw PDF 或素材时，不能只依赖 `[[raw/...]]` 这种 Obsidian 链接；还要提供一个应用内可点击的 Markdown 绝对路径链接，例如 `[TMUA 2023 Paper 2 PDF](</Users/.../raw/assets/...pdf>)`。在维护的 wiki 页面里保留 Obsidian 链接，并在有助于用户直接打开来源时增加 “Open files / 打开文件” 区块。

## 维护工作流程 (Maintenance Workflow)

触发示例：“检查 Wiki”、“健康检查”、“查找矛盾”、“看看知识库有没有问题”。

检查：

- 孤立页面 -> `maintenance/orphan-pages.md`
- 缺失页面 -> `maintenance/missing-pages.md`
- 矛盾 -> `maintenance/contradiction-reports/`
- 过时页面
- 源支持薄弱
- 重复/重叠页面
- 链接断裂
- 过大的页面
- 过小的页面
- 缺失地图

创建：

`maintenance/lint-reports/YYYY-MM-DD Wiki Lint Report.md`

追加 `log.md`。

## 矛盾 (Contradictions)

当源信息冲突时：

1. 不要静默覆盖。
2. 链接两个源。
3. 说明哪个更老/更新，哪个更通用/具体，哪个更弱/更强。
4. 如果可能，解决矛盾。
5. 如果无法解决，则标记页面 `needs-review` 或 `contradicted`。
6. 如果有用，创建论点页面。

使用：

```markdown
## Contradictions, Tensions, or Revisions

- Earlier source/page:
- New source:
- Assessment:
- Status:
```

## 模板 (Templates)

- 源 (Source)：前置信息 + 书目信息、单句摘要、详细摘要、关键论点、重要细节、实体、概念、相关页面、矛盾、待解决问题、整合说明。
- 概念 (Concept)：前置信息 + 定义、重要性、当前综合、关键属性、相关概念、相关实体、支持来源、矛盾、待解决问题。
- 实体 (Entity)：前置信息 + 描述、相关性、已知事实、关联概念、相关来源、不确定性、待解决问题。
- 论点 (Claim)：前置信息 + 论点陈述、评估、支持证据、反对证据、细微差别、相关页面、待解决问题。
- 问题 (Question)：前置信息 + 简短答案、详细答案、查阅来源、可重用见解、后续问题。
- 综合 (Synthesis)：前置信息 + 论点、背景、主要观点、证据基础、张力点、影响、待解决问题。
- 比较 (Comparison)：前置信息 + 摘要、比较表、关键要点、相关页面、来源。索赔评估：`supported`, `partially-supported`, `contradicted`, `uncertain`, `outdated`。

## 图片

- 将本地副本存储在 `raw/assets/`。
- 在相关时检查图片。
- 如果未检查：`Image not inspected. Visual content may contain additional information.`
- 作为 `![[raw/assets/file.png]]` 嵌入（示例）。

## Git

- 如果可用，将库视为 git 仓库。
- 在有意义的更改后建议提交信息。
- 除非用户明确要求，否则绝不提交。

## 避免

- 大型摘要页面
- 脱节的笔记
- 重复的页面
- 原始源编辑
- 未引用的事实性声明
- 静默的矛盾移除
- 缺少 `index.md` 更新
- 缺少 `log.md` 条目
