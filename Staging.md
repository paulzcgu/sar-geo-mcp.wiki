Two tools download elevation, vegetation and OpenStreetMap data for a piece of ground once, and return a handle that every later terrain and planning question names. `prepare_terrain` stages one CalTopo assignment. `prepare_area` stages a circle or polygon the planner chooses, such as a radius round a place last seen. Staging needs no credentials: every source is public. Only reading a private map for context needs a CalTopo key.

## At a glance

| Tool | Question it answers | Needs |
|---|---|---|
| `prepare_terrain` | Stage this assignment's ground. | map id, assignment label |
| `prepare_area` | Stage the ground round a point, or inside a polygon. | centre and radius, or a polygon; optionally a map id |

- Every scenario stages its ground through these tools: `plan_medevac`, `plan_initial_response` and `plan_urban_search` call `prepare_area` (once per resolution they need), and `debrief_assignment` calls `prepare_terrain`.
- Typical flows: `prepare_terrain(map_id, label)` → `terrain_metrics`, `identify_features`, `coverage_for`. `prepare_area(center, radius, map_id)` → `hasty_candidates`, `parking_candidates`, `lz_candidates`, `egress_routes`, `travel_time_rings`, `populated_areas`.
- Every later tool takes the handle, never a file path. The same ground is never downloaded twice.

## How it works

Component module: `components/staging.py`. Assignment staging is `handles.py` (`prepare_terrain`, `resolve`); area staging is `planning/area.py` (`build_area`, `prepare_area`); the download itself is `staging.py` (`stage_terrain`, `refresh_osm`).

### Handles and staged ground

| | Assignment handle | Area handle |
|---|---|---|
| Made by | `prepare_terrain` | `prepare_area` |
| Form | `<map id>_<label>`, letters, digits, `-` and `_` only, such as `ABC1234_A1` | `aoi-` plus 16 hex characters of a hash of the request |
| Ground staged | the assignment's extent plus a 200 m buffer | the area plus a 1,000 m planning buffer |
| Raster | 1,024 pixels on the longest side | 1,024 pixels, or `resolution_m` metres per pixel |
| Goes stale | yes, when the boundary moves on the map | never: its input cannot change |
| Checked on each later call | the boundary fingerprint, against the live map | no boundary check; only the map context is re-read |

The area hash covers the kind (circle or polygon), the coordinates to 7 decimals, the radius, the map id, the buffer and the resolution. The same area on the same map is staged once. A change in any of these stages new ground under a new handle, never a different raster under the old one.

### Why the area buffer is 1,000 m

A trail or road candidate runs to the edge of the staged raster, not the edge of the search circle, so a team is handed the whole trail rather than the arc where the circle cut it. The cost is about 1.6 times the ground to fetch, and a coarser default raster: a 1,500 m area is measured at 4.9 m per pixel instead of 3.9.

### What a staged directory holds

- `subject.json`: the assignment or the area.
- `dem.tif`: USGS 3DEP elevation.
- `evt.tif`: LANDFIRE existing vegetation type.
- `osm.json`: OpenStreetMap ways (trails, roads, waterways, power lines, parking, gates).
- `manifest.json`: sources, resolution, fingerprint, the path the map is read by, and warnings.

Later tools add files beside them, such as `terrain_metrics.json`, `candidates/`, `exports/` and `lz/`. Where this lives on disk is on the [[Offline cache|Offline-cache]] page. A file a person needs is copied out with `save_export` ([[Setup and files|Setup-and-files]]).

### OpenStreetMap top-ups

The OpenStreetMap query has a version. Each time a newer release asks OpenStreetMap for more, older staged areas are topped up the next time `prepare_area` reuses them: one Overpass fetch per 4 km tile, never the elevation or vegetation. A warning names what the old file lacked.

| Query version | Added |
|---|---|
| 3 | parking lots and hardstand |
| 4 | distribution power lines (`power=minor_line`) |
| 5 (current) | road class, access and tracktype on every route, and gates |

- A missing `osm.json` (an earlier Overpass outage) is fetched now, and one that is not valid JSON is fetched again.
- Once a top-up has written `osm.json`, the old outage warning is no longer returned.
- A top-up rewrites the manifest, so every candidate set saved on that ground reports stale from then on. Generate it again.
- `prepare_terrain` does not top up. An assignment handle gets current OpenStreetMap data when it is staged again.

