Analysis scripts in run order. All scripts are Python for ArcGIS Pro (arcpy + numpy only; pandas and scipy are not needed, because Windows Application Control blocks their DLLs on the lab machine). Copies live in the `analysis/` folder of the repository.

| # | Page | File | Needs |
|---|------|------|-------|
| 1 | [Step 1 – Terrain and trail segments](Script-Step-1-Terrain) | `step1_terrain.py` | — |
| 2 | [Step 2 – Wetness indicators and NAIP NDVI](Script-Step-2-Wetness-and-NDVI) | `step2_wetness_ndvi.py` | Step 1 |
| 3 | [Step 2b – NDVI check (read-only)](Script-Step-2b-NDVI-Check) | `step2b_ndvi_check.py` | Step 2 |
| 4 | [Step 3 – K and C factors, erosion and wetness indices](Script-Step-3-Index) | `step3_index.py` | Steps 1–2, soil shapefile, rf18 |
| 5 | [Step 3b – Land-cover fractions and C-value sensitivity](Script-Step-3b-C-Sensitivity) | `step3b_c_sensitivity.py` | Step 3 |
| 6 | [Step 4 – Process types, stable high-risk list, summaries](Script-Step-4-Bivariate) | `step4_bivariate.py` | Step 3 |
| 7 | [Step 5 – Results map and layout](Script-Step-5-Map) | `step5_map.py` | Step 4 |
| 8 | [Step 6 – Combined score RISK_MAX](Script-Step-6-RISK_MAX) | `step6_risk_max.py` | Step 4 |
| 9 | [Step 7 – Effect of land cover on the erosion ranking (read-only)](Script-Step-7-C-Effect) | `step7_c_effect.py` | Step 3 |
| 10 | [Step 9 – Trail closure (pruning) scenario](Script-Step-9-Prune-Scenario) | `step9_prune_scenario.py` | Step 6 |
| 11 | [Presentation figures](Script-Make-Figures) | `make_figures.py` | Steps 1–6 |
| 12 | [911 Emergency Trail Marker map](Script-911-Marker-Map) | `map_911_markers.py` | Field data (signsFinal) |

**Minimum run to rebuild the web-map score:** Step 1 → 2 → 3 → 4 → 6, then export `trail_segments` (LINE_ID, RISK_MAX) to `data/trialSegments.geojson` (see [Maintenance Guide](Maintenance-Guide)). Steps 2b, 3b, 7 are read-only checks; Step 5 and *Presentation figures* make maps; Step 9 is optional.

Common setup: set `GDB`, `TRAILS`, `BOUNDARY`, the DEM, NAIP, soil and `rf18` paths at the top of each script. Close attribute tables and map layers that use an output before rerunning, or the file stays locked (ERROR 010240 / 000496).

[← Erosion Risk Analysis](Erosion-Risk-Analysis)