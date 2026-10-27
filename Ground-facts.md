Six tools that measure ground already staged by `prepare_terrain` or `prepare_area`. They answer two kinds of question: what is this assignment's ground like (slope, landform, drainages, vegetation, access), and can a team stand at, reach and work one part of it. They need a handle and no network, except the map read that checks an assignment's boundary is still current. They report measurements, never a verdict.

## At a glance

| Tool | Question it answers | Needs |
|---|---|---|
| `terrain_metrics` | What are the slope, landform, hydrology, vegetation and access of this assignment? | handle |
| `site_facts` | Can a team stand at, reach and work this face or site? | handle, a WGS84 polygon |
| `list_feature_kinds` | Which terrain features can be identified? | nothing |
| `identify_features` | Where are the drainages, ridges, cliffs, steep bands, clearings, routes and ways in? | handle, kinds |
| `slope_stats` | How steep is the ground inside one named shape? | handle, shape id; `terrain_metrics` first |
| `elevation_profile` | How steep is this drainage channel along its length? | handle, drainage id; `terrain_metrics` first |

- `debrief_assignment` calls `terrain_metrics` (its `metrics` section) and `identify_features` (its `features` section).
- `terrain_metrics` saves `terrain_metrics.json` beside the ground. `slope_stats`, `elevation_profile` and `coverage_for` read that file, so call `terrain_metrics` first on a handle.
- Typical flows: `prepare_terrain` → `terrain_metrics` → `slope_stats` on a shape id. `prepare_area(..., resolution_m=1.0)` → `identify_features(["cliff_pitch"])` → convert a shape to WGS84 → `site_facts`.

## How it works

Component module: `components/ground.py`. The measurements are in `terrain/metrics.py` (`compute_terrain_metrics`), `terrain/features/` (one detector per kind), `terrain/shapes.py` (the shape registry, `shape_slope_statistics`, `drainage_elevation_profile`) and `planning/site.py` (`site_facts`). Travel rate and sweep width come from `terrain/movement.py` and `terrain/traverse.py`.

- **Elevation** is the staged USGS 3DEP raster. Slope and aspect are computed on it.
- **Vegetation** is the LANDFIRE existing vegetation type (30 m), read by lifeform: Tree, Shrub, Herb, Sparse, Developed and so on. It is type, not density. Canopy density is used only where the debrief app has measured it.
- **Travel rate** follows the shared movement model: Tobler's hiking speed, times 0.6 off a way, times a factor for the vegetation lifeform. **Sweep width** comes from a lifeform and density matrix.
- **Drainages** come from D8 flow accumulation (at least 1 ha contributing, 40 m long), with bank-top depth from perpendicular transects every 25 m. **Ridges** are the same method on the inverted elevation.
- **Routes and ways in** come from the staged OpenStreetMap file.
- **Shapes are in Web Mercator.** `terrain_metrics` and `identify_features` return shape geometry in EPSG:3857 metres, with no CRS field. Tools that take WGS84 (`site_facts`, `point_in_geometry`, `buffer_geometry`) need it converted first.
- **Two axes.** Most tools in this server answer "sweep this ground for a person". `site_facts` answers "can a team occupy and work this ground?": the rope-rescue, helispot, command post and staging-area question. It measures the bench above and the landing below a face separately, and vegetation on each footprint separately, because a clean face above a scrub bench is not a usable site.

## terrain_metrics

Everything measured for a staged assignment. The metrics are also saved as `terrain_metrics.json` beside the staged ground.

### Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `handle` | string | required | A handle from `prepare_terrain`, such as `ABC1234_A1`. |

### Output

