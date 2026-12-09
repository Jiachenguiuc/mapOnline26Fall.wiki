[← Step 1 – Terrain and trail segments](Script-Step-1-Terrain) · [All scripts](Analysis-Scripts) · [Step 2b – NDVI check (read-only) →](Script-Step-2b-NDVI-Check)

**File:** `analysis/step2_wetness_ndvi.py`  
**Needs:** Step 1  
**Run in:** ArcGIS Pro Python window or a Notebook opened in ArcGIS Pro (Spatial Analyst license). Only edit the paths in the *Parameters* block.

Computes TWI, tread low points (ponding), draining tread length, creek distance / HAND, and corridor vs background NDVI change from NAIP 2018 and 2024.

```python
# -*- coding: utf-8 -*-
"""
Trail erosion analysis - Step 2: ponding / mud indicators + NAIP 2018->2024 NDVI indicators
------------------------------------------------------------------
Prerequisite: Step 1 has run (GDB contains dem, dem_fill, slope_deg, flowacc, boundary_buf, trail_segments).
Run in the ArcGIS Pro Python window or a Notebook (requires the Spatial Analyst license).

Outputs:
  Rasters twi, naip2018_clip, naip2024_clip, ndvi_2018, ndvi_2024
  New fields on trail_segments:
    TWI_MEAN      mean topographic wetness index along the segment (higher = wetter)
    LOWPOINT      1 = the segment's downhill end is a tread low point (two downhill runs meet; ponding / mud)
    POND_LEN_M    total tread length draining into that low point (m), sum of both downhill runs (0 if not a low point)
    DIST_CREEK_M  distance from segment midpoint to the creek (m) (only if CREEK is given)
    HAND_M        height of the segment above the nearest creek bed (m) (only if CREEK is given; lower = more flood-prone)
    NDVI18 / NDVI24     mean NDVI in the tread corridor (CORR_HALF_W m each side of the centerline)
    DNDVI               NDVI24 - NDVI18
    DNDVI_BG            NDVI change in the background band (BG_IN to BG_OUT m each side)
    DNDVI_REL           DNDVI - DNDVI_BG: change after removing scene-wide differences (sensor, phenology)
                        More negative = more vegetation loss in the corridor than around it (widening, trampling, erosion)
"""
import gc
import math
import os

import numpy as np
import arcpy
from arcpy.sa import Con, Float, Ln, Raster, Tan

# ============================ Parameters ============================
GDB = r"C:\Users\zjc15\Downloads\ai4ess\ai4ess\ai4ess.gdb"
NAIP_2018 = r"C:\Users\zjc15\Downloads\ai4ess\m_3209603_ne_14_060_20181126\m_3209603_ne_14_060_20181126.tif"
NAIP_2024 = r"C:\Users\zjc15\Downloads\ai4ess\m_3209603_ne_14_060_20241106\m_3209603_ne_14_060_20241106.tif"
CREEK = None   # creek centerline (NHD or digitized on the hillshade), e.g. r"C:\GIS\Data\SpringCreek.shp"; None if not available

NAIP_RED_BAND = 1      # NAIP band order: 1 red, 2 green, 3 blue, 4 near-infrared
NAIP_NIR_BAND = 4
CORR_HALF_W = 3.0      # half-width of the tread corridor (m): 1-2 m tread + trail-line position error
BG_IN, BG_OUT = 10.0, 20.0   # background band (m)
SAMPLE_STEP = 1.0      # sampling interval along each segment (m)
FLAT_TOL = 0.05        # same as Step 1: elevation change below this counts as flat
HAND_WINDOW = 3        # search +/-N cells around the nearest creek point for the lowest cell (creek bed)
REMOVE_MAP_LAYERS = True
# ==============================================================

arcpy.CheckOutExtension("Spatial")
arcpy.env.overwriteOutput = True
arcpy.env.workspace = GDB
arcpy.env.scratchWorkspace = GDB
for _v in ["twi", "fa", "slope_deg", "ndvi18", "ndvi24", "Z", "DEM", "TWI", "N18", "N24"]:
    globals().pop(_v, None)
gc.collect()
arcpy.management.ClearWorkspaceCache()


def release(name):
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
            pass
    if arcpy.Exists(path):
        try:
            arcpy.management.Delete(path)
        except Exception as e:
            raise RuntimeError(f"Cannot delete {path} (in use). Close the related attribute table or restart the kernel and retry.\n{e}")
    return path


def save(ras, name):
    path = release(name)
    ras.save(path)
    return Raster(path)


class Grid:
    def __init__(self, path):
        ras = Raster(path)
        self.a = arcpy.RasterToNumPyArray(ras, nodata_to_value=np.nan).astype("float64")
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

    def winmin(self, x, y, k):
        r, c = self._rc(x, y)
        r0, r1 = max(r - k, 0), min(r + k + 1, self.nr)
        c0, c1 = max(c - k, 0), min(c + k + 1, self.nc)
        if r0 >= r1 or c0 >= c1:
            return np.nan
        win = self.a[r0:r1, c0:c1]
        return np.nan if np.all(np.isnan(win)) else float(np.nanmin(win))


def nanmean(v):
    v = np.asarray(v, dtype="float64")
    return np.nan if np.all(np.isnan(v)) else float(np.nanmean(v))


def nz(v):
    return None if v is None or (isinstance(v, float) and math.isnan(v)) else float(v)


seg_fc = os.path.join(GDB, "trail_segments")
dem_path = os.path.join(GDB, "dem")
sr = arcpy.Describe(dem_path).spatialReference

# ---------- 1. TWI ----------
print("1/4 Computing TWI ...")
fa = Raster(os.path.join(GDB, "flowacc"))
slope_deg = Raster(os.path.join(GDB, "slope_deg"))
cs = fa.meanCellWidth
tanb = Tan(slope_deg * math.pi / 180.0)
tanb = Con(tanb < 0.001, 0.001, tanb)          # minimum slope on flat ground, avoids division by zero
save(Ln((fa + 1) * cs / tanb), "twi")
del fa, slope_deg, tanb

# ---------- 2. Clip NAIP + NDVI ----------
print("2/4 Clipping NAIP and computing NDVI ...")
bnd_buf = os.path.join(GDB, "boundary_buf")
arcpy.env.outputCoordinateSystem = sr
for year, src in [(2018, NAIP_2018), (2024, NAIP_2024)]:
    clip = release(f"naip{year}_clip")
    arcpy.management.Clip(src, "#", clip, bnd_buf, "", "NONE", "NO_MAINTAIN_EXTENT")
    red = Float(Raster(os.path.join(clip, f"Band_{NAIP_RED_BAND}")))
    nir = Float(Raster(os.path.join(clip, f"Band_{NAIP_NIR_BAND}")))
    save((nir - red) / (nir + red), f"ndvi_{year}")
    del red, nir
arcpy.env.outputCoordinateSystem = None

# ---------- 3. Read rasters and creek ----------
print("3/4 Reading data ...")
DEM = Grid(dem_path)
TWI = Grid(os.path.join(GDB, "twi"))
N18 = Grid(os.path.join(GDB, "ndvi_2018"))
N24 = Grid(os.path.join(GDB, "ndvi_2024"))

creek_geom = None
if CREEK:
    tmp = release("creek_prj")
    if arcpy.Describe(CREEK).spatialReference.name != sr.name:
        arcpy.management.Project(CREEK, tmp, sr)
    else:
        arcpy.management.CopyFeatures(CREEK, tmp)
    with arcpy.da.SearchCursor(tmp, ["SHAPE@"]) as cur:
        for (g,) in cur:
            if g is not None:
                creek_geom = g if creek_geom is None else creek_geom.union(g)

# ---------- 4. Per-segment calculations ----------
print("4/4 Per-segment calculations ...")
NEW = [("TWI_MEAN", "DOUBLE"), ("LOWPOINT", "SHORT"), ("POND_LEN_M", "DOUBLE"),
       ("DIST_CREEK_M", "DOUBLE"), ("HAND_M", "DOUBLE"),
       ("NDVI18", "DOUBLE"), ("NDVI24", "DOUBLE"), ("DNDVI", "DOUBLE"),
       ("DNDVI_BG", "DOUBLE"), ("DNDVI_REL", "DOUBLE")]
existing = {f.name.upper() for f in arcpy.ListFields(seg_fc)}
for name, ftype in NEW:
    if name.upper() not in existing:
        arcpy.management.AddField(seg_fc, name, ftype)

# 4a. Tread low points: sort by LINE_ID, SEG_NO and read the flow direction of each segment
seg_info = {}   # oid -> (line_id, seg_no, z0, z1, lam)
with arcpy.da.SearchCursor(seg_fc, ["OID@", "LINE_ID", "SEG_NO", "Z_START", "Z_END", "LAMBDA_M"]) as cur:
    for oid, lid, sno, z0, z1, lam in cur:
        seg_info[oid] = (lid, sno, z0, z1, lam or 0.0)

lines = {}
for oid, (lid, sno, z0, z1, lam) in seg_info.items():
    lines.setdefault(lid, []).append((sno, oid, z0, z1, lam))

low = {oid: (0, 0.0) for oid in seg_info}
for lid, segs in lines.items():
    segs.sort()
    d = []
    for sno, oid, z0, z1, lam in segs:
        if z0 is None or z1 is None or abs(z1 - z0) < FLAT_TOL:
            d.append(0)
        else:
            d.append(1 if z1 < z0 else -1)
    for i in range(len(segs) - 1):
        if d[i] == 1 and d[i + 1] == -1:            # previous segment drains forward, next drains backward -> node is a low point
            pond = segs[i][4] + segs[i + 1][4]
            for k in (i, i + 1):
                low[segs[k][1]] = (1, max(low[segs[k][1]][1], pond))

# 4b. Sample TWI, corridor/background NDVI, creek distance and HAND along each segment
n_done = 0
fields = ["OID@", "SHAPE@"] + [n for n, _ in NEW]
with arcpy.da.UpdateCursor(seg_fc, fields) as cur:
    for row in cur:
        oid, seg = row[0], row[1]
        if seg is None or seg.length == 0:
            continue
        p0, p1 = seg.firstPoint, seg.lastPoint
        tx, ty = p1.X - p0.X, p1.Y - p0.Y
        tl = math.hypot(tx, ty) or 1.0
        nx, ny = -ty / tl, tx / tl                    # segment normal vector

        k = max(2, int(seg.length / SAMPLE_STEP) + 1)
        pts = [seg.positionAlongLine(j / (k - 1), True).firstPoint for j in range(k)]

        twi_v = nanmean([TWI.val(p.X, p.Y) for p in pts])

        corr_off = np.arange(-CORR_HALF_W, CORR_HALF_W + 1e-6, 0.5)
        bg_off = np.concatenate([np.arange(BG_IN, BG_OUT + 1e-6, 1.0),
                                 -np.arange(BG_IN, BG_OUT + 1e-6, 1.0)])

        def sample(grid, offs):
            return nanmean([grid.val(p.X + o * nx, p.Y + o * ny) for p in pts for o in offs])

        n18, n24 = sample(N18, corr_off), sample(N24, corr_off)
        b18, b24 = sample(N18, bg_off), sample(N24, bg_off)
        dn = n24 - n18
        dbg = b24 - b18
        drel = dn - dbg

        dist = hand = np.nan
        if creek_geom is not None:
            mid = seg.positionAlongLine(0.5, True)
            near_pt, _, dist, _ = creek_geom.queryPointAndDistance(mid)
            bed = DEM.winmin(near_pt.firstPoint.X, near_pt.firstPoint.Y, HAND_WINDOW)
            zmid = DEM.val(mid.firstPoint.X, mid.firstPoint.Y)
            hand = zmid - bed

        lp, pond = low.get(oid, (0, 0.0))
        row[2:] = [nz(twi_v), lp, pond, nz(dist), nz(hand),
                   nz(n18), nz(n24), nz(dn), nz(dbg), nz(drel)]
        cur.updateRow(row)
        n_done += 1

print(f"Done: updated {n_done} segments")

# Summary
lp_n, total, dr = 0, 0, []
with arcpy.da.SearchCursor(seg_fc, ["LOWPOINT", "DNDVI_REL"]) as cur:
    for lp, d in cur:
        total += 1
        lp_n += 1 if lp == 1 else 0
        if d is not None:
            dr.append(d)
dr = np.array(dr)
print(f"Segments next to tread low points: {lp_n} / {total}")
if dr.size:
    print(f"DNDVI_REL: median {np.median(dr):.3f}, 10th percentile {np.percentile(dr, 10):.3f}, "
          f"90th percentile {np.percentile(dr, 90):.3f}")
```

[← Step 1 – Terrain and trail segments](Script-Step-1-Terrain) · [All scripts](Analysis-Scripts) · [Step 2b – NDVI check (read-only) →](Script-Step-2b-NDVI-Check)