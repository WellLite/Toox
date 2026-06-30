---
type: lint-report
status: active
created: 2026-05-04
updated: 2026-05-04
source_count: 0
tags:
  - maintenance
  - lint-report
---

# 2026-05-04 Wiki Lint Report

Scope: editable Vault content (excluding `raw/`): `wiki/`, `maintenance/`, `outputs/`, `inbox/`, plus `README.md`, `index.md`, `log.md`, and `AGENTS.md`.

## Summary

- Files audited: 74 Markdown files.
- Safe auto-fixes applied: none (clean run).

## Checks Performed

### Markdown tables / Obsidian wikilinks

- No malformed Markdown tables caused by aliased wikilinks (`[[path|alias]]`) inside table cells.
- No obvious table row column-count inconsistencies detected.

### Obsidian links

- No broken Obsidian wikilinks detected in editable scope (note targets and linked assets exist).

### Wiki frontmatter

- No missing YAML frontmatter detected under `wiki/`.

### Math formatting (Obsidian / MathJax)

- No legacy `\\(...\\)` or `\\[...\\]` delimiters detected outside code fences / inline code spans.

### Navigation / index hygiene

- No wiki pages changed since the last run timestamp, so no navigation/index updates were necessary.

