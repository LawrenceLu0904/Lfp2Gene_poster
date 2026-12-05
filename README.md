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
Figure 3 (CCA components), then two results from after the paper, chosen with the advisor on 2026-12-05. A third
new result (correcting a registration error) was dropped as too weak. Table 2 and the supplementary figures are left
out for space.

| Block | Figure file | Source |
|---|---|---|
| Overview | | paper Section 1 |
| From LFPformer to LFP2Gene | `lfp2gene_new.pdf` (repo root) | Lawrence's combined architecture figure (2026-12-05): (a) CCF bridge, (b) LFPformer, (c) MLP decoder; text from the paper's Section 2 and appendix "Pretraining details" |
| Decoding Local Gene Expression | `fig2_metrics.pdf`, panel (a) only (clipped) | paper Fig. 2, Section 3 |
| All Representations Compared | (table) | paper Table 1 |
| Structure Shared with Genes | `fig3_interpret.pdf` | paper Fig. 3, unchanged (95% of the column width); CCF and region-removed numbers from Section 3 / Table 2 |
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

Preview for this README: `pdftoppm -png -r 120 -singlefile poster.pdf poster_preview` (2882 × 4016 px). The PDF
itself is vector (text, header bar) plus images at 200+ ppi; a lower-dpi preview only looks blurry on GitHub.

Overleaf: upload the folder and choose XeLaTeX (Menu → Settings → Compiler) for the same output as `make`.

## Open items

- QR codes: Website = the project page (lawrencelu0904.github.io/Lfp2Gene-page, since 2026-12-05); GitHub and
  Hugging Face = LFPformer's code and weights. All three decoded from the PDF and checked. Lfp2Gene's own code
  repo still returns 404; a commented `\qrpanel` line in the QR strip is ready for when it is public.

## Credits

Layout: [Gemini](https://github.com/anishathalye/gemini) beamerposter theme (MIT, see `LICENSE.md`) with the NYU
colour theme, as in the LFPformer poster. Icons in `logos/icons/`: GitHub mark and globe from
[Octicons](https://github.com/primer/octicons) (MIT); the Hugging Face logo is a trademark of its owner, used to point to the encoder weights.
