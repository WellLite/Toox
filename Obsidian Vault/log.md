# Log

Format: `## [YYYY-MM-DD] type | Title`

Types: `ingest`, `query`, `update`, `lint`, `merge`, `split`, `contradiction`, `source-added`, `export`, `schema-change`.

## [2026-04-29] schema-change | Vault initialized

Created LLM Wiki Vault structure.

Files:

- [[README]]
- [[index]]
- [[log]]
- [[wiki/overview]]
- [[wiki/maps/Home Map]]
- [[wiki/maps/Source Map]]
- [[wiki/maps/Concept Map]]
- [[maintenance/orphan-pages]]
- [[maintenance/missing-pages]]
- [[maintenance/source-queue]]

Outcome: ready for source ingestion.

## [2026-04-29] update | Starter text reduced

Reduced starter files to concise operational text.

## [2026-04-29] ingest | Introduction

Source: [[wiki/sources/Introduction|Introduction]]

Created:

- [[raw/articles/Introduction]]
- [[wiki/sources/Introduction]]
- [[wiki/entities/University of Oxford]]
- [[wiki/concepts/Oxford Undergraduate Mathematics Applications]]
- [[wiki/concepts/Application Process]]
- [[wiki/concepts/Application Materials]]
- [[wiki/concepts/Mathematics Study]]

Updated:

- [[index]]
- [[wiki/overview]]
- [[wiki/maps/Home Map]]
- [[wiki/maps/Source Map]]
- [[wiki/maps/Concept Map]]

Outcome: established the Vault focus as Oxford undergraduate mathematics application preparation.

Contradictions: none.

## [2026-04-29] update | Add 2027 entry cohort

Updated the Vault scope to focus on 2027 entry applicants.

Updated:

- [[wiki/overview]]
- [[wiki/concepts/Oxford Undergraduate Mathematics Applications]]
- [[wiki/concepts/Application Process]]
- [[wiki/maps/Home Map]]
- [[wiki/maps/Concept Map]]
- [[index]]

Outcome: future application-process and timeline pages should be cohort-specific.

## [2026-04-29] update | Revise Introduction raw source

Updated [[raw/articles/Introduction]] to state the 2027 entry cohort explicitly.

Updated:

- [[raw/articles/Introduction]]
- [[wiki/sources/Introduction]]

Outcome: raw source and source page now match the 2027 entry scope.

## [2026-04-29] ingest | Oxford official applying guidance

Sources:

- [[wiki/sources/Oxford Applying]]
- [[wiki/sources/Oxford Guide for Applicants]]
- [[wiki/sources/Oxford Admissions Timeline 2027 Entry]]
- [[wiki/sources/Oxford Admissions Requirements]]

Created:

- [[raw/articles/Oxford Applying]]
- [[raw/articles/Oxford Guide for Applicants]]
- [[raw/articles/Oxford Admissions Timeline 2027 Entry]]
- [[raw/articles/Oxford Admissions Requirements]]
- [[wiki/sources/Oxford Applying]]
- [[wiki/sources/Oxford Guide for Applicants]]
- [[wiki/sources/Oxford Admissions Timeline 2027 Entry]]
- [[wiki/sources/Oxford Admissions Requirements]]
- [[wiki/timelines/2027 Entry Oxford Application Timeline]]
- [[wiki/concepts/UCAS Application]]
- [[wiki/concepts/Admissions Tests]]
- [[wiki/concepts/Written Work]]
- [[wiki/concepts/Oxford Interviews]]
- [[wiki/concepts/Course-Specific Requirements]]

Updated:

- [[index]]
- [[wiki/overview]]
- [[wiki/entities/University of Oxford]]
- [[wiki/concepts/Oxford Undergraduate Mathematics Applications]]
- [[wiki/concepts/Application Process]]
- [[wiki/concepts/Application Materials]]
- [[wiki/maps/Home Map]]
- [[wiki/maps/Source Map]]
- [[wiki/maps/Concept Map]]
- [[maintenance/source-queue]]

Outcome: established the official 2027 entry application-process baseline.

Contradictions: none.

Open questions: exact mathematics-related course requirements and admissions-test booking dates.

## [2026-04-29] query | 2027 entry Oxford application timeline

Question: What is the 2027 entry Oxford application timeline?

Created:

- [[wiki/questions/What Is the 2027 Entry Oxford Application Timeline]]

Updated:

- [[index]]

Outcome: filed a reusable timeline answer with source links.

## [2026-04-29] update | Drill down to TMUA requirements

User correction: general application pages were not enough; the Vault scope requires course-specific follow-up.

Created:

- [[raw/articles/Oxford Admissions Tests 2027 Entry]]
- [[raw/articles/Oxford Mathematics Course Page]]
- [[raw/articles/Oxford Mathematics and Computer Science Course Page]]
- [[raw/articles/Oxford Mathematics and Philosophy Course Page]]
- [[wiki/sources/Oxford Admissions Tests 2027 Entry]]
- [[wiki/sources/Oxford Mathematics Course Page]]
- [[wiki/sources/Oxford Mathematics and Computer Science Course Page]]
- [[wiki/sources/Oxford Mathematics and Philosophy Course Page]]
- [[wiki/concepts/TMUA]]
- [[wiki/entities/UAT-UK]]

