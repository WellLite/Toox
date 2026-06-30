---
type: lint-report
status: active
created: 2026-04-30
updated: 2026-04-30
source_count: 0
tags:
  - lint-report
  - markdown
  - obsidian
  - tables
---
# 2026-04-30 Markdown 表格卫生报告

## 触发原因

用户报告在 [[wiki/maps/TMUA Practice Materials Map|TMUA 模拟材料地图]] 中发现了一个格式错误的表格，其中表格单元格内的 Obsidian 链接别名被拆分成了额外的表格列。

## 问题

Markdown 表格将未转义的 `|` 字符视为列分隔符。Obsidian 链接别名也使用 `|`，因此表格内的链接必须转义别名分隔符。在纯文本中，该模式是：

```markdown
double-left-bracket path \| alias double-right-bracket
```

## 已修复文件

- [[wiki/maps/TMUA Practice Materials Map|TMUA 模拟材料地图]]
- [[wiki/maps/MAT Practice Materials Map|MAT 练习材料地图]]
- [[wiki/maps/Teacher and Student Navigation Map|教师与学生导航图]]
- [[wiki/timelines/2027 Entry Oxford Application Timeline|2027入学牛津申请时间线]]
- [[wiki/questions/What Is the 2027 Entry Oxford Application Timeline|2027入学牛津申请时间线是什么？]]

## 检查项

- 表格行内未转义的 Obsidian 别名链接：剩余 0 个。
- 考虑了转义的表格别名后发现的损坏的 Obsidian 链接：发现 0 个。
- 创建了 12 小时重复自动化：`vault-markdown-hygiene-audit`。

## 剩余问题

本次检查未发现。

## 矛盾之处

无。