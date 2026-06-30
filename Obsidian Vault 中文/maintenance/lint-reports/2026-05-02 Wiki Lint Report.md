---
type: lint-report
status: active
created: 2026-05-02
updated: 2026-05-02
source_count: 0
tags:
  - maintenance
  - lint
  - obsidian
  - markdown
---
# 2026-05-02 Wiki Lint 报告

## 范围

- 检查了 `wiki/`、`maintenance/`、`outputs/`、`inbox/` 的 Markdown 规范性，以及 `README.md`、`index.md`、`log.md` 和 `AGENTS.md`。
- 将 `raw/` 视为只读（不进行编辑）。

## 检查运行情况

- Obsidian 维基链接：解析了 `[[...]]` 的目标（忽略代码围栏和行内代码）。
- 维基前置信息：验证了每个 `wiki/**/*.md` 是否以 YAML 前置信息开头。
- Markdown 表格：验证了每个表格块内列数的一致性（特别关注包含维基链接的单元格）。
- 日志排序：验证了 `log.md` 部分的日期是否非递减（追加式时间顺序）。
- 数学格式：检查了代码围栏外部可编辑的 Markdown 中是否存在遗留的 `\(...\)` 和 `\[...\]` 分隔符。

## 发现与修复

### 由别名维基链接引起的格式错误的表格

原因：表格单元格内的 Obsidian 风格别名管道符（例如 `[[path|alias]]`）可能被解释为表格列分隔符，从而导致列数不一致。

修复：将表格内的别名维基链接替换为非别名维基链接，前提是显示标题已相同（例如 `[[wiki/concepts/TMUA]]`），从而恢复稳定的表格解析。

更新的页面：

- [[wiki/maps/Teacher and Student Navigation Map|教师与学生导航图]]
- [[wiki/questions/What Is the 2027 Entry Oxford Application Timeline|2027入学牛津申请时间线是什么？]]
- [[wiki/timelines/2027 Entry Oxford Application Timeline|2027入学牛津申请时间线]]

## 剩余问题（未自动修复）

### `raw/` 笔记中的文件夹维基链接

两个 `raw/books/*.md` 笔记包含指向文件夹的链接，例如 `[[raw/assets/admissions-tests/MAT]]`，Obsidian 不会将这些解析为笔记链接。

状态：保持不变，因为 `raw/` 被视为 Vault 策略下的不可变项。

## 状态摘要

- 损坏的 Obsidian 维基链接（可编辑范围）：剩余 0 个。
- 缺失的维基前置信息：0 个。
- 表格列数不一致：剩余 0 个（修复后）。
- 代码围栏外部的遗留数学分隔符（可编辑范围）：检测到 0 个。
- `log.md` 追加式排序：正常（未发现顺序错误的日期）。