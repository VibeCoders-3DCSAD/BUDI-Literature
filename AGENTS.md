# BUDI-Literature — Agent Guide

**Thesis**: Development of BUDGIE: A Personal Financial Management App Using SARIMA to Improve Financial Planning. The project was named BUDI, then TAYA; Topical Outline V4 (09.26) and Chapter 2 V3 (09.26) use **BUDGIE**.
**Group 4, III-DCSAD, University of Makati**

---

## Repository Role

This is the **self-contained RRL corpus and matrix generator** for the BUDI thesis. It contains:
- Curated paper corpus (markdown conversions + authored extraction notes)
- The bibliographic authority for that corpus (`metadata.json`)
- PDF fetch and conversion pipeline
- The module taxonomy that organises the corpus (`config/taxonomy.yaml`)
- A generated review matrix and long evidence tables, plus authored per-paper notes and synthesis (`reviews/`)

It does **not** contain thesis documents, application code, or ML model implementations — those live in **BUDI-Base** (documentation) and **BUDI-App** / **BUDI-ML** (code) respectively.

**The official paper set** is the reference list in the Drive (mirrored at
`Base/references/references.md`) plus any paper a task file in `In/` adds. The
corpus is scoped to that set: do not add papers outside it, and do not prune a
paper that the list cites.

**There is no scoring pipeline.** Relevance scores, tiers, embeddings, and a corpus manifest were removed on 2026-09-30. A paper's outline modules are assigned during extraction, and coverage is a count of those assignments. Do not reintroduce a scoring stage.

---

## Coding Standards

| Standard | Location |
|----------|----------|
| RRL naming conventions | `docs/standards/rrl-naming-conventions.md` |
| RRL processing workflow | `docs/standards/rrl-workflow.md` |
| RRL note format | `docs/standards/note-format.md` |
| Review layout and matrix columns | `docs/standards/review-layout.md` |
| Documentation formatting | `docs/standards/documentation-format.md` |

Enforcement: Follow the naming conventions for all paper files. Use the note schema for all extractions. The design rule is **edits go in `config/` and the notes, never in `scripts/build_matrix.py`**.

---

## Top-Level Directory Layout

```
BUDI-Literature/
  AGENTS.md              # This file
  INDEX.md               # Master navigation index
  README.md              # Project overview and quick start
  requirements.txt       # Python dependencies
  config/                # taxonomy.yaml — module namespace (single source of truth)
  scripts/               # fetch, convert, and matrix generation
  literature/            # Related literature: markdowns/ (year-first conversions), sources/ (PDFs)
  studies/               # Related studies: markdowns/, sources/
  reviews/               # Generated matrix, data/*.csv, validation.md; authored notes/, syntheses/
  docs/                  # Standards and documentation
  skills/                # Agent-facing extraction contracts
```

---

## Navigation

| Document | Purpose |
|----------|---------|
| `config/taxonomy.yaml` | The 19 module ids across the 5 Topical Outline V4 sections — the single source of truth for what modules exist |
| `docs/standards/rrl-workflow.md` | Full processing workflow (fetch → convert → extract → build → verify) |
| `docs/standards/note-format.md` | Schema for `reviews/notes/{stem}.md`, including `modules[]` and `module_rationale` |
| `docs/standards/review-layout.md` | The `reviews/` tree, matrix columns, tag namespace, validator rules |
| `docs/standards/rrl-naming-conventions.md` | File naming rules for the corpus |
| `docs/standards/documentation-format.md` | Shared documentation formatting rules |
| `literature/markdowns/metadata.json` | Bibliographic sidecar: verified titles, authors, venues, DOIs, and the stem → `source_pdf` / `conversion_md` binding |
| `reviews/literature-review-matrix.md` | **Generated** 15-column index over the whole corpus — never hand-edit |
| `reviews/data/themes.csv` | **Generated** per-module coverage tally — read before requesting new sources |
| `reviews/data/screening.csv` | **Generated** intake triage queue |
| `reviews/data/quotes.csv` | **Generated** one record per extracted quotation |
| `reviews/data/effects.csv` | **Generated** one record per statistical result |
| `reviews/summary-tables/related-literature.md` | **Generated** Chapter 2 table of contextual works |
| `reviews/summary-tables/related-studies.md` | **Generated** Chapter 2 table of primary studies |
| `reviews/validation.md` | **Generated** validation errors and informational gaps |
| `reviews/notes/{stem}.md` | **Authored** one extraction note per paper — the source of truth for everything but the bibliographic block. The builder writes a stub only for a paper that has none. |
| `reviews/syntheses/` | **Authored** cross-paper synthesis — nothing overwrites it |
| `scripts/build_summary_tables.py` | Builds the two Chapter 2 summary tables from `review_stream` |
| `skills/literature-review-summarizer.md` | Extraction contract for `reviews/notes/{stem}.md`, including the module assignment rules |
| `reviews/references-audit.md` | **Authored** corpus-versus-reference-list coverage: what is cited but unsourced, and the BSP label mapping |