Updated:

- [[AGENTS]]
- [[index]]
- [[wiki/overview]]
- [[wiki/concepts/Oxford Undergraduate Mathematics Applications]]
- [[wiki/concepts/Application Process]]
- [[wiki/concepts/Application Materials]]
- [[wiki/concepts/Admissions Tests]]
- [[wiki/concepts/Written Work]]
- [[wiki/concepts/Course-Specific Requirements]]
- [[wiki/timelines/2027 Entry Oxford Application Timeline]]
- [[wiki/questions/What Is the 2027 Entry Oxford Application Timeline]]
- [[wiki/maps/Home Map]]
- [[wiki/maps/Source Map]]
- [[wiki/maps/Concept Map]]
- [[maintenance/source-queue]]

Outcome: replaced vague UAT-UK language with specific TMUA requirements for checked mathematics-related courses.

Contradictions: resolved generic admissions-test wording.

## [2026-04-29] ingest | TMUA and MAT past-paper archives

Sources:

- [[wiki/sources/TMUA Preparation Materials]]
- [[wiki/sources/Oxford MAT Past Papers]]

Created:

- [[raw/articles/TMUA Preparation Materials]]
- [[raw/articles/Oxford MAT Past Papers]]
- [[raw/assets/admissions-tests/TMUA-download-manifest.tsv]]
- [[raw/assets/admissions-tests/MAT-download-manifest.tsv]]
- [[raw/assets/admissions-tests/TMUA-download-manifest.tsv|TMUA download manifest]]
- [[raw/assets/admissions-tests/MAT-download-manifest.tsv|MAT download manifest]]
- [[wiki/sources/TMUA Preparation Materials]]
- [[wiki/sources/Oxford MAT Past Papers]]
- [[wiki/concepts/MAT]]
- [[wiki/entities/Oxford Mathematical Institute]]
- [[wiki/maps/Admissions Test Materials Map]]

Downloaded:

- 45 TMUA PDFs from UAT-UK.
- 67 MAT PDFs from Oxford Mathematical Institute.

Updated:

- [[index]]
- [[wiki/overview]]
- [[wiki/concepts/TMUA]]
- [[wiki/concepts/Admissions Tests]]
- [[wiki/concepts/Mathematics Study]]
- [[wiki/entities/UAT-UK]]
- [[wiki/maps/Home Map]]
- [[wiki/maps/Source Map]]
- [[wiki/maps/Concept Map]]
- [[maintenance/source-queue]]

Outcome: official TMUA and historical MAT practice materials are stored locally and indexed.

Contradictions: MAT is historical for 2027 entry; TMUA is current.

## [2026-04-29] lint | Add Obsidian links

Updated:

- [[index]]
- [[wiki/overview]]
- [[wiki/maps/Home Map]]
- [[wiki/maps/Source Map]]
- [[wiki/maps/Concept Map]]
- [[wiki/maps/Admissions Test Materials Map]]
- [[wiki/timelines/2027 Entry Oxford Application Timeline]]
- [[wiki/questions/What Is the 2027 Entry Oxford Application Timeline]]
- [[wiki/concepts/Admissions Tests]]
- [[wiki/concepts/Application Materials]]
- [[wiki/concepts/Application Process]]
- [[wiki/concepts/Course-Specific Requirements]]
- [[wiki/concepts/MAT]]
- [[wiki/concepts/Mathematics Study]]
- [[wiki/concepts/Oxford Interviews]]
- [[wiki/concepts/Oxford Undergraduate Mathematics Applications]]
- [[wiki/concepts/TMUA]]
- [[wiki/concepts/UCAS Application]]
- [[wiki/concepts/Written Work]]
- [[wiki/entities/Oxford Mathematical Institute]]
- [[wiki/entities/UAT-UK]]
- [[wiki/entities/University of Oxford]]
- [[wiki/sources/Introduction]]
- [[wiki/sources/Oxford Admissions Requirements]]
- [[wiki/sources/Oxford Admissions Tests 2027 Entry]]
- [[wiki/sources/Oxford Admissions Timeline 2027 Entry]]
- [[wiki/sources/Oxford Applying]]
- [[wiki/sources/Oxford Guide for Applicants]]
- [[wiki/sources/Oxford MAT Past Papers]]
- [[wiki/sources/Oxford Mathematics Course Page]]
- [[wiki/sources/Oxford Mathematics and Computer Science Course Page]]
- [[wiki/sources/Oxford Mathematics and Philosophy Course Page]]
- [[wiki/sources/TMUA Preparation Materials]]
- [[maintenance/source-queue]]

Created:

- [[maintenance/lint-reports/2026-04-29 Link Maintenance Report]]

Outcome:

- Added more Obsidian links across the Vault's maintained wiki layer.
- Checked 713 active links.
- Found 0 broken active links.

Contradictions: none.

## [2026-04-29] update | Expand README for users

Updated:

- [[README]]

Outcome:

- Rewrote the README as a user-facing introduction to the Vault.
- Clarified the current Oxford 2027 mathematics-application focus.
- Added reading entry points, directory roles, usage instructions, and maintenance principles.

Contradictions: none.

## [2026-04-29] update | Reorganize navigation for teachers and students

Created:

- [[wiki/maps/Teacher and Student Navigation Map]]
- [[wiki/maps/TMUA Practice Materials Map]]
- [[wiki/maps/MAT Practice Materials Map]]

Updated:

- [[README]]
- [[index]]
- [[wiki/overview]]
- [[wiki/maps/Home Map]]
- [[wiki/maps/Concept Map]]
- [[wiki/maps/Source Map]]
- [[wiki/maps/Admissions Test Materials Map]]
- [[log]]

Outcome: reduced duplicate flat navigation, split the large admissions-test materials page into clearer TMUA and MAT child maps, and made the Vault easier to browse by student or teacher task.

Contradictions: none.

## [2026-04-29] create | Draft bilingual MAT/TMUA mathematics textbook

Created:

- [[raw/books/MAT-TMUA-Mathematics-Textbook-EN]]
- [[raw/books/MAT-TMUA-Mathematics-Textbook-ZH]]

Updated:

- [[index]]
- [[log]]

Outcome: added paired English and Chinese Markdown textbook drafts covering algebra, functions, coordinate geometry, sequences, trigonometry, calculus, counting, probability, number theory, proof, logic, and discrete reasoning for MAT/TMUA preparation. Examples are original training versions labelled by historical paper families, with official wording left in the archived PDFs.

Contradictions: none.

## [2026-04-29] create | Build MAT/TMUA knowledge-point network

Created:

- [[wiki/maps/MAT TMUA Knowledge Network]]
- [[wiki/concepts/mat-tmua/algebra/Factorisation]]
- [[wiki/concepts/mat-tmua/algebra/Quadratics]]
- [[wiki/concepts/mat-tmua/algebra/Equations and Inequalities]]
- [[wiki/concepts/mat-tmua/algebra/Logarithms and Powers]]
- [[wiki/concepts/mat-tmua/functions/Function Language]]
- [[wiki/concepts/mat-tmua/functions/Graph Transformations]]
- [[wiki/concepts/mat-tmua/geometry/Coordinate Geometry]]
- [[wiki/concepts/mat-tmua/geometry/Pythagoras and Distance]]
- [[wiki/concepts/mat-tmua/geometry/Circle Geometry]]
- [[wiki/concepts/mat-tmua/geometry/Trigonometry]]
- [[wiki/concepts/mat-tmua/geometry/Vectors]]
- [[wiki/concepts/mat-tmua/calculus/Differentiation]]
- [[wiki/concepts/mat-tmua/calculus/Integration]]
- [[wiki/concepts/mat-tmua/calculus/Sequences and Series]]
- [[wiki/concepts/mat-tmua/discrete/Combinations and Binomial Counting]]
- [[wiki/concepts/mat-tmua/probability/Probability]]
- [[wiki/concepts/mat-tmua/discrete/Modular Arithmetic]]
- [[wiki/concepts/mat-tmua/discrete/Invariants and Recursion]]
- [[wiki/concepts/mat-tmua/reasoning/Necessary and Sufficient Conditions]]
- [[wiki/concepts/mat-tmua/reasoning/Proof Methods]]
- [[wiki/concepts/mat-tmua/reasoning/Sets and Quantifiers]]

Updated:

- [[index]]
- [[wiki/maps/Concept Map]]
- [[log]]

Outcome: replaced the textbook-first approach with an Obsidian-native network of linked knowledge-point pages. Each page explains the concept deeply, links to related concepts, and records where the concept appears in the MAT/TMUA archive without duplicating official question text.

Contradictions: none.

## [2026-04-29] update | Surface MAT/TMUA knowledge network in navigation

Updated:

- [[README]]
- [[wiki/maps/Home Map]]
- [[wiki/maps/Teacher and Student Navigation Map]]
- [[wiki/maps/MAT TMUA Knowledge Network]]
- [[log]]

Outcome: moved the visible entry point to [[wiki/maps/MAT TMUA Knowledge Network]] and added links from the main reading/navigation pages so the new knowledge-point network is easier to find in Obsidian.

Contradictions: none.

## [2026-04-29] create | Add MAT/TMUA learning sequence

Created:

- [[wiki/maps/MAT TMUA Learning Sequence]]

Updated:

- [[README]]
- [[index]]
- [[wiki/maps/Home Map]]
- [[wiki/maps/Teacher and Student Navigation Map]]
- [[wiki/maps/Concept Map]]
- [[wiki/maps/MAT TMUA Knowledge Network]]
- [[log]]

