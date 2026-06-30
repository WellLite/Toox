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
  - mathjax
  - mathematics
---
# 2026-04-30 MathJax 格式报告

## 触发原因

用户报告说，在 Obsidian 中，数学表达式显示为原始文本而不是可读的渲染公式。

## 采用的标准

- 行内数学：使用美元定界符的 MathJax。
- 显示数学：使用双美元定界符的显示 MathJax。
- 已将代码围栏外的遗留 LaTeX 定界符进行了转换。

## 为什么这有帮助

新的格式仍然是纯 LaTeX，因此大型语言模型（LLMs）可以可靠地读取和编辑它。在 Obsidian 中，它通过渲染数学表达式而不是显示原始定界符语法，改善了用户阅读体验。

## 已更新的区域

- [[raw/books/MAT-TMUA-Mathematics-Textbook-EN|面向 MAT 与 TMUA 的数学教材]]
- [[raw/books/MAT-TMUA-Mathematics-Textbook-ZH|面向 MAT 与 TMUA 的数学教材]]
- [[wiki/maps/MAT TMUA Learning Sequence|MAT TMUA 学习序列]]
- `wiki/concepts/mat-tmua/` 下的 MAT/TMUA 知识页面

## 检查项

- 代码围栏外的遗留数学定界符：剩余 0 个。
- 转换后损坏的 Obsidian 链接：发现 0 个。
- 表格行内未转义的 Obsidian 别名链接：发现 0 个。
- 定期自动化的 `vault-markdown-hygiene-audit` 已更新，纳入了 MathJax 定界符的卫生处理。

## 剩余问题

本次检查未发现。

## 矛盾之处

无。