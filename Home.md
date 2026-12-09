# Spring Creek Forest Trail Explorer — Documentation

This wiki explains how to **reproduce and maintain** the trail survey data, the trail erosion-risk analysis, and the public web map for Lee F. Jackson Spring Creek Forest Preserve (Garland, Texas).

- **Public web map:** https://jiachenguiuc.github.io/mapOnline26Fall/
- **Source code and web data:** https://github.com/Jiachenguiuc/mapOnline26Fall

## Pages

| Page | What it covers |
| --- | --- |
| [[Field Data Collection]] | How the trail lines and field survey points (signs, amenities, habitat, photos) were collected, their attribute schema, and how to add new surveys |
| [[Erosion Risk Analysis]] | Inputs, model, and the step-by-step ArcGIS Pro / Python workflow that produces the risk score for every 10 m trail segment |
| [[Web Map]] | How the website is built, which data files it reads, how to update them, and how to publish |
| [[Maintenance Guide]] | What to update, when, and a checklist for each update |

## Project components at a glance

```
Field survey (Oct 2026)          Analysis (ArcGIS Pro + Python)          Web map (GitHub Pages)
─────────────────────────        ────────────────────────────────        ──────────────────────
Trail lines (trailsFinal)   ──►  10 m trail segments                ──►  data/trialSingle.geojson
Survey points (signsFinal)  ──►  Erosion index E + Wetness index W  ──►  data/trialSegments.geojson
Point photos                     Risk score RISK_MAX                ──►  data/signage.json
                                 Flow accumulation raster           ──►  data/images/, image-manifest.json
                                                                    ──►  data/analysis/flowacc-overlay.png
```

## Software

- ArcGIS Pro 3.x with the Spatial Analyst (or Image Analyst) extension
- ArcGIS Pro's built-in Python environment (`arcgispro-py3`); the analysis scripts use only `arcpy` and `numpy`
- Any text editor and a web browser for the web map; no build step is needed

## Contributor

Jiacheng — field data collection (trail and survey points), erosion-risk analysis, and web map development. See [[Roles and Contributions]].
