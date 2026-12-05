# LFP2Gene: NeurIPS 2026 Workshop on Foundation Models for the Brain and Body poster

Poster for **LFP2Gene: Recovering Local Molecular Composition from Local Field Potentials**
(Sydney, Saturday 12 December 2026, Hall 1; poster sessions 10:40-12:00 and 15:30-17:00).

![poster preview](poster_preview.png)

- `poster.tex`: poster source, **61 × 85 cm portrait** (2 columns + a QR strip)
- `poster.pdf`: compiled poster (page size checked: 61.0 × 85.0 cm)
- `figures/`: the camera-ready paper's figures, copied unchanged as vector PDFs from
  `NeurIPs-Workshop/Main-Camera-ready-figures/`, plus the poster figures (`poster_*`, below)
- `logos/`, `fonts/Roboto/`, `beamertheme*.sty`, `Makefile`: from the LFPformer poster template
  (github.com/subro608/lfpformer_poster)

## Size

NeurIPS 2026 workshop posters: "61 cm (W) × 85 cm (H) Portrait format", and "Do not print your poster larger than
what is listed here" ([neurips.cc/Conferences/2026/PosterInstructions](https://neurips.cc/Conferences/2026/PosterInstructions),
read 2026-12-05). The first version (commit `05bfad4`, `git show 05bfad4:poster.tex`) was 120 × 80 cm landscape
and has been replaced. The venue's own print ordering for Sydney closed on 16 November, so print it elsewhere at
61 × 85 cm, 100% scale (no "fit to page" on a larger sheet).

## Content

Left column: the camera-ready paper (`NeurIPs-Workshop/LFP2GENE_workshop_final.tex`). Right column: the paper's
CCA / PLS components on the brain (supplementary, encoder), then two results from after the paper, chosen with the advisor on 2026-12-05. A
third new result (correcting a registration error) was dropped as too weak. Paper Figure 3, Table 2 and the
supplementary insertion / CCA-on-the-brain figures are left out for space.

| Block | Figure file | Source |
|---|---|---|
| Overview | | paper Section 1 |
| LFPformer: A Pre-trained LFP Encoder | `poster_lfpformer.png` | LFPformer's architecture drawing (Dey, Lu et al., NeurIPS 2026; `/scratch/sd5963/lfpformer_poster/figures/model.png`): panel letter removed, "768-d" -> 1024-d (large encoder), its MaskPred-only scatter replaced by the LFP2Gene paper's embedding scatter under "+ distance loss"; text from the paper's appendix "Pretraining details" |
| LFP2Gene: Decoding Genes | `poster_lfp2gene_atlas.png`, `poster_lfp2gene_decoder.png` | panels (a) and (c) of the paper's Fig. 1, letters removed; the decoder's input is LFPformer's trapezoid marked "frozen" |
| Decoding Local Gene Expression | `fig2_metrics.pdf`, panel (a) only (clipped) | paper Fig. 2, Section 3 |
| All Representations Compared | (table) | paper Table 1 |
| Structure Shared with Genes | `poster_brainmaps.pdf` | paper supp. figures (CCA / PLS components on the brain), encoder only: CCA 1-5 over the matching PLS components (1, 3, 2, 6, 4, sign-matched), same cube scores; CCF and region-removed numbers from Section 3 / Table 2 |
| Accuracy Against Sphere Radius | `poster_radius.pdf` | `lfp2gene/lab/2026-11-23_location_baseline/` (D13 / D14) |
| Scaling With Training Compute | `poster_compute.pdf` | `lfp2gene/lab/2026-11-25_training_flops/` (D15) |
| Conclusions | | paper + the two new results |

The `poster_*.pdf` figures are re-plots of saved numbers (nothing refit), made by
`lfp2gene/lab/2026-12-05_poster_figures/make_poster_figs.py` in the paper's colours and sized for one poster
column; every plotted value is in that folder's `figs/poster_numbers.csv`. The new results differ from the paper's
setting: 477 genes shared by Zhuang-ABCA and Allen WMB, embeddings from whole recordings, base (95M) and large
(318M) ManipDistc encoders; the poster says so in the first new block.

## Build

```bash
make            # tectonic (XeTeX); on Torch: /scratch/sd5963/conda_envs/tex/bin/tectonic
# keep tectonic's package cache off /home (inode cap):
TECTONIC_CACHE_DIR=/scratch/pl2820/.cache/tectonic make TECTONIC=/scratch/sd5963/conda_envs/tex/bin/tectonic
```

Overleaf: upload the folder and choose XeLaTeX (Menu → Settings → Compiler) for the same output as `make`.

## Open items

- QR codes point to the LFPformer encoder (website, GitHub, Hugging Face). Lfp2Gene's own repo still returns 404
  (2026-12-05); a commented `\qrpanel` line in the QR strip is ready for when it is public. The project page
  (lawrencelu0904.github.io/Lfp2Gene-page) is live and could take a QR code instead.

## Credits

Layout: [Gemini](https://github.com/anishathalye/gemini) beamerposter theme (MIT, see `LICENSE.md`) with the NYU
colour theme, as in the LFPformer poster. Icons in `logos/icons/`: GitHub mark and globe from
[Octicons](https://github.com/primer/octicons) (MIT); the Hugging Face logo is a trademark of its owner, used to point to the encoder weights.