Outcome: added a recommended learning order for students building the MAT/TMUA knowledge system from weak or incomplete foundations. The route moves from mathematical language to algebra, functions, geometry, calculus, counting/probability, discrete structure, proof, and then integrated paper practice.

Contradictions: none.

## [2026-04-29] update | Add MAT/TMUA learning instructions to README

Updated:

- [[README]]
- [[log]]

Outcome: added a practical guide explaining how students and teachers should use the MAT/TMUA learning sequence, knowledge network, concept pages, and past-paper maps as a learning workflow.

Contradictions: none.

## [2026-04-30] lint | Fix Markdown table alias pipes and schedule hygiene audit

Created:

- [[maintenance/lint-reports/2026-04-30 Markdown Table Hygiene Report]]

Updated:

- [[wiki/maps/TMUA Practice Materials Map]]
- [[wiki/maps/MAT Practice Materials Map]]
- [[wiki/maps/Teacher and Student Navigation Map]]
- [[wiki/timelines/2027 Entry Oxford Application Timeline]]
- [[wiki/questions/What Is the 2027 Entry Oxford Application Timeline]]
- [[log]]

Outcome: fixed malformed Markdown tables caused by unescaped Obsidian link alias pipes inside table cells. Created recurring automation `vault-markdown-hygiene-audit` to audit and safely fix Markdown/Obsidian hygiene issues every 12 hours.

Contradictions: none.

## [2026-04-30] lint | Vault markdown hygiene audit (automation)

Created:

- [[maintenance/lint-reports/2026-04-30 Wiki Lint Report]]
- [[wiki/questions/index]]
- [[wiki/syntheses/index]]

Updated:

- [[README]]
- [[index]]
- [[wiki/maps/TMUA Practice Materials Map]]
- [[wiki/maps/MAT Practice Materials Map]]
- [[wiki/maps/Admissions Test Materials Map]]
- [[wiki/maps/MAT TMUA Knowledge Network]]
- [[wiki/concepts/TMUA]]
- [[wiki/sources/TMUA Preparation Materials]]
- [[wiki/sources/Oxford MAT Past Papers]]
- [[log]]

Outcome: fixed broken Obsidian wikilinks caused by linking to folders and added durable index pages for `wiki/questions/` and `wiki/syntheses/`, with navigation links from [[index]] and [[README]].

Contradictions: none.

## [2026-04-30] update | Convert practice-material tables to list indexes

Updated:

- [[wiki/maps/TMUA Practice Materials Map]]
- [[wiki/maps/MAT Practice Materials Map]]
- [[log]]

Outcome: converted past-paper material indexes from Markdown tables to year-by-year lists so Obsidian link aliases can use normal alias syntax without table pipe escaping. Removed duplicate manifest links in both maps.

Contradictions: none.

## [2026-04-30] lint | Standardize math formatting for Obsidian rendering

Created:

- [[maintenance/lint-reports/2026-04-30 MathJax Formatting Report]]

Updated:

- [[raw/books/MAT-TMUA-Mathematics-Textbook-EN]]
- [[raw/books/MAT-TMUA-Mathematics-Textbook-ZH]]
- [[wiki/maps/MAT TMUA Learning Sequence]]
- MAT/TMUA knowledge pages under `wiki/concepts/mat-tmua/`
- [[log]]

Outcome: converted legacy LaTeX math delimiters to Obsidian-friendly MathJax delimiters: inline formulas now use dollar-delimited math and display formulas use double-dollar display blocks. Updated recurring automation `vault-markdown-hygiene-audit` to keep checking math formatting every 12 hours.

Contradictions: none.

## [2026-05-01] lint | Vault markdown hygiene audit (automation)

Created:

- [[maintenance/lint-reports/2026-05-01 Wiki Lint Report]]

Updated:

- [[log]]

Outcome: audited 71 editable Markdown files across `wiki/`, `maintenance/`, `README.md`, `index.md`, `log.md`, and `AGENTS.md`. Confirmed 0 broken live Obsidian links, 0 missing wiki frontmatter files, 0 table column-count inconsistencies, 0 legacy math delimiters in editable scope, and no missing navigation links for recent wiki index pages.

Contradictions: none.

## [2026-05-02] lint | Vault markdown hygiene audit (automation)

Created:

- [[maintenance/lint-reports/2026-05-02 Wiki Lint Report]]

Updated:

- [[log]]

Outcome: audited 72 editable Markdown files across `wiki/`, `maintenance/`, `README.md`, `index.md`, `log.md`, and `AGENTS.md`. Confirmed 0 broken live Obsidian links, 0 missing wiki frontmatter files, 0 table column-count inconsistencies, 0 unescaped wikilink alias pipes inside tables, 0 legacy math delimiters in editable scope, and no missing navigation links for recently modified wiki pages.

Contradictions: none.

## [2026-05-02] lint | Vault markdown hygiene audit (automation) - fixes applied

Fixed table parsing issues by removing aliased wikilinks inside Markdown tables (Obsidian alias pipes can be interpreted as table column separators).

