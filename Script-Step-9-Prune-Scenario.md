[← Step 7 – Effect of land cover on the erosion ranking (read-only)](Script-Step-7-C-Effect) · [All scripts](Analysis-Scripts) · [Presentation figures →](Script-Make-Figures)

**File:** `analysis/step9_prune_scenario.py`  
**Needs:** Step 6  
**Run in:** ArcGIS Pro Python window or a Notebook opened in ArcGIS Pro (Spatial Analyst license). Only edit the paths in the *Parameters* block.

Compares mean risk, high-risk length and network connectivity before and after closing selected segments. (Step 8, an RF 2024 validation, was dropped and has no script.)

```python
# -*- coding: utf-8 -*-
"""
Trail erosion analysis - Step 9: trail closure (pruning) scenario
------------------------------------------------------------------
Usage
  1) First run: the script adds a field PRUNE (default 0) to trail_segments and stops.
  2) In ArcGIS Pro, select the segments to close (by attribute, by location or by hand),
     and set their PRUNE to 1 with Calculate Field. (Save edits on the Edit tab.)
     Whole trails can be selected with Select By Attributes -> LINE_ID IN (...) -> PRUNE = 1
  3) Run again: prints the before/after comparison. Copy to PRUNE2 etc. for more scenarios (change PRUNE_FIELD).

Important: all scores (RISK_MAX, E_PCT, W_PCT, ...) keep the values computed on the full network and are not re-normalized;
otherwise percentile scores are re-ranked, both means stay near 0.5, and nothing can be compared.
Does not need pandas / scipy (numpy only).
"""
from collections import Counter

import numpy as np
import arcpy

# ============================ Parameters ============================
fc = r"C:\Users\zjc15\Downloads\ai4ess\ai4ess\ai4ess.gdb\trail_segments"
PRUNE_FIELD = "PRUNE"       # 1 = close / remove, 0 = keep
SCORE = "RISK_MAX"          # main score; E_PCT and W_PCT are reported as well
SNAP = 1.0                  # tolerance for treating segment ends as connected (m)
# ==============================================================

fields = {f.name.upper(): f.name for f in arcpy.ListFields(fc)}
if PRUNE_FIELD.upper() not in fields:
    arcpy.management.AddField(fc, PRUNE_FIELD, "SHORT")
    arcpy.management.CalculateField(fc, PRUNE_FIELD, "0", "PYTHON3")
    print(f"Added field {PRUNE_FIELD} (all 0). Set it to 1 for the segments to close, then run this script again.")
    raise SystemExit

cols = ["SHAPE@", PRUNE_FIELD, "LEN_M", SCORE, "E_PCT", "W_PCT", "STABLE_HIGH", "PROC_TYPE"]
cols = [c for c in cols if c == "SHAPE@" or c.upper() in fields]
P, L, S, E, W, ST, PT, ENDS = [], [], [], [], [], [], [], []
with arcpy.da.SearchCursor(fc, cols) as cur:
    for row in cur:
        d = dict(zip(cols, row))
        g = d["SHAPE@"]
        P.append(1 if d.get(PRUNE_FIELD) == 1 else 0)
        L.append(d.get("LEN_M") or g.length)
        S.append(np.nan if d.get(SCORE) is None else d[SCORE])
        E.append(np.nan if d.get("E_PCT") is None else d["E_PCT"])
        W.append(np.nan if d.get("W_PCT") is None else d["W_PCT"])
        ST.append(d.get("STABLE_HIGH") or 0)
        PT.append(d.get("PROC_TYPE"))
        ENDS.append(((round(g.firstPoint.X / SNAP), round(g.firstPoint.Y / SNAP)),
                     (round(g.lastPoint.X / SNAP), round(g.lastPoint.Y / SNAP))))
P, L, S, E, W, ST = (np.array(x, dtype="float64") for x in (P, L, S, E, W, ST))
PT = np.array(PT, dtype=object)
keep = P == 0
if P.sum() == 0:
    print(f"{PRUNE_FIELD} is 0 everywhere; no segments have been selected for closure.")
    raise SystemExit

hi_thr = np.nanquantile(S, 0.8)     # top-20% threshold of the full network (kept fixed)


def wmean(x, w):
    ok = ~np.isnan(x)
    return float(np.sum(x[ok] * w[ok]) / np.sum(w[ok])) if ok.any() else float("nan")


def components(mask):
    """Number of connected network components (segments joined at their ends)"""
    parent = {}

    def find(a):
        while parent.setdefault(a, a) != a:
            parent[a] = parent[parent[a]]
            a = parent[a]
        return a

    for i in np.where(mask)[0]:
        a, b = ENDS[i]
        parent[find(a)] = find(b)
    return len({find(k) for k in parent}) if parent else 0


def summary(mask):
    return dict(
        n_segments=int(mask.sum()),
        length_km=L[mask].sum() / 1000,
        mean_risk=wmean(S[mask], L[mask]),
        mean_erosion=wmean(E[mask], L[mask]),
        mean_wetness=wmean(W[mask], L[mask]),
        high_risk_length_share=float(L[mask & (S >= hi_thr)].sum() / L[mask].sum()),
        stable_high=int(ST[mask].sum()),
        components=components(mask),
    )


allm = np.ones(len(P), bool)
before, after, removed = summary(allm), summary(keep), summary(~keep)

print(f"Main score: {SCORE} (length-weighted mean; full-network top-20% threshold = {hi_thr:.3f}, fixed)\n")
print(f"{'Measure':<24}{'Before':>12}{'After':>12}{'Removed':>12}")
for k in before:
    fmt = (lambda v: f"{v:>12d}") if isinstance(before[k], int) else (lambda v: f"{v:>12.3f}")
    print(f"{k:<24}" + fmt(before[k]) + fmt(after[k]) + fmt(removed[k]))

d_risk = before["mean_risk"] - after["mean_risk"]
print(f"\nMean risk fell by {d_risk:.3f} ({d_risk / before['mean_risk'] * 100:.1f}%), "
      f"removed {removed['length_km']:.2f} km ({removed['length_km'] / before['length_km'] * 100:.1f}%)")
print(f"Mean risk reduction per km removed: {d_risk / removed['length_km']:.3f}")
print(f"Stable high-risk segments removed: {removed['stable_high']} / {before['stable_high']}")
print("Process types of removed segments:", dict(Counter(PT[~keep].tolist())))
if after["components"] > before["components"]:
    print(f"WARNING: the network went from {before['components']} to {after['components']} pieces; some trails are cut off.")
else:
    print("Network connectivity did not get worse.")
```

[← Step 7 – Effect of land cover on the erosion ranking (read-only)](Script-Step-7-C-Effect) · [All scripts](Analysis-Scripts) · [Presentation figures →](Script-Make-Figures)