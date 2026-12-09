[← Step 3 – K and C factors, erosion and wetness indices](Script-Step-3-Index) · [All scripts](Analysis-Scripts) · [Step 4 – Process types, stable high-risk list, summaries →](Script-Step-4-Bivariate)

**File:** `analysis/step3b_c_sensitivity.py`  
**Needs:** Step 3  
**Run in:** ArcGIS Pro Python window or a Notebook opened in ArcGIS Pro (Spatial Analyst license). Only edit the paths in the *Parameters* block.

Writes the share of each land-cover class in each segment corridor and checks how much the erosion ranking changes under different C-value tables.

```python
# -*- coding: utf-8 -*-
"""
Trail erosion analysis - Step 3b: corridor land-cover fractions + C-value sensitivity
------------------------------------------------------------------
1) Counts the share of each land-cover class in each segment's corridor (CORR_HALF_W m each side) and writes to trail_segments:
     F_WATER, F_BARE, F_GRASS, F_TREE, F_DEV
2) Recomputes the erosion index under several C-value scenarios and compares the ranking with the current one (Spearman rho, top-20% overlap J)
Does not change E_IDX / RISK or other result fields. Does not need pandas / scipy (numpy only).
"""
import math
import os
from collections import Counter

import numpy as np
import arcpy

# ============================ Parameters ============================
GDB = r"C:\Users\zjc15\Downloads\ai4ess\ai4ess\ai4ess.gdb"
LANDCOVER = r"C:\Users\zjc15\Downloads\ai4ess\ai4ess\rf18"   # same as LANDCOVER in Step 3
CORR_HALF_W = 3.0
CLASSES = {1: "F_WATER", 2: "F_BARE", 3: "F_GRASS", 4: "F_TREE", 5: "F_DEV"}

# C-value scenarios (keys are class values; water is excluded and the remaining classes are renormalized)
SCENARIOS = {
    "A current (tread exposure)":     {2: 1.0, 3: 0.10, 4: 0.90, 5: 0.0},
    "B weaker grass protection":      {2: 1.0, 3: 0.30, 4: 0.90, 5: 0.0},
    "C stronger canopy protection":   {2: 1.0, 3: 0.10, 4: 0.50, 5: 0.0},
    "D grass = canopy":               {2: 1.0, 3: 0.50, 4: 0.50, 5: 0.0},
    "E standard land-use C":          {2: 1.0, 3: 0.05, 4: 0.005, 5: 0.0},
    "F no C":                         {2: 1.0, 3: 1.0, 4: 1.0, 5: 1.0},
}
BASE = "A current (tread exposure)"
# ==============================================================

seg_fc = os.path.join(GDB, "trail_segments")
sr = arcpy.Describe(seg_fc).spatialReference

# ---------- numpy-only helpers: this computer's application control policy blocks the pandas / scipy DLLs ----------
def rankdata(x):
    """Average ranks (ties share the mean rank), NaN stays NaN; same result as pandas Series.rank()"""
    x = np.asarray(x, dtype="float64")
    out = np.full(x.shape, np.nan)
    ok = ~np.isnan(x)
    if ok.any():
        _, inv, cnt = np.unique(x[ok], return_inverse=True, return_counts=True)
        out[ok] = (np.cumsum(cnt) - (cnt - 1) / 2.0)[inv.ravel()]
    return out


def spearman(a, b):
    """Spearman correlation (pairs with NaN on either side are ignored)"""
    a, b = np.asarray(a, dtype="float64"), np.asarray(b, dtype="float64")
    ok = ~(np.isnan(a) | np.isnan(b))
    if ok.sum() < 3:
        return np.nan
    return float(np.corrcoef(rankdata(a[ok]), rankdata(b[ok]))[0, 1])


def top_set(x, q=0.8):
    """Indices of samples with value >= the q-quantile"""
    x = np.asarray(x, dtype="float64")
    return set(np.where(x >= np.nanquantile(x, q))[0])


def jaccard(a, b):
    return len(a & b) / len(a | b) if (a | b) else float("nan")


def fnum(v):
    """None → NaN"""
    return np.nan if v is None else float(v)
# ------------------------------------------------------------------------------------

ras = arcpy.Raster(LANDCOVER)
arr = arcpy.RasterToNumPyArray(ras, nodata_to_value=-1)
x0, y1, cs = ras.extent.XMin, ras.extent.YMax, ras.meanCellWidth
lc_sr = ras.spatialReference
tr = arcpy.ListTransformations(sr, lc_sr)
tr = tr[0] if tr else ""
print(f"Land-cover raster: {arr.shape[0]} x {arr.shape[1]}, cell {cs:.2f} m")

# ---------- 1. Corridor class fractions ----------
OID, K, LS, AL, FR = [], [], [], [], []
with arcpy.da.SearchCursor(seg_fc, ["OID@", "SHAPE@", "K_FACTOR", "LS_TRAIL", "ALIGN"]) as cur:
    for oid, g, k, ls, al in cur:
        if lc_sr.name == sr.name:
            gg = g
        else:
            gg = g.projectAs(lc_sr, tr) if tr else g.projectAs(lc_sr)
        p0, p1 = gg.firstPoint, gg.lastPoint
        tl = math.hypot(p1.X - p0.X, p1.Y - p0.Y) or 1.0
        nx, ny = -(p1.Y - p0.Y) / tl, (p1.X - p0.X) / tl
        n = max(2, int(gg.length / cs) + 1)
        counts = {c: 0 for c in CLASSES}
        for j in range(n):
            pt = gg.positionAlongLine(j / (n - 1), True).firstPoint
            for o in np.arange(-CORR_HALF_W, CORR_HALF_W + 1e-6, cs):
                r = int((y1 - (pt.Y + o * ny)) / cs)
                c = int(((pt.X + o * nx) - x0) / cs)
                if 0 <= r < arr.shape[0] and 0 <= c < arr.shape[1]:
                    v = int(arr[r, c])
                    if v in counts:
                        counts[v] += 1
        tot = sum(counts.values()) or 1
        OID.append(oid); K.append(fnum(k)); LS.append(fnum(ls) if ls is not None else 0.0); AL.append(fnum(al))
        FR.append([counts[c] / tot for c in CLASSES])
K, LS, AL, FR = np.array(K), np.nan_to_num(np.array(LS)), np.array(AL), np.array(FR)
FNAMES = list(CLASSES.values())

existing = {f.name.upper() for f in arcpy.ListFields(seg_fc)}
for f in FNAMES:
    if f not in existing:
        arcpy.management.AddField(seg_fc, f, "DOUBLE")
idx = {oid: i for i, oid in enumerate(OID)}
with arcpy.da.UpdateCursor(seg_fc, ["OID@"] + FNAMES) as cur:
    for row in cur:
        row[1:] = [float(v) for v in FR[idx[row[0]]]]
        cur.updateRow(row)

print("\nMean share of each class in the corridors:")
for j, f in enumerate(FNAMES):
    print(f"  {f:<8} {FR[:, j].mean():.3f}")
print("Dominant class per segment corridor:", dict(Counter(FNAMES[j] for j in FR.argmax(axis=1))))

# ---------- 2. C-value sensitivity ----------
align_mod = 0.5 + 0.5 * np.where(np.isnan(AL), 0.5, AL)
col = {c: j for j, c in enumerate(CLASSES)}


def e_scores(ctab):
    land = list(ctab)                                  # excludes water
    w = FR[:, [col[c] for c in land]]
    s = w.sum(axis=1, keepdims=True)
    C = np.where(s[:, 0] > 0, (w / np.where(s == 0, 1, s)) @ np.array([ctab[c] for c in land]), 1.0)
    return K * LS * align_mod * C


base = e_scores(SCENARIOS[BASE])
print(f"\nC-value scenarios (baseline: {BASE})")
print(f"{'Scenario':<32}{'rho':>8}{'J(top20%)':>12}")
for name, ctab in SCENARIOS.items():
    e = e_scores(ctab)
    print(f"{name:<32}{spearman(base, e):>8.3f}{jaccard(top_set(base), top_set(e)):>12.2f}")
```

[← Step 3 – K and C factors, erosion and wetness indices](Script-Step-3-Index) · [All scripts](Analysis-Scripts) · [Step 4 – Process types, stable high-risk list, summaries →](Script-Step-4-Bivariate)