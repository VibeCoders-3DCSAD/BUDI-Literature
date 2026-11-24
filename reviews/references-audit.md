# References Audit

Audited 2026-11-24 against `Base/references/references.md` §A. 75 references are in
scope; 57 satisfy all five conditions and 18 do not.

Re-run the same day, after the Box, Yeo and BSP labels were reconciled across the
reference list and Appendix A, with the full matrix recomputed from the files. The
label work changed no condition. The re-run did correct one cell: He and Zhou (2022)
is never named in Chapter II, so condition 2 fails for it and the earlier count of 50
passing works was one too high.

Third pass, same day, after the fourteen drafted rows were pasted into Tables A.1 and
A.2. Condition 3 now passes for all 75, and the overall total rises from 49 to 55.
Six works moved to a full pass: Bhutta et al. (2023), Gaudreault and Branco (2024),
Lopez-Ledezma and Velarde (2025), Machfud and Martianto (2023), Mostajabdaveh et al.
(2025), and Peysakhovich and Sieradzki (2026). The other eight still fail a condition
they failed before, so the remaining 20 gaps are untouched by the appendix work.

Fourth pass, same day, after the Bangor and Hnatkowska notes were extracted from
their held PDFs. Both works now carry a `review_stream` and appear in the generated
tables, so condition 4 passes for 69 works and condition 5 for 63, and the total
rises from 55 to 57. The remaining 18 gaps are all sources, notes or categories for
works the corpus does not hold.

Each reference is the citing unit, not a file. A work passes only when it is listed,
discussed, tabulated, categorised, and held with a note.

## How each condition was checked

| # | Condition | Test |
| :-- | :--- | :--- |
| 1 | Present in the References list | Entry exists in `Base/references/references.md` §A and has a row in `Base/references/citation-map.csv`. The reverse was also tested: every in-text citation in Chapter II resolves to a §A entry. |
| 2 | Discussed in Chapter II at least once | Surname and year occur together in `Base/chapters/working-v3/chapter-2.md`, with institutional aliases (BSP, PSA, FSCC, ISO, ISTQB) handled explicitly. |
| 3 | In the summary tables | A row in Table A.1 or A.2 of `Base/chapters/working-v3/appendices.md`. The generated table (`reviews/summary-tables/related-literature.md` or `related-studies.md`) is reported in its own matrix column, because a work with no extracted note cannot appear there. |
| 4 | Categorised as related literature or related study | `review_stream` in the note frontmatter, cross-checked against placement under `literature/` or `studies/`. |
| 5 | Source and notes in the repo | PDF in `literature/sources/` (named in `literature/markdowns/metadata.json`) and an authored note in `reviews/notes/` with `status: extracted`. |

## Result by condition

| # | Condition | Pass | Fail |
| :-- | :--- | ---: | ---: |
| 1 | In the References list | 75 | 0 |
| 2 | Discussed in Chapter II | 68 | 7 |
| 3 | In the summary tables | 75 | 0 |
| 4 | Categorised literature or study | 69 | 6 |
| 5 | PDF and note in the repo | 63 | 12 |
| — | All five conditions | 57 | 18 |

Table A.1 carries 25 rows and Table A.2 carries 50, one row for every reference entry.
The generated tables carry 19 and 50, matching the 69 extracted notes, so six works
with an appendix row have no generated-table row because they have no note.

## Per-reference matrix

`A.1`/`A.2` names the appendix table the work appears in; `L`/`S` marks the generated
table it appears in; `category` is its `review_stream`.

