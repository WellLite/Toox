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
# 2026-04-30 MathJax Formatting Report

## Trigger

User reported that mathematical expressions were showing as raw text rather than readable rendered formulas in Obsidian.

## Standard Adopted

- Inline mathematics: use dollar-delimited MathJax.
- Display mathematics: use double-dollar display MathJax.
- Legacy LaTeX delimiters were converted outside code fences.

## Why This Helps

The new format is still plain LaTeX, so LLMs can read and edit it reliably. In Obsidian, it improves the user reading experience by rendering mathematical expressions instead of displaying raw delimiter syntax.

## Updated Areas

- [[raw/books/MAT-TMUA-Mathematics-Textbook-EN]]
- [[raw/books/MAT-TMUA-Mathematics-Textbook-ZH]]
- [[wiki/maps/MAT TMUA Learning Sequence]]
- MAT/TMUA knowledge pages under `wiki/concepts/mat-tmua/`

## Checks

- Legacy math delimiters outside code fences: 0 remaining.
- Broken Obsidian links after conversion: 0 found.
- Unescaped Obsidian alias links inside table rows: 0 found.
- Recurring automation `vault-markdown-hygiene-audit` updated to include MathJax delimiter hygiene.

## Remaining Issues

None identified in this pass.

## Contradictions

None.
