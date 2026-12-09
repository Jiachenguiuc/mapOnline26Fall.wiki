[← Presentation figures](Script-Make-Figures) · [All scripts](Analysis-Scripts) · [Erosion Risk Analysis →](Erosion-Risk-Analysis)

**File:** `analysis/map_911_markers.py`  
**Needs:** Field data (signsFinal)  
**Run in:** ArcGIS Pro Python window or a Notebook opened in ArcGIS Pro (Spatial Analyst license). Only edit the paths in the *Parameters* block.

Selects the 911 Emergency Trail Markers from the field-survey layer signsFinal and makes a map with the preserve boundary.

```python
# -*- coding: utf-8 -*-
"""
Map of the 911 Emergency Trail Markers and the preserve boundary only
------------------------------------------------------------------
Must run in a Notebook / Python window inside ArcGIS Pro (uses the "CURRENT" project).
Creates the map "911 Emergency Markers" and its layout, and exports PNG / PDF; existing maps are not changed.

First selects the 911 Emergency Trail Markers from signsFinal by the Name field, saves them as the feature class markers_911, then makes the map.
"""
import os
import arcpy

# ============================ Parameters ============================
GDB = r"C:\Users\zjc15\Downloads\ai4ess\ai4ess\ai4ess.gdb"
OUT_DIR = r"C:\Users\zjc15\Downloads\ai4ess\ai4ess"
SIGNS_LAYER = "signsFinal"     # layer with all survey points (its data source is looked up in the project's maps)
SIGNS_PATH = None              # or the full path to signsFinal; None = look it up by layer name
NAME_FIELD = "Name"
NAME_LIKE = "%911%"            # points whose Name contains 911
MARKER_OUT = os.path.join(GDB, "markers_911")   # output feature class
BOUNDARY = os.path.join(GDB, "LeeFJacksonBoundary")
KEYWORDS = ["911", "emergency"]
LABEL_FIELD = ""       # label field, e.g. "PointID"; "" = no labels (PointID has many nulls)

MAP_NAME = "911 Emergency Markers"
LAYOUT_NAME = "911 Emergency Markers Layout"
TITLE = "911 Emergency Trail Markers"
MARKER_COLOR = [215, 25, 28]   # red
MARKER_SIZE = 10
PAGE_W, PAGE_H = 8.5, 11       # inches
DPI = 300
# ==============================================================

aprx = arcpy.mp.ArcGISProject("CURRENT")


def rgb(c, a=100):
    return {"RGB": list(c) + [a]}


# ---------- Select the 911 markers from signsFinal and export ----------
def find_signs():
    if SIGNS_PATH:
        return SIGNS_PATH
    for mp in aprx.listMaps():
        for lyr in mp.listLayers():
            if lyr.isFeatureLayer and lyr.name.lower() == SIGNS_LAYER.lower():
                return lyr.dataSource
    cand = os.path.join(GDB, SIGNS_LAYER)
    return cand if arcpy.Exists(cand) else None


signs = find_signs()
if not signs:
    raise RuntimeError(f"{SIGNS_LAYER} not found. Put its full path in the SIGNS_PATH parameter.")
print("Survey point layer:", signs)

where = f"{arcpy.AddFieldDelimiters(signs, NAME_FIELD)} LIKE '{NAME_LIKE}'"
for mp in aprx.listMaps():                      # remove an old output from the maps before overwriting
    for lyr in mp.listLayers():
        if lyr.supports("DATASOURCE") and os.path.normcase(lyr.dataSource) == os.path.normcase(MARKER_OUT):
            mp.removeLayer(lyr)
if arcpy.Exists(MARKER_OUT):
    arcpy.management.Delete(MARKER_OUT)
arcpy.analysis.Select(signs, MARKER_OUT, where)
marker_path = MARKER_OUT
n_pts = int(arcpy.management.GetCount(marker_path)[0])
print(f"Filter: {where} -> exported {n_pts} points: {marker_path}")
if n_pts == 0:
    raise RuntimeError("The filter returned 0 points; check NAME_FIELD / NAME_LIKE.")

# ---------- New map ----------
for m in aprx.listMaps(MAP_NAME):
    aprx.deleteItem(m)
for l in aprx.listLayouts(LAYOUT_NAME):
    aprx.deleteItem(l)

m = aprx.createMap(MAP_NAME, "MAP")
for bl in m.listLayers():                  # remove the automatic basemap, keep only the two layers
    if bl.isBasemapLayer:
        m.removeLayer(bl)

bnd = m.addDataFromPath(BOUNDARY)
bnd.name = "Preserve boundary"
s = bnd.symbology
s.updateRenderer("SimpleRenderer")
s.renderer.symbol.color = rgb([0, 0, 0], 0)            # no fill
s.renderer.symbol.outlineColor = rgb([0, 0, 0])
s.renderer.symbol.outlineWidth = 1.5
bnd.symbology = s

mk = m.addDataFromPath(marker_path)
mk.name = "911 emergency trail marker"
s = mk.symbology
s.updateRenderer("SimpleRenderer")
s.renderer.symbol.color = rgb(MARKER_COLOR)
s.renderer.symbol.size = MARKER_SIZE
try:
    s.renderer.symbol.outlineColor = rgb([255, 255, 255])
    s.renderer.symbol.outlineWidth = 1
except Exception:
    pass
mk.symbology = s

# ---------- Labels ----------
label_field = LABEL_FIELD
if label_field:
    try:
        lc = mk.listLabelClasses()[0]
        lc.expressionEngine = "Arcade"
        lc.expression = f"$feature.{label_field}"
        mk.showLabels = True
        print("Label field:", label_field)
    except Exception as ex:
        print("Labels could not be set (turn them on manually in the map):", ex)
else:
    print("No labels (set LABEL_FIELD, e.g. \"PointID\", if needed)")

print("Map created:", MAP_NAME)

# ---------- Layout + export ----------
try:
    lyt = aprx.createLayout(PAGE_W, PAGE_H, "INCH", LAYOUT_NAME)
    mf = lyt.createMapFrame(arcpy.Extent(0.4, 1.8, PAGE_W - 0.4, PAGE_H - 0.9), m, "Main map")
    mf.camera.setExtent(mf.getLayerExtent(bnd, False, True))
    mf.camera.scale *= 1.05

    def style(cls, prefer):
        items = aprx.listStyleItems("ArcGIS 2D", cls, prefer) or aprx.listStyleItems("ArcGIS 2D", cls)
        return items[0]

    lyt.createMapSurroundElement(arcpy.Point(0.5, 1.6), "LEGEND", mf, style("LEGEND", "Legend 1"), "Legend")
    lyt.createMapSurroundElement(arcpy.Point(PAGE_W - 1.0, PAGE_H - 1.8), "NORTH_ARROW", mf,
                                 style("NORTH_ARROW", "ArcGIS North 1"), "North arrow")
    lyt.createMapSurroundElement(arcpy.Point(PAGE_W - 3.6, 0.8), "SCALE_BAR", mf,
                                 style("SCALE_BAR", "Scale Line 1 Metric"), "Scale bar")
    title = aprx.createTextElement(lyt, arcpy.Point(PAGE_W / 2, PAGE_H - 0.45), "POINT", TITLE, 18,
                                   name="Title")
    title.setAnchor("CENTER_POINT")
    title.elementPositionX = PAGE_W / 2

    png = os.path.join(OUT_DIR, "map_911_markers.png")
    lyt.exportToPNG(png, resolution=DPI)
    lyt.exportToPDF(os.path.join(OUT_DIR, "map_911_markers.pdf"), resolution=DPI)
    print("Layout created and exported:", png)
except Exception as ex:
    print("Automatic layout did not complete:", ex)
    print("The map is ready; use Insert -> New Layout to lay it out manually.")
```

[← Presentation figures](Script-Make-Figures) · [All scripts](Analysis-Scripts) · [Erosion Risk Analysis →](Erosion-Risk-Analysis)