| # | Work (citing form) | Stem | 1 Refs | 2 Ch II | 3 App. table | 3 Repo table | 4 Category | 5 PDF | 5 Note |
| ---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Adams, Bord, & Katcher (2022) | `I--Adams-2022` | yes | **no** | A.2 | S | study | yes | yes |
| 2 | Alenazi & Sas (2023) | `A--Alenazi-2023` | yes | yes | A.2 | S | study | yes | yes |
| 3 | Arfani (2022) | `I--Arfani-2022` | yes | yes | A.1 | L | literature | yes | yes |
| 4 | Ariningsih & Muhammad (2024) | `I--Ariningsih-2024` | yes | yes | A.1 | L | literature | yes | yes |
| 5 | Arumugam & Natarajan (2023) | `A--Arumugam-2023` | yes | yes | A.2 | S | study | yes | yes |
| 6 | Bangor et al. (2008) | `I--Bangor-2008` | yes | yes | A.1 | L | literature | yes | yes |
| 7 | Bhutta et al. (2023) | `I--Bhutta-2023` | yes | yes | A.2 | S | study | yes | yes |
| 8 | BSP (2025) | `L--BangkoSentral-2025` | yes | **no** | A.2 | S | study | yes | yes |
| 9 | BSP (2026a) | `L--BangkoSentral-2026a` | yes | yes | A.2 | S | study | yes | yes |
| 10 | BSP (2026b) | `L--BangkoSentral-2026b` | yes | yes | A.2 | S | study | yes | yes |
| 11 | Board of Governors (2024) | `I--FederalReserve-2024` | yes | yes | A.2 | S | study | **no** | yes |
| 12 | Box et al. (2015) | `I--Box-2015` | yes | yes | A.1 | L | literature | yes | yes |
| 13 | Brooke (1996) | `I--Brooke-1996` | yes | yes | A.1 | L | literature | yes | yes |
| 14 | Bürgi (2025) | `I--Burgi-2025` | yes | yes | A.2 | S | study | yes | yes |
| 15 | Bunyi (2024) | `L--Bunyi-2024` | yes | yes | A.2 | S | study | yes | yes |
| 16 | Chow and Lin (1971) | `A--ChowLin-1971` | yes | **no** | A.2 | S | study | yes | yes |
| 17 | Claro & Noval (2025) | `L--Claro-2025` | yes | yes | A.2 | S | study | yes | yes |
| 18 | Cumaio et al. (2026) | `I--Cumaio-2026` | yes | yes | A.2 | S | study | yes | yes |
| 19 | Danahy et al. (2024) | `I--Danahy-2024` | yes | yes | A.2 | S | study | yes | yes |
| 20 | Dasmariñas et al. (2024) | `L--Dasmarinas-2024` | yes | yes | A.2 | S | study | yes | yes |
| 21 | Dastjerdy et al. (2023) | `X--Dastjerdy-2023` | yes | yes | A.1 | **none** | **none** | **no** | **no** |
| 22 | De Zarzà et al. (2024) | `A--DeZarza-2024` | yes | yes | A.2 | S | study | yes | yes |
| 23 | Deaton (1985) | `A--Deaton-1985` | yes | **no** | A.2 | S | study | yes | yes |
| 24 | Denton (1971) | `A--Denton-1971` | yes | **no** | A.2 | S | study | yes | yes |
| 25 | Dey & Arefin (2025) | `A--DeyArefin-2025` | yes | yes | A.2 | S | study | yes | yes |
| 26 | Dobos et al. (2023) | `A--Dobos-2023` | yes | yes | A.2 | S | study | yes | yes |
| 27 | D'Souza et al. (2026) | `A--DSouza-2026` | yes | yes | A.1 | L | literature | yes | yes |
| 28 | Esperanza et al. (2025) | `L--Esperanza-2025` | yes | yes | A.2 | S | study | yes | yes |
| 29 | FSCC (2024) | `L--FSCC-2024` | yes | yes | A.2 | S | study | yes | yes |
| 30 | Francisco et al. (2026) | `L--Francisco-2026` | yes | yes | A.2 | S | study | yes | yes |
| 31 | Ganong et al. (2025) | `I--Ganong-2025` | yes | yes | A.2 | S | study | yes | yes |
| 32 | Gaudreault and Branco (2024) | `A--GaudreaultBranco-2024` | yes | yes | A.2 | S | study | yes | yes |
| 33 | Ghonaim & El-Sharawy (2025) | `A--Ghonaim-2025` | yes | yes | A.2 | S | study | yes | yes |
| 34 | Gulbakyt et al. (2025) | `A--Gulbakyt-2025` | yes | yes | A.2 | S | study | yes | yes |
| 35 | Guo et al. (2024) | `A--Guo-2024` | yes | yes | A.2 | S | study | yes | yes |
| 36 | Agrawal et al. (2025) | `A--Hamdare-2025` | yes | yes | A.2 | S | study | **no** | yes |
| 37 | Hamid et al. (2023) | `I--Hamid-2023` | yes | yes | A.2 | S | study | yes | yes |
| 38 | He & Zhou (2022) | `I--HeZhou-2022` | yes | **no** | A.2 | S | study | yes | yes |
| 39 | Hewamalage et al. (2023) | `I--Hewamalage-2023` | yes | yes | A.1 | L | literature | yes | yes |
| 40 | Hnatkowska et al. (2022) | `I--Hnatkowska-2022` | yes | yes | A.2 | S | study | yes | yes |
| 41 | Huang et al. (2025) | `A--Huang-2025` | yes | yes | A.2 | S | study | yes | yes |
| 42 | Hyndman & Kostenko (2007) | `I--Hyndman-2007` | yes | yes | A.1 | L | literature | yes | yes |
| 43 | Hyndman & Koehler (2006) | `I--HyndmanKoehler-2006` | yes | yes | A.1 | L | literature | yes | yes |
| 44 | ISTQB (2023) | `X--ISTQB-2023` | yes | **no** | A.1 | **none** | **none** | **no** | **no** |
| 45 | ISO (2023) | `I--ISO-2023` | yes | yes | A.1 | L | literature | yes | yes |
| 46 | Laaber et al. (2024) | `I--Laaber-2024` | yes | yes | A.1 | L | literature | yes | yes |
| 47 | Laspiñas & Murcia (2024) | `L--LaspinasMurcia-2024` | yes | yes | A.2 | S | study | yes | yes |
| 48 | Lewis (2018) | `I--Lewis-2018` | yes | yes | A.1 | L | literature | yes | yes |
| 49 | Lewis (1982) | `X--LewisCD-1982` | yes | yes | A.1 | **none** | **none** | **no** | **no** |
| 50 | Lianto et al. (2023) | `I--Lianto-2023` | yes | yes | A.1 | L | literature | yes | yes |
| 51 | Lim et al. (2025) | `I--Lim-2025` | yes | yes | A.1 | L | literature | yes | yes |
| 52 | Lin et al. (2025) | `X--Lin-2025` | yes | yes | A.1 | **none** | **none** | **no** | **no** |
| 53 | Lopez-Ledezma and Velarde (2025) | `A--LopezLedezma-2025` | yes | yes | A.2 | S | study | yes | yes |
| 54 | Lu et al. (2025) | `A--Lu-2025` | yes | yes | A.2 | L | study | yes | yes |
| 55 | Machfud and Martianto (2023) | `I--Machfud-2023` | yes | yes | A.2 | S | study | yes | yes |
| 56 | Mostajabdaveh et al. (2025) | `A--Mostajabdaveh-2025` | yes | yes | A.2 | S | study | yes | yes |
| 57 | Peysakhovich and Sieradzki (2026) | `A--Peysakhovich-2026` | yes | yes | A.2 | S | study | yes | yes |
| 58 | PSA (2025) | `L--PSA-2025` | yes | yes | A.2 | S | study | **no** | yes |
| 59 | Pesaran & Timmermann (1992) | `I--PesaranTimmermann-1992` | yes | yes | A.1 | L | literature | yes | yes |
| 60 | PSA (2026) | `L--PSA-2026` | yes | yes | A.2 | S | study | **no** | yes |
| 61 | Powers (2011) | `X--Powers-2011` | yes | yes | A.1 | **none** | **none** | **no** | **no** |
| 62 | Pradipta et al. (2024) | `I--Pradipta-2024` | yes | yes | A.2 | S | study | yes | yes |
| 63 | Samli et al. (2026) | `I--Samli-2026` | yes | yes | A.2 | S | study | yes | yes |
| 64 | Santiago et al. (2025) | `L--Santiago-2025` | yes | yes | A.2 | S | study | yes | yes |
| 65 | Sapiri & Awaluddin (2023) | `I--Sapiri-2023` | yes | yes | A.2 | S | study | **no** | yes |
| 66 | Sathe & Panse (2023) | `I--Sathe-2023` | yes | yes | A.1 | L | literature | yes | yes |
| 67 | Simonse et al. (2024) | `I--Simonse-2024` | yes | yes | A.2 | S | study | yes | yes |
| 68 | Thakur & Jadhav (2025) | `A--Thakur-2025` | yes | yes | A.2 | S | study | yes | yes |
| 69 | Theil (1966) | `X--Theil-1966` | yes | yes | A.1 | **none** | **none** | **no** | **no** |
| 70 | Tukey (1977) | `I--Tukey-1977` | yes | yes | A.1 | L | literature | yes | yes |
| 71 | Vecina & Encarnacion (2025) | `L--Vecina-2025` | yes | yes | A.2 | S | study | **no** | yes |
| 72 | Yadav et al. (2026) | `I--Yadav-2026` | yes | yes | A.1 | L | literature | yes | yes |
| 73 | Yeo et al. (2023) | `I--Yeo-2023` | yes | yes | A.2 | S | study | yes | yes |
| 74 | Yoganandham (2025) | `I--Yoganandham-2025` | yes | yes | A.1 | L | literature | yes | yes |
| 75 | Zhong (2025) | `A--Zhong-2025` | yes | yes | A.2 | S | study | yes | yes |

