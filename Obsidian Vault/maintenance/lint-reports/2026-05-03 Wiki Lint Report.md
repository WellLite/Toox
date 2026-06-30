---
type: lint-report
status: active
created: 2026-05-03
updated: 2026-05-03
source_count: 0
tags:
  - maintenance
  - lint
  - obsidian
  - markdown
---

# 2026-05-03 Wiki Lint Report

## Scope

- Checked Markdown hygiene in `wiki/`, `maintenance/`, `outputs/`, `inbox/`, plus `README.md`, `index.md`, `log.md`, and `AGENTS.md`.
- Treated `raw/` as read-only (no edits).

## Checks Run

- Obsidian wikilinks: resolved `[[...]]` targets (ignoring code fences and inline code).
- Wiki frontmatter: verified every `wiki/**/*.md` starts with YAML frontmatter.
- Markdown tables: verified consistent column counts within each table block (with special attention to table cells containing wikilinks and alias pipes).
- Log ordering: verified `log.md` section dates are non-decreasing (append-only chronology).
- Math formatting: checked editable Markdown for legacy `\(...\)` and `\[...\]` delimiters outside code fences.

## Findings & Fixes

### Log ordering

Fix: ensured the new `log.md` entry for this run is appended at the end of `log.md` so section dates remain non-decreasing (append-only chronology).

No other actionable hygiene issues found in editable scope today.

## Remaining Issues (Not Auto-Fixed)

- None detected in editable scope.
- Note: `raw/` may contain folder-target wikilinks (known from prior runs) and is not modified by policy.

## Status Summary

- Broken Obsidian wikilinks (editable scope): 0.
- Missing wiki frontmatter: 0.
- Table column-count inconsistencies: 0.
- Legacy math delimiters outside code fences (editable scope): 0.
- `log.md` append-only ordering: OK.
