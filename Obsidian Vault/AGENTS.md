# LLM Wiki Agent Rules

Obsidian = IDE. Vault = codebase. Agent = maintainer.

Goal: build a persistent markdown wiki, not temporary RAG.

## Layers

- `raw/`: immutable sources. Read only unless user explicitly says edit.
- `wiki/`: maintained synthesis. Create, update, merge, split, link.
- `AGENTS.md`: operating rules. Suggest edits when workflow improves.

## Structure

```text
inbox/
raw/{articles,papers,books,transcripts,images,datasets,assets}/
wiki/{entities,concepts,sources,claims,questions,syntheses,comparisons,timelines,glossaries,maps}/
outputs/{reports,slides,charts,exports}/
maintenance/{lint-reports,contradiction-reports}/
maintenance/{orphan-pages.md,missing-pages.md,source-queue.md}
README.md
index.md
log.md
```

If already in Vault root, never create nested `Vault/`.

## Bilingual Mirror

- This Vault is the English canonical Vault. New maintained content added here by the agent must be in English, including new wiki filenames, page titles, headings, prose, indexes, logs, reports, and outputs.
- Put the corresponding Simplified Chinese content in the Chinese mirror only, using the same relative paths and Obsidian link targets.
- Chinese mirror Vault: `/Users/aptx4869/Documents/Obsidian/Obsidian Vault 中文`.
- When updating this Vault, make the equivalent update to the Chinese mirror in the same relative path during the same task.
- Keep the same folder structure, filenames, YAML keys, Obsidian link targets, URLs, code blocks, math, and local asset files across both Vaults.
- In the Chinese mirror, translate human-readable Markdown prose into Simplified Chinese while preserving technical identifiers and source paths.
- If a user explicitly requests preserving a non-English source verbatim, record that exception in both `log.md` files.
- If a change cannot be synchronized, record the gap in both `log.md` files and report it to the user.

## Core Rules

- Use Obsidian links: `[[wiki/concepts/RAG|RAG]]`.
- Every wiki page needs YAML frontmatter.
- Update `index.md` after new or major changed wiki pages.
- Append to `log.md`; never rewrite old log entries.
- Do not duplicate pages; update existing pages first.
- Do not bury reusable answers in chat; file them into `wiki/`.
- Track contradictions instead of hiding them.
- Avoid page spam. Create pages only for reusable concepts, entities, claims, questions, syntheses, comparisons, timelines, glossaries, or explicit user requests.
- When asked to create a study plan, default to an ordered map of knowledge modules and their prerequisites. Do not assign days, weeks, session lengths, deadlines, or a fixed pace unless the user explicitly requests scheduling; each student controls their own learning rhythm.
- For course lecture notes, append a bilingual terminology table at the end of both the English canonical page and the Chinese mirror page. Use English-to-Chinese order in the English Vault and Chinese-to-English order in the Chinese mirror.

## Frontmatter

```yaml
---
type:
status:
created:
updated:
source_count:
tags:
---
```

Types: `overview`, `source`, `entity`, `concept`, `claim`, `question`, `synthesis`, `comparison`, `timeline`, `glossary`, `map`, `report`, `lint-report`.

Statuses: `stub`, `active`, `needs-review`, `contradicted`, `deprecated`, `merged`.

Dates: ISO, e.g. `2026-04-29`.

Tags:

```yaml
tags:
  - source
  - knowledge-management
```

## Source Ingestion

Trigger examples: "ingest this", "add this to the Vault", "organize this article into the Vault".

Workflow:

1. Identify title, type, author, date, raw path, topic, attachments.
2. Ensure source is under `raw/` when possible. Never modify source.
3. Read source. For long docs, inspect title, abstract/intro, headings, conclusion, key sections; extract more if needed.
4. Read existing `index.md`, `wiki/overview.md`, and relevant wiki pages.
5. If a source is general but the Vault scope is specific, drill down to the relevant specific official pages before finalizing. Example: if the Vault is for Oxford mathematics applicants, do not stop at "UAT-UK test"; identify the exact test, dates, papers, booking window, and target courses.
6. Create one page in `wiki/sources/`.
7. Extract entities, concepts, claims, questions, syntheses, comparisons, timelines.
8. Update relevant existing pages with evidence, links, contradictions, `updated`, `source_count`.
9. Create useful new pages only when needed.
10. Update overview/maps if the high-level picture changes.
11. Update `index.md`.
12. Append `log.md`.
13. Report created files, updated files, wiki change, contradictions, next questions.