| Field | Type | Meaning |
|---|---|---|
| `schema_version` | string | Version of the metrics format (`0.4.0`). |
| `assignment_label` | string | The assignment the ground was staged for. |
| `elevation` | object | `min_m`, `max_m`, `relief_m`. |
| `slope` | object | `mean_deg`, `p90_deg`, `max_deg`, and `distribution`: area fractions in the bands `0_15`, `15_27`, `27_35`, `35_45` and `45_plus` degrees. |
| `aspect` | object | `dominant` compass point and the fraction facing each of 8 points. |
| `vegetation` | object | `lifeform_fractions`, `dominant_lifeform`, `top_types` (LANDFIRE type names with fractions), `type_source`. `canopy_fraction`, `density_class` and `method` are null when no canopy panel was measured. |
| `traverse` | object | `baseline_rate_kmh` (Tobler, off a way), `vegetation_adjusted_rate_kmh`, `effective_sweep_width_m`, `sweep_time_hours_per_pass`, `method`, and `assumptions`. |
| `hydrology` | object or null | `drainages`: each with `id`, `length_m` inside the assignment, `full_length_m`, `contributing_area_m2`, `depth_m` and `sidewall_slope_deg` (left and right), `transect_count`, `any_transect_truncated`, `method`. Also `upstream_truncated` and the detector `assumptions`. |
| `landforms` | object or null | `fractions` of ridge, valley, bench and slope ground; `cliff_band_count`; `assumptions`. |
| `access` | object or null | `routes`, `ingress_count` and `source`, from OpenStreetMap. Null when no `osm.json` was staged. |
| `shapes` | list | Every shape the metrics name: `id`, `kind`, `geometry` (EPSG:3857), `properties`. These ids feed `slope_stats` and `elevation_profile`. |
| `data_quality` | object | `dem_resolution_m`, `latitude_deg`, `area_m2`, and `warnings` about missing or truncated inputs. |
| `staleness` | object | `current`, `checked`, the fingerprints and the provenance of the check. See [[Concepts]]. |

### Example call

```json
{ "handle": "ABC1234_A1" }
```

### Notes

- When `staleness.current` is false, the boundary moved after staging and the numbers describe the old polygon. Call `prepare_terrain` again.
- When `staleness.checked` is false, the boundary could not be checked. That is not the same as current.
- A missing input is a warning in `data_quality.warnings` and a null, never a zero.
- Re-staging, or an OpenStreetMap top-up, deletes `terrain_metrics.json`, so the readers never use metrics for ground that changed.

## site_facts

Measures whether a team can occupy and work one place: a rope-rescue face, a helispot, a command post or a staging area. It reports what the ground is. The thresholds that turn a shrub fraction or a bench slope into a decision belong to the agency running the operation.

### Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `handle` | string | required | Any staged handle whose raster covers the geometry. |
| `geometry` | object | required | GeoJSON Polygon or MultiPolygon in WGS84: a `cliff_pitch` or `steep_band` shape converted from EPSG:3857, a `steeper_in_caltopo` patch from `slope_shading`, a drawn polygon, or a buffered line. |
| `band_m` | number | `35.0` | Width in ground metres of the bench and landing bands, at the high and low edges. |

### Output

| Field | Type | Meaning |
|---|---|---|
| `face` | object | `vertical_extent_m` (what a rigger reads), `elevation_low_m`, `elevation_high_m`, `span_m` along the contour, `aspect`, `slope_mean_deg`, `slope_p25_deg`, `slope_p75_deg`, `slope_max_deg`, `area_m2`. |
| `bench_above` | object | The band within `band_m` of the high edge: slope quartiles and `area_m2`. The ground the operation stands on. |
| `landing_below` | object | The same band at the low edge, where a litter arrives. |
| `vegetation` | object | For each of `face`, `bench_above` and `landing_below`: `tree`, `shrub`, `herb`, `sparse` fractions, `dominant_lifeform`, `top_types`, `evt_pixels`. |
| `warnings` | list | Missing inputs. |
| `assumptions` | object | `band_m`, `edge_tolerance_m`, `dem_resolution_m`, the sources, `no_verdict`, and `blind_to`: what bare-earth elevation and 30 m vegetation cannot see. |
| `staleness` | object | The same block as `terrain_metrics`. |

