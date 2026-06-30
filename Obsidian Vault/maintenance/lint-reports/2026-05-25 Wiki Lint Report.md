---
type: lint-report
status: active
created: 2026-05-25
updated: 2026-05-25
source_count: 0
tags:
  - maintenance
  - lint-report
---

# 2026-05-25 Wiki Lint Report

Scope: editable Vault content (`wiki/`, `maintenance/`, `index.md`, `log.md`, `README.md`). `raw/` remained read-only.

## Fixes Applied

- Fixed broken Obsidian link target referenced by `AGENTS.md` by creating `wiki/concepts/RAG.md` and linking it from `index.md`.

## Checks Performed (No Action Needed)

- No malformed Markdown tables caused by aliased wikilinks splitting columns (`[[...|...]]`) in `wiki/`.
- No table column-count inconsistencies in detected Markdown tables in `wiki/`.
- No legacy MathJax delimiters (`\\(...\\)`, `\\[...\\]`) outside code fences in `wiki/`.
- No missing YAML frontmatter in `wiki/`.
- `log.md` remained append-only ordered.

## Known Limitations / Mirror Sync

- Chinese mirror sync under `/Users/aptx4869/Documents/Obsidian/Obsidian Vault 中文/` was not applied in this run due to current sandbox write restrictions.