## prepare_terrain

Stages the ground for one assignment on a CalTopo map and returns its handle. Call it before any terrain question about an assignment.

Re-staging is skipped when the ground is already staged and the boundary has not moved. The assignment is always read with a forced check (`max_age_seconds` 0), so "already current" is never said of a boundary nobody checked. The tiles underneath survive a boundary change, so a re-stage after an edit costs compute, not bandwidth.

### Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `map_id` | string | required | CalTopo map id. |
| `label` | string | required | Assignment label, matched as `get_assignment` matches it. |
| `public` | boolean | `true` | How the map is read. The choice is recorded with the ground, and every later check uses it. |
| `force` | boolean | `false` | Re-stage even when the boundary has not moved. |

### Output

| Field | Type | Meaning |
|---|---|---|
| `handle` | string | The assignment handle. |
| `staged` | boolean | `true` when ground was downloaded or rebuilt on this call. |
| `reason` | string | `already current`, `not staged before`, or `boundary changed since it was staged`. |
| `fingerprint` | string | Hash of the assignment's boundary now. |
| `previous_fingerprint` | string or null | Only when `staged` is true: the fingerprint the old ground had. |
| `warnings` | list | Only when `staged` is true: source problems, such as an Overpass outage. |
| `provenance` | object | Source and age of the map read. See [[CalTopo map reads|CalTopo-map-reads]]. |

### Example call

```json
{ "map_id": "ABC1234", "label": "A1" }
```

### Notes

- With `force: true` on an unchanged boundary, `reason` reads `boundary changed since it was staged`. The reason is chosen from whether old ground existed, not from `force`. (`prepare_area` says `forced` in the same case.)
- A missing or ambiguous label is refused, as in `get_assignment`.
- A handle whose boundary later moves still answers, but every computation's `staleness.current` is then `false`. Call `prepare_terrain` again.

## prepare_area

Stages the ground round a planner-chosen area and returns its handle. Give exactly one of a centre with a radius, or a GeoJSON Polygon.

The radius is `radius_m`, or `radius` with `radius_unit`. "Half a mile" is `radius: 0.5, radius_unit: "mi"`. Never convert by hand: the tool converts once, before the hash, so half a mile and 804.672 m are one handle.

### Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `center_latitude` | number or null | null | Centre of a circle, WGS84. |
| `center_longitude` | number or null | null | Centre of a circle, WGS84. |
| `radius_m` | number or null | null | Circle radius in metres. Always metres. |
| `geometry` | GeoJSON object or null | null | A Polygon in WGS84, instead of a circle. |
| `map_id` | string | `""` | Optional map context: its assignments and tracks are what a boundary or an overlap is compared against. |
| `public` | boolean | `true` | How that map is read. |
| `force` | boolean | `false` | Stage again even when the ground exists. |
| `resolution_m` | number or null | null | Ground metres per pixel, instead of the 1,024-pixel raster. |
| `radius` | number or null | null | Circle radius in `radius_unit`. |
| `radius_unit` | `m`, `km`, `ft`, `yd`, `mi` | `m` | Unit of `radius`. |

### Output

| Field | Type | Meaning |
|---|---|---|
| `handle` | string | The area handle, `aoi-...`. |
| `staged` | boolean | `true` when ground was downloaded on this call. |
| `reason` | string | `already staged`, `not staged before`, or `forced`. |
| `extent_m` | number | Longest side of the area itself, before the buffer. |
| `dem_resolution_m` | number | Ground metres per pixel of the staged elevation. |
| `warnings` | list | Source problems and top-ups, such as a missing `osm.json` fetched now, or a map that could not be read. |
| `map_provenance` | object or null | Source and age of the map read, when `map_id` was given. |
| `osm_available` | boolean | `true` when `osm.json` exists, so trails, roads and parking can be read. |
| `area` | object | `kind` (`circle` or `polygon`), `center` (null for a polygon), `radius_m` and `geometry`: the area itself, not the buffered ground. Draw it, or pass it on to `caltopo_export`. |

### Example calls

Half a mile round a point in town:

```json
{ "center_latitude": 37.5072, "center_longitude": -122.2605, "radius": 0.5, "radius_unit": "mi" }
```

`area.radius_m` is 804.672 and `extent_m` about 1,609. At the default raster the ground is 1,609 + 2 × 1,000 m across over 1,024 pixels, so `dem_resolution_m` is about 3.5.

A wildland search with map context, fine enough for landing zones:

```json
{
  "center_latitude": 37.4244,
  "center_longitude": -122.3151,
  "radius_m": 1000,
  "map_id": "ABC1234",
  "resolution_m": 2.0
}
```

### Resolution

- At the default raster a 25 m rock face a couple of metres wide is simply not there. Sweeps of two preserves found no cliffs at 6 to 7 m per pixel and real ones at 1 m.
- The scenarios stage the same point at two resolutions: 2 m for landing zones (`lz_candidates` grades nothing coarser than 3 m) and 10 m for walking (`egress_routes` and `travel_time_rings`). Each is its own handle.
- A fine resolution costs bandwidth and time in proportion. Ask for it for a small steep feature, not by default.

### Refusals, before any download

| Call | Error |
|---|---|
| `radius_m: 5000` | `the area is 10000 m across; the limit is 9000 m so the staged raster stays at 10 m. Use a smaller radius or polygon.` |
| `radius_m: 3000, resolution_m: 0.5` | `0.5 m per pixel over 8000 m needs 16000 pixels; 3DEP exportImage caps at 8000 per axis, so the finest this extent can be staged at is 1.00 m. Ask for a coarser resolution or a smaller area.` |
| `radius_m: 800, radius: 0.5, radius_unit: "mi"` | `give the radius once: radius_m, or radius with radius_unit` |
| `radius_m: 2, radius_unit: "km"` | `radius_unit 'km' applies to radius, not to radius_m, which is always metres: ...` |
| a MultiPolygon `geometry` | `geometry must be a GeoJSON Polygon in WGS84` |
| a centre and a polygon, or neither | refused, asking for exactly one of the centre and radius, or the polygon |

### Public and private map context

The handle hashes the map id but not `public`, because how the map is read does not change the ground. A call corrected from `public: true` to `public: false` on a private map lands on the same handle, and once its own read has worked, every later read of the map for that ground goes through the account. A later call that leaves `public` at its default on a private map, and whose read fails, says so in its warnings and leaves the recorded path as it was. `prepare_terrain` records the path the same way.

A map that cannot be read is a warning, not a failure: the ground is staged without map context.

## Limits

- An area may be at most 9,000 m across before the buffer.
- `geometry` must be a single Polygon.
- A `resolution_m` finer than 3DEP can serve (8,000 pixels per axis) is refused with the finest value named. It is never quietly coarsened.
- An area handle never goes stale; its map context is read fresh. An assignment handle goes stale when its boundary moves.
- Staging reads public sources: USGS 3DEP, LANDFIRE and OpenStreetMap through Overpass. An Overpass outage stages the ground without `osm.json`, with a warning; `prepare_area` fetches it on a later call.
- The canopy panel and imagery for landing zones are not staged here. `lz_candidates` fetches them through the WMS token.

## Python use

```python
from sar_geo_mcp.config import CaltopoConfig
from sar_geo_mcp.context import ServerContext
from sar_geo_mcp.components.staging import prepare_area, prepare_terrain

ctx = ServerContext.build(CaltopoConfig.from_env())
area = prepare_area(ctx, center_latitude=37.4244, center_longitude=-122.3151,
                    radius=1, radius_unit="mi", map_id="ABC1234")
print(area["handle"], area["dem_resolution_m"], area["osm_available"], area["warnings"])

assignment = prepare_terrain(ctx, map_id="ABC1234", label="A1")
print(assignment["handle"], assignment["reason"])
```

## See also

[[Concepts]] · [[CalTopo map reads|CalTopo-map-reads]] · [[Ground facts|Ground-facts]] · [[Offline cache|Offline-cache]] · [[Hasty lines and boundaries|Hasty-lines-and-boundaries]] · [[Landing zones|Landing-zones]] · [[Egress]] · [[Scenario conventions|Scenario-conventions]]
