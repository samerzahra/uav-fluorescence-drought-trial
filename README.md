# Drone chlorophyll fluorescence in a wheat drought trial

Plot-level analysis of drone-based chlorophyll fluorescence (PhiPSII) and NDVI in a winter wheat drought trial.

**Question:** Does fluorescence detect drought stress and genotype differences earlier than NDVI, and can it predict the yield response?

> The dataset is simulated for practice purposes. Column names are in German, as delivered by a (fictional) breeding partner.

## Key results

Presentation of the results (German): [`slides/ergebnisse.pdf`](slides/ergebnisse.pdf)

- Fluorescence detects drought stress **two weeks earlier** than NDVI (significant from flight 2 vs. flight 4).
- Genotype differences in the drought response (genotype × treatment) appear **three weeks earlier** (flight 2 vs. flight 5).
- At flight 2, the PhiPSII tolerance index ranks the genotypes like the final yield response (Spearman ρ = 0.94, 95 % CI 0.75–0.99), **about 11 weeks before harvest**. NDVI at the same flight: ρ = 0.33 (not significant).
- The four most tolerant genotypes selected at flight 2 are exactly the four most tolerant by yield.
- Drone PhiPSII agrees well with handheld PAM measurements over all flights (R² = 0.95, RMSE = 0.046), with a small systematic offset (bias = +0.04). Within single flights, R² rises from 0.42 (flight 1, small differences between plots) to 0.93 (flight 5).

![Relative drought effect over time](results/time_course_relative.png)

![PhiPSII tolerance index vs. yield index](results/tolerance_phipsii_vs_yield.png)

## Data

- 12 winter wheat genotypes, 2 water treatments (irrigated / rainout shelter), 4 blocks, split-plot design
- 96 plots of 1.5 m × 6 m
- 5 drone flights from 6 May to 3 June 2026: PhiPSII and NDVI orthomosaics, 10 cm, EPSG:25832
- Handheld PAM measurements on 16 reference plots, grain yield and heading date per plot, field notes

## Workflow

| Notebook | Issue | Content |
|---|---|---|
| `01_load_data` | #1 | Load data, CSV formats, CRS check and reprojection, visual checks |
| `02_plot_metrics` | #2 | Inner buffer 0.2 m, canopy mask NDVI > 0.5, plot medians per flight |
| `03_quality_control` | #3 | Checks of PAM and yield data |
| `04_validation_pam` | #4 | Drone vs. handheld PAM |
| `05_drought_effect` | #5 | Time course, split-plot tests, genotype × treatment |
| `06_tolerance_ranking` | #6 | Tolerance index and rank correlation with yield |

All data decisions are documented in [`docs/qc_log.md`](docs/qc_log.md).

## Key methodological choices

- **Polygons reprojected, not rasters**, so pixel values stay unchanged
- **Canopy mask from NDVI (structure), metric from PhiPSII (physiology)**, so stressed canopy is not discarded
- **Relative comparison within block and flight** removes light effects (midday flight 3, PAR 1650)
- **Water treatment tested at strip level (n = 4)** to avoid pseudo-replication

## Limitations

- Fluorescence shows the photosynthetic status at the time of the flight. It does not capture phenology or events after the last flight (example G07: about 5 days earlier heading, so the heat of 6–10 June hit it in early grain filling rather than at anthesis).
- Only 4 replicates of the water treatment, so the test has low power for small effects.
- Drone and PAM differ by a small offset; absolute values would need a calibration.
- One site, one season and 12 genotypes (simulated data): the early ranking must be confirmed across years and sites before it is used for selection.

## Repository structure

```
data/             input data (simulated)
docs/             task description, QC log
notebooks/        analysis notebooks 01–06
results/          tables and figures
slides/           presentation (German)
environment.yml   conda environment
```

## How to run

```
conda env create -f environment.yml
conda activate uav-fluoreszenz
```

Open the notebooks in VS Code or Jupyter and run them in order from 01 to 06.

## Author

Samer Zahra · M.Sc. Crop Science (University of Bonn), sensor-based crop production and data analysis