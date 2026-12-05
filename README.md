# GE-SpMM Retuned: project talk

Slides for our CSC 548 (Parallel Systems, NC State, Fall 2026) final-project talk.
Narasimhareddy Dilip Kumar Irala (nirala) and Pradyumna Chacham (pchacha2).

This is the version of 30 Nov 2026, updated with the final-campaign results. The first version (18 Nov) is kept
unchanged in [`2026-11-18/`](2026-11-18/).

14 slides: the problem (2–3), the paper and its two tricks (4–6), our work (7–8), results (9–10),
takeaways (11), future work (12), hypotheses (13), thank you and questions (14).

## View the slides

- **NC State design:** https://pradyumna-chacham.github.io/gespmm-talk/
- **Alternative design (same content):** https://pradyumna-chacham.github.io/gespmm-talk/alt/
- **PDFs** in [`downloads/`](downloads/), one per design.
- **18 Nov version:** https://pradyumna-chacham.github.io/gespmm-talk/2026-11-18/ (its PDF and PPTX exports are in `2026-11-18/downloads/`).
- **Locally:** `python3 -m http.server 8000` in this folder, then open http://localhost:8000 (or `/alt/`).

Keys while presenting: `→` / `←` move, `F` full screen, `S` opens the speaker view (notes and a timer), `Esc` shows all slides.

**On a phone:** held upright, the slides are shown as one scrolling page at normal text size
(columns stacked, diagrams resized). Turn the phone sideways for the normal 16:9 slides.

## What is in this folder

| Path | What it is |
|---|---|
| `index.html`, `assets/theme.css`, `assets/final.css` | NC State deck (reveal.js), speaker notes on every slide |
| `alt/index.html`, `alt/alt.css` | Alternative-design deck, same content and notes |
| `assets/mobile.css`, `alt/mobile-alt.css` | Phone (portrait) reading layout; not used on desktop or in the PDFs |
| `assets/fonts/` | Inter and JetBrains Mono as static TrueType files (SIL Open Font License) |
| `SCRIPT.md` | All speaker notes as one script |
| `downloads/` | PDF exports of both decks (`decktape reveal --size 1280x720`) |
| `vendor/reveal/` | reveal.js 5.1.0 (MIT licence), so the slides work offline |
| `2026-11-18/` | The 18 Nov version of the talk, unchanged |

## Changes since 18 Nov

No slides were added. Claims that were wrong or out of date were fixed with the final-campaign results.

| Slide | Change |
|---|---|
| 2 | Memory-bound line uses the measured roof (427 GB/s) and the profiled intensity (about 1 flop per byte) |
| 7 | `auto` described as it ships: 5-NN over a 9-setting portfolio including merge path, 0.22 ms |
| 9 | Vendor bar is the per-case best of MKL and AOCL-Sparse (MKL runs 128-bit code on this AMD CPU); default `merge` kernel, all 118 matrices; measured scaling and counters replace inferred claims |
| 10 | CUDA 13.0 also tested (same code); our 960 kernels audited; 4060 Ti sentence fixed |
| 11 | Held-out headline 1.18× next to the paper’s fixed settings on the same graphs (0.88×), replacing the hindsight 1.58× ceiling; scoped to the 5060 Ti (tie on RTX PRO 6000, loss on 2080 Super) |
| 12 | Finished items removed; outdated merge-path negative replaced by the per-GPU selector gap; takeaway reworded |
| 13 | H5, H6 and H8 use the final-run numbers |
| 1, 14 | Unity IDs added |

The GPU and CPU headlines come from one of three planned replicas.

Fonts are self-hosted as static files because Chrome embeds the variable web font as Type 3 glyphs in PDFs,
which do not copy as text. With the static files, text copies correctly from the PDFs.

## Where the numbers come from

Every number on the slides comes from our measurement runs on NCSU ARC (RTX 5060 Ti GPU, AMD EPYC 9115 CPU),
with cross-GPU checks on an RTX PRO 6000 and an RTX 2080 SUPER. The analysis and decision log
are in the `gespmm-retuned` repository.