Created:

- [[maintenance/lint-reports/2026-05-02 Wiki Lint Report]]

Updated:

- [[wiki/maps/Teacher and Student Navigation Map]]
- [[wiki/questions/What Is the 2027 Entry Oxford Application Timeline]]
- [[wiki/timelines/2027 Entry Oxford Application Timeline]]
- [[AGENTS]]
- [[log]]

Remaining: folder-target wikilinks exist in `raw/books/*.md` (left unchanged by policy).

Contradictions: none.

## [2026-05-03] lint | Vault markdown hygiene audit (automation)

Created:

- [[maintenance/lint-reports/2026-05-03 Wiki Lint Report]]

Updated:

- [[log]]

Outcome: audited 73 editable Markdown files across `wiki/`, `maintenance/`, `outputs/`, `inbox/`, plus `README.md`, `index.md`, `log.md`, and `AGENTS.md`. Confirmed 0 broken live Obsidian links, 0 missing wiki frontmatter files, 0 table column-count inconsistencies, 0 unescaped wikilink alias pipes inside tables, 0 legacy math delimiters in editable scope, and `log.md` chronology is append-only.

Contradictions: none.

## [2026-05-04] lint | Vault markdown hygiene audit (automation)

Created:

- [[maintenance/lint-reports/2026-05-04 Wiki Lint Report]]

Updated:

- [[log]]

Outcome: audited 74 editable Markdown files across `wiki/`, `maintenance/`, `outputs/`, `inbox/`, plus `README.md`, `index.md`, `log.md`, and `AGENTS.md`. Confirmed 0 broken live Obsidian links, 0 missing wiki frontmatter files, 0 malformed Markdown tables (including alias-pipe splits), 0 legacy math delimiters in editable scope, and `log.md` chronology remains append-only ordered.

Contradictions: none.

## [2026-05-05] lint | Vault markdown hygiene audit (automation)

Created:

- [[maintenance/lint-reports/2026-05-05 Wiki Lint Report]]

Updated:

- [[log]]

Outcome: audited 75 editable Markdown files across `wiki/`, `maintenance/`, `outputs/`, `inbox/`, plus `README.md`, `index.md`, `log.md`, and `AGENTS.md`. Confirmed 0 broken live Obsidian links, 0 missing wiki frontmatter files, 0 malformed Markdown tables (including alias-pipe splits), 0 legacy math delimiters in editable scope, and `log.md` chronology remains append-only ordered.

Contradictions: none.

## [2026-05-08] scope | Expanded Vault to Oxford TMUA computer science routes

Created:

- [[raw/articles/Oxford Computer Science Course Page]]
- [[raw/articles/Oxford Computer Science and Philosophy Course Page]]
- [[raw/articles/Oxford Mathematical Institute TMUA]]
- [[wiki/sources/Oxford Computer Science Course Page]]
- [[wiki/sources/Oxford Computer Science and Philosophy Course Page]]
- [[wiki/sources/Oxford Mathematical Institute TMUA]]
- [[wiki/comparisons/Oxford TMUA Course Requirements Comparison]]
- [[wiki/comparisons/index]]

Updated:

- [[README]]
- [[index]]
- [[wiki/overview]]
- [[wiki/concepts/Oxford Undergraduate Mathematics Applications]]
- [[wiki/concepts/Course-Specific Requirements]]
- [[wiki/concepts/TMUA]]
- [[wiki/concepts/Admissions Tests]]
- [[wiki/concepts/Application Process]]
- [[wiki/concepts/Application Materials]]
- [[wiki/concepts/Mathematics Study]]
- [[wiki/concepts/Oxford Interviews]]
- [[wiki/concepts/Written Work]]
- [[wiki/concepts/UCAS Application]]
- [[wiki/entities/Oxford Mathematical Institute]]
- [[wiki/entities/UAT-UK]]
- [[wiki/timelines/2027 Entry Oxford Application Timeline]]
- [[wiki/questions/What Is the 2027 Entry Oxford Application Timeline]]
- [[wiki/maps/Home Map]]
- [[wiki/maps/Teacher and Student Navigation Map]]
- [[wiki/maps/Concept Map]]
- [[wiki/maps/Source Map]]
- [[wiki/maps/Admissions Test Materials Map]]
- [[wiki/maps/MAT TMUA Knowledge Network]]
- [[wiki/sources/Oxford Admissions Tests 2027 Entry]]
- [[wiki/sources/Oxford Admissions Requirements]]
- [[wiki/sources/Oxford Mathematics Course Page]]
- [[wiki/sources/Oxford Mathematics and Computer Science Course Page]]
- [[wiki/sources/Oxford Mathematics and Philosophy Course Page]]
- [[wiki/sources/Introduction]]
- [[wiki/sources/Oxford Applying]]
- [[wiki/sources/Oxford Guide for Applicants]]
- [[maintenance/source-queue]]
- [[log]]