### Example call

A made-up polygon on area ground staged at 1 m:

```json
{
  "handle": "<handle from prepare_area>",
  "geometry": {
    "type": "Polygon",
    "coordinates": [[[-122.3154, 37.4242], [-122.3148, 37.4242], [-122.3148, 37.4247],
                     [-122.3154, 37.4247], [-122.3154, 37.4242]]]
  },
  "band_m": 35
}
```

### Notes

- A missing vegetation raster is a warning and a null, never a zero. A shrub fraction of 0.0 that really means "not measured" is the most dangerous answer this tool could give.
- A band with no measured cells reads null slopes and `area_m2` 0.
- A geometry that covers no measured cell is refused. The usual causes are coordinates still in EPSG:3857, or in latitude-longitude order.

## list_feature_kinds

Lists the feature kinds `identify_features` accepts. The list is generated from the detector registry, so it always matches the server.

### Inputs

None.

### Output

| Field | Type | Meaning |
|---|---|---|
| `kinds` | list | One entry per kind: `kind`, `description`, `assumptions` (the thresholds the detector uses). |

### The eight kinds on 0.42.0

| Kind | What it finds | Main thresholds |
|---|---|---|
| `steep_band` | Contiguous ground steeper than 35 or 45 degrees. | 35° and 45°, at least 500 m² |
| `clearing` | Open patches inside the assignment: attractors and landing-zone candidates. | at least 300 m², canopy proxy 0.15 |
| `drainage` | Channels ranked by contributing area, with bank-top ravine depth. | at least 1 ha contributing, 40 m long |
| `cliff_band` | Contiguous near-vertical ground. | 55°, at least 200 m² |
| `route` | Trails, tracks, roads and waterways from OpenStreetMap, clipped to the staged extent. | Overpass, 4 km tiles, query version 5 |
| `ingress` | Points where a trail, track or road crosses the assignment boundary. | OpenStreetMap |
| `ridge` | Ridgelines ranked by inverted contributing area. | at least 1 ha, 40 m long |
| `cliff_pitch` | Steep ground ranked by the vertical drop you could rig on, tallest first. | 55°, at least 8 m vertical, 40 m² |

### Example call

```json
{}
```

## identify_features

Finds the selected terrain features on a staged handle. Only the kinds asked for are computed: `drainage` alone never reads vegetation or roads. Each kind comes back in the same envelope.

### Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `handle` | string | required | A staged handle. |
| `kinds` | list of strings | required | Kind names from `list_feature_kinds`. An empty list or an unknown kind is refused. |

### Output

| Field | Type | Meaning |
|---|---|---|
| `results` | object | One entry per kind asked for. |
| `results.<kind>.kind` | string | The kind name. |
| `results.<kind>.shapes` | list | `id` (citable, such as `drainage_0`), `kind`, `geometry` (EPSG:3857), `properties` (length, area, contributing area and so on). |
| `results.<kind>.summary` | object | `count`, plus facts for the kind: drainage adds `drainages` and `upstream_truncated`; ridge adds `truncated`. |
| `results.<kind>.warnings` | list | Missing inputs and edge effects. A missing input is a warning, never an error. |
| `results.<kind>.assumptions` | object | The thresholds used. |
| `staleness` | object | The same block as `terrain_metrics`. |

### Example call

```json
{ "handle": "ABC1234_A1", "kinds": ["drainage", "ridge", "steep_band"] }
```

### Notes

- An empty `shapes` list with no warning means "looked, none found". With a warning, it means the input was missing.
- A feature that reaches the edge of the elevation raster has an understated contributing area, and the kind says so in `warnings`.
- `route` and `ingress` need `osm.json`. Without it they warn and return no shapes.
- An unknown kind is refused before anything is read, naming the kinds that exist: `unknown feature kind(s): cliff. Available: steep_band, clearing, ...`.
- `hasty_candidates` no longer offers drainage and ridge corridors (since 0.37.0), but `identify_features` still finds drainages and ridges.

