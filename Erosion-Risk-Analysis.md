# Erosion Risk Analysis

Every trail is cut into ~10 m segments. Each segment gets an **erosion index** (water running down the tread), a **wetness index** (ponding, mud and flooding), and a combined **risk score** used on the web map.

## 1. Model

**Erosion index (trail-adapted RUSLE)**

```
E = K × LS_trail × C × (0.5 + 0.5·A)
```

| Term | Meaning | How it is computed |
| --- | --- | --- |
| K | Soil erodibility | SSURGO K factor, whole soil, surface layer (0.20–0.28) |
| LS_trail | RUSLE slope length–steepness, on the tread | McCool equations; slope = along-trail grade; slope length = distance down the tread from the nearest grade reversal (max 150 m) |
| C | Tread exposure | Random Forest land cover (NAIP 2018), mean within ±3 m of the centerline: bare 1.0, tree 0.9, grass 0.1, developed 0; water pixels ignored |
| A | Slope alignment | \|cos φ\|, φ = angle between trail and fall line; 0.5 where the hillslope is under 2% |
| R, P | Rainfall erosivity, support practice | Constant across the preserve, so omitted |

**Wetness index (AHP-weighted)**

| Component | Weight | How it is computed |
| --- | --- | --- |
| Low points | 0.33 | Tread low point where two downhill runs meet; scaled by contributing tread length / 100 m |
| Drainage crossings | 0.33 | Max flow accumulation within ±2 m of the segment (log, rescaled) |
| TWI | 0.17 | ln(a / tan β), mean along the segment |
| Floodplain | 0.17 | 1 if the segment lies on SSURGO map unit 37 (Frio silty clay, frequently flooded) |

Consistency ratio CR = 0.00.

**Risk score**

```
RISK_MAX = max(E_PCT, W_PCT)
```

`E_PCT` and `W_PCT` are percentile ranks of E and W across the network. A segment is high-risk if it ranks high on either process. `PROC_TYPE` labels each segment: **Both**, **Erosion**, **Wetness** (top 20% of one or both indices) or **Other**.

## 2. Inputs

| Dataset | Source | Path used in the scripts |
| --- | --- | --- |
| 1 m lidar DEM (2 tiles, 2018) | USGS 3DEP | `USGS_1M_14_x71y365_TX_Pecos_Dallas_2018_D19.tif`, `…x72y365…tif` |
| NAIP 2018, 0.6 m, 4-band | USDA NAIP | `m_3209603_ne_14_060_20181126.tif` |
| Land cover | Random Forest classification of NAIP 2018 (see §5) | `rf18` |
| Soils | SSURGO, Dallas County TX113, version 24 (2026-09-03), via Web Soil Survey | `soilmu_a_aoi.shp` + K values typed in `step3_index.py` |
| Preserve boundary | Project data | `ai4ess.gdb\LeeFJacksonBoundary` |
| Trails | [[Field Data Collection]] | `ai4ess.gdb\trailsFinal` |

All paths are set in the **Parameters** block at the top of each script. Change them there only.

## 3. Running the workflow

The scripts are in the `analysis/` folder of the repository. The full English source of every script, in run order, is on the wiki: **[Analysis Scripts](Analysis-Scripts)** (click a script name in the table below to open its page). Open ArcGIS Pro, open the project, create a Notebook (Insert → New Notebook), and run each script in its own cell **in this order**:

| Step | Script | Output |
| --- | --- | --- |
| 1 | [`step1_terrain.py`](Script-Step-1-Terrain) | DEM mosaic/clip, hillshade, slope, flow accumulation, smoothed DEM; **rebuilds `trail_segments`** with grade, alignment, tread flow length, LS_trail |
| 2 | [`step2_wetness_ndvi.py`](Script-Step-2-Wetness-and-NDVI) | TWI, low points, NAIP NDVI fields |
| 2b (optional) | [`step2b_ndvi_check.py`](Script-Step-2b-NDVI-Check) | Correlation report only |
| 3 | [`step3_index.py`](Script-Step-3-Index) | K, floodplain, C, E_IDX, W_IDX, RISK_IDX, sensitivity analysis, P_TOP20; `trail_segments_risk.csv` |
| 3b (optional) | [`step3b_c_sensitivity.py`](Script-Step-3b-C-Sensitivity) | Land-cover fractions per segment; C-value scenarios |
| 4 | [`step4_bivariate.py`](Script-Step-4-Bivariate) | PROC_TYPE, STABLE_HIGH, PRIORITY; `trail_priority_list.csv`, `trail_summary_by_type.csv` |
| 5 | [`step5_map.py`](Script-Step-5-Map) | Map + layout of process types |
| 6 | [`step6_risk_max.py`](Script-Step-6-RISK_MAX) | E_PCT, W_PCT, **RISK_MAX** (the score used on the web map) |
| 7 (optional) | [`step7_c_effect.py`](Script-Step-7-C-Effect) | Effect of C on the erosion ranking |
| 9 (optional) | [`step9_prune_scenario.py`](Script-Step-9-Prune-Scenario) | Trail-closure scenario (mark segments with `PRUNE = 1`) |
| — | [`make_figures.py`](Script-Make-Figures) | All report / presentation maps as PNG |

