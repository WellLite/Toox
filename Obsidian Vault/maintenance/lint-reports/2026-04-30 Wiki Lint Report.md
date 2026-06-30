---
type: lint-report
status: active
created: 2026-04-30
updated: 2026-04-30
source_count: 0
tags:
  - maintenance
  - lint
  - obsidian
  - markdown
---

# 2026-04-30 Wiki Lint Report

## Scope

- Checked Markdown hygiene in `wiki/`, `maintenance/`, plus `README.md`, `index.md`, and `log.md`.
- Treated `raw/` as read-only (no edits).

## Checks Run

- Obsidian wikilinks: resolved `[[...]]` targets (including `\|`-escaped alias pipes used in tables), ignoring code fences / inline code.
- Wiki frontmatter: verified every `wiki/**/*.md` starts with YAML frontmatter.
- Markdown tables: verified consistent column counts within each table block.
- Log ordering: verified `log.md` section dates are non-decreasing (append-only chronology).

## Findings & Fixes

### Broken Obsidian wikilinks (folders)

Cause: links like `[[raw/assets/admissions-tests/TMUA|TMUA folder]]` point to a folder, which Obsidian does not resolve as a note/file link.

Fix: replaced folder wikilinks with stable file links to manifests:

- `[[raw/assets/admissions-tests/TMUA-download-manifest.tsv|TMUA download manifest]]`
- `[[raw/assets/admissions-tests/MAT-download-manifest.tsv|MAT download manifest]]`

Updated pages:

- [[wiki/maps/TMUA Practice Materials Map]]
- [[wiki/maps/MAT Practice Materials Map]]
- [[wiki/maps/Admissions Test Materials Map]]
- [[wiki/maps/MAT TMUA Knowledge Network]]
- [[wiki/concepts/TMUA]]
- [[wiki/sources/TMUA Preparation Materials]]
- [[wiki/sources/Oxford MAT Past Papers]]
- `log.md`

### README directory links

Cause: `[[wiki/questions]]` and `[[wiki/syntheses]]` referenced folders.

Fix: created durable index pages and repointed the README links:

- [[wiki/questions/index]]
- [[wiki/syntheses/index]]
- `README.md` now links to those pages.
- `index.md` now includes both as navigation entries.

## Status Summary

- Broken Obsidian wikilinks: 0 remaining (post-fix).
- Missing wiki frontmatter: 0.
- Table column-count inconsistencies: 0 detected.
- `log.md` append-only ordering: OK (no out-of-order dates found).

## Open Questions / Follow-ups

- If you want folder-click navigation inside Obsidian (not just manifest-based access), consider adding a dedicated wiki page per local archive directory and linking to that page instead of linking to folders directly.

