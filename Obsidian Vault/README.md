# LLM Wiki Vault

This is a personal knowledge base managed with Obsidian and maintained long-term by an LLM.

It is not just a regular folder, nor is it simply dumping materials in for later searching. The goal of this Vault is to continuously organize materials into a Markdown wiki that accumulates, updates, and links together. Every time valuable material is added, the LLM reads it, summarizes it, extracts concepts, updates related pages, and integrates the new understanding into the existing knowledge structure.

## Current Focus

This Vault currently serves a clear goal: to help students preparing for the 2027 entry Oxford undergraduate joint honours programs in Mathematics, Computer Science, and related fields that require the TMUA.

Key areas include:

- Application process and key dates
- Application components such as UCAS, materials, interviews, and entrance exams
- Mathematics study and preparation pathways
- Current TMUA exam information
- MAT historical past papers and practice value
- Adjacent application requirements for Computer Science / Computer Science and Philosophy
- Continuous tracking and integration of Oxford official website information

## How to Read

It is recommended not to start by browsing the folders. Instead, navigate by identity and task:

- [[wiki/maps/Home Map]]: Shortest entry point.
- [[wiki/maps/Teacher and Student Navigation Map]]: Task navigation for teachers and students.
- [[index]]: Full vault directory.
- [[wiki/overview]]: Current overview.

Common lookup paths:

- Students checking dates: [[wiki/timelines/2027 Entry Oxford Application Timeline]]
- Students comparing course requirements: [[wiki/comparisons/Oxford TMUA Course Requirements Comparison]]
- Students arranging past paper practice: [[wiki/maps/TMUA MAT Practice Sequence]]
- Students looking for TMUA practice: [[wiki/maps/TMUA Practice Materials Map]]
- Students looking for MAT old papers: [[wiki/maps/MAT Practice Materials Map]]
- Students/Teachers studying MAT and TMUA by knowledge point: [[wiki/maps/MAT TMUA Knowledge Network]]
- Students/Teachers viewing recommended study order: [[wiki/maps/MAT TMUA Learning Sequence]]
- Teachers verifying sources: [[wiki/maps/Source Map]]
- Teachers viewing knowledge structure: [[wiki/maps/Concept Map]]
- Teachers confirming the latest factual baseline: [[wiki/syntheses/2027 Entry Oxford TMUA Fact Baseline]]

## How to Use It for MAT/TMUA Study

This Vault is not designed for "drilling through question books," but rather for a "Knowledge Network + Past Paper Evidence + Study Roadmap" approach. We recommend using it as follows:

### Student Path

1. First, open [[wiki/maps/MAT TMUA Learning Sequence]].
   - This page tells you the study order: first learn mathematical language, then algebra, functions, geometry, calculus, counting probability, discrete structures, and proof reasoning, finally moving to comprehensive past papers.
   - Do not randomly work through past papers at the beginning. The difficulty in MAT/TMUA often lies not in a specific formula, but in whether you can understand the logical structure of the problem.

2. When reaching a stage, open the corresponding knowledge point page.
   - For example, when studying algebra, read [[wiki/concepts/mat-tmua/algebra/Factorisation]], [[wiki/concepts/mat-tmua/algebra/Quadratics]], and [[wiki/concepts/mat-tmua/algebra/Equations and Inequalities]] in sequence.
   - Each knowledge point page contains: definitions, deep understanding, related knowledge points, and where it appears in past papers.

3. When reading a knowledge point, do not just memorize formulas.
   - First, look at *why* this knowledge point is important.
   - Then, see which other knowledge points it connects to.
   - Finally, check "Past-Paper Appearances" to find the relevant questions in the corresponding PDFs.

4. When doing problems, use two past paper maps:
   - Current exam practice: [[wiki/maps/TMUA Practice Materials Map]]
   - Historical deep practice: [[wiki/maps/MAT Practice Materials Map]]

5. After completing a problem or set of problems, return to the knowledge point page for review.
   - Which structure did I miss?
   - Was it a formula I didn't know, or did I misread the question?
   - Which knowledge point does this question correspond to?
   - What other pages is this knowledge point connected to?

6. After completing a full paper, write a three-line summary.
   - Structures missed:
   - Knowledge points not familiar:
   - Pages to review next time:

### Teacher Path

1. First, use [[wiki/maps/MAT TMUA Learning Sequence]] to plan the teaching sequence.
2. Use [[wiki/maps/MAT TMUA Knowledge Network]] to view the inclusion, prerequisite, and linkage relationships between knowledge points.
3. Each lesson should revolve around one or a set of knowledge points, rather than a set of papers.
4. Use the "Past-Paper Appearances" on the knowledge point page to find corresponding past papers.
5. Use [[wiki/maps/TMUA MAT Practice Sequence]] to arrange diagnostics, topical remediation, timed papers, and deep MAT questions.
6. After class, fill in common student errors on the corresponding knowledge point page, or ask the LLM to organize them into new [[wiki/questions/index|wiki/questions]] or [[wiki/syntheses/index|wiki/syntheses]] pages.

### One Learning Cycle

```text
Study Order Page
→ Knowledge Point Page
→ Related Knowledge Points
→ Corresponding Past Paper PDF
→ Practice Problems
→ Review/Reflection
→ Return to Knowledge Point Page for Deeper Understanding
```

If you don't know what to study next, return to [[wiki/maps/MAT TMUA Learning Sequence]]. If you know where the mistake was, return to the corresponding knowledge point page. This back-and-forth jumping is how the Obsidian knowledge network is used.

## Directory Division

- `raw/` stores raw materials and serves as the source of truth. The LLM should not modify this unless explicitly instructed.
- `wiki/` stores organized knowledge, including source pages, concept pages, entity pages, timelines, question pages, and maps.
- `maintenance/` stores maintenance records, such as broken links, missing pages, orphaned pages, and lint reports.
- `outputs/` stores finished products exported later, such as reports, charts, and slides.
- `AGENTS.md` is the operational guideline for the LLM maintaining this Vault.

## Wiki Subdirectory Logic

- `wiki/maps/` is the entry and navigation point, suitable for quick lookups.
- `wiki/concepts/` contains reusable knowledge points, such as TMUA, MAT, and application processes.
- `wiki/sources/` contains source notes, used to verify official websites and raw materials.
- `wiki/timelines/` holds timelines.
- `wiki/questions/` holds reusable Q&A.
- `wiki/comparisons/` holds cross-references between courses, requirements, and preparation paths.
- `wiki/entities/` holds institutions and organizations.

Prioritize entering via `wiki/maps/`, then jumping to specific concepts, timelines, or source pages.

## Usage Method

If you want to add new material, place the file in the appropriate folder under `raw/`, for example:

- `raw/articles/`
- `raw/papers/`
- `raw/books/`
- `raw/transcripts/`
- `raw/images/`
- `raw/datasets/`
- `raw/assets/`

Then tell the LLM:

```text
Ingest raw/articles/example.md into the wiki.
```

Or:

```text
Please organize this material into my Vault.
```

The LLM should first read [[AGENTS]], and then update `wiki/`, `index.md`, the map pages, and `log.md` according to the rules.

## Maintenance Principles

The value of this Vault comes from continuous maintenance, not from one-time summarization.

- New materials must enter the existing structure, not become isolated notes.
- Important concepts must have dedicated pages and be linked using `[[...]]`.
- When conflicts between old and new information are found, record the contradiction instead of silently overwriting.
- Every meaningful organization must update [[log]].
- Do not draw conclusions based on memory; confirm content from the official website or raw materials.
