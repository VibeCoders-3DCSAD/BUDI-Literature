# References Audit

Audited 2026-11-24 against `Base/references/references.md` §A. 75 references are in
scope; 67 satisfy all five conditions and 8 do not.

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

Sixth pass, same day, after four of the six missing PDFs were restored: the Federal
Reserve report, Agrawal et al. (2025), Sapiri and Awaluddin (2023) and Vecina and
Encarnacion (2025). Condition 5 moves to 67 of 75 and the total to 67, leaving 8.

Fifth pass, same day, after the seven drafted sentences were pasted into Chapter II
and the citation map was recomputed against the new text. Condition 2 now passes for
all 75 works, and six of the seven gain a full pass, taking the total from 57 to 63.
ISTQB remains in the 12 because it still has no note and no held source.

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
| 2 | Discussed in Chapter II | 75 | 0 |
| 3 | In the summary tables | 75 | 0 |
| 4 | Categorised literature or study | 69 | 6 |
| 5 | PDF and note in the repo | 67 | 8 |
| — | All five conditions | 67 | 8 |

Table A.1 carries 25 rows and Table A.2 carries 50, one row for every reference entry.
The generated tables carry 19 and 50, matching the 69 extracted notes, so six works
with an appendix row have no generated-table row because they have no note.

## Per-reference matrix

`A.1`/`A.2` names the appendix table the work appears in; `L`/`S` marks the generated
table it appears in; `category` is its `review_stream`.

| # | Work (citing form) | Stem | 1 Refs | 2 Ch II | 3 App. table | 3 Repo table | 4 Category | 5 PDF | 5 Note |
| ---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Adams, Bord, & Katcher (2022) | `I--Adams-2022` | yes | yes | A.2 | S | study | yes | yes |
| 2 | Alenazi & Sas (2023) | `A--Alenazi-2023` | yes | yes | A.2 | S | study | yes | yes |
| 3 | Arfani (2022) | `I--Arfani-2022` | yes | yes | A.1 | L | literature | yes | yes |
| 4 | Ariningsih & Muhammad (2024) | `I--Ariningsih-2024` | yes | yes | A.1 | L | literature | yes | yes |
| 5 | Arumugam & Natarajan (2023) | `A--Arumugam-2023` | yes | yes | A.2 | S | study | yes | yes |
| 6 | Bangor et al. (2008) | `I--Bangor-2008` | yes | yes | A.1 | L | literature | yes | yes |
| 7 | Bhutta et al. (2023) | `I--Bhutta-2023` | yes | yes | A.2 | S | study | yes | yes |
| 8 | BSP (2025) | `L--BangkoSentral-2025` | yes | yes | A.2 | S | study | yes | yes |
| 9 | BSP (2026a) | `L--BangkoSentral-2026a` | yes | yes | A.2 | S | study | yes | yes |
| 10 | BSP (2026b) | `L--BangkoSentral-2026b` | yes | yes | A.2 | S | study | yes | yes |
| 11 | Board of Governors (2024) | `I--FederalReserve-2024` | yes | yes | A.2 | S | study | yes | yes |
| 12 | Box et al. (2015) | `I--Box-2015` | yes | yes | A.1 | L | literature | yes | yes |
| 13 | Brooke (1996) | `I--Brooke-1996` | yes | yes | A.1 | L | literature | yes | yes |
| 14 | Bürgi (2025) | `I--Burgi-2025` | yes | yes | A.2 | S | study | yes | yes |
| 15 | Bunyi (2024) | `L--Bunyi-2024` | yes | yes | A.2 | S | study | yes | yes |
| 16 | Chow and Lin (1971) | `A--ChowLin-1971` | yes | yes | A.2 | S | study | yes | yes |
| 17 | Claro & Noval (2025) | `L--Claro-2025` | yes | yes | A.2 | S | study | yes | yes |
| 18 | Cumaio et al. (2026) | `I--Cumaio-2026` | yes | yes | A.2 | S | study | yes | yes |
| 19 | Danahy et al. (2024) | `I--Danahy-2024` | yes | yes | A.2 | S | study | yes | yes |
| 20 | Dasmariñas et al. (2024) | `L--Dasmarinas-2024` | yes | yes | A.2 | S | study | yes | yes |
| 21 | Dastjerdy et al. (2023) | `X--Dastjerdy-2023` | yes | yes | A.1 | **none** | **none** | **no** | **no** |
| 22 | De Zarzà et al. (2024) | `A--DeZarza-2024` | yes | yes | A.2 | S | study | yes | yes |
| 23 | Deaton (1985) | `A--Deaton-1985` | yes | yes | A.2 | S | study | yes | yes |
| 24 | Denton (1971) | `A--Denton-1971` | yes | yes | A.2 | S | study | yes | yes |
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
| 36 | Agrawal et al. (2025) | `A--Hamdare-2025` | yes | yes | A.2 | S | study | yes | yes |
| 37 | Hamid et al. (2023) | `I--Hamid-2023` | yes | yes | A.2 | S | study | yes | yes |
| 38 | He & Zhou (2022) | `I--HeZhou-2022` | yes | yes | A.2 | S | study | yes | yes |
| 39 | Hewamalage et al. (2023) | `I--Hewamalage-2023` | yes | yes | A.1 | L | literature | yes | yes |
| 40 | Hnatkowska et al. (2022) | `I--Hnatkowska-2022` | yes | yes | A.2 | S | study | yes | yes |
| 41 | Huang et al. (2025) | `A--Huang-2025` | yes | yes | A.2 | S | study | yes | yes |
| 42 | Hyndman & Kostenko (2007) | `I--Hyndman-2007` | yes | yes | A.1 | L | literature | yes | yes |
| 43 | Hyndman & Koehler (2006) | `I--HyndmanKoehler-2006` | yes | yes | A.1 | L | literature | yes | yes |
| 44 | ISTQB (2023) | `X--ISTQB-2023` | yes | yes | A.1 | **none** | **none** | **no** | **no** |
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
| 65 | Sapiri & Awaluddin (2023) | `I--Sapiri-2023` | yes | yes | A.2 | S | study | yes | yes |
| 66 | Sathe & Panse (2023) | `I--Sathe-2023` | yes | yes | A.1 | L | literature | yes | yes |
| 67 | Simonse et al. (2024) | `I--Simonse-2024` | yes | yes | A.2 | S | study | yes | yes |
| 68 | Thakur & Jadhav (2025) | `A--Thakur-2025` | yes | yes | A.2 | S | study | yes | yes |
| 69 | Theil (1966) | `X--Theil-1966` | yes | yes | A.1 | **none** | **none** | **no** | **no** |
| 70 | Tukey (1977) | `I--Tukey-1977` | yes | yes | A.1 | L | literature | yes | yes |
| 71 | Vecina & Encarnacion (2025) | `L--Vecina-2025` | yes | yes | A.2 | S | study | yes | yes |
| 72 | Yadav et al. (2026) | `I--Yadav-2026` | yes | yes | A.1 | L | literature | yes | yes |
| 73 | Yeo et al. (2023) | `I--Yeo-2023` | yes | yes | A.2 | S | study | yes | yes |
| 74 | Yoganandham (2025) | `I--Yoganandham-2025` | yes | yes | A.1 | L | literature | yes | yes |
| 75 | Zhong (2025) | `A--Zhong-2025` | yes | yes | A.2 | S | study | yes | yes |

