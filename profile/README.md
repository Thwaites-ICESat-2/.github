# Thwaites-ICESat-2

Open-source glaciology tools and methodological modules built around NASA's **ICESat-2** mission (ATL03, ATL06), **ICESat/GLAS**, **ITS_LIVE**, **REMA**, and **Sentinel-1**, developed for studies of **Thwaites Glacier** and the **Thwaites Eastern Ice Shelf (TEIS)** in West Antarctica (2018–2026) at the Institute of Geosciences, University of Brasília.

Rather than burying reusable algorithms inside monolithic manuscript repositories, each repository below isolates a self-contained method with validation figures, unit tests, and known limitations documented transparently.

## Repositories

### Photon Clouds, Fracture, and Ice-Shelf Mechanics
- **[`dda-ice-py`](https://github.com/Thwaites-ICESat-2/dda-ice-py)** — Open $O(N)$ Python reimplementation of DDA-ice for ATL03 surface and crevasse detection (benchmarked against Negribreen, Herzfeld et al. 2021), plus a prominence/shape detector and advected REMA strip depth validation.
- **[`crevasse-depth-models`](https://github.com/Thwaites-ICESat-2/crevasse-depth-models)** — 2D Nye (zero-stress) and Linear Elastic Fracture Mechanics (LEFM) crevasse-depth models with firn density, remote ITS_LIVE v2 strain rates, spatially correlated Monte Carlo propagation, and RK4 upstream back-trajectories.
- **[`coupled-ssa-fem`](https://github.com/Thwaites-ICESat-2/coupled-ssa-fem)** — Pure-Python (`numpy`/`scipy`) 2D bilinear $Q_1$ finite-element solver for the coupled Shallow Shelf/Stream Approximation with an internal free grounding line and exact discrete adjoint gradients.

### Ice Mélange, Basal Melt, and Cloud-Native Velocity
- **[`is2-coherent-melange`](https://github.com/Thwaites-ICESat-2/is2-coherent-melange)** — Along-track classification of coherent ice vs. ice mélange from ICESat-2, RGT fixed-effects cycle series, two-level step-change break dating, and daily AMSR2/ERA5 forcing checks.
- **[`lagrangian-basal-melt-is2`](https://github.com/Thwaites-ICESat-2/lagrangian-basal-melt-is2)** — Lagrangian ice-shelf basal melt estimation over coherent ice, hydrostatic-thickness error evaluation against airborne MCoRDS radar, annual composite grounding lines, and an independent Eulerian flux-box check.
- **[`s1-cloud-veltrack`](https://github.com/Thwaites-ICESat-2/s1-cloud-veltrack)** — Cloud-native Sentinel-1 IW GRDH glacier velocity tracking via Microsoft Planetary Computer STAC and GDAL `/vsicurl/` windowed reads (no full-scene downloads).

### Basin Altimetry and Statistical Estimators
- **[`is2-repeat-track-ked`](https://github.com/Thwaites-ICESat-2/is2-repeat-track-ked)** — Vectorized ATL06 repeat-track fitting (ATL11 style), Kriging with External Drift (KED) normalized for the velocity proportional effect, ICESat/GLAS vs. ICESat-2 fixed effects, and exact EPSG:3031 scale-factor corrections.
- **[`glacio-stats`](https://github.com/Thwaites-ICESat-2/glacio-stats)** — Statistical estimators for polar altimetry: linear + annual-cycle OLS with AR(1)-adjusted standard errors, IMBIE-style moving-window rates, sparse IRLS-Huber regression, deterministic RGT block bootstrapping, and step-change permutation tests.

## Notes on code and licensing

- All repositories are licensed under **BSD-3-Clause**.
- All code (packages, scripts, functions, comments, configs, tests), documentation (`README.md`, `docs/`), and figures (`examples/generate_figures.py`, pure Python + `matplotlib`, zero R dependencies) are written in English and self-contained.
- Companion method notebooks and walk-throughs: [williamjot.github.io/thwaites-notebooks](https://williamjot.github.io/thwaites-notebooks/)
