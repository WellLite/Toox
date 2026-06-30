---
type: lint-report
status: active
created: 2026-05-12
updated: 2026-05-12
source_count: 0
tags:
  - maintenance
  - lint-report
  - markdown
  - obsidian
---
# 2026-05-12 Wiki Lint Report

## Scope

Editable scope only: `wiki/`, `maintenance/`, `outputs/`, `inbox/`, plus `README.md`, `index.md`, `log.md`, and `AGENTS.md`. `raw/` was not modified.

## Fixes Applied

### Malformed Markdown tables (Obsidian alias pipes)

Fixed Markdown tables where aliased wikilinks (e.g. `[[...|...]]`) were splitting table columns by replacing the aliased link with a non-aliased wikilink plus plain text.

- `wiki/questions/How To Understand Quantifiers.md`
- `wiki/questions/What Are the Set and Logic Question Types.md`

### `log.md` chronology

Moved misplaced `2026-05-08` entries so the file is again chronological (append-only order).

- `log.md`

## Checks Run (No Action Needed)

- Wiki YAML frontmatter: no missing wiki frontmatter detected.
- Table column consistency: no obvious pipe-count mismatches detected outside code fences.
- Math formatting: no legacy `\(...\)` or `\[...\]` delimiters detected outside code fences / inline code spans in editable scope.

## Remaining Issues / Gaps

- Chinese mirror sync: unable to apply the equivalent updates under `/Users/aptx4869/Documents/Obsidian/Obsidian Vault 中文/` due to current sandbox write restrictions. Mirror needs manual sync for:
  - `wiki/questions/How To Understand Quantifiers.md`
  - `wiki/questions/What Are the Set and Logic Question Types.md`
  - `log.md`