`docs/OUTLINE-V4-COVERAGE_OLD.md` is the retired hand-maintained coverage view; `reviews/data/themes.csv` now generates the same figure from live assignments. The docs under `docs/standards/batch-*-algorithm-screening.md`, `docs/standards/bucket-bucket-triage.md`, `docs/standards/migration-workflow.md`, `docs/standards/summary-format_OLD.md`, and `docs/notes-to-improve-lrm.md` are **historical records** of completed work and of the retired JSON pipeline, not current specs.

---

## Corpus Structure

Every curated paper has up to three files:

| File | Location |
|------|----------|
| `{Author, Year}.pdf` | `literature/sources/` or `studies/sources/` (committed through Git LFS) |
| `{YYYY-Author}.md` | `literature/markdowns/` or `studies/markdowns/`, one per paper |
| `{stem}.md` | `reviews/notes/` — the authored extraction note |

The stem (`L--Cuevas-2023`) is the stable id and names the note. The PDF keeps the
author-and-year name; the conversion uses the year-first name specified in
`literature/INSTRUCTION.md`. The stem-to-file binding is recorded in the sidecar
— it is **not** derivable from the filenames.

Plus one corpus-wide file: `literature/markdowns/metadata.json`. The retired
`literature/markdowns/{stem}_summarized.json` files are gone; the note replaced them.

### File Prefix Convention

`L--` = local (Philippine), `I--` = international, `A--` = algorithm/system focus.
Full reference: `docs/standards/rrl-naming-conventions.md`

### Corpus Layout

Conversions are split by `review_stream`: contextual works live flat in
`literature/markdowns/` and primary studies in `studies/markdowns/`, one
`YYYY[-suffix]-Author[_&_Author2][_et_al].md` per paper. Do not reintroduce
per-intake subdirectories: `scripts/common.py` discovers both collections by
globbing `*/markdowns/*.md` and mapping each filename back to its stem through
`metadata.json`. A conversion the sidecar does not list is ignored. There are 73
active papers as of 2026-11-28 (21 literature, 52 studies).

Intake provenance is tracked in git history, not in the directory layout. The
earlier `batch-1..6` and `batch-7` conversion working files were flattened or
removed as superseded.

---

## Processing Pipeline

### 1. Fetch PDFs

```bash
# From a sibling directory:
python3 scripts/fetch_pdfs.py --source local --path ../BUDI-Base/archived-literature/papers/

# From a .zip archive:
python3 scripts/fetch_pdfs.py --source local --path /path/to/archives/

# From remote URL:
python3 scripts/fetch_pdfs.py --source remote --url https://example.com/papers.zip
```

### 2. Convert

```bash
python3 scripts/prepare_pdf.py literature/sources/ --page-aware
# Then rename the conversion year-first and move it into the matching collection:
mv literature/sources/{Author, Year}_marked.md literature/markdowns/YYYY-Author.md
mv literature/sources/{Author, Year}_marked.md studies/markdowns/YYYY-Author.md
# and add a metadata.json entry for the new stem (source_pdf, source_pdf_path, conversion_md)
```

### 3. Extract into a note

