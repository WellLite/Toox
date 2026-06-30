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
# 2026-04-30 Markdown Table Hygiene Report

## Trigger

User reported a malformed table in [[wiki/maps/TMUA Practice Materials Map]] where Obsidian link aliases inside table cells were being split into extra table columns.

## Issue

Markdown tables treat unescaped `|` characters as column separators. Obsidian link aliases also use `|`, so links inside tables must escape the alias separator. In plain text, the pattern is:

```markdown
double-left-bracket path \| alias double-right-bracket
```

## Fixed Files

- [[wiki/maps/TMUA Practice Materials Map]]
- [[wiki/maps/MAT Practice Materials Map]]
- [[wiki/maps/Teacher and Student Navigation Map]]
- [[wiki/timelines/2027 Entry Oxford Application Timeline]]
- [[wiki/questions/What Is the 2027 Entry Oxford Application Timeline]]

## Checks

- Unescaped Obsidian alias links inside table rows: 0 remaining.
- Broken Obsidian links after accounting for escaped table aliases: 0 found.
- 12-hour recurring automation created: `vault-markdown-hygiene-audit`.

## Remaining Issues

None identified in this pass.

## Contradictions

None.
