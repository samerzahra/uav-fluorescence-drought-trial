# Quality control log

Simulated winter wheat drought trial 2026. Decisions made during data preparation (issues #1–#3, #22).

| # | Data | Issue | Decision | Reason | Notebook |
|---|---|---|---|---|---|
| 1 | Plot polygons | CRS is EPSG:4326, rasters are EPSG:25832 | reproject polygons to EPSG:25832 | lossless for vectors; reprojecting rasters would resample the values | 01 |
| 2 | CSV files | different separators and decimal marks | read each file with explicit `sep` / `decimal` | partner exports are not uniform | 01 |
| 3 | Plot IDs | `Parzelle` (GeoJSON, CSVs) vs. `plot_id` (design) | rename to `plot_id`, join with `validate="one_to_one"` | consistent joins, duplicate IDs would stop the code | 02 |
| 4 | Rasters | mixed pixels at plot edges, weeds in alleys | inner buffer 0.2 m | removes edge and weed pixels | 02 |
| 5 | Rasters | bare soil inside plots | canopy mask NDVI > 0.5, median per plot | mask from structure, metric from physiology | 02 |
| 6 | Flight 4 | incomplete mosaic at the eastern edge of block 1 (6.7 % NoData) | plots with < 80 % valid pixels set to missing (1007, 1008, 1015, 1016, 1023, 1024) | partial coverage may not represent the plot | 01, 02 |
| 7 | Flight 3 | midday flight, PAR 1650 | keep; no absolute comparison across flights | lower PhiPSII in all plots is a light effect, not drought; relative values or flight as factor in #5 | 01, 02 |
| 8 | Plot 2010 | wild boar damage from 2026-05-22 | keep drone metrics, exclude from yield analysis | canopy mask protects PhiPSII; yield reduced by the damage | 02, 03 |
| 9 | PAM | 1 exact duplicate row | remove one copy | double data entry | 03 |
| 10 | PAM | 1 plot ID with prefix "P" | remove prefix | unambiguous, ID exists in the design | 03 |
| 11 | PAM | decimal comma in some values | convert to decimal point | formatting only | 03 |
| 12 | PAM | PhiPSII = 6.14 (plot 4018, 2026-05-27, leaf 2) | remove | physically impossible; correct value unknown; 2 leaves remain | 03 |
| 13 | Yield | plot 4008 −20 % vs. group median | keep | sandy knoll in block 4, plausible drought response | 03 |
| 14 | Yield | G07 heading ~5 days earlier | keep, interpret with care | genotype trait, check in #6 | 03 |
| 15 | PAM | two operators (AK, TB) | no correction | no relevant offset (TB − AK = 0.005, p = 0.33) | 04 |
