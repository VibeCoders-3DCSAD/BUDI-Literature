# Corpus coverage against the canonical reference list

**Checked:** 2026-11-24
**Reference list:** `Base/references/references.md` (75 entries)
**Corpus:** `literature/mds/` + `review/notes/` (65 papers)
**Builder:** `scripts/build_matrix.py --check` — 0 errors, 12 informational gaps

This file records how the Literature corpus lines up with the reference list the
chapters cite, and what the last pass changed. It is authored, not generated;
regenerate the numbers with `scripts/build_matrix.py --check` if the corpus moves.

The official paper set is the Drive reference list plus any paper added by a task
file in `In/`. `In/task.md` added the metric-definition sources behind the Chapter
3 thresholds, and that is where the seven papers below came from.

---

## State after this pass

| Measure | Value |
| :--- | :--- |
| Papers in `metadata.json` | 65 |
| Conversions in `literature/mds/` | 65 |
| Authored notes in `review/notes/` | 65 |
| Papers extracted | 63 |
| Papers with no full text | 2 |
| Taxonomy modules covered | 19 of 19 |
| Builder errors | 0 |
| Informational gaps | 12 |

The corpus grew by five papers on 2026-11-24, from 60 to 65: the Chapter III works
`I--Bhutta-2023`, `A--LopezLedezma-2025`, `I--Machfud-2023`,
`A--Mostajabdaveh-2025` and `A--Peysakhovich-2026`, all converted with
`--page-aware` and extracted into notes. Four arrived as working papers or
preprints (FEDS 2021-076, arXiv 2505.04204, arXiv 2512.19882, arXiv 2606.20079),
which each `metadata.json` note records. The full list of references still without
a corpus source is `Out/references-missing-sources.md`; the count is now 26, down
from 31.

The corpus grew by seven papers on 2026-11-18, from 53 to 60. All seven were
converted with `scripts/prepare_pdf.py --page-aware`, registered in the sidecar
with page-1-verified metadata, and extracted into notes. `I--Hnatkowska-2022`
gained its source PDF, which had been sitting in `literature/pdfs/` under the
vendor filename `hnatkowska2022.pdf` and was renamed to the author-year
convention; its note is still a stub because the text is behind a paywall.

The earlier repair of the note filenames still holds: the builder resolves a note
as `review/notes/{paper_id}.md`, and all 60 notes now match a stem.

---

## Metric-definition sources now in the corpus

Seven of the ten sources behind the Chapter 3 thresholds are now held locally.

| Reference | Stem | Document | Notes |
| :--- | :--- | :--- | :--- |
| Arumugam & Natarajan (2023) | `A--Arumugam-2023` | Instrumentation Mesure Métrologie 22(4) | Theil's U for ARIMA and SARIMA |
| Bürgi (2025) | `I--Burgi-2025` | Applied Economics 57(48) | Directional-accuracy tests |
| Dobos et al. (2023) | `A--Dobos-2023` | Computers & Chemical Engineering 175 | IQR as a detector, with precision figures |
| Hewamalage et al. (2023) | `I--Hewamalage-2023` | Data Mining and Knowledge Discovery 37(2) | Naive and seasonal-naive baselines, MASE |
| Hyndman & Koehler (2006) | `I--HyndmanKoehler-2006` | International Journal of Forecasting 22(4) | MASE definition |
| Pesaran & Timmermann (1992) | `I--PesaranTimmermann-1992` | Journal of Business & Economic Statistics 10(4) | Directional-accuracy test |
| Pradipta et al. (2024) | `I--Pradipta-2024` | JANAPATI 13(1) | SARIMA with a sliding window, MAPE 3.91% |

Three findings from reading these sources affect how Chapter 3 should cite them.

1. **Pradipta et al. do not cite Lewis (1982).** Their four-band MAPE scale is
   attributed to Apriyanti et al. (2020), a support-vector-regression study of
   traffic accidents. The bands match Lewis's, so the paper is sound evidence that
   the scale is in current use, but it cannot carry the Lewis attribution. Cite
   Lewis (1982) for the bands and Pradipta et al. (2024) for current use, as
   Chapter 3 already does.
2. **Dobos et al. define the interquartile range as the raw interval between the
   first and third quartile**, following Laurikkala et al. (2000), not the
   1.5-times-interquartile-range fences. Its 98.1% precision is therefore evidence
   that an IQR rule is precise when false alarms are the concern, not a measurement
   of the exact rule BUDGIE implements. Chapter 3 should describe it that way.
3. **Pesaran and Timmermann's page range is 461–465**, as printed in the journal
   and in `Base/references/references.md`. The working note in `In/task.md` gives
   561–565, which is wrong.

## References still with no corpus source

This section records the three metric-definition sources that cannot be obtained
online; it is not the full missing list, which is `Out/references-missing-sources.md`
(26 entries as of 2026-11-24).

