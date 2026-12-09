[← Step 2b – NDVI check (read-only)](Script-Step-2b-NDVI-Check) · [All scripts](Analysis-Scripts) · [Step 3b – Land-cover fractions and C-value sensitivity →](Script-Step-3b-C-Sensitivity)

**File:** `analysis/step3_index.py`  
**Needs:** Steps 1–2, soil shapefile, rf18  
**Run in:** ArcGIS Pro Python window or a Notebook opened in ArcGIS Pro (Spatial Analyst license). Only edit the paths in the *Parameters* block.

Overlays the soil map units (K factor, frequently flooded soil), takes the C factor from the RF18 land-cover classification, builds the erosion index E and the AHP wetness index W, and runs one-at-a-time and Monte Carlo sensitivity tests.

```python
# -*- coding: utf-8 -*-
"""
Trail erosion analysis - Step 3: K factor, floodplain, indices, sensitivity analysis
------------------------------------------------------------------
Prerequisite: Steps 1 and 2 have run. Does not need pandas / scipy (numpy only).
Run in the ArcGIS Pro Python window or a Notebook.

Model
  Erosion index E  = K x LS_TRAIL x C x alignment modifier   (adapted RUSLE; R constant, P = 1: no effect on ranking)
  Wetness index W  = AHP-weighted (tread low points, drainage crossings, TWI, floodplain)
  Combined index   = W_E x E_IDX + W_W x W_IDX
  E and W are each robustly rescaled first (5th-95th percentile stretched to 0-1)

New fields on trail_segments
  MUSYM, K_FACTOR, FLOOD (1 = frequently flooded soil unit), C_FACTOR, E_RAW,
  E_IDX, W_IDX, RISK_IDX, RISK_CLASS (High/Moderate/Low), P_TOP20 (Monte Carlo: share of runs in the top 20% with weights perturbed +/-20%)
"""
import math
import os

import csv
from collections import Counter

import numpy as np
import arcpy

# ============================ Parameters ============================
GDB = r"C:\Users\zjc15\Downloads\ai4ess\ai4ess\ai4ess.gdb"
SOIL_SHP = r"C:\Users\zjc15\Downloads\ai4ess\wss_aoi_2026-11-30_03-58-44\spatial\soilmu_a_aoi.shp"

# Web Soil Survey: K Factor, Whole Soil, Surface Layer, Dominant Condition (Dallas County TX113)
K_TABLE = {"5": 0.24, "6": 0.24, "7": 0.28, "28": 0.20, "30": 0.20,
           "37": 0.24, "47": 0.20, "67": 0.28}
FLOOD_MUSYM = {"37"}          # Frio silty clay, 0–1% slopes, frequently flooded

# C factor: land-cover raster from the Random Forest classification + class value -> C value; None = treat every tread as bare (C = 1)
LANDCOVER = r"C:\Users\zjc15\Downloads\ai4ess\ai4ess\rf18"   # path to the RF18 classification
C_TABLE = {
    2: 1.0,   # Bare Soil: exposed tread
    3: 0.1,   # Grass: grass-covered or grass-edged tread; roots and cover reduce erosion
    4: 0.9,   # Tree: the tread under canopy is still bare; the canopy removes only a little raindrop energy
    5: 0.0,   # Developed: paved tread, no soil erosion
}             # 1 Water is left out -> ignored (mostly misclassified shadows)
CORR_HALF_W = 3.0             # corridor half-width for C (m)

ALIGN_WEIGHT = 0.5            # alignment modifier = (1 - a) + a x ALIGN; 0 = not used. Null ALIGN (hillslope < 2%) is set to 0.5
POND_CAP = 100.0              # draining tread length (m) that scores the full value 1

# AHP pairwise comparison matrix for the wetness index (upper triangle, Saaty 1-9 scale; >1 = row more important than column)
W_NAMES = ["POND", "CROSS", "TWI", "FLOOD"]   # tread low points, drainage crossings, topographic wetness, floodplain
W_PAIRS = {("POND", "CROSS"): 1, ("POND", "TWI"): 2, ("POND", "FLOOD"): 2,
           ("CROSS", "TWI"): 2, ("CROSS", "FLOOD"): 2,
           ("TWI", "FLOOD"): 1}

W_E, W_W = 0.5, 0.5           # weights of erosion vs wetness in the combined index
HIGH_Q, MID_Q = 0.80, 0.50    # combined index >= 80th percentile = High; 50-80 = Moderate; < 50 = Low
N_MC = 1000                   # Monte Carlo runs
PERTURB = 0.20                # weight perturbation +/-20%
# ==============================================================

arcpy.env.overwriteOutput = True
seg_fc = os.path.join(GDB, "trail_segments")
sr = arcpy.Describe(seg_fc).spatialReference
rng = np.random.default_rng(42)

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


def ahp(names, pairs):
    n = len(names)
    M = np.ones((n, n))
    for (a, b), v in pairs.items():
        i, j = names.index(a), names.index(b)
        M[i, j], M[j, i] = v, 1.0 / v
    vals, vecs = np.linalg.eig(M)
    k = int(np.argmax(vals.real))
    w = np.abs(vecs[:, k].real)
    w /= w.sum()
    ri = {1: 0, 2: 0, 3: 0.58, 4: 0.90, 5: 1.12, 6: 1.24, 7: 1.32}[n]
    cr = ((vals[k].real - n) / (n - 1)) / ri if ri else 0.0
    return w, cr


def robust01(x):
    x = np.asarray(x, dtype="float64")
    lo, hi = np.nanpercentile(x, [5, 95])
    if hi <= lo:
        return np.zeros_like(x)
    return np.clip((x - lo) / (hi - lo), 0, 1)


# ---------- 1. Read segments ----------
print("1/5 Reading segments ...")
OID, GEOM, LS, ALIGN, FA, TWI, LOW, POND_LEN = [], [], [], [], [], [], [], []
with arcpy.da.SearchCursor(seg_fc, ["OID@", "SHAPE@", "LS_TRAIL", "ALIGN", "FA_MAX",
                                    "TWI_MEAN", "LOWPOINT", "POND_LEN_M"]) as cur:
    for oid, shp, ls, al, fa, twi, lp, pond in cur:
        OID.append(oid); GEOM.append(shp)
        LS.append(fnum(ls)); ALIGN.append(fnum(al)); FA.append(fnum(fa)); TWI.append(fnum(twi))
        LOW.append(lp or 0); POND_LEN.append(pond or 0.0)
LS, ALIGN, FA, TWI = map(np.array, (LS, ALIGN, FA, TWI))
LOW, POND_LEN = np.array(LOW), np.array(POND_LEN, dtype="float64")
N = len(OID)
print(f"  {N} segments")

# ---------- 2. Soils: K factor, floodplain ----------
print("2/5 Overlaying soil map units ...")
soil_sr = arcpy.Describe(SOIL_SHP).spatialReference
trans = arcpy.ListTransformations(sr, soil_sr)
trans = trans[0] if trans else ""
soil = []
with arcpy.da.SearchCursor(SOIL_SHP, ["SHAPE@", "MUSYM"]) as cur:
    for g, mu in cur:
        soil.append((g, str(mu).strip()))

MUSYM, K, FLOOD = [], [], []
for g in GEOM:
    mid = g.positionAlongLine(0.5, True)
    p = mid.projectAs(soil_sr, trans) if trans else mid.projectAs(soil_sr)
    mu = next((m for poly, m in soil if poly.contains(p)), None)
    MUSYM.append(mu)
    K.append(K_TABLE.get(mu, np.nan) if mu else np.nan)
    FLOOD.append(1 if mu in FLOOD_MUSYM else 0)
K, FLOOD = np.array(K, dtype="float64"), np.array(FLOOD)
n_miss = int(np.isnan(K).sum())
if n_miss:
    kfill = float(np.nanmedian(K))
    print(f"  {n_miss} segments fall outside the soil polygons; K filled with the median {kfill}")
    K[np.isnan(K)] = kfill
print("  Segments per map unit:", dict(Counter(MUSYM)))

# ---------- 3. C factor ----------
print("3/5 C factor ...")
if LANDCOVER and C_TABLE:
    ras = arcpy.Raster(LANDCOVER)
    arr = arcpy.RasterToNumPyArray(ras, nodata_to_value=-1)
    x0, y1, cs = ras.extent.XMin, ras.extent.YMax, ras.meanCellWidth
    lc_sr = ras.spatialReference
    lc_trans = arcpy.ListTransformations(sr, lc_sr)
    lc_trans = lc_trans[0] if lc_trans else ""
    cvals = []
    for g in GEOM:
        if lc_sr.name != sr.name:
            gg = g.projectAs(lc_sr, lc_trans) if lc_trans else g.projectAs(lc_sr)
        else:
            gg = g
        p0, p1 = gg.firstPoint, gg.lastPoint
        tl = math.hypot(p1.X - p0.X, p1.Y - p0.Y) or 1.0
        nx, ny = -(p1.Y - p0.Y) / tl, (p1.X - p0.X) / tl
        k = max(2, int(gg.length) + 1)
        vals = []
        for j in range(k):
            pt = gg.positionAlongLine(j / (k - 1), True).firstPoint
            for o in np.arange(-CORR_HALF_W, CORR_HALF_W + 1e-6, cs):
                r = int((y1 - (pt.Y + o * ny)) / cs)
                c = int(((pt.X + o * nx) - x0) / cs)
                if 0 <= r < arr.shape[0] and 0 <= c < arr.shape[1] and int(arr[r, c]) in C_TABLE:
                    vals.append(C_TABLE[int(arr[r, c])])
        cvals.append(np.mean(vals) if vals else 1.0)
    C = np.array(cvals, dtype="float64")
else:
    C = np.ones(N)
    print("  No land-cover classification given; C = 1 (tread treated as bare)")
print(f"  C median {np.median(C):.3f}, range {C.min():.3f}-{C.max():.3f}")

# ---------- 4. Indices ----------
print("4/5 Computing indices ...")
align_mod = (1 - ALIGN_WEIGHT) + ALIGN_WEIGHT * np.where(np.isnan(ALIGN), 0.5, ALIGN)
E_RAW = K * np.nan_to_num(LS) * C * align_mod
E_IDX = robust01(E_RAW)

COMP = np.nan_to_num(np.column_stack([
    np.where(LOW == 1, np.clip(POND_LEN / POND_CAP, 0, 1), 0.0),   # POND
    robust01(np.log1p(FA)),                                       # CROSS
    robust01(TWI),                                                # TWI
    FLOOD.astype("float64"),                                      # FLOOD
]), nan=0.0)

w_base, cr = ahp(W_NAMES, W_PAIRS)
print("  Wetness index AHP weights: " + ", ".join(f"{n} {w:.3f}" for n, w in zip(W_NAMES, w_base))
      + f"; CR = {cr:.3f}" + (" (< 0.1, consistent)" if cr < 0.1 else " (>= 0.1, revise the comparison matrix)"))


def compute(wv, we, ww):
    wv = np.asarray(wv) / np.sum(wv)
    W = robust01(COMP @ wv)
    return (we * E_IDX + ww * W) / (we + ww), W


RISK, W_IDX = compute(w_base, W_E, W_W)
q_hi, q_mid = np.quantile(RISK, [HIGH_Q, MID_Q])
CLASS = np.where(RISK >= q_hi, "High", np.where(RISK >= q_mid, "Moderate", "Low"))

# ---------- 5. Sensitivity analysis ----------
print("5/5 Sensitivity analysis ...")
base_top = top_set(RISK, HIGH_Q)
print(f"  One-at-a-time +/-{int(PERTURB * 100)}%: Spearman correlation with baseline / overlap of top-20% segments (Jaccard)")
for i, name in enumerate(W_NAMES + ["Erosion vs wetness"]):
    out = []
    for s in (-PERTURB, PERTURB):
        wv, we, ww = w_base.copy(), W_E, W_W
        if i < len(W_NAMES):
            wv[i] *= (1 + s)
        else:
            we, ww = W_E * (1 + s), W_W * (1 - s)
        r, _ = compute(wv, we, ww)
        out.append(f"{s:+.0%}: ρ={spearman(RISK, r):.3f}, J={jaccard(top_set(r, HIGH_Q), base_top):.2f}")
    print(f"    {name:<10} " + "   ".join(out))

hits = np.zeros(N)
for _ in range(N_MC):
    wv = w_base * rng.uniform(1 - PERTURB, 1 + PERTURB, len(w_base))
    we = W_E * rng.uniform(1 - PERTURB, 1 + PERTURB)
    ww = W_W * rng.uniform(1 - PERTURB, 1 + PERTURB)
    r, _ = compute(wv, we, ww)
    hits[list(top_set(r, HIGH_Q))] += 1
P_TOP20 = hits / N_MC
print(f"  Monte Carlo {N_MC} runs: stable high-risk segments (in the top 20% in >= 80% of runs): {int((P_TOP20 >= 0.8).sum())}, "
      f"baseline top 20%: {len(base_top)}")

# ---------- Write back ----------
NEW = [("MUSYM", "TEXT"), ("K_FACTOR", "DOUBLE"), ("FLOOD", "SHORT"), ("C_FACTOR", "DOUBLE"),
       ("E_RAW", "DOUBLE"), ("E_IDX", "DOUBLE"), ("W_IDX", "DOUBLE"), ("RISK_IDX", "DOUBLE"),
       ("RISK_CLASS", "TEXT"), ("P_TOP20", "DOUBLE")]
existing = {f.name.upper() for f in arcpy.ListFields(seg_fc)}
for name, t in NEW:
    if name.upper() not in existing:
        if t == "TEXT":
            arcpy.management.AddField(seg_fc, name, t, field_length=10)
        else:
            arcpy.management.AddField(seg_fc, name, t)

idx = {oid: i for i, oid in enumerate(OID)}
with arcpy.da.UpdateCursor(seg_fc, ["OID@"] + [n for n, _ in NEW]) as cur:
    for row in cur:
        i = idx[row[0]]
        row[1:] = [MUSYM[i], float(K[i]), int(FLOOD[i]), float(C[i]), float(E_RAW[i]),
                   float(E_IDX[i]), float(W_IDX[i]), float(RISK[i]), str(CLASS[i]), float(P_TOP20[i])]
        cur.updateRow(row)

out_csv = os.path.join(os.path.dirname(GDB), "trail_segments_risk.csv")
with open(out_csv, "w", newline="", encoding="utf-8-sig") as fh:
    wr = csv.writer(fh)
    wr.writerow(["OID", "MUSYM", "K", "FLOOD", "C", "LS_TRAIL", "ALIGN", "E_RAW", "E_IDX",
                 "W_IDX", "RISK_IDX", "RISK_CLASS", "P_TOP20"])
    for i in range(N):
        wr.writerow([OID[i], MUSYM[i], K[i], FLOOD[i], C[i], LS[i], ALIGN[i], E_RAW[i], E_IDX[i],
                     W_IDX[i], RISK[i], CLASS[i], P_TOP20[i]])

print("\nDone. Risk classes:", dict(Counter(CLASS.tolist())))
print("Spearman correlation of erosion and wetness indices:", round(spearman(E_IDX, W_IDX), 3))
print("Segments on the floodplain:", int(FLOOD.sum()), "/", N)
print("Table exported:", out_csv)
```

[← Step 2b – NDVI check (read-only)](Script-Step-2b-NDVI-Check) · [All scripts](Analysis-Scripts) · [Step 3b – Land-cover fractions and C-value sensitivity →](Script-Step-3b-C-Sensitivity)