Outcome: resolved the previous scope question by including Computer Science and Computer Science and Philosophy in the maintained Vault scope because official Oxford sources confirm both require [[wiki/concepts/TMUA|TMUA]] and no written work. Added a comparison page for all checked [[wiki/concepts/TMUA|TMUA]] routes and refreshed core application, timeline, source, and navigation pages.

Contradictions: one timing-source tension recorded on [[wiki/sources/Oxford Computer Science Course Page]]: the Computer Science course page still has a less specific statement that test dates will be announced in April 2026, while more specific Oxford [[wiki/concepts/TMUA|TMUA]] sources give the October 2026 dates and booking window. Status: resolved for the test requirement; use dated [[wiki/concepts/TMUA|TMUA]] sources for schedule.

## [2026-05-08] update | Refresh TMUA facts and build practice system

Created:

- [[wiki/syntheses/2027 Entry Oxford TMUA Fact Baseline]]
- [[wiki/maps/TMUA MAT Practice Sequence]]

Updated:

- [[README]]
- [[index]]
- [[wiki/overview]]
- [[wiki/timelines/2027 Entry Oxford Application Timeline]]
- [[wiki/questions/What Is the 2027 Entry Oxford Application Timeline]]
- [[wiki/concepts/TMUA]]
- [[wiki/concepts/MAT]]
- [[wiki/concepts/Admissions Tests]]
- [[wiki/concepts/Application Process]]
- [[wiki/concepts/Mathematics Study]]
- All MAT/TMUA knowledge pages under `wiki/concepts/mat-tmua/`
- [[wiki/maps/Home Map]]
- [[wiki/maps/Teacher and Student Navigation Map]]
- [[wiki/maps/Concept Map]]
- [[wiki/maps/Source Map]]
- [[wiki/maps/Admissions Test Materials Map]]
- [[wiki/maps/TMUA Practice Materials Map]]
- [[wiki/maps/MAT Practice Materials Map]]
- [[wiki/maps/MAT TMUA Learning Sequence]]
- [[wiki/maps/MAT TMUA Knowledge Network]]
- [[wiki/syntheses/index]]
- [[wiki/sources/Oxford Admissions Timeline 2027 Entry]]
- [[wiki/sources/Oxford Mathematical Institute TMUA]]
- [[wiki/sources/TMUA Preparation Materials]]
- [[wiki/sources/Oxford MAT Past Papers]]
- [[maintenance/source-queue]]
- [[log]]

Outcome: refreshed high-volatility 2027 entry facts against official Oxford and UAT-UK sources, created a fact-baseline synthesis for dates/test format/source hierarchy, created a May-October [[wiki/concepts/TMUA|TMUA]]/[[wiki/concepts/MAT|MAT]] practice sequence, and upgraded all existing MAT/TMUA concept pages with exam signals, common traps, and practice bridges.

Contradictions: no new contradictions. Existing Computer Science course-page timing-source tension remains documented in [[wiki/sources/Oxford Computer Science Course Page]] and [[wiki/syntheses/2027 Entry Oxford TMUA Fact Baseline]].

## [2026-05-08] query | Explain how to use the Vault

Created:

- [[wiki/questions/How To Use This Vault]]

Updated:

- [[index]]
- [[wiki/questions/index]]
- [[log]]

Outcome: answered the reusable user question about how to use the Vault and filed it as a Chinese question page. The guide points students and teachers to the existing navigation, timeline, TMUA, practice-sequence, knowledge-network, and source-verification pages.

Contradictions: none.

## [2026-05-08] synthesis | Create Euclidean-style Chapter 01 MAT/TMUA lecture

Created:

- [[wiki/syntheses/MAT TMUA Chapter 01 Mathematical Language and Proof Reasoning Lecture]]

Updated:

- [[index]]
- [[wiki/syntheses/index]]
- [[wiki/maps/MAT TMUA Knowledge Network]]
- [[wiki/maps/MAT TMUA Learning Sequence]]
- [[wiki/concepts/mat-tmua/reasoning/Sets and Quantifiers]]
- [[wiki/concepts/mat-tmua/reasoning/Necessary and Sufficient Conditions]]
- [[wiki/concepts/mat-tmua/reasoning/Proof Methods]]
- [[log]]

Outcome: created the first course-lecture page for the MAT/TMUA knowledge system. The chapter follows an Elements-style structure: working axioms for mathematical language, derived theorems for quantifiers/conditions/proof methods, and worked problems that train the theorem layer.

Contradictions: none. Note: the lecture uses "axiom" as a teaching-layer working rule, not as a formal replacement for set theory or mathematical logic.

## [2026-05-08] update | Add bilingual terminology requirement to lecture workflow

Updated:

- [[wiki/syntheses/MAT TMUA Chapter 01 Mathematical Language and Proof Reasoning Lecture]]
- [[AGENTS]]
- [[log]]

Outcome: appended a Chinese-English terminology table to the Chapter 01 lecture and added a standing rule that future course lecture notes must end with bilingual terminology tables in both the English canonical Vault and the Chinese mirror.

Contradictions: none.

