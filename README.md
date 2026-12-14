# SCSO

Code for "<paper title>" (<authors>, <year>): a benchmark of nine methods that predict
single-cell spatial transcriptomics or proteomics from H&E, against four baselines.

Results and source data: <Zenodo DOI>

| Step | Folder | What it does |
|---|---|---|
| 0 | `data/`, `codex_crc/` | Download public data, build per-cell tables, register H&E |
| 1 | `methods/st/benchmark/common/`, `methods/sp/benchmark/sp_common/` | Train/test splits |
| 2 | `methods/st/benchmark/<method>/`, `methods/sp/benchmark/<method>/` | Prepare inputs, train, predict |
| 3 | `methods/*/benchmark/baselines/` | Baselines B0-B3 |
| 4 | `methods/st/benchmark/eval/`, `methods/sp/benchmark/sp_eval/` | Metrics |
| 5 | `figures/` | One folder per figure panel |

Other experiments: `prime/` (Xenium Prime 5K, Atera), `xplatform/`, `trimodal/`,
`sp_codex_common/` (PhenoCycler), `sp_xplat_common/` (Orion and PhenoCycler).

## Methods

All models were trained from scratch on each fold.

| Arm | Method | Repository | Commit |
|---|---|---|---|
| RNA | GHIST | github.com/SydneyBioX/GHIST | 917456b |
| RNA | SpatialEx | github.com/KEAML-JLU/SpatialEx | c3e1e06 |
| RNA | sCellST | github.com/sysbio-curie/sCellST | 503e37a |
| RNA | iSCALE | github.com/amesch441/iSCALE | 18a0d83 |
| Protein | Rosie | gitlab.com/enable-medicine-public/rosie | 0477e5f |
| Protein | HEX | github.com/lilab-stanford/HEX | 84ca63d |
| Protein | GigaTIME | github.com/prov-gigatime/GigaTIME | 3bc2d88 |
| Protein | HistoPlexer | github.com/ratschlab/HistoPlexer | b378fc5 |
| Protein | SpatialEx+ | github.com/KEAML-JLU/SpatialEx | c3e1e06 |

Each method keeps its own licence. Our fixes to these repositories (crashes and memory only)
are in `methods/patches/`. UNI and MUSK weights need an access request on Hugging Face;
put UNI in `weights/UNI/`.

## Use

Run everything from the repository root (or set `SCSO_ROOT` to it).

```bash
bash methods/setup_upstream.sh                 # clone the repositories above, apply patches
bash methods/st/benchmark/GHIST/env_setup.sh   # one environment per RNA method; protein methods use SpatialEx's
```

Package versions are in `envs/`. Tested on Linux (RHEL 8), Python 3.10 and 3.11, one NVIDIA A100 (40 GB).
SLURM headers and `load_py310.sh` are specific to our cluster.

Quick check: extract `tables.tar.gz` and `figure_data.tar.gz` from Zenodo here, then

```bash
python figures/fig2/make_fig2a.py              # redraws Fig. 2a, CPU, a few seconds
```

`make_*.py` scripts redraw panels from the Zenodo tables; panels that show H&E or measured
per-cell maps also need the raw data. Which script draws which panel: `figures/README.md`.
Full rerun: steps 0-5; data sources are in `data/README.md`.

## Names

| Paper | Files and folders |
|---|---|
| B0, training mean | `B0_global*`, `B0__*`, `XB0_global_mean` |
| B1, morphology kNN | `B3_knn_uni_k*`, `B3k*`, `XB3_knn*` |
| B2, H&E-type mean | `B2_realistic*`, `B2_he_clf*`, `B2__*`, `XB2_he_type` |
| B3, true-type mean | `B1_oracle*`, `B1__*`, `XB1_oracle_type` |
| Fig. 5, downstream | `figures/fig6/` |
| Fig. 6, tri-modal | `figures/fig5/` |
| Panel letters | `figures/README.md` |
| PhenoCycler | `codex`, `SP_CODEX` |

MIT licence. Contact: <contact>