## Findings

### 1. The References list is complete

All 75 entries are present and every in-text citation in Chapter II resolves to an
entry. No orphan citation was found.

### 2. Every work is now discussed in Chapter II

This finding is closed. Seven works had no Chapter II discussion before 2026-11-24, and
each now has one: Adams, Bord and Katcher (2022) in the classifier paragraph, the Bangko
Sentral ng Pilipinas (2025) in the Philippine evidence paragraph, Chow and Lin (1971),
Deaton (1985) and Denton (1971) in a new paragraph on reconciling sources reported at a
coarser frequency, the International Software Testing Qualifications Board (2023) in the
rule-based evaluation, and He and Zhou (2022) in the savings and debt paragraph. The
seven sentences are the drafts in `Out/chapter-2-audit-citations.md`, pasted unchanged
except for the Deaton paragraph, which sits after the paragraph ending "which leaves a
two-layer design as the practical resolution".

Six of the seven now pass all five conditions; ISTQB still fails conditions 4 and 5,
because it has neither a note nor a source copy.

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

### 5. Eight works lack a source or a note

**Two series entries no longer have a PDF (2).** The two Philippine Statistics
Authority entries, PSA (2025) and PSA (2026), each hold a note but no source file. Both
are series entries: the 2025 entry concatenates the four quarterly HFCE press releases
and the 2026 entry the first two. Neither metadata entry ever recorded a filename,
because the entries were built by printing PSA's releases rather than by fetching one
document. The PSA site answers automated requests with a challenge page and the Wayback
Machine holds no snapshot of the releases or of their PDFs, so these two need a manual
download from a browser and a re-run of this audit.

**Restored on 2026-11-24 (4).** Agrawal et al. (2025), Board of Governors of the
Federal Reserve System (2024), Sapiri and Awaluddin (2023) and Vecina and Encarnacion
(2025) were found in the archived literature copy and in the publishers' own files. The
Federal Reserve report and Agrawal et al. are byte-identical to the files that were
converted, matching the SHA-256 hashes in their conversion frontmatter; Sapiri and
Awaluddin is the journal's open-access file at the same 9-page length; Vecina and
Encarnacion is the article at its published 18 pages, two fewer than the converted copy,
so that metadata entry now records the file actually held.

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

1. Download the two PSA series entries in a browser, place them in `literature/sources/`
   and record them in `metadata.json`.
2. Source the six unheld works, or agree they are Chapter III-only and accept the gap.
3. Decide whether `studies/` should hold the 50 study-classified works.
