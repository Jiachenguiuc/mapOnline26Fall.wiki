[← Step 6 – Combined score RISK_MAX](Script-Step-6-RISK_MAX) · [All scripts](Analysis-Scripts) · [Step 9 – Trail closure (pruning) scenario →](Script-Step-9-Prune-Scenario)

**File:** `analysis/step7_c_effect.py`  
**Needs:** Step 3  
**Run in:** ArcGIS Pro Python window or a Notebook opened in ArcGIS Pro (Spatial Analyst license). Only edit the paths in the *Parameters* block.

Compares the erosion ranking with and without the C factor.

```python
# -*- coding: utf-8 -*-
"""
Trail erosion analysis - Step 7: effect of land cover (C factor from RF18) on the erosion ranking (read-only)
Does not need pandas / scipy (numpy only).
"""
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

arr = arcpy.da.TableToNumPyArray(fc, ["K_FACTOR", "LS_TRAIL", "ALIGN", "C_FACTOR", "E_RAW"],
                                 skip_nulls=False, null_value=np.nan)
K, LS, AL, C, E_RAW = (arr[f].astype("float64") for f in ["K_FACTOR", "LS_TRAIL", "ALIGN", "C_FACTOR", "E_RAW"])

align_mod = 0.5 + 0.5 * np.where(np.isnan(AL), 0.5, AL)
E_NOC = K * np.nan_to_num(LS) * align_mod          # without C

print(f"Spearman rho, with C vs without C = {spearman(E_RAW, E_NOC):.3f}")
print(f"Top-20% erosion overlap J = {jaccard(top_set(E_RAW), top_set(E_NOC)):.2f}")
q = np.nanpercentile(C, [0, 25, 50, 75, 100])
print(f"C distribution: mean {np.nanmean(C):.3f}, min {q[0]:.3f}, 25% {q[1]:.3f}, median {q[2]:.3f}, "
      f"75% {q[3]:.3f}, max {q[4]:.3f}")
print("Segments with C = 0 (developed / paved):", int(np.sum(C == 0)))
```

[← Step 6 – Combined score RISK_MAX](Script-Step-6-RISK_MAX) · [All scripts](Analysis-Scripts) · [Step 9 – Trail closure (pruning) scenario →](Script-Step-9-Prune-Scenario)