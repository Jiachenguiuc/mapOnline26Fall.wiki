[← Step 2 – Wetness indicators and NAIP NDVI](Script-Step-2-Wetness-and-NDVI) · [All scripts](Analysis-Scripts) · [Step 3 – K and C factors, erosion and wetness indices →](Script-Step-3-Index)

**File:** `analysis/step2b_ndvi_check.py`  
**Needs:** Step 2  
**Run in:** ArcGIS Pro Python window or a Notebook opened in ArcGIS Pro (Spatial Analyst license). Only edit the paths in the *Parameters* block.

Tests whether any terrain variable is related to the NAIP vegetation-change indicator. In our run there was no clear signal, so NDVI is reported as a limitation and not used in the score.

```python
# -*- coding: utf-8 -*-
"""
Trail erosion analysis - Step 2b: relation between each variable and the NAIP change indicator (DNDVI_REL) (read-only)
------------------------------------------------------------------
Run after Step 2. Does not need pandas / scipy (numpy only).
Note: neighbouring segments are not independent (spatial autocorrelation), so p-values are optimistic; focus on the sign and size of the correlations.
"""
import math
import os

import numpy as np
import arcpy

GDB = r"C:\Users\zjc15\Downloads\ai4ess\ai4ess\ai4ess.gdb"
POND_MIN = 30.0     # ponding point: low point with draining tread length >= this value (m)
N_PERM = 5000       # number of permutations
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


def spearman_perm(a, b, n_perm, rng):
    """Spearman correlation + permutation-test p-value (two-sided)"""
    a, b = np.asarray(a, dtype="float64"), np.asarray(b, dtype="float64")
    ok = ~(np.isnan(a) | np.isnan(b))
    ra, rb = rankdata(a[ok]), rankdata(b[ok])
    r = float(np.corrcoef(ra, rb)[0, 1])
    perm = np.array([np.corrcoef(ra, rng.permutation(rb))[0, 1] for _ in range(n_perm)])
    return r, (np.sum(np.abs(perm) >= abs(r)) + 1) / (n_perm + 1), int(ok.sum())


def mannwhitney_p(a, b):
    """Mann-Whitney U test, normal approximation with tie correction (two-sided)"""
    a, b = np.asarray(a, dtype="float64"), np.asarray(b, dtype="float64")
    n1, n2 = len(a), len(b)
    ranks = rankdata(np.concatenate([a, b]))
    u = ranks[:n1].sum() - n1 * (n1 + 1) / 2
    n = n1 + n2
    _, cnt = np.unique(ranks, return_counts=True)
    tie = np.sum(cnt ** 3 - cnt) / (n * (n - 1))
    sd = math.sqrt(n1 * n2 / 12 * ((n + 1) - tie))
    z = (abs(u - n1 * n2 / 2) - 0.5) / sd if sd > 0 else 0.0
    return math.erfc(z / math.sqrt(2))

seg_fc = os.path.join(GDB, "trail_segments")
cols = ["GRADE_PCT", "SIDE_SLOPE_PCT", "ALIGN", "LAMBDA_M", "LS_TRAIL", "FA_MAX",
        "TWI_MEAN", "LOWPOINT", "POND_LEN_M", "HAND_M", "NDVI18", "DNDVI_REL"]
have = {f.name for f in arcpy.ListFields(seg_fc)}
cols = [c for c in cols if c in have]
arr = arcpy.da.TableToNumPyArray(seg_fc, cols, skip_nulls=False, null_value=np.nan)
D = {c: arr[c].astype("float64") for c in cols}
D["LOG_FA"] = np.log1p(D["FA_MAX"])
POND = (D["LOWPOINT"] == 1) & (np.nan_to_num(D["POND_LEN_M"]) >= POND_MIN)
Y = D["DNDVI_REL"]

thr = np.nanmedian(D["NDVI18"])
GREEN = D["NDVI18"] >= thr
groups = [("All", np.ones(len(Y), bool)), ("Open", ~GREEN), ("Greener/canopy", GREEN)]
print(f"Segments {len(Y)}; NDVI18 median {thr:.3f} (group split)\n")

preds = [c for c in ["GRADE_PCT", "LS_TRAIL", "ALIGN", "LAMBDA_M", "LOG_FA",
                     "TWI_MEAN", "POND_LEN_M", "HAND_M", "SIDE_SLOPE_PCT"] if c in D]
print("Spearman correlation with DNDVI_REL (negative = larger value, more relative vegetation loss)")
print(f"{'Variable':<16}" + "".join(f"{g:>16}" for g, _ in groups))
for p in preds:
    out = []
    for _, m in groups:
        x, y = D[p][m], Y[m]
        ok = ~(np.isnan(x) | np.isnan(y))
        if ok.sum() < 10 or len(np.unique(x[ok])) < 3:
            out.append("   —")
            continue
        r, pv, n = spearman_perm(x, y, N_PERM, rng)
        star = "**" if pv < 0.01 else ("*" if pv < 0.05 else "")
        out.append(f"{r:+.2f}{star} (n={n})")
    print(f"{p:<16}" + "".join(f"{o:>16}" for o in out))

print("\nPonding points vs other segments (DNDVI_REL median, Mann-Whitney test)")
for name, m in groups:
    a = Y[m & POND]; b = Y[m & ~POND]
    a, b = a[~np.isnan(a)], b[~np.isnan(b)]
    if len(a) >= 5 and len(b) >= 5:
        print(f"  {name}: ponding {np.median(a):+.3f} (n={len(a)})  other {np.median(b):+.3f} (n={len(b)})  "
              f"p={mannwhitney_p(a, b):.3f}")
    else:
        print(f"  {name}: too few ponding points (n={len(a)})")

print("\nSegments steeper than 10% vs other")
steep = D["GRADE_PCT"] > 10
a, b = Y[steep], Y[~steep & ~np.isnan(D["GRADE_PCT"])]
a, b = a[~np.isnan(a)], b[~np.isnan(b)]
if len(a) and len(b):
    print(f"  steep {np.median(a):+.3f} (n={len(a)})  other {np.median(b):+.3f} (n={len(b)})")
```

[← Step 2 – Wetness indicators and NAIP NDVI](Script-Step-2-Wetness-and-NDVI) · [All scripts](Analysis-Scripts) · [Step 3 – K and C factors, erosion and wetness indices →](Script-Step-3-Index)