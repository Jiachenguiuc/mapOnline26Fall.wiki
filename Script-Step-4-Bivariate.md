[← Step 3b – Land-cover fractions and C-value sensitivity](Script-Step-3b-C-Sensitivity) · [All scripts](Analysis-Scripts) · [Step 5 – Results map and layout →](Script-Step-5-Map)

**File:** `analysis/step4_bivariate.py`  
**Needs:** Step 3  
**Run in:** ArcGIS Pro Python window or a Notebook opened in ArcGIS Pro (Spatial Analyst license). Only edit the paths in the *Parameters* block.

Classifies segments as Both / Erosion / Wetness / Other, flags stable high-risk segments, ranks priorities and exports the CSV tables used in the report.

```python
# -*- coding: utf-8 -*-
"""
Trail erosion analysis - Step 4: bivariate classification + stable high-risk list + summaries
------------------------------------------------------------------
Prerequisite: Step 3 has run (trail_segments has E_IDX, W_IDX, RISK_IDX, P_TOP20, ...).
Does not need pandas / scipy (numpy only).

New fields on trail_segments
  E_HIGH / W_HIGH   1 = erosion / wetness index in the top HIGH_Q (default top 20%)
  PROC_TYPE         Both / Erosion (erosion-dominated) / Wetness (wetness-dominated) / Other
  STABLE_HIGH       1 = in the top 20% in >= STABLE_P of the Monte Carlo runs (stable high risk)
  PRIORITY          priority rank (stable high risk first, then by P_TOP20 and RISK_IDX)
Exports
  trail_priority_list.csv   stable high-risk segments (with midpoint lat/lon for field checks on a phone map)
  trail_summary_by_type.csv length and mean characteristics of each process type (for the report)
"""
import csv
import os
from collections import Counter

import numpy as np
import arcpy

# ============================ Parameters ============================
GDB = r"C:\Users\zjc15\Downloads\ai4ess\ai4ess\ai4ess.gdb"
HIGH_Q = 0.80        # an index >= 80th percentile counts as "high"
STABLE_P = 0.80      # P_TOP20 >= 0.8 counts as stable high risk
# ==============================================================

seg_fc = os.path.join(GDB, "trail_segments")
out_dir = os.path.dirname(GDB)
wgs84 = arcpy.SpatialReference(4326)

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

NUM = ["LINE_ID", "SEG_NO", "LEN_M", "GRADE_PCT", "ALIGN", "LAMBDA_M", "LS_TRAIL", "TWI_MEAN",
       "LOWPOINT", "POND_LEN_M", "FA_MAX", "K_FACTOR", "FLOOD", "C_FACTOR", "E_IDX", "W_IDX",
       "RISK_IDX", "P_TOP20", "DNDVI_REL"]
have = {f.name.upper() for f in arcpy.ListFields(seg_fc)}
NUM = [c for c in NUM if c.upper() in have]

D = {c: [] for c in NUM}
OID, MUSYM, LAT, LON = [], [], [], []
with arcpy.da.SearchCursor(seg_fc, ["OID@", "SHAPE@", "MUSYM"] + NUM) as cur:
    for row in cur:
        OID.append(row[0])
        mid = row[1].positionAlongLine(0.5, True).projectAs(wgs84)
        LAT.append(round(mid.firstPoint.Y, 6))
        LON.append(round(mid.firstPoint.X, 6))
        MUSYM.append(row[2])
        for c, v in zip(NUM, row[3:]):
            D[c].append(fnum(v))
D = {c: np.array(v, dtype="float64") for c, v in D.items()}
N = len(OID)

# ---------- Bivariate classification ----------
e_thr = float(np.nanquantile(D["E_IDX"], HIGH_Q))
w_thr = float(np.nanquantile(D["W_IDX"], HIGH_Q))
E_HIGH = (D["E_IDX"] >= e_thr).astype(int)
W_HIGH = (D["W_IDX"] >= w_thr).astype(int)
PROC = np.where((E_HIGH == 1) & (W_HIGH == 1), "Both",
                np.where(E_HIGH == 1, "Erosion", np.where(W_HIGH == 1, "Wetness", "Other")))
STABLE = (np.nan_to_num(D["P_TOP20"]) >= STABLE_P).astype(int)
order = np.lexsort((-np.nan_to_num(D["RISK_IDX"]), -np.nan_to_num(D["P_TOP20"]), -STABLE))
PRIORITY = np.empty(N, dtype=int)
PRIORITY[order] = np.arange(1, N + 1)

# ---------- Write back ----------
NEW = [("E_HIGH", "SHORT"), ("W_HIGH", "SHORT"), ("PROC_TYPE", "TEXT"),
       ("STABLE_HIGH", "SHORT"), ("PRIORITY", "LONG")]
for name, t in NEW:
    if name.upper() not in have:
        if t == "TEXT":
            arcpy.management.AddField(seg_fc, name, t, field_length=10)
        else:
            arcpy.management.AddField(seg_fc, name, t)
idx = {oid: i for i, oid in enumerate(OID)}
with arcpy.da.UpdateCursor(seg_fc, ["OID@"] + [n for n, _ in NEW]) as cur:
    for row in cur:
        i = idx[row[0]]
        row[1:] = [int(E_HIGH[i]), int(W_HIGH[i]), str(PROC[i]), int(STABLE[i]), int(PRIORITY[i])]
        cur.updateRow(row)

# ---------- Summaries ----------
print(f"Erosion 'high' threshold {e_thr:.3f}, wetness 'high' threshold {w_thr:.3f}\n")
TYPES = ["Both", "Erosion", "Wetness", "Other"]
cols = [("Segments", None, "n"), ("Length_m", "LEN_M", "sum"), ("MeanGrade_%", "GRADE_PCT", "mean"),
        ("FloodplainShare", "FLOOD", "mean"), ("LowPointShare", "LOWPOINT", "mean"),
        ("MeanTWI", "TWI_MEAN", "mean"), ("StableHigh", "STABLE", "sum")]
if "C_FACTOR" in D:
    cols.append(("MeanC", "C_FACTOR", "mean"))
summary = []
for t in TYPES:
    m = PROC == t
    rec = [t]
    for _, f, how in cols:
        if how == "n":
            rec.append(int(m.sum()))
            continue
        v = STABLE[m].astype(float) if f == "STABLE" else D[f][m]
        val = float(np.nansum(v)) if how == "sum" else (float(np.nanmean(v)) if m.any() else float("nan"))
        rec.append(int(val) if f == "STABLE" else round(val, 3))
    summary.append(rec)
header = ["PROC_TYPE"] + [c[0] for c in cols]
print("Summary by process type:")
print("".join(f"{h:>16}" for h in header))
for rec in summary:
    print("".join(f"{str(v):>16}" for v in rec))
print()

print("Process types of stable high-risk segments:", dict(Counter(PROC[STABLE == 1].tolist())))
print("Mean erosion / wetness index per soil map unit:")
for mu in sorted(set(MUSYM), key=lambda x: str(x)):
    m = np.array([x == mu for x in MUSYM])
    print(f"  {str(mu):>6}  E_IDX {np.nanmean(D['E_IDX'][m]):.3f}  W_IDX {np.nanmean(D['W_IDX'][m]):.3f}  (n={int(m.sum())})")
print()

# Merge consecutive high-risk segments into "problem sections" for field work
st_idx = sorted(np.where(STABLE == 1)[0], key=lambda i: (D["LINE_ID"][i], D["SEG_NO"][i]))
runs = []
for i in st_idx:
    if runs and D["LINE_ID"][i] == D["LINE_ID"][runs[-1][-1]] and D["SEG_NO"][i] == D["SEG_NO"][runs[-1][-1]] + 1:
        runs[-1].append(i)
    else:
        runs.append([i])
longest = max((sum(D["LEN_M"][j] for j in run) for run in runs), default=0)
print(f"Stable high-risk segments: {len(st_idx)}, merged into {len(runs)} problem sections; longest {longest:.0f} m")

keep = ["PRIORITY", "OID", "LINE_ID", "SEG_NO", "PROC_TYPE", "P_TOP20", "RISK_IDX", "E_IDX", "W_IDX",
        "GRADE_PCT", "LOWPOINT", "FLOOD", "MUSYM", "LAT", "LON"]
with open(os.path.join(out_dir, "trail_priority_list.csv"), "w", newline="", encoding="utf-8-sig") as fh:
    wr = csv.writer(fh)
    wr.writerow(keep)
    for i in sorted(np.where(STABLE == 1)[0], key=lambda i: PRIORITY[i]):
        val = {"PRIORITY": PRIORITY[i], "OID": OID[i], "PROC_TYPE": PROC[i], "MUSYM": MUSYM[i],
               "LAT": LAT[i], "LON": LON[i]}
        wr.writerow([val[k] if k in val else D.get(k, [None] * N)[i] for k in keep])
with open(os.path.join(out_dir, "trail_summary_by_type.csv"), "w", newline="", encoding="utf-8-sig") as fh:
    wr = csv.writer(fh)
    wr.writerow(header)
    wr.writerows(summary)
print("Exported: trail_priority_list.csv, trail_summary_by_type.csv ->", out_dir)
```

[← Step 3b – Land-cover fractions and C-value sensitivity](Script-Step-3b-C-Sensitivity) · [All scripts](Analysis-Scripts) · [Step 5 – Results map and layout →](Script-Step-5-Map)