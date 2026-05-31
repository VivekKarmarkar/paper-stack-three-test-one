# paper-stack-three-test-one

Test harness for **Stack 3** of the `identify-papers-*` skill family — the user-curated stack that turns a folder (or tree) of PDFs into an OpenAlex-enriched bibliography, with zero verify/validate gates.

## Overview

Stack 3 assumes the source folder is already curated by a human, so it skips the heuristic classification and verification gates that Stacks 1 and 2 use. Every PDF gets a metadata lookup; every result lands in the bibliography. This repo demonstrates that pipeline end-to-end across two inputs:

- `precomps/` — a flat folder of 4 PDFs (exercises `/identify-papers-user-folder`)
- `shortlisted/` — a 3-subfolder tree of 8 PDFs grouped by methodology (exercises `/identify-papers-user-tree`)

Both inputs flow through the same cap-stone (`/identify-papers-user`) which hits OpenAlex per candidate, dedupes by DOI with address-union, and emits a canonical bibliography file. The bibliographies are then rendered to typeset PDFs via `/latex`.

## Pipeline

```
PDFs in folder/tree
        │
        ▼
/identify-papers-user-folder      (flat folder, no recursion)
/identify-papers-user-tree        (recursive walk, skip noise dirs)
        │
        ▼
identified_papers_user_*_candidates.md   ← title + abs-path per PDF
        │
        ▼
/identify-papers-user             (OpenAlex enrichment + dedup)
        │
        ▼
identified_papers_user.md         ← full bibliography (metadata + abstracts)
        │
        ▼
/latex                            (render bibliography as PDF)
        │
        ▼
bibliography*.pdf
```

## Contents

| Path | What it is |
|------|------------|
| `precomps/` | Flat folder, 4 PDFs (tomography / FEA preliminaries) |
| `shortlisted/Mathematical Foundations/` | 1 PDF — Raghavan & Yagle 1994 |
| `shortlisted/Statics/` | 5 PDFs — Konofagou 2004 → Zhang/Karniadakis 2022 |
| `shortlisted/Vibrations/` | 2 PDFs — Peters 2007 thesis, Feng 2022 (VVT) |
| `identified_papers_user_folder_candidates.md` | Output of `/identify-papers-user-folder precomps/` |
| `identified_papers_user_tree_candidates.md` | Output of `/identify-papers-user-tree shortlisted/` |
| `identified_papers_user.md` | OpenAlex-enriched canonical bibliography (currently from the tree scan) |
| `bibliography.tex` / `.pdf` | Typeset bibliography for the `precomps/` run |
| `bibliography_shortlisted.tex` / `.pdf` | Typeset bibliography for the `shortlisted/` tree, grouped by subfolder |

## Reproducing the runs

From the repo root:

```bash
# Flat folder
/identify-papers-user-folder precomps/
/identify-papers-user                # auto-detects folder candidates
/latex a /pdf with ONLY a BIBLIOGRAPHY

# Recursive tree
/identify-papers-user-tree shortlisted/
/identify-papers-user                # auto-detects tree candidates (preferred)
/latex a /pdf with ONLY a BIBLIOGRAPHY for the tree you just analyzed
```

All four skills live under `~/.claude/skills/identify-papers-user{,-folder,-tree}/` and `~/.claude/skills/latex/`.

## Tech stack

- **Python 3** — skill helpers (`extract_folder_candidates.py`, `extract_tree_candidates.py`, `enrich_user_candidates.py`)
- **pdfinfo / pdftotext** (poppler-utils) — PDF metadata + title extraction
- **OpenAlex API** — bibliographic enrichment, 150 ms throttle between calls
- **pdflatex** — bibliography rendering (Pendulum-reference visual palette)

## Notes from this test run

- The `precomps/` flat scan and the `shortlisted/` tree share three papers (Mei 2017, Konofagou 2004, Feng 2022). Stack 3's address-union dedup only runs within a single candidate file; cross-file merging is the job of a future `/merge-paper-lists`.
- A `NoneType` bug in `enrich_user_candidates.py` (line 70) was caught and fixed mid-run: `(rec.get("primary_location") or {}).get("source", {})` returns `None` rather than `{}` when OpenAlex sets `source` explicitly to null. Guard with `(... or {})` after each `.get()`.
- All 8 tree candidates and all 4 folder candidates resolved via OpenAlex `search` mode (no DOI extraction needed). Even the 2007 PhD thesis resolved cleanly.