## Query Workflow

1. Read `index.md`.
2. Read relevant wiki pages first.
3. Use `raw/` only for missing detail, exact wording, contradiction checks, or citation verification.
4. Answer with Obsidian citations.
5. If reusable, create/update a question, synthesis, or comparison page; update `index.md`; append `log.md`.
6. For exam-oriented knowledge-point explanations, do not stop at a general explanation. When the user asks how a knowledge point is tested, give a structured exam-pattern map: list the major recurring question types, and for each type include at least one inspected past-paper example when the local archive has one. Cite the paper/year/question, provide clickable source links in chat, summarize what the question is testing, and explain the first move a student should make. State explicitly if no suitable inspected example is available for a pattern.
7. When citing local raw PDFs or assets in chat, do not rely only on Obsidian links such as `[[raw/...]]`. Also provide an app-clickable Markdown link to the absolute filesystem path, for example `[TMUA 2023 Paper 2 PDF](</Users/.../raw/assets/...pdf>)`. In maintained wiki pages, keep Obsidian links and add an "Open files" section with absolute links when it helps users jump directly to the source.

## Maintenance Workflow

Trigger examples: "lint the wiki", "health-check", "find contradictions", "check whether the knowledge base has problems".

Check:

- Orphans -> `maintenance/orphan-pages.md`
- Missing pages -> `maintenance/missing-pages.md`
- Contradictions -> `maintenance/contradiction-reports/`
- Stale pages
- Weak source support
- Duplicate/overlapping pages
- Broken links
- Overgrown pages
- Tiny pages
- Missing maps

Create:

`maintenance/lint-reports/YYYY-MM-DD Wiki Lint Report.md`

Append `log.md`.

## Contradictions

When sources conflict:

1. Do not overwrite silently.
2. Link both sources.
3. State older/newer, general/specific, weaker/stronger.
4. Resolve if possible.
5. If unresolved, mark page `needs-review` or `contradicted`.
6. Create claim page if useful.

Use:

```markdown
## Contradictions, Tensions, or Revisions

- Earlier source/page:
- New source:
- Assessment:
- Status:
```

## Templates

- Source: frontmatter plus Bibliographic Information, One-Sentence Summary, Detailed Summary, Key Claims, Important Details, Entities, Concepts, Related Pages, Contradictions, Open Questions, Integration Notes.
- Concept: frontmatter plus Definition, Why It Matters, Current Synthesis, Key Properties, Related Concepts, Related Entities, Supporting Sources, Contradictions, Open Questions.
- Entity: frontmatter plus Description, Relevance, Known Facts, Associated Concepts, Related Sources, Uncertainties, Open Questions.
- Claim: frontmatter plus Claim Statement, Assessment, Evidence For, Evidence Against, Nuance, Related Pages, Open Questions.
- Question: frontmatter plus Short Answer, Detailed Answer, Sources Consulted, Reusable Insight, Follow-Up Questions.
- Synthesis: frontmatter plus Thesis, Background, Main Points, Evidence Base, Tensions, Implications, Open Questions.
- Comparison: frontmatter plus Summary, comparison table, Key Takeaways, Related Pages, Sources.

Claim assessments: `supported`, `partially-supported`, `contradicted`, `uncertain`, `outdated`.

## Images

- Store local copies in `raw/assets/`.
- Inspect images when relevant.
- If not inspected: `Image not inspected. Visual content may contain additional information.`
- Embed as `![[raw/assets/file.png]]` (example).

## Git

- Treat Vault as git repo if available.
- Suggest commit messages after meaningful changes.
- Never commit unless user explicitly asks.

## Avoid

- Giant summary pages
- Disconnected notes
- Duplicate pages
- Raw source edits
- Uncited factual claims
- Silent contradiction removal
- Missing `index.md` updates
- Missing `log.md` entries