## slope_stats

Slope statistics inside one shape named in the terrain metrics: "how steep is that sidewall?"

### Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `handle` | string | required | A handle on which `terrain_metrics` has run. |
| `shape_id` | string | required | A shape id from `terrain_metrics.shapes`, such as `ridge_0` or `drainage_3`. |

### Output

| Field | Type | Meaning |
|---|---|---|
| `pixels` | integer | Elevation cells inside the shape. |
| `mean_deg`, `p90_deg`, `max_deg` | number or null | Slope inside the shape. Null, with `pixels: 0`, when the shape covers no valid elevation. A zero mean would read as flat ground. |
| `staleness` | object | The same block as `terrain_metrics`. |

### Example call

```json
{ "handle": "ABC1234_A1", "shape_id": "ridge_0" }
```

### Notes

- An id not in the registry is refused, and the error lists every id that exists.
- Without `terrain_metrics.json` on the handle, the call is refused and says to call `terrain_metrics` first.

## elevation_profile

Elevation along a drainage centreline, to read how steep the channel is. Distances are true ground metres, not the Web Mercator units the grid is stored in, which differ by about a quarter at California latitudes.

### Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `handle` | string | required | A handle on which `terrain_metrics` has run. |
| `drainage_id` | string | required | A drainage id from `terrain_metrics.hydrology.drainages`, such as `drainage_0`. |
| `samples` | integer | `50` | Number of intervals along the line. The answer has one point more. |

### Output

| Field | Type | Meaning |
|---|---|---|
| `distances_m` | list of numbers | Ground distance of each sample from the start of the line. |
| `elevations_m` | list of numbers | Elevation at each sample. |
| `staleness` | object | The same block as `terrain_metrics`. |

### Example call

```json
{ "handle": "ABC1234_A1", "drainage_id": "drainage_0", "samples": 10 }
```

### Notes

- The profile covers the part of the drainage inside the assignment (`length_m`), not its `full_length_m`.
- Without `terrain_metrics.json` on the handle, call `terrain_metrics` first.

## Limits

- No feasibility verdict, by design. The thresholds belong to the agency.
- Shapes come back in EPSG:3857. Convert them to WGS84 before passing them to a WGS84 tool.
- At the default 1,024-pixel raster a narrow rock face is not there. Stage with `resolution_m` (1 to 2 m) for cliffs and pitches. See [[Staging]].
- An undercut face reads shallower than it is. Bare-earth elevation sees no boulders, downed timber or understory.
- Vegetation is LANDFIRE type at 30 m, not density. Sweep width and travel rate come from the lifeform.
- OpenStreetMap lacks social trails, ranch roads and many fences.

## Python use

```python
from sar_geo_mcp.config import CaltopoConfig
from sar_geo_mcp.context import ServerContext
from sar_geo_mcp.components.ground import identify_features, slope_stats, terrain_metrics
from sar_geo_mcp.components.staging import prepare_terrain

ctx = ServerContext.build(CaltopoConfig.from_env())
handle = prepare_terrain(ctx, map_id="ABC1234", label="A1")["handle"]
metrics = terrain_metrics(ctx, handle)
print(metrics["slope"]["mean_deg"], metrics["traverse"]["effective_sweep_width_m"])
for shape in metrics["shapes"]:
    if shape["kind"] == "ridge":
        print(shape["id"], slope_stats(ctx, handle, shape["id"]))
steep = identify_features(ctx, handle, ["steep_band"])["results"]["steep_band"]
print(steep["summary"]["count"], steep["warnings"])
```

## See also

[[Concepts]] · [[Staging]] · [[Geometry]] · [[Search coverage|Search-coverage]] · [[Relief and slope|Relief-and-slope]] · [[debrief_assignment|Debrief-assignment]]
