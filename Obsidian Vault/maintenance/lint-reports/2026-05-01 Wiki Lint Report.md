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

# 2026-05-01 Wiki Lint Report

## Scope

- Checked 71 Markdown files across `wiki/`, `maintenance/`, `README.md`, `index.md`, `log.md`, and `AGENTS.md`.
- Treated `raw/` as read-only and did not edit source materials.

## Checks Run

- Obsidian wikilinks: resolved `[[...]]` targets, including links to raw Markdown and binary assets.
- Wiki frontmatter: verified every `wiki/**/*.md` file starts with YAML frontmatter.
- Markdown tables: verified consistent column counts within each table block, including escaped `\|` alias pipes inside table cells.
- Log ordering: verified `log.md` entries remain in append-only chronological order.
- Math formatting: checked editable Markdown for legacy `\(...\)` and `\[...\]` delimiters outside code fences.
- Navigation coverage: checked that recently created wiki index/navigation pages remain reachable from `index.md` or map pages.

## Findings

- Broken Obsidian links: 0 in live content.
- Missing wiki frontmatter: 0.
- Table column-count inconsistencies: 0.
- Legacy math delimiters in editable scope: 0.
- Recent wiki navigation/index gaps: 0 detected.
- `log.md` append-only ordering: OK.

## Fixes Applied

- Added this dated lint report.
- Appended a new audit entry to `log.md`.

## Remaining Issues

- None found in the editable Vault scope.
- `raw/` was intentionally excluded from edits.