## [2026-05-08] schema-change | Set English-canonical Vault language rule

Updated:

- [[AGENTS]]
- [[log]]

Outcome: clarified that this Vault is the English canonical Vault. Future agent-created maintained content in this Vault should be English, while the Simplified Chinese version belongs in the Chinese mirror Vault at the corresponding relative path.

Contradictions: none.

## [2026-05-08] schema-change | Require past-paper examples in exam explanations

Updated:

- [[AGENTS]]
- [[wiki/questions/How To Understand Quantifiers]]
- [[log]]

Outcome: recorded the user's teaching preference that exam-oriented knowledge explanations must include concrete past-paper examples when available. Expanded the quantifier explanation with an inspected TMUA 2023 Paper 2 Question 3 example showing how a universal claim becomes a counterexample search.

Contradictions: none.

## [2026-05-08] maintenance | Convert Chinese content in English Vault back to English

Renamed:

- [[outputs/exports/MAT TMUA Knowledge Outline]]
- [[wiki/questions/How To Use This Vault]]
- [[wiki/questions/How To Understand Quantifiers]]

Updated:

- [[AGENTS]]
- [[README]]
- [[index]]
- [[log]]
- [[raw/books/MAT-TMUA-Mathematics-Textbook-ZH]]
- [[wiki/concepts/mat-tmua/reasoning/Sets and Quantifiers]]
- [[wiki/maps/MAT TMUA Knowledge Outline]]
- [[wiki/questions/index]]
- [[wiki/syntheses/index]]
- [[wiki/syntheses/MAT TMUA Chapter 01 Mathematical Language and Proof Reasoning Lecture]]

Outcome: converted the existing Chinese-maintained pages and exports in the English canonical Vault back to English, including page filenames, titles, link aliases, index entries, the knowledge outline export, and the Chapter 01 lecture. The Chinese mirror keeps the corresponding Simplified Chinese content under the same English relative paths.

Contradictions: none.

## [2026-05-08] schema-change | Add clickable local source links for chat citations

Updated:

- [[AGENTS]]
- [[wiki/questions/How To Understand Quantifiers]]
- [[log]]

Outcome: recorded that chat answers should not rely only on Obsidian `[[raw/...]]` links for local PDFs or assets. Added absolute-path Markdown links to the TMUA 2023 Paper 2 example and worked answers so users can open the source directly from the app.

Contradictions: none.

## [2026-05-08] schema-change | Require per-pattern past-paper examples

Updated:

- [[AGENTS]]
- [[wiki/questions/How To Understand Quantifiers]]
- [[log]]

Outcome: tightened the exam-explanation rule: when a user asks how a knowledge point is tested, the answer should enumerate the major recurring question types and attach an inspected past-paper example to each type when available. Expanded the quantifier page with examples from TMUA 2023 Paper 2 Q3/Q11, TMUA 2022 Paper 2 Q9/Q10/Q13, TMUA 2019 Paper 2 Q3, and TMUA Early Specimen Paper 2 Q9.

Contradictions: none.

## [2026-05-08] query | Explain how quantifiers appear in exams

Updated:

- [[wiki/questions/How To Understand Quantifiers]]
- [[log]]

Outcome: expanded the reusable quantifier explanation with a student-facing section on common exam patterns: must/can wording, counterexamples, quantifier order, necessary/sufficient conditions, and set-language translations.

Contradictions: none.

## [2026-05-08] query | Explain quantifiers

Created:

- [[wiki/questions/How To Understand Quantifiers]]

Updated:

- [[wiki/concepts/mat-tmua/reasoning/Sets and Quantifiers]]
- [[wiki/questions/index]]
- [[index]]
- [[log]]

Outcome: answered the user's request for a student-friendly explanation of quantifiers and filed it as a reusable Chinese question page linked from the Sets and Quantifiers concept page.

Contradictions: none.

## [2026-05-08] output | Refine clean knowledge outline

Updated:

- [[outputs/exports/MAT TMUA Knowledge Outline]]
- [[wiki/maps/MAT TMUA Knowledge Outline]]
- [[log]]

Outcome: refined the MAT/TMUA knowledge outline by merging sparse sections, grouping proof with mathematical language, grouping counting/probability with discrete structure, and adding numeric labels for easier scanning in Obsidian.

Contradictions: none.

## [2026-05-08] output | Create clean knowledge outline export

Created:

- [[outputs/exports/MAT TMUA Knowledge Outline]]

Updated:

- [[log]]

Outcome: created a clean Markdown export containing only level-one and level-two headings for the MAT/TMUA knowledge outline, without frontmatter, links, or explanatory text.

Contradictions: none.

## [2026-05-08] query | Create MAT/TMUA knowledge outline

Created:

- [[wiki/maps/MAT TMUA Knowledge Outline]]

Updated:

- [[index]]
- [[log]]

Outcome: converted the existing [[wiki/maps/MAT TMUA Learning Sequence|MAT/TMUA learning sequence]] and [[wiki/maps/MAT TMUA Knowledge Network|knowledge network]] into a reusable heading-only outline of all maintained MAT/TMUA knowledge blocks and subtopics.

