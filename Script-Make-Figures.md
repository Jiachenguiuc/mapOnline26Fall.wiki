[← Step 9 – Trail closure (pruning) scenario](Script-Step-9-Prune-Scenario) · [All scripts](Analysis-Scripts) · [911 Emergency Trail Marker map →](Script-911-Marker-Map)

**File:** `analysis/make_figures.py`  
**Needs:** Steps 1–6  
**Run in:** ArcGIS Pro Python window or a Notebook opened in ArcGIS Pro (Spatial Analyst license). Only edit the paths in the *Parameters* block.

Exports all map figures (PNG, 300 dpi) and the E/W scatter plot (SVG) used in the presentation.

```python
# -*- coding: utf-8 -*-
"""
Presentation figures: export all data maps (PNG, 300 dpi) + E/W scatter plot (SVG) in one run
------------------------------------------------------------------
Run in a Notebook opened inside ArcGIS Pro ("CURRENT" project). Prerequisite: Steps 1-6 have run.
Each figure gets its own map + layout (names start with "Fig"), kept after export so you can adjust and re-export.
A failure in one figure does not stop the others. Does not need pandas / scipy / matplotlib.

Outputs (OUT_DIR)
  fig01_study_area.png    study area: hillshade + NAIP + boundary + trails
  fig04_E_PCT.png         erosion index percentile
  fig05_RF18.png          Random Forest land cover
  fig06_W_PCT.png         wetness index percentile + frequently flooded soil (Frio, 37)
  fig07_scatter.svg       E_PCT vs W_PCT scatter (colored by PROC_TYPE)
  fig08_process_type.png  main result: process type + stable high-risk outline
  fig08b_RISK_MAX.png     combined risk score
"""
import math
import os

import numpy as np
import arcpy

# ============================ Parameters ============================
GDB = r"C:\Users\zjc15\Downloads\ai4ess\ai4ess\ai4ess.gdb"
OUT_DIR = r"C:\Users\zjc15\Downloads\ai4ess\ai4ess\figures"
RF18 = r"C:\Users\zjc15\Downloads\ai4ess\ai4ess\rf18"
SOIL_SHP = r"C:\Users\zjc15\Downloads\ai4ess\wss_aoi_2026-11-30_03-58-44\spatial\soilmu_a_aoi.shp"
BOUNDARY = os.path.join(GDB, "boundary")
TRAILS = os.path.join(GDB, "trails")
SEG = os.path.join(GDB, "trail_segments")
HILLSHADE = os.path.join(GDB, "hillshade")
NAIP = os.path.join(GDB, "naip2018_clip")
PAGE_W, PAGE_H, DPI = 10.0, 7.5, 300           # landscape, fits a slide
ONLY = None    # redo only some figures, e.g. ["fig04_E_PCT", "fig06_W_PCT"]; None = all
# ==============================================================

os.makedirs(OUT_DIR, exist_ok=True)
aprx = arcpy.mp.ArcGISProject("CURRENT")
INK = [34, 34, 34]
TYPE_COLOR = {"Both": [215, 25, 28], "Erosion": [253, 141, 60], "Wetness": [44, 123, 182], "Other": [200, 200, 200]}
TYPE_LABEL = {"Both": "Erosion + wetness", "Erosion": "Erosion-dominated",
              "Wetness": "Wetness-dominated", "Other": "Lower risk"}
TYPE_WIDTH = {"Both": 4.0, "Erosion": 3.2, "Wetness": 3.2, "Other": 1.6}


def rgb(c, a=100):
    return {"RGB": list(c) + [a]}


def new_map(name):
    for mp in aprx.listMaps(name):
        aprx.deleteItem(mp)
    for ly in aprx.listLayouts(name + " Layout"):
        aprx.deleteItem(ly)
    mp = aprx.createMap(name, "MAP")
    for bl in mp.listLayers():
        if bl.isBasemapLayer:
            mp.removeLayer(bl)
    return mp


def add_base(mp, naip=True, naip_transp=55):
    hs = mp.addDataFromPath(HILLSHADE)
    hs.name = "Hillshade"
    nl = None
    if naip:
        nl = mp.addDataFromPath(NAIP)
        nl.name = "NAIP 2018"
        nl.transparency = naip_transp
    return [hs] + ([nl] if nl else [])


def add_naip_only(mp, transp=45):
    """Light base map: semi-transparent NAIP only (for index maps, makes lines stand out)"""
    nl = mp.addDataFromPath(NAIP)
    nl.name = "NAIP 2018"
    nl.transparency = transp
    return [nl]


def add_boundary(mp):
    b = mp.addDataFromPath(BOUNDARY)
    b.name = "Preserve boundary"
    s = b.symbology
    s.updateRenderer("SimpleRenderer")
    s.renderer.symbol.color = rgb([0, 0, 0], 0)
    s.renderer.symbol.outlineColor = rgb(INK)
    s.renderer.symbol.outlineWidth = 1.5
    b.symbology = s
    return b


E_COLORS = [[254, 227, 145], [254, 196, 79], [254, 153, 41], [236, 112, 20], [179, 0, 0]]
W_COLORS = [[198, 219, 239], [158, 202, 225], [107, 174, 214], [49, 130, 189], [8, 81, 156]]


def graduated(mp, field, title, colors, width=3.0):
    ly = mp.addDataFromPath(SEG)
    ly.name = title
    s = ly.symbology
    s.updateRenderer("GraduatedColorsRenderer")
    s.renderer.classificationField = field
    s.renderer.classificationMethod = "Quantile"
    s.renderer.breakCount = 5
    labels = ["Very low", "Low", "Moderate", "High", "Very high"]
    for brk, lab, col in zip(s.renderer.classBreaks, labels, colors):
        brk.symbol.color = rgb(col)
        brk.symbol.size = width
        brk.label = lab
    ly.symbology = s
    return ly


def style(cls, prefer):
    items = aprx.listStyleItems("ArcGIS 2D", cls, prefer) or aprx.listStyleItems("ArcGIS 2D", cls)
    return items[0]


def hide_in_legend_cim(lyt, layers):
    """Hide base layers in the legend (edits the layout's CIM definition)"""
    try:
        uris = {l.URI for l in layers}
        cim = lyt.getDefinition("V3")
        for el in cim.elements:
            if el.__class__.__name__ == "CIMLegend":
                for it in el.items:
                    if getattr(it, "layerURI", None) in uris:
                        it.isVisible = False
        lyt.setDefinition(cim)
    except Exception as ex:
        print("    (Could not hide base layers in the legend; uncheck them manually in the layout)", ex)


def export(mp, name, title, extent_layer, hide_layers=(), pad=1.10):
    lyt = aprx.createLayout(PAGE_W, PAGE_H, "INCH", mp.name + " Layout")
    mf = lyt.createMapFrame(arcpy.Extent(0.3, 0.3, 7.2, PAGE_H - 0.8), mp, "Main map")
    mf.camera.setExtent(mf.getLayerExtent(extent_layer, False, True))
    mf.camera.scale *= pad
    aprx.createTextElement(lyt, arcpy.Point(0.3, PAGE_H - 0.45), "POINT", title, 16, name="Title")
    leg = lyt.createMapSurroundElement(arcpy.Point(7.4, PAGE_H - 0.9), "LEGEND", mf, style("LEGEND", "Legend 1"), "Legend")
    if hide_layers:
        hide_in_legend_cim(lyt, hide_layers)
        leg = lyt.listElements("LEGEND_ELEMENT", "Legend")[0]
    try:
        leg.fittingStrategy = "AdjustFontSize"      # shrink text so the legend fits its frame
    except Exception:
        pass
    leg.elementPositionX, leg.elementPositionY = 7.4, PAGE_H - 0.9
    leg.elementWidth, leg.elementHeight = 2.35, 4.2
    na = lyt.createMapSurroundElement(arcpy.Point(9.2, 1.9), "NORTH_ARROW", mf, style("NORTH_ARROW", "ArcGIS North 1"), "North arrow")
    na.elementHeight = 0.6
    sb = lyt.createMapSurroundElement(arcpy.Point(7.4, 0.7), "SCALE_BAR", mf, style("SCALE_BAR", "Scale Line 1 Metric"), "Scale bar")
    sb.elementWidth = 2.0
    out = os.path.join(OUT_DIR, name + ".png")
    lyt.exportToPNG(out, resolution=DPI)
    print("  ✓", out)


def run(name, fn):
    if ONLY and name not in ONLY:
        return
    print(name)
    try:
        fn()
    except Exception as ex:
        print(f"  x {name} did not complete: {ex}")


# ---------- Figures ----------
def fig01():
    mp = new_map("Fig01 Study area")
    base = add_base(mp)
    b = add_boundary(mp)
    t = mp.addDataFromPath(TRAILS)
    t.name = "Trails"
    s = t.symbology
    s.updateRenderer("SimpleRenderer")
    s.renderer.symbol.color = rgb([215, 25, 28])
    s.renderer.symbol.size = 2.0
    t.symbology = s
    export(mp, "fig01_study_area", "Spring Creek Forest Preserve: trail network", b, base, pad=1.03)


def fig04():
    mp = new_map("Fig04 Erosion index")
    base = add_naip_only(mp)
    b = add_boundary(mp)
    g = graduated(mp, "E_PCT", "Erosion index (percentile)", E_COLORS)
    export(mp, "fig04_E_PCT", "Erosion index: trail-adapted RUSLE", g, base)


def fig05():
    mp = new_map("Fig05 Land cover")
    hs = mp.addDataFromPath(HILLSHADE)
    hs.name = "Hillshade"
    rf = mp.addDataFromPath(RF18)
    rf.name = "Land cover (Random Forest, NAIP 2018)"
    b = add_boundary(mp)
    t = mp.addDataFromPath(TRAILS)
    t.name = "Trails"
    s = t.symbology
    s.updateRenderer("SimpleRenderer")
    s.renderer.symbol.color = rgb(INK)
    s.renderer.symbol.size = 1.2
    t.symbology = s
    export(mp, "fig05_RF18", "Random Forest land cover (OA 85.1%, Kappa 0.80)", t, [hs], pad=1.25)


def fig06():
    mp = new_map("Fig06 Wetness index")
    base = add_naip_only(mp)
    so = mp.addDataFromPath(SOIL_SHP)
    so.name = "Frequently flooded soil (Frio, map unit 37)"
    so.definitionQuery = "MUSYM = '37'"
    s = so.symbology
    s.updateRenderer("SimpleRenderer")
    s.renderer.symbol.color = rgb([44, 123, 182], 18)
    s.renderer.symbol.outlineColor = rgb([44, 123, 182], 60)
    s.renderer.symbol.outlineWidth = 0.8
    so.symbology = s
    b = add_boundary(mp)
    g = graduated(mp, "W_PCT", "Wetness index (percentile)", W_COLORS)
    export(mp, "fig06_W_PCT", "Wetness index: low points, crossings, TWI, floodplain", g, base)


def fig08():
    mp = new_map("Fig08 Process type")
    base = add_naip_only(mp)
    b = add_boundary(mp)
    st = mp.addDataFromPath(SEG)
    st.name = "Stable high risk"
    st.definitionQuery = "STABLE_HIGH = 1"
    s = st.symbology
    s.updateRenderer("SimpleRenderer")
    s.renderer.symbol.color = rgb([0, 0, 0])
    s.renderer.symbol.size = 7.5
    st.symbology = s
    pt = mp.addDataFromPath(SEG)
    pt.name = "Dominant process"
    s = pt.symbology
    s.updateRenderer("UniqueValueRenderer")
    s.renderer.fields = ["PROC_TYPE"]
    for grp in s.renderer.groups:
        for it in grp.items:
            v = str(it.values[0][0])
            if v in TYPE_COLOR:
                it.symbol.color = rgb(TYPE_COLOR[v])
                it.symbol.size = TYPE_WIDTH[v]
                it.label = TYPE_LABEL[v]
    pt.symbology = s
    mp.moveLayer(pt, st, "AFTER")
    export(mp, "fig08_process_type", "Two degradation processes, few stable hot spots", pt, base)


def fig08b():
    mp = new_map("Fig08b Risk score")
    base = add_naip_only(mp)
    b = add_boundary(mp)
    g = graduated(mp, "RISK_MAX", "Risk score (percentile)", E_COLORS)
    export(mp, "fig08b_RISK_MAX", "Trail degradation risk: max of erosion and wetness", g, base)


def fig07_svg():
    E, W, T = [], [], []
    with arcpy.da.SearchCursor(SEG, ["E_PCT", "W_PCT", "PROC_TYPE"]) as cur:
        for e, w, t in cur:
            if e is not None and w is not None:
                E.append(e); W.append(w); T.append(t or "Other")
    E, W = np.array(E), np.array(W)

    def rank(x):
        _, inv, cnt = np.unique(x, return_inverse=True, return_counts=True)
        return (np.cumsum(cnt) - (cnt - 1) / 2.0)[inv.ravel()]

    rho = float(np.corrcoef(rank(E), rank(W))[0, 1])
    S, L, B = 520, 80, 60                      # plot size, left margin, top margin
    X = lambda v: L + v * S
    Y = lambda v: B + (1 - v) * S
    hex_ = lambda c: "#%02x%02x%02x" % tuple(c)
    p = [f'<svg xmlns="http://www.w3.org/2000/svg" width="{L + S + 230}" height="{B + S + 80}" font-family="Arial" font-size="14">',
         f'<rect width="100%" height="100%" fill="white"/>',
         f'<text x="{L}" y="32" font-size="18" font-weight="bold" fill="#222">Erosion and wetness rank differently (Spearman ρ = {rho:+.2f})</text>',
         f'<rect x="{X(0.8)}" y="{Y(1)}" width="{0.2 * S}" height="{S}" fill="#FDD49E" opacity="0.35"/>',
         f'<rect x="{X(0)}" y="{Y(1)}" width="{S}" height="{0.2 * S}" fill="#9ECAE1" opacity="0.35"/>',
         f'<rect x="{X(0)}" y="{Y(1)}" width="{S}" height="{S}" fill="none" stroke="#999"/>']
    for v in (0, 0.2, 0.4, 0.6, 0.8, 1.0):
        p.append(f'<text x="{X(v)}" y="{Y(0) + 22}" text-anchor="middle" fill="#666">{v:.1f}</text>')
        p.append(f'<text x="{X(0) - 10}" y="{Y(v) + 5}" text-anchor="end" fill="#666">{v:.1f}</text>')
    p.append(f'<line x1="{X(0.8)}" y1="{Y(0)}" x2="{X(0.8)}" y2="{Y(1)}" stroke="#555" stroke-dasharray="5 4"/>')
    p.append(f'<line x1="{X(0)}" y1="{Y(0.8)}" x2="{X(1)}" y2="{Y(0.8)}" stroke="#555" stroke-dasharray="5 4"/>')
    order = {"Other": 0, "Erosion": 1, "Wetness": 1, "Both": 2}
    for e, w, t in sorted(zip(E, W, T), key=lambda r: order.get(r[2], 0)):
        c = hex_(TYPE_COLOR.get(t, [200, 200, 200]))
        p.append(f'<circle cx="{X(e):.1f}" cy="{Y(w):.1f}" r="4.5" fill="{c}" fill-opacity="0.85" stroke="white" stroke-width="0.6"/>')
    p.append(f'<text x="{X(0.5)}" y="{Y(0) + 50}" text-anchor="middle" fill="#222">Erosion index (percentile, E_PCT)</text>')
    p.append(f'<text transform="translate({L - 50},{Y(0.5)}) rotate(-90)" text-anchor="middle" fill="#222">Wetness index (percentile, W_PCT)</text>')
    lx, ly = X(1) + 30, Y(1) + 10
    for i, k in enumerate(["Both", "Erosion", "Wetness", "Other"]):
        p.append(f'<circle cx="{lx}" cy="{ly + 26 * i}" r="6" fill="{hex_(TYPE_COLOR[k])}"/>')
        p.append(f'<text x="{lx + 14}" y="{ly + 26 * i + 5}" fill="#222">{TYPE_LABEL[k]} (n={T.count(k)})</text>')
    p.append(f'<text x="{lx}" y="{ly + 130}" fill="#666" font-size="12">Dashed lines: top 20% of each index.</text>')
    p.append(f'<text x="{lx}" y="{ly + 148}" fill="#666" font-size="12">Risk = max(E_PCT, W_PCT).</text>')
    p.append("</svg>")
    out = os.path.join(OUT_DIR, "fig07_scatter.svg")
    with open(out, "w", encoding="utf-8") as fh:
        fh.write("\n".join(p))
    print("  ✓", out)


run("fig01_study_area", fig01)
run("fig04_E_PCT", fig04)
run("fig05_RF18", fig05)
run("fig06_W_PCT", fig06)
run("fig07_scatter", fig07_svg)
run("fig08_process_type", fig08)
run("fig08b_RISK_MAX", fig08b)
print("\nDone. Figures are in:", OUT_DIR)
```

[← Step 9 – Trail closure (pruning) scenario](Script-Step-9-Prune-Scenario) · [All scripts](Analysis-Scripts) · [911 Emergency Trail Marker map →](Script-911-Marker-Map)