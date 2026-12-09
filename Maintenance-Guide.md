# Maintenance Guide

## When to update what

| Trigger | Update | Pages |
| --- | --- | --- |
| New field survey round | Append points and photos; export points and photos to the site | [[Field Data Collection]] §3 → [[Web Map]] §3 steps 3–4 |
| Trail opened, closed or rerouted | Edit `trailsFinal`; rerun analysis Steps 1–6; export trails and segments | [[Field Data Collection]] → [[Erosion Risk Analysis]] §3 → [[Web Map]] §3 steps 1–2 |
| Trail repaired (water bar, raised tread, paving) | Rerun Steps 3–6 if surface or cover changed (paving → C = 0) | [[Erosion Risk Analysis]] |
| New NAIP imagery (about every 2 years) | Reclassify land cover, check class codes, rerun Steps 3–6 | [[Erosion Risk Analysis]] §5 |
| New lidar DEM | Replace tiles, set `RECOMPUTE_TERRAIN = True`, rerun Steps 1–6; regenerate flow overlay | [[Erosion Risk Analysis]], [[Web Map]] §3 step 5 |
| New SSURGO version (yearly, usually September) | Check K values and map unit 37 in Web Soil Survey; update `K_TABLE` if changed | [[Erosion Risk Analysis]] §2 |

## Checklist for every update

- [ ] Edits saved in ArcGIS Pro (no open edit session)
- [ ] Field names unchanged (`Trail_Name`, `Trail_Type`, `Surface_Type`, `Name`, `Category`, `PointID`, `LINE_ID`, `RISK_MAX`)
- [ ] Analysis Steps 1–6 rerun in order if trails changed
- [ ] Web files exported as GeoJSON in WGS 84, same file names
- [ ] Site tested locally (`python -m http.server`)
- [ ] `?v=` bumped in `index.html` if `script.js` or `style.css` changed
- [ ] Pushed to `main`; live site checked

## Field priorities from the 2026 analysis

`trail_priority_list.csv` (from Step 4) lists the 51 stable high-risk segments with coordinates, grouped into 32 short problem sections. Suggested responses:

| Process type | Typical fix |
| --- | --- |
| Erosion-dominated | Water bars / grade dips, reroute fall-line sections |
| Wetness-dominated | Raise the tread, add drainage or a culvert, boardwalk in the floodplain |
| Both | Treat first: usually where a trail descends to the creek |

A field check of these segments (photo and a simple erosion rating) is the most useful next step to validate the model.