Contradictions: none.

## [2026-05-08] maintenance | Create Chinese mirror Vault

Created:

- `/Users/aptx4869/Documents/Obsidian/Obsidian Vault 中文`

Updated:

- [[AGENTS]]
- [[log]]

Outcome: added a standing bilingual mirror rule to [[AGENTS]] and created a same-structure Simplified Chinese mirror Vault. Future edits to this Vault should be synchronized to the Chinese mirror in the same relative paths.

Contradictions: none.

## [2026-05-09] query | Map set and logic question types

Created:

- [[wiki/questions/What Are the Set and Logic Question Types]]

Updated:

- [[index]]
- [[wiki/questions/index]]
- [[log]]

Outcome: created a reusable exam-pattern map for set and logic question types in the MAT/TMUA preparation scope, with inspected TMUA Paper 2 examples and direct PDF links for the main source families.

Contradictions: none.

## [2026-05-09] query | Introduce 03.1 Function Language

Created:

- [[wiki/questions/What Is Function Language]]

Updated:

- [[index]]
- [[wiki/questions/index]]
- [[wiki/concepts/mat-tmua/functions/Function Language]]
- [[log]]

Outcome: answered the reusable question about 03.1 Function Language, explaining functions as complete objects with rule, domain, range, graph, composition, and inverse behaviour. Inspected [[raw/assets/admissions-tests/TMUA/TMUA-2023-paper-1.pdf|TMUA 2023 Paper 1 Q11]] and its worked answers as the concrete exam example.

Contradictions: none.

## [2026-05-12] lint | Vault markdown hygiene audit (automation) - fixes applied

Created:

- [[maintenance/lint-reports/2026-05-12 Wiki Lint Report]]

Updated:

- [[wiki/questions/How To Understand Quantifiers]]
- [[wiki/questions/What Are the Set and Logic Question Types]]
- [[log]]

Outcome: fixed malformed Markdown tables caused by aliased wikilinks inside table cells, and restored `log.md` chronological ordering. Chinese mirror sync remains pending due to current sandbox write restrictions.

Contradictions: none.

## [2026-05-18] lint | Vault markdown hygiene audit (automation) - fixes applied

Created:

- [[maintenance/lint-reports/2026-05-18 Wiki Lint Report]]

Updated:

- [[log]]

Outcome: restored `log.md` chronological ordering after detecting a misplaced `2026-05-12` automation entry. Chinese mirror sync remains pending due to current sandbox write restrictions.

Contradictions: none.

## [2026-05-25] lint | Vault markdown hygiene audit (automation) - fixes applied

Created:

- [[wiki/concepts/RAG]]
- [[maintenance/lint-reports/2026-05-25 Wiki Lint Report]]

Updated:

- [[index]]
- [[log]]

Outcome: added a missing `wiki/concepts/RAG` concept page to resolve a broken link target referenced by `AGENTS.md`, and linked it from `index.md`. Chinese mirror sync remains pending due to current sandbox write restrictions.

Contradictions: none.

## [2026-05-27] query | latest public TMUA paper

Created:

- [[wiki/questions/What Is the Latest Public TMUA Paper]]

Updated:

- [[index]]
- [[wiki/questions/index]]
- [[log]]

Outcome: answered and filed the reusable lookup for the latest publicly released official [[wiki/concepts/TMUA|TMUA]] papers. As of 2026-05-27, the official UAT-UK preparation archive and local map point to TMUA 2023 as the latest public paper set, with Paper 1, Paper 2, answer key, and worked answers.

Contradictions: none.

## [2026-06-30] query | sets and logic study plan

Created:

- [[wiki/questions/How Should I Study Sets and Logic for TMUA]]

Updated:

- [[index]]
- [[wiki/questions/index]]
- [[wiki/concepts/mat-tmua/reasoning/Sets and Quantifiers]]
- [[log]]

Outcome: created a seven-day, 60–90-minute-per-day learning plan that moves from set notation and operations to quantifiers, counterexamples, necessary and sufficient conditions, proof critique, and timed TMUA Paper 2 practice. Each major exam pattern includes an inspected local-paper example where one is catalogued, and the pure-notation gap is stated explicitly. The equivalent Simplified Chinese page and navigation updates were synchronized to the Chinese mirror.

Contradictions: none.

## [2026-06-30] workflow-change | default study plans are self-paced module maps

Updated:

- [[AGENTS]]
- [[wiki/questions/How Should I Study Sets and Logic for TMUA]]
- [[index]]
- [[log]]

Outcome: added a persistent rule that study-plan requests should default to ordered knowledge modules and prerequisite relationships, without days, weeks, session lengths, deadlines, or a fixed pace unless the user explicitly requests scheduling. Revised the sets-and-logic plan from a seven-day schedule into a self-paced module sequence and synchronized the equivalent Simplified Chinese changes.

Contradictions: none.
