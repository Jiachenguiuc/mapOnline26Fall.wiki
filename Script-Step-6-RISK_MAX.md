[← Step 5 – Results map and layout](Script-Step-5-Map) · [All scripts](Analysis-Scripts) · [Step 7 – Effect of land cover on the erosion ranking (read-only) →](Script-Step-7-C-Effect)

**File:** `analysis/step6_risk_max.py`  
**Needs:** Step 4  
**Run in:** ArcGIS Pro Python window or a Notebook opened in ArcGIS Pro (Spatial Analyst license). Only edit the paths in the *Parameters* block.

Adds E_PCT, W_PCT and RISK_MAX = max(E_PCT, W_PCT), the final score shown on the web map.

```python
# -*- coding: utf-8 -*-
"""
Trail erosion analysis - Step 6: combined score RISK_MAX (max of percentiles)
  E_PCT / W_PCT = percentile ranks of the erosion / wetness indices; RISK_MAX = max(E_PCT, W_PCT)
Does not need pandas / scipy (numpy only).
"""
from collections import Counter

import numpy as np
import arcpy

fc = r"C:\Users\zjc15\Downloads\ai4ess\ai4ess\ai4ess.gdb\trail_segments"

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

for f in ["E_PCT", "W_PCT", "RISK_MAX"]:
    if f not in [x.name for x in arcpy.ListFields(fc)]:
        arcpy.management.AddField(fc, f, "DOUBLE")

OID, E, W, RI, PT = [], [], [], [], []
with arcpy.da.SearchCursor(fc, ["OID@", "E_IDX", "W_IDX", "RISK_IDX", "PROC_TYPE"]) as cur:
    for oid, e, w, ri, pt in cur:
        OID.append(oid); E.append(fnum(e)); W.append(fnum(w)); RI.append(fnum(ri)); PT.append(pt)
E, W, RI, PT = np.array(E), np.array(W), np.array(RI), np.array(PT, dtype=object)

E_PCT = rankdata(E) / np.sum(~np.isnan(E))
W_PCT = rankdata(W) / np.sum(~np.isnan(W))
RISK_MAX = np.fmax(E_PCT, W_PCT)

idx = {oid: i for i, oid in enumerate(OID)}
with arcpy.da.UpdateCursor(fc, ["OID@", "E_PCT", "W_PCT", "RISK_MAX"]) as cur:
    for row in cur:
        i = idx[row[0]]
        row[1:] = [float(E_PCT[i]), float(W_PCT[i]), float(RISK_MAX[i])]
        cur.updateRow(row)

a, b = top_set(RI), top_set(RISK_MAX)
print(f"Overlap with the RISK_IDX top 20%: J = {jaccard(a, b):.2f}")
print("Process types in the RISK_MAX top 20%:", dict(Counter(PT[list(b)].tolist())))
```

[← Step 5 – Results map and layout](Script-Step-5-Map) · [All scripts](Analysis-Scripts) · [Step 7 – Effect of land cover on the erosion ranking (read-only) →](Script-Step-7-C-Effect)