Use an AI agent to write `reviews/notes/{stem}.md` (note grammar:
`docs/standards/note-format.md`, extraction contract:
`skills/literature-review-summarizer.md`). The two fields that matter most are
frontmatter `modules[]` — the taxonomy ids this paper covers, each with a
`module_rationale` clause — and the per-result Statistical Evidence and Quotes
tables in the note body. The agent writes the whole file, so a generated stub is
replaced, never edited in place.

### 4. Build the review matrix

```bash
python3 scripts/build_matrix.py         # regenerate the matrix, data/*.csv, and validation.md
python3 scripts/build_matrix.py --check # validate only, exit 1 on any error
```

Inputs are `metadata.json`, every `reviews/notes/*.md`, and `config/taxonomy.yaml`.
A full build writes the matrix, the five `data/*.csv` tables, `validation.md`, and
a stub for each paper that has no note — it never overwrites a note that exists.

### 5. Verify and read coverage

```bash
python3 scripts/build_matrix.py --check
```

Gaps are informational; errors mean the corpus contradicts itself. To decide what
to source next, read `reviews/data/themes.csv` — a module with zero papers is a
gap in the corpus, not a reason to loosen an assignment.

---

## Script Reference

| Script | Purpose |
|--------|---------|
| `scripts/fetch_pdfs.py` | Fetch PDFs from local archive or remote source |
| `scripts/prepare_pdf.py` | Convert PDFs to Markdown with metadata and page-aware extraction |
| `scripts/count_pdf_pages.py` | List PDFs with page counts (optional filtering) |
| `scripts/check_dupe_pdfs.py` | Find duplicate PDFs by hash cascade |
| `scripts/build_matrix.py` | Build the generated matrix, long tables, and validation report, and write note stubs for papers that have no note |
| `scripts/common.py` | Shared helpers (corpus paths, text cleaning, frontmatter parsing) |

---

## Python Environment

A `.venv/` exists (gitignored). Install dependencies from the repository root:

```bash
source .venv/bin/activate
pip install -r requirements.txt
```

---

## Important Gotchas

- **PDFs are not committed.** Use `scripts/fetch_pdfs.py` to obtain them. The matrix build operates entirely on markdown conversions and notes — PDFs are only needed for conversion.
- **`reviews/notes/` and `reviews/syntheses/` are authored.** Never hand-edit the matrix, the CSVs, or `validation.md`: `scripts/build_matrix.py` overwrites them from `metadata.json`, the `reviews/notes/*.md` files, and `config/taxonomy.yaml`. The builder never overwrites a note you wrote; it writes a stub only for a paper that has no note. To change a value, fix the source and rebuild. Run `build_matrix.py --check` after any extraction; it exits 1 on an error.
- **A rename is cheap now, a module rename is not.** Corpus stems are keys in `metadata.json`; renaming one means editing the sidecar too. Renaming or removing a *module* id is worse: the ids live in every note's frontmatter `modules[]` and in the `Module` column of each `## Quotes` table, so the corpus keeps reporting the old namespace until the notes are retagged.
- **Stems name the first author, but source PDF filenames often do not.** Seven corpus stems were built from filenames and turned out to name a later author. Each was corrected on 2026-09-26 after reading page 1. Verify any stem against the PDF before citing it. `literature/markdowns/metadata.json` is the citation authority and records verification per entry (73 active entries as of 2026-11-28, all verified from page 1; the file wraps them under an `entries` key, so count there, not at the top level).
- **A paper that contradicts itself is not an extraction bug.** `A--Aldrees-2025` reports different headline figures in its abstract and its conclusion. Keep both rows with their locators in `## Statistical Evidence` and record the discrepancy in `## Limitations and Gaps`; the validator flags the conflict and deliberately does not choose.
- **Never score or rank a paper.** Assigning a module says where the paper sits in the outline, not how good it is. `high`/`medium`/`low` relevance, weights, and tiers were all retired with `config/modules.yaml`.
- **Batch structure is by intake run**, not by topic. Re-organize by topic when the topical outline is finalized.
- **`topic_tags`, `topic_relevance`, and `quotes[].theme` are retired.** They belonged to the old JSON summaries, which are gone; the note pipeline does not read them and no retired-vocabulary check remains. Do not write them.
