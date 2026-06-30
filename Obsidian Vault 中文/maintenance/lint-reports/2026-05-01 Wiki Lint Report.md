---
type: lint-report
status: active
created: 2026-05-01
updated: 2026-05-01
source_count: 0
tags:
  - maintenance
  - lint
  - obsidian
  - markdown
---
# 2026-05-01 Wiki Lint 报告

## 范围

- 检查了 `wiki/`、`maintenance/`、`README.md`、`index.md`、`log.md` 和 `AGENTS.md` 中的 71 个 Markdown 文件。
- 将 `raw/` 视为只读，未编辑源材料。

## 运行检查

- Obsidian 维基链接：解析了 `[[...]]` 目标，包括指向原始 Markdown 和二进制资产的链接。
- 维基前置信息：验证了每个 `wiki/**/*.md` 文件是否以 YAML 前置信息开头。
- Markdown 表格：验证了每个表格块内列数的一致性，包括表格单元格内转义的 `\|` 别名管道符。
- 日志排序：验证了 `log.md` 条目是否保持追加式时间顺序。
- 数学格式：检查了代码围栏外部可编辑 Markdown 中是否存在遗留的 `\(...\)` 和 `\[...\]` 分隔符。
- 导航覆盖率：检查了最近创建的维基索引/导航页面是否仍可从 `index.md` 或地图页面到达。

## 发现

- 损坏的 Obsidian 链接：在实时内容中发现 0 个。
- 缺失的维基前置信息：0 个。
- 表格列数不一致：0 个。
- 可编辑范围内遗留的数学分隔符：0 个。
- 最近的维基导航/索引间隙：检测到 0 个。
- `log.md` 追加式排序：正常。

## 已应用的修复

- 添加了此日期报告。
- 向 `log.md` 追加了一条新的审计记录。

## 剩余问题

- 在可编辑的 Vault 范围内未发现问题。
- `raw/` 已被有意排除在编辑范围之外。