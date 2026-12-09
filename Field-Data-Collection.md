# Field Data Collection

Two datasets come from the field: the **trail network** (lines) and **survey points** (signs, amenities, habitat features, other observations, with photos).

## 1. Trail network — `trailsFinal`

| Item | Value |
| --- | --- |
| Source | Spring Creek Trails Map, checked and edited against the existing community field audit and field visits |
| Field dates | October 14, 21, 27 and 30, 2026 |
| Geometry | Polyline, one feature per trail section between junctions |
| Stored in | Project file geodatabase (`ai4ess.gdb\trailsFinal`) |
| Web copy | `data/trialSingle.geojson` (WGS 84), exported from `trails_single` — see [[Web Map]] |

**Attributes used downstream**

| Field | Meaning | Values |
| --- | --- | --- |
| `Trail_Name` | Trail name shown in the web map list and popups | text |
| `Trail_Type` | Trail category used by the web map's *Trail type* filter | text |
| `Surface_Type` | Tread surface used by the *Surface* filter | natural dirt / concrete |
| `OBJECTID` | Unique ID; the analysis segments reference it as `LINE_ID` | integer |

**Editing rules**

- Snap trail ends to each other at junctions (enable snapping in ArcGIS Pro). Breaks in the network make the connectivity check in the closure scenario report extra pieces.
- Digitize on the 1 m lidar hillshade, not only on aerial imagery: trails under tree canopy are visible in the hillshade but hidden in NAIP.
- After editing, **save edits** (Edit tab → Save). An open edit session locks the geodatabase and the analysis scripts fail with `ERROR 000496: Table is being edited`.

## 2. Survey points — `signsFinal`

| Item | Value |
| --- | --- |
| Field dates | October 14, 21, 27 and 30, 2026 |
| Geometry | Point |
| Stored in | Project file geodatabase (`signsFinal`), photos as attachments |
| Web copy | `data/signage.json`, photos in `data/images/<PointID>/`, lookup in `data/image-manifest.json` |

**Attributes**

| Field | Meaning | Example values |
| --- | --- | --- |
| `Name` | What the point is | 911 Emergency Trail Marker, Directional Sign, Downhill Warning Sign, Bench, Bird Nest Box, Butterfly Garden, Time-lapse Photo Point, Missing Signage Location |
| `Category` | Group used for the map symbol | Signage, Amenity, Habitat, Attraction, Other |
| `Physical Condition` | Condition rating of the feature | Good Condition, … |
| `Visibility & Vegetation` | Whether vegetation hides the feature | Clear (fully visible), Partially Obstructed, … |
| `PointID` | ID that links the point to its photos | integer |
| `ParentGlobalID` | Link to the photo / repeat records from the survey form | GUID |

**Known data issues to keep in mind**

- One `Category` value is misspelled `Singage`. The web map treats it as `Signage`; correct it in the source when convenient.
- `PointID` is empty for part of the points. Points without a `PointID` show "No photos available" on the web map. Assign IDs before exporting if photos exist for them.

## 3. Adding a new survey round

1. Collect new points with the same form and fields as above (keep the field names unchanged — the web map reads them by name).
2. Give every new point a unique `PointID`; store its photos in a folder named after that ID (`data/images/<PointID>/`).
3. Append the new points to `signsFinal` (Geoprocessing → **Append**, schema type *Test*).
4. Update trail geometry in `trailsFinal` if trails were opened, closed or rerouted, then save edits.
5. If trails changed, rerun the analysis from Step 1 ([[Erosion Risk Analysis]]).
6. Export the updated layers to the web map ([[Web Map]], section *Updating the data*).

## 4. Derived layer: 911 emergency markers

The 911 Emergency Trail Markers are a subset of `signsFinal`. [`map_911_markers.py`](Script-911-Marker-Map) (full source on the wiki) selects them with `Name LIKE '%911%'`, saves them as `markers_911`, and produces a map of the markers and the preserve boundary. Rerun it after any survey update.

## To confirm before handing over

- Name of the field app / survey form used (e.g. ArcGIS Field Maps or Survey123) and where the form is stored
- Full list of allowed values for `Physical Condition`, `Visibility & Vegetation` and `Trail_Type`