## Findings

### 1. The References list is complete

All 75 entries are present and every in-text citation in Chapter II resolves to an
entry. No orphan citation was found.

### 2. Seven works are never discussed in Chapter II

| Work | Where it is cited instead |
| :--- | :--- |
| Adams, Bord, & Katcher (2022) | Chapter III, line 256 (credit-card behaviour) |
| Bangko Sentral ng Pilipinas (2025) | Chapter I, lines 44 and 160 |
| Chow and Lin (1971) | Chapter III, line 480 |
| Deaton (1985) | Chapter III, line 478 |
| Denton (1971) | Chapter III, line 480 |
| ISTQB (2023) | Chapter III, lines 493 and 495 |
| He & Zhou (2022) | Chapter III, line 726 and three further uses |

He and Zhou (2022) is the same defect in Chapter III rather than Chapter I: it has an
A.2 row and a note, and its four uses sit in the Chapter III metrics discussion, so it
needs a sentence in Chapter II or an honest Chapter III-only status.

The three temporal-disaggregation and pseudo-panel sources support Chapter III's
FIES distribution and personal-estimate criteria, and ISTQB supports the rule-based
test criteria. Each needs at least one sentence in Chapter II — the natural homes are
the National HFCE forecasting discussion for Chow–Lin, Deaton and Denton, and the
rule-based classification evaluation for ISTQB — or the reference list entry needs to
be understood as Chapter III-only, which the condition does not allow.

