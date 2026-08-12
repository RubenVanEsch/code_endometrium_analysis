# Analysis code: Human Embryo Implantation involves Fusion with the Endometrial Epithelium

Jupyter notebooks for the single-cell analyses reported in the accompanying manuscript.

## Notebooks

Run from the repository root — all paths inside the notebooks are relative (`./resources/`, `./plots/`).

1. `endometrium_organoids_analysis_manuscript.ipynb` (R) — organoid QC, doublet removal and clustering. Writes the `.RDS` used by notebook 2.
2. `endometrium_organoids_integration_manuscript.ipynb` (R) — Harmony integration of the organoids with the endometrium atlas epithelium.
3. `fetal_atlas_check_manuscript.ipynb` (R) — fetal endometrium atlas check and fusion-gene feature plots.
4. `in_vivo_endometrium_atlas_fusion_genes_manuscript.ipynb` (Python) — fusion-gene expression across the endometrium atlas.

Notebooks 1 and 2 must be run in that order; 3 and 4 are standalone. Each notebook opens with a header listing its inputs and outputs.

## Data

Input data is not included here. Place it under `resources/`; figures are written to `plots/`.

Published datasets used:

- Adult endometrium atlas (notebooks 2 and 4) — [Reproductive Cell Atlas, non-pregnant uterus](https://www.reproductivecellatlas.org/non-pregnant-uterus.html)
- Fetal endometrium atlas (notebook 3) — [Petropoulos–Lanner labs, human embryo stem datasets](https://petropoulos-lanner-labs.clintec.ki.se/resource/human_embryo_stem_datasets/psd.R3.6.em.seurat.ob.rds)

The endometrium organoid data generated for this study is available as described in the Data availability statement of the paper.

## Environment

R 4.4.3 and Python 3.14.2. Package versions are recorded in the `sessionInfo()` / `session_info()` output stored in each notebook, and in `environment_R.yml` and `environment_python.yml`.

## Citation

See `CITATION.cff`. Please cite the accompanying paper.

## License

MIT — see `LICENSE`.