Step 8 (an RF 2024 land-cover validation) was dropped: the 2024 classification showed a systematic bias, so its results are not reliable and the script is not published. The numbering jumps from 7 to 9 for that reason.

**Rules**

- Steps 1 → 6 must run in order. Step 1 deletes and rebuilds `trail_segments`, so every later field is lost until Steps 2–6 run again.
- Set `RECOMPUTE_TERRAIN = True` in Step 1 only when the DEM, boundary or smoothing window changes; otherwise the terrain rasters are reused.

## 4. Output fields on `trail_segments`

| Field | Meaning |
| --- | --- |
| `LINE_ID`, `SEG_NO` | Parent trail (`trails_single` OBJECTID) and segment order |
| `GRADE_PCT`, `ALIGN`, `LAMBDA_M`, `LS_TRAIL` | Terrain metrics |
| `K_FACTOR`, `FLOOD`, `C_FACTOR`, `MUSYM` | Soil and cover |
| `E_IDX`, `W_IDX` / `E_PCT`, `W_PCT` | Indices (0–1) / percentile ranks |
| `RISK_MAX` | **Final risk score** |
| `PROC_TYPE` | Both / Erosion / Wetness / Other |
| `STABLE_HIGH`, `P_TOP20`, `PRIORITY` | Robust high-risk flag, Monte Carlo frequency, priority rank |
| `RISK_IDX`, `RISK_CLASS` | Earlier 50/50 weighted score (kept for comparison) |

## 5. Land-cover classification (C factor)

1. Imagery tab → Classification Wizard on `naip2018_clip`, supervised, pixel-based.
2. Classes: 1 Water, 2 Bare Soil, 3 Grass, 4 Tree, 5 Developed (training samples: `trainingSamples18`).
3. Classifier: Random Trees, 100 trees, depth 30, 2000 samples per class, no segmented image.
4. Save the classifier definition with an `.ecd` extension **in a folder, not in a geodatabase**.
5. Accuracy assessment (101 random points): overall accuracy 85.1%, Kappa 0.80. Water is over-predicted (tree shadows), which is why water pixels are ignored in C.
6. **Check the class codes** before running Step 3: open the classified raster's attribute table and confirm Value ↔ class name. `C_TABLE` in `step3_index.py` and `step3b_c_sensitivity.py` must use the same codes.

## 6. Results (trailsFinal, 331 segments, December 2026)

| Measure | Value |
| --- | --- |
| Median along-trail grade | 2.0% (12 segments > 10%) |
| Segments on the floodplain | 167 of 331 |
| Correlation of E and W | ρ = −0.33 |
| Stable high-risk segments | 51, grouped into 32 problem sections (longest 40 m) |
| Process types | Erosion 62, Wetness 62, Both 5, Other 202 |

## 7. Troubleshooting

| Message | Cause and fix |
| --- | --- |
| `ERROR 000496: Table is being edited` | An edit session is open. Edit tab → **Save**, then rerun. |
| `ERROR 010240: Could not save raster dataset` | Output locked by a map layer. The scripts remove their own layers automatically; otherwise remove the layer or restart the Notebook kernel. |
| `DLL load failed … Application Control policy has blocked this file` | The computer blocks pandas / scipy. The scripts do not need them; do not add those imports. |
| `ERROR 000814: Invalid file type` (classification) | Classifier output name lacks `.ecd`, or was placed in a geodatabase. |
| A field is missing in the Symbology field list | Remove the layer and add it again from the geodatabase (field list is cached). |