### 3. Every reference now has an appendix row

This finding is closed. Fourteen works had no row in Table A.1 or A.2 before
2026-11-24; all fourteen now have one, placed in the tables' alphabetical order, which
takes them to 25 and 50 rows.

| Work | Table | Rows added |
| :--- | :--- | :--- |
| Bangor et al. (2008) | A.1 | after Ariningsih |
| Dastjerdy et al. (2023) | A.1 | after D'Souza |
| ISTQB (2023) | A.1 | after ISO |
| Lin et al. (2025) | A.1 | after Lim |
| Bhutta et al. (2023) | A.2 | after Board of Governors |
| Chow and Lin (1971) | A.2 | after Claro |
| Deaton (1985) | A.2 | after de Zarzà |
| Denton (1971) | A.2 | after Deaton |
| Gaudreault and Branco (2024) | A.2 | after Ganong |
| Hnatkowska et al. (2022) | A.2 | after He |
| Lopez-Ledezma and Velarde (2025) | A.2 | after Laspiñas |
| Machfud and Martianto (2023) | A.2 | after Lu |
| Mostajabdaveh et al. (2025) | A.2 | after Machfud |
| Peysakhovich and Sieradzki (2026) | A.2 | after the 2026 PSA report |

Three of these (Chow–Lin, Deaton, Denton) are the Chapter III sources from finding 2;
six (Dastjerdy, ISTQB, Lin, Gaudreault, Lopez-Ledezma, Peysakhovich) are algorithm
sources; the remaining five (Bangor, Bhutta, Hnatkowska, Machfud, Mostajabdaveh) are
cited in Chapter II prose. Three of the rows are unverified placeholders because the
work has no note and no held copy: Dastjerdy, ISTQB and Lin.