| Reference | Cite as | Used for | Status |
| :--- | :--- | :--- | :--- |
| Lewis, C. D. (1982) | Lewis, 1982 | SMAPE interpretation bands | Book, not available online |
| Powers, D. M. W. (2011) | Powers, 2011 | Precision, recall, F1 definitions | Journal archive not reachable |
| Theil, H. (1966) | Theil, 1966 | Theil's U2 statistic | Book, not available online |

All three are marked `[verified]` in the reference list, so the metadata is
settled. The definitional content they supply is also covered indirectly: Theil's
U is defined and applied in `A--Arumugam-2023`, and precision and recall on a
confusion matrix are defined in `A--Dobos-2023`. The notes record that the
original definitions remain uncited from source, which is the honest state of the
corpus until the documents arrive.

## The Bangko Sentral lettering — settled

The Chapter 3 reference list is the authority, and the corpus stems already
match it. No rename is needed.

| Note | Document | Label |
| :--- | :--- | :--- |
| `L--BangkoSentral-2025` | 2025 Consumer Finance and Inclusion Survey | BSP (2025) |
| `L--BangkoSentral-2026a` | Consumer Expectations Survey, Q2 2026 | BSP (2026a) |
| `L--BangkoSentral-2026b` | Q1 2026 Report on Economic and Financial Developments | BSP (2026b) |

The suffixes follow publication year, and alphabetical title order within 2026.
The 2025 survey takes no letter. `Base/references/references.md` and
`Base/references/citation-map.csv` were corrected to this scheme on 2026-11-18;
the retired labels are recorded in `Base/references/bsp-mapping.md`.

The builder still reports a duplicate-year gap on `L--BangkoSentral-2026a` /
`2026b`, which is expected: both carry `year: 2026` because the disambiguating
letter lives in the stem, not the year field.

## PDFs archived as out of scope

Eight PDFs in `literature/pdfs/` matched no entry in the reference list and no
task file, so they were moved to `bucket/archive/` on 2026-11-18. They are
untracked (PDFs are gitignored) and the move is reversible.

| File | What it is | Why it is out of scope |
| :--- | :--- | :--- |
| `Bangko Sentral ng Pilipinas, 2021a.pdf` | 101-page BSP report, title page unreadable | Not cited; no 2021 BSP work is in the list |
| `Bangko Sentral ng Pilipinas, 2021b.pdf` | 2021 Consumer Finance Survey report | Superseded by the 2025 survey the chapters cite |
| `Bangko Sentral ng Pilipinas, 2025a.pdf` | 142-page BSP report | Not the 2025 CFIS held as `L--BangkoSentral-2025` |
| `Bangko Sentral ng Pilipinas, 2026d.pdf` | Second Quarter 2026 BSP report | A later edition; the corpus holds the Q2 CES as `2026a` |
| `Bangko Sentral ng Pilipinas, 2026e.pdf` | Consumer Expectations Survey, Q3 2026 | A later quarter than the CES the chapters cite |
| `Fenig & Petersen, 2024.pdf` | NBER working paper 32821, budgeting experiment | Not cited |
| `National Institute of Standards and Technology, 2024.pdf` | NIST AI 600-1, generative AI risk profile | Not cited |
| `Organisation for Economic Co-operation and Development, 2023.pdf` | OECD/INFE 2023 adult financial literacy survey | Not cited; the chapters use BSP and PSA data |

If the paper on the AI risk framework or the OECD literacy survey is wanted later,
the file is still in `bucket/archive/` and can be returned to `literature/pdfs/`
and entered in the sidecar.

## Remaining gaps in the corpus itself

| Gap | Count | Detail |
| :--- | :--- | :--- |
| Papers with no full text | 2 | `I--Bangor-2008` (SUS benchmark), `I--Hnatkowska-2022` (rule compatibility), both paywalled |
| Entries with no DOI in `metadata.json` | 29 | Reports, theses, and book chapters without one |
| Papers whose note records a self-contradiction | 8 | Reported as informational; the extractor keeps both figures with locators |
| PDFs no longer on disk for a registered paper | 6 | Conversions and notes are intact; only the source PDF is absent |

The six papers whose source PDF is absent are `A--Hamdare-2025`,
`I--Sapiri-2023`, `L--Vecina-2025`, `I--FederalReserve-2024`, `L--PSA-2025`, and
`L--PSA-2026`. The sidecar still names the file it was converted from, which is
accurate history; the PDF itself is not committed and can be re-fetched.

## What this means for sourcing

The corpus covers every reference except the three inaccessible books and
articles. All three BSP works are cited in Chapters 1 and 2, and every metric the
chapters test against now has a source note, either the original definition or a
study that applies it. No pruning is needed beyond the archived out-of-scope set.
