# Web Map

**Live site:** https://jiachenguiuc.github.io/mapOnline26Fall/

A static website (HTML + CSS + JavaScript, no build step) hosted on GitHub Pages. It shows the surveyed trails, the field survey points with photos, the preserve boundary, and an **Erosion risk analysis** mode that colors trail segments by risk.

## 1. Repository layout

| Path | Purpose |
| --- | --- |
| `index.html` | Page structure: header, sidebar (search, filters, trail list), map panel, legend |
| `style.css` | All styling; mobile layout below 760 px width |
| `script.js` | Map logic: loads data, draws layers, filters, popups, analysis mode |
| `risk.js` | `quantileBreaks()` — nearest-rank quantile breaks for the risk classes |
| `data/` | All data the site reads (table below) |
| `tools/prepare_flow_overlay.py` | Builds the flow-accumulation web overlay (PNG + JSON) from the ArcGIS grid |
| `tools/update_image_manifest.py` | Rebuilds `data/image-manifest.json` from the photo folders |
| `.nojekyll` | Tells GitHub Pages to serve files as-is |
| `.gitignore` | Keeps desktop GIS rasters and temporary files out of the repo |

**Libraries:** Leaflet 1.9.4 (loaded from unpkg); basemap tiles from OpenStreetMap.

## 2. Data files the site reads

| File | Content | Fields the site uses |
| --- | --- | --- |
| `data/trialSingle.geojson` | Trail sections | `Trail_Name`, `Trail_Type`, `Surface_Type`, `OBJECTID` |
| `data/trialSegments.geojson` | 10 m analysis segments | `LINE_ID` (= `OBJECTID` of the trail section), `RISK_MAX` |
| `data/LeeFJacksonBoundary.geojson` | Preserve boundary | `Preserve`, `Owner`, `Location`, `Parcel_Num` |
| `data/signage.json` | Survey points | `Name`, `Category`, `PointID` |
| `data/image-manifest.json` | `PointID` → list of photo file paths | — |
| `data/images/<PointID>/…` | Point photos | — |
| `data/analysis/flowacc-overlay.png` + `.json` | Flow-accumulation image and its bounds / stretch | `bounds`, `stretch` |

All GeoJSON must be in **WGS 84 (EPSG:4326)**. Field names are case-sensitive.

**How the analysis mode works:** the *Erosion risk analysis* button switches the trail layer to `trialSegments.geojson`. Each segment inherits `Trail_Name`, `Trail_Type` and `Surface_Type` from the trail section whose `OBJECTID` equals its `LINE_ID`. Segments are colored in five quantile classes of `RISK_MAX` (Very low → Very high), computed in the browser.

## 3. Updating the data

Run these after new field surveys or a new analysis run.

1. **Trail sections** — export `trails_single` (created by analysis Step 1; its `OBJECTID` matches the segments' `LINE_ID`):
   Geoprocessing → **Features To JSON** → Output `trialSingle.geojson`, check **Output to GeoJSON** and **Project to WGS_1984**.
2. **Risk segments** — export `trail_segments` the same way to `trialSegments.geojson`. Keep at least `LINE_ID` and `RISK_MAX`; `PROC_TYPE`, `E_PCT` and `W_PCT` can be kept for future use.
3. **Survey points** — export `signsFinal` to `signage.json` (same tool and options).
4. **Photos** — put each point's photos in a folder named after its `PointID`: `data/images/<PointID>/` (jpg, jpeg, png, webp or gif). Then run
   ```bash
   python tools/update_image_manifest.py
   ```
   It rebuilds `data/image-manifest.json` and prints how many photos and points it indexed.
5. **Flow overlay** (only if the DEM changed) — in ArcGIS Pro, save the log-transformed flow-accumulation raster (FlowAcc_Log) as an Esri grid at `data/images/flowacc_log`, then run
   ```bash
   python tools/prepare_flow_overlay.py
   ```
   It needs `rasterio`, `numpy` and `pillow` (install them in a separate Python environment if ArcGIS Pro's environment blocks them). It reprojects the grid to Web Mercator, clips it to the preserve boundary, stretches it (0.5% / 99.5% percentile clip, light-cyan → blue) and writes `data/analysis/flowacc-overlay.png` and `.json`. The source grid itself is excluded from Git by `.gitignore`.
6. Replace the files in `data/`, keeping the same file names.

> Exporting `trailsFinal` instead of `trails_single` breaks the link between segments and trail names, because the IDs differ.

## 4. Testing locally

The page loads data with `fetch`, so it must be served over HTTP (opening `index.html` directly from disk will not load the data):

```bash
cd mapOnline26Fall
python -m http.server 8000
```

Open http://localhost:8000, then check: the trail list fills, filters work, points show photos, and the *Erosion risk analysis* button colors the segments.

## 5. Publishing

1. Commit and push to the `main` branch.
2. GitHub Pages publishes the repository root automatically (Settings → Pages shows the source and status). Changes appear within a few minutes.
3. If you changed `script.js` or `style.css`, change the `?v=` value after the file name in `index.html` so browsers load the new version instead of a cached copy.

## 6. Common edits

| Task | Where |
| --- | --- |
| Map start position / zoom | `script.js`: center `[32.964, -96.653]`, zoom 16 |
| Trail type colors | `script.js`: `TYPES` |
| Point category colors / icons | `script.js`: `POINT_COLORS` |
| Boundary style | `script.js`: color `#007bff`, weight 4 |
| Number of risk classes | `script.js`: the `quantileBreaks(…)` call (currently 5 classes) |
| Page text | `index.html` |
