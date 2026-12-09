[← Step 4 – Process types, stable high-risk list, summaries](Script-Step-4-Bivariate) · [All scripts](Analysis-Scripts) · [Step 6 – Combined score RISK_MAX →](Script-Step-6-RISK_MAX)

**File:** `analysis/step5_map.py`  
**Needs:** Step 4  
**Run in:** ArcGIS Pro Python window or a Notebook opened in ArcGIS Pro (Spatial Analyst license). Only edit the paths in the *Parameters* block.

Builds the “Trail Erosion Results” map and layout in ArcGIS Pro and exports a PNG.

```python
# -*- coding: utf-8 -*-
"""
Trail erosion analysis - Step 5: automatic map + layout + export
------------------------------------------------------------------
Must run in a Notebook / Python window inside ArcGIS Pro (uses the "CURRENT" project).
Creates a map "Trail Erosion Results" and a layout; existing maps are not changed.

Layers in the map (top to bottom)
  Process type     trail_segments by PROC_TYPE (unique values)
  Stable high risk segments with STABLE_HIGH = 1, thick black line underneath as an outline
  Erosion / wetness index  graduated colors (hidden by default; turn on for separate maps)
  Preserve boundary
  NAIP 2018 (semi-transparent)
  Hillshade
"""
import os
import arcpy

# ============================ Parameters ============================
GDB = r"C:\Users\zjc15\Downloads\ai4ess\ai4ess\ai4ess.gdb"
OUT_DIR = r"C:\Users\zjc15\Downloads\ai4ess\ai4ess"
MAP_NAME = "Trail Erosion Results"
LAYOUT_NAME = "Trail Erosion Layout"

# Legend labels
LABELS = {"Both": "Erosion + wetness",
          "Erosion": "Erosion-dominated",
          "Wetness": "Wetness-dominated",
          "Other": "Lower risk"}
COLORS = {"Both": [215, 25, 28],        # red
          "Erosion": [253, 141, 60],    # orange
          "Wetness": [44, 123, 182],    # blue
          "Other": [190, 190, 190]}       # light gray
LINE_W = {"Both": 3.5, "Erosion": 3.0, "Wetness": 3.0, "Other": 1.5}
NAIP_TRANSPARENCY = 55     # 0–100
PAGE_W, PAGE_H = 8.5, 11   # inches
DPI = 300
# ==============================================================

aprx = arcpy.mp.ArcGISProject("CURRENT")
p = lambda name: os.path.join(GDB, name)

# Delete a map / layout with the same name first, so the script can be rerun
for m in aprx.listMaps(MAP_NAME):
    aprx.deleteItem(m)
for l in aprx.listLayouts(LAYOUT_NAME):
    aprx.deleteItem(l)

m = aprx.createMap(MAP_NAME, "MAP")
for bl in m.listLayers():          # remove the basemap added automatically
    if bl.isBasemapLayer:
        m.removeLayer(bl)


def rgb(c, a=100):
    return {"RGB": list(c) + [a]}


# ---------- Base layers ----------
hs = m.addDataFromPath(p("hillshade"))
hs.name = "Hillshade (lidar 1 m)"
naip = m.addDataFromPath(p("naip2018_clip"))
naip.name = "NAIP 2018"
naip.transparency = NAIP_TRANSPARENCY

bnd = m.addDataFromPath(p("boundary"))
bnd.name = "Preserve boundary"
sym = bnd.symbology
sym.updateRenderer("SimpleRenderer")
sym.renderer.symbol.color = rgb([0, 0, 0], 0)
sym.renderer.symbol.outlineColor = rgb([0, 0, 0])
sym.renderer.symbol.outlineWidth = 1.5
bnd.symbology = sym

# ---------- Erosion / wetness index (hidden by default) ----------
def graduated(field, title, ramp_name):
    lyr = m.addDataFromPath(p("trail_segments"))
    lyr.name = title
    s = lyr.symbology
    s.updateRenderer("GraduatedColorsRenderer")
    s.renderer.classificationField = field
    s.renderer.classificationMethod = "Quantile"
    s.renderer.breakCount = 5
    ramps = aprx.listColorRamps(ramp_name)
    if ramps:
        s.renderer.colorRamp = ramps[0]
    for brk in s.renderer.classBreaks:
        brk.symbol.size = 3
    lyr.symbology = s
    lyr.visible = False
    return lyr


e_lyr = graduated("E_IDX", "Erosion index (E)", "Yellow to Red")
w_lyr = graduated("W_IDX", "Wetness index (W)", "Yellow-Green-Blue (Continuous)")

# ---------- Stable high risk (outline) ----------
st = m.addDataFromPath(p("trail_segments"))
st.name = "Stable high risk (P_TOP20 ≥ 0.8)"
st.definitionQuery = "STABLE_HIGH = 1"
s = st.symbology
s.updateRenderer("SimpleRenderer")
s.renderer.symbol.color = rgb([0, 0, 0])
s.renderer.symbol.size = 7
st.symbology = s

# ---------- Process type (main layer) ----------
pt = m.addDataFromPath(p("trail_segments"))
pt.name = "Degradation process"
s = pt.symbology
s.updateRenderer("UniqueValueRenderer")
s.renderer.fields = ["PROC_TYPE"]
for grp in s.renderer.groups:
    for it in grp.items:
        v = str(it.values[0][0])
        if v in COLORS:
            it.symbol.color = rgb(COLORS[v])
            it.symbol.size = LINE_W[v]
            it.label = LABELS[v]
pt.symbology = s

# Drawing order: process type on top, stable high risk outline beneath it
m.moveLayer(pt, st, "AFTER")
print("Map created:", MAP_NAME)

# ---------- Layout ----------
try:
    lyt = aprx.createLayout(PAGE_W, PAGE_H, "INCH", LAYOUT_NAME)
    mf = lyt.createMapFrame(arcpy.Extent(0.4, 2.2, PAGE_W - 0.4, PAGE_H - 0.9), m, "Main map")
    mf.camera.setExtent(mf.getLayerExtent(bnd, False, True))
    mf.camera.scale *= 1.08

    def style(cls, prefer):
        items = aprx.listStyleItems("ArcGIS 2D", cls, prefer) or aprx.listStyleItems("ArcGIS 2D", cls)
        return items[0]

    leg = lyt.createMapSurroundElement(arcpy.Point(0.5, 2.0), "LEGEND", mf,
                                       style("LEGEND", "Legend 1"), "Legend")
    leg.elementPositionX, leg.elementPositionY = 0.5, 2.05
    try:   # hide base layers and hidden index layers in the legend
        for item in leg.items:
            if item.name in (hs.name, naip.name, e_lyr.name, w_lyr.name):
                item.visible = False
    except Exception:
        pass

    na = lyt.createMapSurroundElement(arcpy.Point(PAGE_W - 1.0, PAGE_H - 2.0), "NORTH_ARROW", mf,
                                      style("NORTH_ARROW", "ArcGIS North 1"), "North arrow")
    sb = lyt.createMapSurroundElement(arcpy.Point(PAGE_W - 3.6, 1.0), "SCALE_BAR", mf,
                                      style("SCALE_BAR", "Scale Line 1 Metric"), "Scale bar")

    title = aprx.createTextElement(lyt, arcpy.Point(PAGE_W / 2, PAGE_H - 0.45), "POINT",
                                   "Trail degradation risk, Spring Creek Forest Preserve", 18,
                                   name="Title")
    title.setAnchor("CENTER_POINT")
    title.elementPositionX = PAGE_W / 2

    png = os.path.join(OUT_DIR, "trail_risk_map.png")
    lyt.exportToPNG(png, resolution=DPI)
    lyt.exportToPDF(os.path.join(OUT_DIR, "trail_risk_map.pdf"), resolution=DPI)
    print("Layout created and exported:", png)
except Exception as ex:
    print("Automatic layout did not complete (possibly an older ArcGIS Pro version):", ex)
    print("The map is ready; use Insert -> New Layout to lay it out manually.")
```

[← Step 4 – Process types, stable high-risk list, summaries](Script-Step-4-Bivariate) · [All scripts](Analysis-Scripts) · [Step 6 – Combined score RISK_MAX →](Script-Step-6-RISK_MAX)