Two year labels also disagreed with the reference list. Both are now resolved: the
appendix rows carry the list's years, the consolidated file was regenerated, and
Section C of `Base/references/references.md` records the resolution.

| Work | Appendix table (before) | Reference list and appendix (now) |
| :--- | :--- | :--- |
| Box et al. | (2016) | (2015), fifth edition |
| Yeo et al. | (2024; published online 2023) | (2023) |

The generated table also labelled both Bangko Sentral ng Pilipinas 2026 works
"(2026)", omitting the `a`/`b` suffixes the appendix and the reference list use.
That is fixed in the build script, which now prints the lettered year the stem
carries, so the two reports are distinguishable again.

### 4. Six works have no literature-or-study category

Bangor et al. (2008) and Hnatkowska et al. (2022) were the two works whose notes
existed only as stubs; both are now extracted from their held PDFs, and they take the
categories their appendix rows already implied, Bangor as literature and Hnatkowska as
a study. The six that remain have no note at all.

| Work | Reason |
| :--- | :--- |
| Dastjerdy et al. (2023) | No note and no source in the corpus |
| ISTQB (2023) | No note and no source in the corpus |
| Lewis (1982) | No note and no source in the corpus |
| Lin et al. (2025) | No note and no source in the corpus |
| Powers (2011) | No note and no source in the corpus |
| Theil (1966) | No note and no source in the corpus |

Placement is also unresolved at the directory level: `studies/sources/` and
`studies/markdowns/` are empty, so all 69 held sources sit under `literature/`. The
literature-or-study split currently exists only in `review_stream` and the two
generated tables, not in the corpus layout.

### 5. Twelve works lack a source or a note

**No PDF in the repo (6).** Agrawal et al. (2025), Board of Governors of the Federal
Reserve System (2024), Philippine Statistics Authority (2025), Philippine Statistics
Authority (2026), Sapiri and Awaluddin (2023), and Vecina and Encarnacion (2025). Each
has a conversion and an extracted note, and each metadata entry records that its PDF
was left behind in `bucket/` during the 2026-11-24 restructure. Those six files are not
elsewhere in the workspace.

**No extraction note (6).** Dastjerdy et al. (2023), ISTQB (2023), Lewis (1982), Lin
et al. (2025), Powers (2011), and Theil (1966) have neither a PDF nor a note and are
the open sources tracked in `Out/references-missing-sources.md`. Bangor et al. (2008)
and Hnatkowska et al. (2022) left this list when their notes were extracted.

### Method note

The audit was computed from the reference list, citation map, chapters, appendices,
metadata, notes and generated tables by surname-and-year matching with institutional
aliases. The one hand-checked ambiguity is Lewis: the 1982 methods guide and the 2018
SUS review share a surname and were resolved by year.

The re-run tightened the matcher in three places after it disagreed with the first
pass. Map entries for co-authored works carry no comma, so the leading surname is the
text before the first comma, `&` or `and`; surnames are matched on word boundaries, so
`He` no longer matches inside another word and `Lin` no longer matches `Lianto`; and a
citation in an appendix cell or a generated-table row is read from the author part that
precedes the first parenthesised year, which keeps a year mentioned later in the same
cell from standing in for the citation. He and Zhou surfaced under the stricter rules:
its four uses are in Chapter III, and the loose first pass had counted the bare surname
as a Chapter II mention.

## What would close the audit

1. Discuss the seven finding-2 works in Chapter II. All seven drafts are in
   `Out/chapter-2-audit-citations.md`, anchored to existing sentences and awaiting a
   paste into the chapter.
2. Hold the six missing PDFs again.
3. Source the six unheld works, or agree they are Chapter III-only and accept the gap.
4. Decide whether `studies/` should hold the 50 study-classified works.
