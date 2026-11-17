# LFP2Gene: NeurIPS 2026 Brain & Body Foundation Models workshop poster

Poster for **LFP2Gene: Recovering Local Molecular Composition from Local Field Potentials**.

![poster preview](poster_preview.png)

- `poster.tex`: poster source (120 × 80 cm landscape, 4 columns)
- `poster.pdf`: compiled poster
- `figures/`: the camera-ready paper's figures, copied unchanged as vector PDFs from
  `NeurIPs-Workshop/Main-Camera-ready-figures/`
- `logos/`, `fonts/Roboto/`, `beamertheme*.sty`, `Makefile`: from the LFPformer poster template
  (github.com/subro608/lfpformer_poster)

Every number and claim is taken from the camera-ready paper (`NeurIPs-Workshop/LFP2GENE_workshop_final.tex`):
Table 1 (all representations), Table 2 (region label), Sections 3.1 to 3.4 and Figures 1 to 3, Supp. Figs (insertion, CCA on the brain).

| Block | Figure file | Paper source |
|---|---|---|
| Method | `lfp2gene_pipeline.pdf` | Fig. 1 |
| Decoding local gene expression | `fig2_metrics.pdf` | Fig. 2 |
| All representations compared | (table) | Table 1 |
| One held-out insertion | `fig_insertion_53b58cc3_table1.pdf` | Supp. Fig. (insertion) |
| Structure shared with genes | `fig_cca_cubes_stacked.pdf` | Supp. Fig. (CCA components on the brain) |
| Removing brain-region identity | (table) | Table 2 |
| What the shared components contain | `fig3_interpret.pdf` | Fig. 3 |
| spare | `cca_pls_matrices.pdf` | Supp. Fig. (CCA/PLS matrices) |

## Build

```bash
make            # tectonic (XeTeX); on Torch: /scratch/sd5963/conda_envs/tex/bin/tectonic
# keep tectonic's package cache off /home (inode cap):
TECTONIC_CACHE_DIR=/scratch/pl2820/.cache/tectonic make TECTONIC=/scratch/sd5963/conda_envs/tex/bin/tectonic
```

Overleaf: upload the folder and choose XeLaTeX (Menu → Settings → Compiler) for the same output as `make`.

## Open items

- QR codes point to the LFPformer encoder (website, GitHub, Hugging Face). Lfp2Gene's own repo and Pages site
  returned 404 on 2026-11-16; a commented `\qrpanel` line in the last block is ready for when they are public.
- Check the workshop's poster size and orientation; the template's 120 × 80 cm landscape is kept.
- Footer workshop name: "NeurIPS 2026 Workshop on Brain & Body Foundation Models" (check the official wording).

## Credits

Layout: [Gemini](https://github.com/anishathalye/gemini) beamerposter theme (MIT, see `LICENSE.md`) with the NYU
colour theme, as in the LFPformer poster. Icons in `logos/icons/`: GitHub mark and globe from
[Octicons](https://github.com/primer/octicons) (MIT); the Hugging Face logo is a trademark of its owner, used to point to the encoder weights.
