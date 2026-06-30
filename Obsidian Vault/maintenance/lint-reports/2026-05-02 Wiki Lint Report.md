---
type: lint-report
status: active
created: 2026-05-02
updated: 2026-05-02
source_count: 0
tags:
  - maintenance
  - lint
  - obsidian
  - markdown
---

# 2026-05-02 Wiki Lint Report

## Scope

- Checked Markdown hygiene in `wiki/`, `maintenance/`, `outputs/`, `inbox/`, plus `README.md`, `index.md`, `log.md`, and `AGENTS.md`.
- Treated `raw/` as read-only (no edits).

## Checks Run

- Obsidian wikilinks: resolved `[[...]]` targets (ignoring code fences and inline code).
- Wiki frontmatter: verified every `wiki/**/*.md` starts with YAML frontmatter.
- Markdown tables: verified consistent column counts within each table block (with special attention to table cells containing wikilinks).
- Log ordering: verified `log.md` section dates are non-decreasing (append-only chronology).
- Math formatting: checked editable Markdown for legacy `\(...\)` and `\[...\]` delimiters outside code fences.

## Findings & Fixes

### Malformed tables caused by aliased wikilinks

Cause: Obsidian-style alias pipes inside table cells (for example `[[path|alias]]`) can be interpreted as table column separators, causing inconsistent column counts.

Fix: replaced aliased wikilinks inside tables with non-aliased wikilinks where the displayed title was already identical (for example `[[wiki/concepts/TMUA]]`), restoring stable table parsing.

Updated pages:

- [[wiki/maps/Teacher and Student Navigation Map]]
- [[wiki/questions/What Is the 2027 Entry Oxford Application Timeline]]
- [[wiki/timelines/2027 Entry Oxford Application Timeline]]

## Remaining Issues (Not Auto-Fixed)

### Folder wikilinks inside `raw/` notes

Two `raw/books/*.md` notes contain links like `[[raw/assets/admissions-tests/MAT]]` that point to folders, which Obsidian does not resolve as note links.

Status: left unchanged because `raw/` is treated as immutable by Vault policy.

## Status Summary

- Broken Obsidian wikilinks (editable scope): 0 remaining.
- Missing wiki frontmatter: 0.
- Table column-count inconsistencies: 0 remaining (post-fix).
- Legacy math delimiters outside code fences (editable scope): 0 detected.
- `log.md` append-only ordering: OK (no out-of-order dates found).

