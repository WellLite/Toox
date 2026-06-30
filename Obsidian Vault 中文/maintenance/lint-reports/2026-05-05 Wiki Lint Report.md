---
type: lint-report
status: active
created: 2026-05-05
updated: 2026-05-05
source_count: 0
tags:
  - maintenance
  - lint-report
---
# 2026-05-05 Wiki Lint 报告

范围：可编辑的 Vault 内容（不包括 `raw/`）：`wiki/`, `maintenance/`, `outputs/`, `inbox/`，以及 `README.md`, `index.md`, `log.md`，和 `AGENTS.md`。

## 摘要

- 审计文件数：75 个 Markdown 文件。
- 应用的安全自动修复：无（运行干净）。

## 执行的检查

### Markdown 表格 / Obsidian 维基链接

- 表格单元格内没有由别名维基链接（`[[path|alias]]`）引起的格式错误的 Markdown 表格。
- 未检测到明显的表格行列数不一致问题。

### Obsidian 链接

- 在可编辑范围内未检测到损坏的 Obsidian 维基链接（注意目标和链接的资源存在）。

### 维基前置信息 (Wiki frontmatter)

- 在 `wiki/` 下未检测到缺失的 YAML 前置信息。

### 数学格式（Obsidian / MathJax）

- 在代码围栏/行内代码跨度之外未检测到遗留的 `\\(...\\)` 或 `\\[...\\]` 分隔符。

### 导航 / 索引卫生

- 自上次运行时间以来没有更改的维基页面，因此不需要进行导航/索引更新。