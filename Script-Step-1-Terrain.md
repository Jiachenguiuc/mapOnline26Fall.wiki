[← Erosion Risk Analysis](Erosion-Risk-Analysis) · [All scripts](Analysis-Scripts) · [Step 2 – Wetness indicators and NAIP NDVI →](Script-Step-2-Wetness-and-NDVI)

**File:** `analysis/step1_terrain.py`  
**Needs:** —  
**Run in:** ArcGIS Pro Python window or a Notebook opened in ArcGIS Pro (Spatial Analyst license). Only edit the paths in the *Parameters* block.

Mosaics and clips the 1 m lidar DEM, derives hillshade, slope, flow accumulation and hillslope LS, splits the trails into 10 m segments and computes along-trail grade, slope alignment, tread flow length and the trail-adapted LS factor.

```python
# -*- coding: utf-8 -*-
"""
Trail erosion analysis - Step 1: terrain processing + trail segment metrics
--------------------------------------------------
Run in the ArcGIS Pro Python window or a Notebook (requires the Spatial Analyst license).
Only edit the paths in the "Parameters" block below.

Outputs (all in the GDB):
  dem / dem_fill / dem_smooth / hillshade / slope_deg / flowacc / ls_hillslope
  trail_segments: trail segments of about SEG_LEN m each, with these fields
    Z_START, Z_END   elevation at both ends of the segment (m, smoothed DEM)
    GRADE_PCT        along-trail grade (%)
    SIDE_SLOPE_PCT   slope of the hillside the segment sits on (%)
    ALIGN            slope alignment |cos theta|: 1 = straight down the fall line, 0 = along the contour; null where hillslope < 2%
    LAMBDA_M         tread flow length: distance down the tread from the nearest grade reversal (high point) (m)
    LS_TRAIL         trail-adapted RUSLE LS (along-trail grade + tread flow length)
    FA_MAX           max flow accumulation near the segment (cells); large = trail crosses a channel / flow line
"""
import math
import os

import numpy as np
import arcpy
from arcpy.sa import (ExtractByMask, Fill, FlowAccumulation, FlowDirection,
                      FocalStatistics, Hillshade, NbrRectangle, Power, Sin, Slope)

# ============================ Parameters ============================
GDB = r"C:\Users\zjc15\Downloads\ai4ess\ai4ess\ai4ess.gdb"          # output GDB, created if missing
DEM_TILES = [
    r"C:\Users\zjc15\Downloads\ai4ess\USGS_1M_14_x71y365_TX_Pecos_Dallas_2018_D19.tif",
    r"C:\Users\zjc15\Downloads\ai4ess\USGS_1M_14_x72y365_TX_Pecos_Dallas_2018_D19.tif",
]
BOUNDARY = r"C:\Users\zjc15\Downloads\ai4ess\ai4ess\ai4ess.gdb\LeeFJacksonBoundary"
BOUNDARY_WHERE = None   # SQL to select the study area if the boundary layer has several polygons, e.g. "OBJECTID = 3"
TRAILS = r"C:\Users\zjc15\Downloads\ai4ess\ai4ess\ai4ess.gdb\trailsFinal"

SEG_LEN = 10.0          # segment length (m)
CLIP_BUFFER = 200.0     # buffer around the boundary when clipping the DEM (m), keeps part of the upslope catchment
SMOOTH_CELLS = 5        # smoothing window (cells), damps lidar noise and trail-line position error
SAMPLE_STEP = 1.0       # sampling interval along each segment (m)
FA_WINDOW = 2           # take the max flow accumulation within +/-N cells of each sample point
FLAT_TOL = 0.05         # elevation change below this (m) counts as flat; tread flow length restarts
MAX_LAMBDA = 150.0      # cap on tread flow length (m): assume water leaves the tread within this distance
MIN_SIDE_SLOPE = 0.02   # below this hillslope (2%) alignment is meaningless and is left null

RECOMPUTE_TERRAIN = False  # False: reuse existing terrain rasters and only rebuild trail segments (fast; use when changing SEG_LEN)
                           # True: recompute everything (use after changing the boundary, DEM or SMOOTH_CELLS)
REMOVE_MAP_LAYERS = True   # before overwriting, remove map layers that point to these outputs (otherwise the files are locked)
# ==============================================================

import gc

arcpy.CheckOutExtension("Spatial")
arcpy.env.overwriteOutput = True

if not arcpy.Exists(GDB):
    arcpy.management.CreateFileGDB(os.path.dirname(GDB), os.path.basename(GDB))
arcpy.env.workspace = GDB
arcpy.env.scratchWorkspace = GDB

# Release raster objects left from a previous run (in a Notebook, old variables lock the files)
for _v in ["dem", "filled", "fdir", "fa", "slope_deg", "ls_hill", "dem_s", "Z", "GX", "GY", "FA"]:
    globals().pop(_v, None)
gc.collect()
arcpy.management.ClearWorkspaceCache()


def release(name):
    """Clean up before overwriting: remove map layers that point to this output, then delete the old dataset"""
    path = os.path.join(GDB, name)
    if REMOVE_MAP_LAYERS:
        try:
            aprx = arcpy.mp.ArcGISProject("CURRENT")
            for m in aprx.listMaps():
                for lyr in m.listLayers():
                    if lyr.supports("DATASOURCE") and \
                            os.path.normcase(lyr.dataSource) == os.path.normcase(path):
                        m.removeLayer(lyr)
                        print(f"  Removed layer '{lyr.name}' from map '{m.name}'")
        except Exception:
            pass  # skip when not running inside ArcGIS Pro
    if arcpy.Exists(path):
        try:
            arcpy.management.Delete(path)
        except Exception as e:
            raise RuntimeError(
                f"Cannot delete {path}; it is still in use. Close any attribute table/layer that uses it, "
                f"or restart the Notebook kernel and run again.\nOriginal error: {e}")
    return path


def save(ras, name):
    path = release(name)
    ras.save(path)
    return arcpy.Raster(path)

sr = arcpy.Describe(DEM_TILES[0]).spatialReference
print("DEM coordinate system:", sr.name)


# ---------- 1. Bring boundary and trails into the DEM coordinate system ----------
def to_dem_sr(fc, out_name, where=None):
    lyr = arcpy.management.MakeFeatureLayer(fc, out_name + "_lyr", where)
    out = release(out_name)
    if arcpy.Describe(fc).spatialReference.name != sr.name:
        print(f"  Projecting {out_name} -> {sr.name}")
        arcpy.management.Project(lyr, out, sr)
    else:
        arcpy.management.CopyFeatures(lyr, out)
    arcpy.management.Delete(lyr)
    return out


print("1/5 Preparing boundary and trails ...")
bnd = to_dem_sr(BOUNDARY, "boundary", BOUNDARY_WHERE)
trails = to_dem_sr(TRAILS, "trails")
TERRAIN = ["dem", "hillshade", "dem_fill", "slope_deg", "flowacc", "ls_hillslope", "dem_smooth"]
need_terrain = RECOMPUTE_TERRAIN or not all(arcpy.Exists(os.path.join(GDB, t)) for t in TERRAIN)

if need_terrain:
    bnd_buf = release("boundary_buf")
    arcpy.analysis.Buffer(bnd, bnd_buf, f"{CLIP_BUFFER} Meters", dissolve_option="ALL")

    # ---------- 2. Mosaic and clip the DEM ----------
    print("2/5 Mosaicking and clipping the DEM ...")
    release("dem_mosaic")
    arcpy.management.MosaicToNewRaster(DEM_TILES, GDB, "dem_mosaic", sr,
                                       "32_BIT_FLOAT", number_of_bands=1)
    dem = save(ExtractByMask(os.path.join(GDB, "dem_mosaic"), bnd_buf), "dem")
    cs = dem.meanCellWidth
    arcpy.env.snapRaster = dem
    arcpy.env.extent = dem
    arcpy.env.cellSize = dem
    print(f"  Cell size {cs:.2f} m, rows x cols {dem.height} x {dem.width}")

    # ---------- 3. Terrain derivatives ----------
    print("3/5 Hillshade, fill, slope, flow accumulation, hillslope LS ...")
    save(Hillshade(dem, 315, 45), "hillshade")
    filled = save(Fill(dem), "dem_fill")
    slope_deg = save(Slope(filled, "DEGREE"), "slope_deg")
    fdir = FlowDirection(filled, "NORMAL", None, "D8")
    fa = save(FlowAccumulation(fdir, None, "FLOAT", "D8"), "flowacc")

    # Hillslope LS (Moore & Burch 1986), for maps and comparison
    ls_hill = Power((fa + 1) * cs / 22.13, 0.4) * \
        Power(Sin(slope_deg * math.pi / 180.0) / 0.0896, 1.3)
    save(ls_hill, "ls_hillslope")

    save(FocalStatistics(dem, NbrRectangle(SMOOTH_CELLS, SMOOTH_CELLS, "CELL"), "MEAN", "DATA"),
         "dem_smooth")
    del filled, slope_deg, fdir, fa, ls_hill
else:
    print("2-3/5 Terrain rasters already exist; reusing them (set RECOMPUTE_TERRAIN = True to recompute)")


# ---------- 4. Read rasters into numpy for sampling along lines ----------
class Grid:
    def __init__(self, ras, arr=None):
        ras = arcpy.Raster(ras) if isinstance(ras, str) else ras
        self.a = arr if arr is not None else \
            arcpy.RasterToNumPyArray(ras, nodata_to_value=np.nan).astype("float64")
        self.x0, self.y1 = ras.extent.XMin, ras.extent.YMax
        self.cs = ras.meanCellWidth
        self.nr, self.nc = self.a.shape

    def _rc(self, x, y):
        return int((self.y1 - y) / self.cs), int((x - self.x0) / self.cs)

    def val(self, x, y):
        r, c = self._rc(x, y)
        if 0 <= r < self.nr and 0 <= c < self.nc:
            return self.a[r, c]
        return np.nan

    def winmax(self, x, y, k):
        r, c = self._rc(x, y)
        r0, r1 = max(r - k, 0), min(r + k + 1, self.nr)
        c0, c1 = max(c - k, 0), min(c + k + 1, self.nc)
        if r0 >= r1 or c0 >= c1:
            return np.nan
        win = self.a[r0:r1, c0:c1]
        return np.nan if np.all(np.isnan(win)) else float(np.nanmax(win))


print("4/5 Reading rasters ...")
dem_s_path = os.path.join(GDB, "dem_smooth")
Z = Grid(dem_s_path)
d_row, d_col = np.gradient(Z.a, Z.cs)
GX = Grid(dem_s_path, d_col)      # dz/dx (east)
GY = Grid(dem_s_path, -d_row)     # dz/dy (north; array rows increase downward, hence the minus sign)
FA = Grid(os.path.join(GDB, "flowacc"))


def rusle_ls(lam, grade):
    """RUSLE (McCool 1987/1989) LS using along-trail grade and tread flow length"""
    s = math.sin(math.atan(grade))
    beta = (s / 0.0896) / (3 * s ** 0.8 + 0.56) if s > 0 else 0.0
    m = beta / (1 + beta)
    L = (lam / 22.13) ** m
    S = 10.8 * s + 0.03 if grade < 0.09 else 16.8 * s - 0.50
    return L * S


# ---------- 5. Split trails into segments and compute metrics ----------
print("5/5 Splitting trails into segments and computing metrics ...")
single = release("trails_single")
arcpy.management.MultipartToSinglepart(trails, single)

seg_fc = release("trail_segments")
arcpy.management.CreateFeatureclass(GDB, "trail_segments", "POLYLINE",
                                    has_m="DISABLED", has_z="DISABLED",
                                    spatial_reference=sr)
FIELDS = [("LINE_ID", "LONG"), ("SEG_NO", "LONG"), ("LEN_M", "DOUBLE"),
          ("Z_START", "DOUBLE"), ("Z_END", "DOUBLE"), ("GRADE_PCT", "DOUBLE"),
          ("SIDE_SLOPE_PCT", "DOUBLE"), ("ALIGN", "DOUBLE"), ("LAMBDA_M", "DOUBLE"),
          ("LS_TRAIL", "DOUBLE"), ("FA_MAX", "DOUBLE")]
for name, ftype in FIELDS:
    arcpy.management.AddField(seg_fc, name, ftype)


def nz(v):
    return None if v is None or (isinstance(v, float) and math.isnan(v)) else float(v)


n_seg = 0
with arcpy.da.SearchCursor(single, ["OID@", "SHAPE@"]) as rcur, \
        arcpy.da.InsertCursor(seg_fc, ["SHAPE@"] + [f[0] for f in FIELDS]) as icur:
    for oid, line in rcur:
        if line is None or line.length < 1:
            continue
        n = max(1, int(round(line.length / SEG_LEN)))
        step = line.length / n

        nodes = [line.positionAlongLine(i * step).firstPoint for i in range(n + 1)]
        z = [Z.val(p.X, p.Y) for p in nodes]

        # Flow direction per segment: +1 = downhill in digitized direction, -1 = downhill against it, 0 = flat
        d = []
        for i in range(n):
            dz = z[i + 1] - z[i]
            d.append(0 if (math.isnan(dz) or abs(dz) < FLAT_TOL) else (1 if dz < 0 else -1))

        # Tread flow length: accumulate downhill from each grade reversal (local high point)
        lam = [step] * n
        run = 0.0
        for i in range(n):
            run = run + step if d[i] == 1 else 0.0
            if d[i] == 1:
                lam[i] = run
        run = 0.0
        for i in range(n - 1, -1, -1):
            run = run + step if d[i] == -1 else 0.0
            if d[i] == -1:
                lam[i] = run
        lam = [min(v, MAX_LAMBDA) for v in lam]

        for i in range(n):
            seg = line.segmentAlongLine(i * step, (i + 1) * step, False)
            p0, p1 = nodes[i], nodes[i + 1]
            grade = abs(z[i + 1] - z[i]) / step if not (math.isnan(z[i]) or math.isnan(z[i + 1])) else np.nan

            # Sample along the segment: mean terrain gradient + max flow accumulation
            k = max(2, int(step / SAMPLE_STEP) + 1)
            gx, gy, fam = [], [], []
            for j in range(k):
                pt = seg.positionAlongLine(j / (k - 1), True).firstPoint
                gx.append(GX.val(pt.X, pt.Y))
                gy.append(GY.val(pt.X, pt.Y))
                fam.append(FA.winmax(pt.X, pt.Y, FA_WINDOW))
            mgx, mgy = np.nanmean(gx), np.nanmean(gy)
            side = math.hypot(mgx, mgy)

            # Slope alignment |cos theta|: angle between segment direction and the steepest hillslope direction
            tx, ty = p1.X - p0.X, p1.Y - p0.Y
            tl = math.hypot(tx, ty)
            align = abs(tx * mgx + ty * mgy) / (tl * side) if (tl > 0 and side >= MIN_SIDE_SLOPE) else np.nan

            ls_t = rusle_ls(lam[i], grade) if not math.isnan(grade) else np.nan
            fa_max = np.nanmax(fam) if not np.all(np.isnan(fam)) else np.nan

            icur.insertRow([seg, oid, i + 1, step, nz(z[i]), nz(z[i + 1]),
                            nz(grade * 100), nz(side * 100), nz(align), lam[i],
                            nz(ls_t), nz(fa_max)])
            n_seg += 1

print(f"Done: {n_seg} segments -> {seg_fc}")

# Quick summary
g = arcpy.da.TableToNumPyArray(seg_fc, ["GRADE_PCT", "LS_TRAIL"], null_value=-1)
gv = g["GRADE_PCT"][g["GRADE_PCT"] >= 0]
if gv.size:
    print(f"Along-trail grade (%): median {np.median(gv):.1f}, 90th percentile {np.percentile(gv, 90):.1f}, max {gv.max():.1f}")
    print(f"Segments steeper than 10%: {(gv > 10).sum()} / {gv.size}")
```

[← Erosion Risk Analysis](Erosion-Risk-Analysis) · [All scripts](Analysis-Scripts) · [Step 2 – Wetness indicators and NAIP NDVI →](Script-Step-2-Wetness-and-NDVI)