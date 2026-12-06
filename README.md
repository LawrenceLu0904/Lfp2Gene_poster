# LFP2Gene: NeurIPS 2026 Workshop on Foundation Models for the Brain and Body poster

Poster for **LFP2Gene: Recovering Local Molecular Composition from Local Field Potentials**
(Sydney, Saturday 12 December 2026, Hall 1; poster sessions 10:40-12:00 and 15:30-17:00).

![poster preview](poster_preview.png)

- `poster.tex`: poster source, **61 × 85 cm portrait** (2 columns + a strip with two QR codes, funding and references)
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
Figure 3 (CCA components), then two results from after the paper (cell types, compute), chosen with the advisor on 2026-12-05. A third
new result (correcting a registration error) was dropped as too weak. Table 2 and the supplementary figures are left
out for space.

| Block | Figure file | Source |
|---|---|---|
| Overview | | paper Section 1 |
| From LFPformer to LFP2Gene | `lfp2gene_new.pdf` (repo root) | Lawrence's combined architecture figure (2026-12-05): (a) CCF bridge, (b) LFPformer, (c) MLP decoder; text from the paper's Section 2 and appendix "Pretraining details". Two labels corrected in the PDF itself on 2026-12-06 (embedding "768-d" to "1024-d", PCA panel "MaskPred" to "LFPformer"): the old text was removed and the new text drawn in TeX Gyre Heros (the Helvetica clone), because the embedded Helvetica subset lacks the glyphs. The figure's source file still has the old labels |
| Decoding Local Gene Expression | `fig2_metrics.pdf`, panel (a) only (clipped) | paper Fig. 2, Section 3 |
| All Representations Compared | (table) | paper Table 1 |
| Structure Shared with Genes | `fig3_interpret.pdf` | paper Fig. 3, unchanged (95% of the column width); CCF and region-removed numbers from Section 3 / Table 2 |
| Predicting Cell-Type Composition | `poster_celltype_baselines.pdf` | `lfp2gene/lab/2026-12-05_celltype_baselines/` (Table 1 for cell types: Table 1's seven representations, channels, 34 test mice and MLP decoder, on 5,322 cluster proportions at 400 um, summed to 5 taxonomy levels; region average of the true region for reference). Replaced the sphere-radius figure on 2026-12-05, then the R1 encoder-only plot (`poster_celltype.pdf`) the same day |
| Scaling With Training Compute | `poster_compute.pdf` | `lfp2gene/lab/2026-11-25_training_flops/` (D15) |
| Conclusions | | paper + the two new results |

The `poster_*.pdf` figures are made by `lfp2gene/lab/2026-12-05_poster_figures/make_poster_figs.py` in the paper's
colours and sized for one poster column; every plotted value is in that folder's `figs/poster_numbers.csv`. The
compute figure re-plots saved numbers in a setting that differs from the paper's: 477 genes shared by Zhuang-ABCA and
Allen WMB, embeddings from whole recordings, base (95M) and large (318M) ManipDistc encoders. The cell-type figure
comes from a new run (`lfp2gene/lab/2026-12-05_celltype_baselines/`) in the paper's own setting: Table 1's
embeddings, channels and decoder, with cell-type proportions as the target.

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

- Bottom strip (2026-12-06, Lawrence): two QR codes, LFP2Gene
  (https://neuroinformaticslab.com/lfp2gene/, the lab address that redirects to lawrencelu0904.github.io/Lfp2Gene-page)
  and LFPformer (https://neuroinformaticslab.com/lfpformer/, which redirects to lfpformer-nyu.vercel.app), then the
  funding line and the references. Each code has its name and short url to its right, centred on the code. Codes are 2.4 cm, error-correction level L (fewer, larger modules); both decode to their URLs
  (OpenCV, from a 300 dpi render of poster.pdf). To make room: fig2 width 0.845, fig3 0.94, tighter rule spacing.
  The earlier QR row (website, LFPformer GitHub, Hugging Face) was removed on 2026-12-05.

## Credits

Layout: [Gemini](https://github.com/anishathalye/gemini) beamerposter theme (MIT, see `LICENSE.md`) with the NYU
colour theme, as in the LFPformer poster. Icons in `logos/icons/`: GitHub mark and globe from
[Octicons](https://github.com/primer/octicons) (MIT); the Hugging Face logo is a trademark of its owner, used to point to the encoder weights.
