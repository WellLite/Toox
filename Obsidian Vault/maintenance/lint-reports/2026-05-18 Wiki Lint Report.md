---
type: lint-report
status: active
created: 2026-05-18
updated: 2026-05-18
source_count: 0
tags:
  - maintenance
  - lint-report
---

# 2026-05-18 Wiki Lint Report

Scope: editable Vault content (`wiki/`, `maintenance/`, `index.md`, `log.md`, `README.md`). `raw/` remained read-only.

## Fixes Applied

- Restored `log.md` chronological ordering by moving the misplaced `## [2026-05-12] lint | Vault markdown hygiene audit (automation) - fixes applied` block to the end of the file (after the `2026-05-09` entries).

## Checks Performed (No Action Needed)

- No malformed Markdown tables caused by aliased wikilinks splitting columns (`[[...|...]]`) in `wiki/`.
- No table column-count inconsistencies in detected Markdown tables in `wiki/`.
- No legacy MathJax delimiters (`\\(...\\)`, `\\[...\\]`) outside code fences in `wiki/`.
- No missing YAML frontmatter in `wiki/`.
- No missing navigation links for wiki pages created/updated after `2026-05-11` (checked against `index.md` and `wiki/**/index.md`).

## Known Limitations / Mirror Sync

- Chinese mirror sync under `/Users/aptx4869/Documents/Obsidian/Obsidian Vault 中文/` was not applied in this run due to current sandbox write restrictions.
