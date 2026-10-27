`hasty_candidates` lists the trails and roads around a staged area that a team can run on day one, measured and ordered by distance from the centre. Mapped waterways come back as thin corridors only when you ask for them. Drainages and ridges are not offered. `describe_boundary` says what the edges of an assignment, a drawn shape or a candidate follow, and flags it against a corpus of real assignments. Both need a handle from `prepare_area`; a `map_id` on that area adds overlap with existing assignments. Neither gives a verdict: the order is distance, and a flag means "unusual", not "wrong".

## At a glance

| Tool | Question it answers | Needs |
|---|---|---|
| `hasty_candidates` | Which lines (and, if asked, creek corridors) can the first teams search? | an area handle |
| `describe_boundary` | What does this boundary follow, and how does it compare to real assignments? | a handle and one target |

- `plan_initial_response` calls `hasty_candidates` as its `hasty` section, with trails and roads by default.
- No scenario calls `describe_boundary`. The scenarios point to it as a drill-down on a candidate id.
- `get_candidate` and `caltopo_export` read the saved set: see [[Candidates and norms|Candidates-and-norms]]. `prepare_area` is on [[Staging]].

Typical flow: `parse_coordinate` on what the reporting party said → `prepare_area(center, radius_m, map_id)` → `hasty_candidates(handle)` → read the summaries → `describe_boundary` or `get_candidate` for the shortlist only → present to a human.

## How it works

### hasty_candidates

Domain module: `planning/corridors.py`. Walking minutes: `terrain/movement.py` and `planning/travel.py`.

- **Set id.** It hashes the parameters, with a digest of the server's assignment norms, into a set id such as `hasty-1a2b3c`. If that set already exists on the handle and the map has not changed, it reads the set back (`reused: true`).
- **Lines.** It groups each OpenStreetMap trail or road class by name into connected components. A named way is one candidate end to end, never split at a junction. A trail that loops or forks comes back whole, with `facts.branches` counting its pieces. Unnamed ways merge only where one way's end meets another's (within 5 m). Lines shorter than 30 m (or `min_length_m`) are dropped.
- **Lines run to the staged ground's edge.** That is the area plus the 1,000 m planning buffer, not the search circle: a team is handed a trail, not the arc where the circle cut it. When a way carries on past the staged ground, `facts.clipped_at_edge` is true and a warning says so.
- **Corridors, only when `include` names `waterway`.** Each mapped OpenStreetMap waterway is clipped to the area. The longest piece inside is the axis, kept when it is 100 m or more. The axis is buffered to its corpus width (30 m by default). Since 0.37.0 the corridor is the mapped creek alone, not matched against the elevation model's drainage network (`sources` is `["waterway"]`).
- **Facts.** Each candidate is measured: length, distance and bearing from the centre, nearest point, mean slope, gain and loss, ingress (junctions and area crossings on the way in), effort, walking minutes from the centre, and overlap with the map's existing assignments.
- **Order and limit.** Candidates are sorted by distance, then cut to `limit` (50 by default). The set is saved beside the staged ground, where `get_candidate` reads the geometry.

`travel_minutes_from_center` comes from one Dijkstra solve outward from the centre over the shared movement model, the same walk `travel_time_rings` draws and `egress_routes` walk-out uses. The two agree cell for cell at the default pace. See [[Travel-time rings|Travel-time-rings]].

### describe_boundary

Domain module: `planning/boundary.py`.

- It walks the target's edge in 10 m steps. At each sample it names the nearest mapped feature within a tolerance.
- Tolerances: road and trail 20 m; barrier (fence or power line) 20 m; waterway and water edge 25 m; elevation-model drainage and ridge 30 m. On a tie, a mapped class wins over one the elevation model inferred.
- Consecutive samples of one class form a run. Runs shorter than 30 m merge into their neighbours.
- It also measures straight drawn edges (one segment of 150 m or more), edges shared with other assignments on the map (within 15 m), the interior's linear metres, slope and landform, and the shape class.
- Shape: a **corridor** has an aspect of at least 3, a mean width of at most 250 m, and one class covering at least half its axis. A **line** is a LineString target. Anything else is a **block**.
- Norm flags compare the target with the assignment corpus: 4,673 assignments (4,528 polygons and 145 lines) on 65 maps.

The tolerances are loose on purpose. A planner drawing on a phone is 10 to 20 m off the line they mean, and OpenStreetMap trails are offset by as much. A match says "this edge was meant to be that feature", not "this edge is on it".

## hasty_candidates

Lists the lines a team can run on day one. Each trail and road is a line end to end. A mapped waterway is a thin corridor, listed only when `include` names it. The answer holds no geometry: fetch it with `get_candidate` for the shortlist only. The order is distance, a fact. It is never a ranking.

### Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `handle` | string | required | A handle from `prepare_area`. |
| `include` | list of `trail`, `road`, `waterway`, or null | null (= `["trail", "road"]`) | The kinds wanted. Waterway corridors come back only when named here. Any other value, `drainage` and `ridge` included, is refused by the schema. |
| `corridor_widths_m` | object or null | null | The waterway corridor's width in metres, for example `{"waterway": 40}`. Left out, it keeps the corpus width of 30 m. Must be above 0. |
| `max_distance_m` | number or null | null | Drops candidates farther than this from the centre. |
| `limit` | integer or null | null (= 50) | Keeps the first that many after the ordering. `0` returns every candidate. A negative number is refused. |
| `min_length_m` | number or null | null (= 30 m) | Minimum length for line candidates only. Corridors keep their 100 m minimum. Must be above 0. The corpus p10 for a line assignment is 593 m: use that to ask "what could a team actually be assigned". |

Every parameter is hashed into the set id. A different `limit` makes a different set, and "the default 50" and "all of them" (`0`) are two sets.

### Output

| Field | Type | Meaning |
|---|---|---|
| `set_id` | string | `hasty-` plus a hash. Candidate ids are `<set_id>.<n>`. |
| `tool`, `params`, `handle`, `created_at` | — | What made the set, and when. |
| `summary` | object | `count`, `by_kind`, `by_axis`, `dropped_beyond_max_distance`, `truncated_to`, `total_before_limit`, `existing_assignments`. |
| `candidates[]` | list | One summary per candidate, no geometry. |
| `candidates[].id`, `kind` | string | `kind` is `line` (trail, road) or `corridor` (waterway). |
| `candidates[].axis`, `axis_ids`, `sources`, `name` | — | The class, the OpenStreetMap feature ids it follows, where it came from, and its name or null. |
| `facts.length_m` | number | Line: total length on the staged ground. Corridor: axis length. |
| `facts.branches` | integer | Lines only. More than 1 means it is not a single walk end to end; a warning says so. |
| `facts.clipped_at_edge` | boolean | Lines only. True when the way runs on past the staged ground. |
| `facts.width_m`, `facts.area_acres` | number | Corridors only. |
| `facts.distance_from_center_m`, `bearing_from_center_deg`, `nearest_point` | — | Geodesic, from the area's centre. |
| `facts.travel_minutes_from_center` | number or null | Walking minutes from the centre on the shared movement model. Null when the walk never reaches the candidate, or (with a warning) on ground over 1,800 × 1,800 cells. |
| `facts.slope_mean_deg`, `gain_m`, `loss_m` | number | Ground along the candidate. |
| `facts.ingress` | object | `junctions` and `area_crossings` on the way in. |
| `facts.effort` | object | Sweep rate, sweep width and hours per pass. Assumptions shared by every candidate sit once in `assumptions.effort`. |
| `facts.overlap_existing_pct`, `overlap_labels`, `overlap_reason` | — | Overlap with the map's assignments when the set was made. Null with a reason when no map was readable: unknown, not zero. |
| `candidates[].norm_flags` | list | Corpus flags: length for a line, width for a corridor. |
| `candidates[].warnings` | list | The candidate's own warnings (branches, clipped at the edge). |
| `assumptions` | object | Every rule and constant used. `assumptions.travel` states the movement model. |
| `warnings` | list | Set warnings: limit applied, missing OpenStreetMap, an unreadable map. |
| `map_version` | string or null | The map state the overlap was measured against. Null with no map. |
| `reused` | boolean | True when an earlier identical set was read back. |
| `facts_note` | string | The facts in a reused set date from `created_at`. |
| `staleness`, `map_provenance` | object | See [[Concepts]]. |

Effort: a trail or road is walked at the on-trail speed, which vegetation does not slow. A corridor is swept at the off-trail speed times its vegetation factor. Canopy density changes sweep width, never speed.

### Example call

The 20 nearest trails and roads, within 2,000 m of the centre:

```json
{ "handle": "<handle from prepare_area>", "max_distance_m": 2000, "limit": 20 }
```

Trails, roads and creek corridors, at assignment length, with a 40 m creek corridor:

```json
{
  "handle": "<handle from prepare_area>",
  "include": ["trail", "road", "waterway"],
  "corridor_widths_m": {"waterway": 40},
  "min_length_m": 593,
  "limit": 0
}
```

A call with `"include": ["drainage"]` is refused by the schema before any ground is read: `include` takes `trail`, `road` or `waterway` only.

### Nulls, unknowns and warnings

- `overlap_existing_pct` is null with `overlap_reason` when the area was staged without a map or the map could not be read. A 0 means the map was read and nothing overlaps.
- `travel_minutes_from_center` null means the walk never reached the candidate (cut off by cliffs or water), or the ground was staged too fine to walk.
- With no `osm.json` on the ground there are no line candidates, and a warning says trails and roads are unknown.
- When `limit` cuts the list, a warning says how many there were. The rest are farther from the centre.
- The ground's "a drainage / a ridgeline reaches the raster edge" warnings are always dropped from a hasty set: they speak of axes this list does not offer.

## describe_boundary

Describes one target on staged ground: what its edges follow, how it was drawn, what it holds. It measures and flags; it never scores. A target outside the staged extent is refused.

### Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `handle` | string | required | Any staged handle: an area from `prepare_area` or an assignment from `prepare_terrain`. |
| `target` | object | required | Exactly one key: `{"assignment": "A1"}` (a label on the handle's map), `{"geometry": <GeoJSON Polygon or LineString, WGS84>}`, or `{"candidate": "<id from hasty_candidates>"}`. Zero or two keys are refused. |
| `resource_type` | string | `""` | Bands the area flag against that resource's target range (`GROUND`, `DOG_TRAIL`, `UAV`, …). Blank, or a type the corpus has no median for, uses the whole corpus. |

An `assignment` target needs a map on the handle. With no map, or a map that cannot be read, it is refused.

### Output

| Field | Type | Meaning |
|---|---|---|
| `shape` | string | `corridor`, `block` or `line`. |
| `axis_feature`, `axis_ratio` | string, number or null | A corridor's axis class and how much of its length that class covers (at most 1). Null for a block, and for a corridor with no axis. |
| `size` | object | `area_acres`, `perimeter_m`, `length_m`, `width_m`, `mean_width_m`. Area, perimeter and width are null for a line. |
| `boundary.composition_pct` | object | Share of the edge following each class: `road`, `trail`, `waterway`, `barrier`, `water_edge`, `drainage`, `ridge`, `none`. |
| `boundary.on_feature_pct` | number | Share of the edge on any feature. |
| `boundary.straight_pct`, `straight_freehand_pct` | number | Share of the edge drawn as straight segments of 150 m or more, and share of the edge that is both straight and on no feature. |
| `boundary.shared_pct`, `shared_with`, `shared_reason` | — | Edge shared with other assignments on the map, within 15 m. `shared_pct` is null with a reason when no map was read. |
| `boundary.runs[]` | list | Citable runs: `follows`, `start_m`, `end_m`, `wraps`, `feature_id`, `feature_name`. On a closed ring one run may wrap past the start (`wraps: true`). |
| `interior` | object | Linear metres of each class inside (`road_m`, `trail_m`, …), `slope_mean_deg`, `slope_p90_deg`, `landform_fractions`. Empty for a line. |
| `norm_flags[]` | list | Each metric outside its band: `metric`, `value`, `corpus_p10`, `corpus_p50`, `corpus_p90`, `band`, `note`. The area metric is `area_acres`. |
| `assumptions` | object | Tolerances, sampling, the corridor rule, and `area_band`: which band the area was read against. |
| `warnings` | list | Raster edge, missing or old OpenStreetMap, a stale candidate set. |
| `staleness`, `map_provenance` | object | `map_provenance` is null when the handle has no map. |

With a known `resource_type`, the area is banded against that resource's target range: p25 to p75 derived from its corpus median, in acres. Every other metric is banded against the whole corpus p10–p90, which has no per-resource figures.

### Example call

An assignment on the handle's map, banded as a drone assignment:

```json
{ "handle": "<handle from prepare_area>", "target": {"assignment": "A1"}, "resource_type": "UAV" }
```

A hasty candidate, against the whole corpus:

```json
{ "handle": "<handle from prepare_area>", "target": {"candidate": "<id from hasty_candidates>"} }
```

A drawn line:

```json
{
  "handle": "<handle from prepare_area>",
  "target": {"geometry": {"type": "LineString",
                          "coordinates": [[-122.3151, 37.4244], [-122.3390, 37.4100]]}}
}
```

### Nulls, unknowns and warnings

- With no `osm.json`, a warning says trails, roads, waterways and barriers are unknown. The edge then reads as drainage, ridge or `none`.
- Ground staged by an older OpenStreetMap query lacks barriers and water edges (before version 2) or distribution power lines (before version 4). A warning names what is missing and the re-stage.
- A target thinner than a pixel is measured on touched pixels, with a warning.

## Limits

- The hasty order is distance only. Choosing among candidates is the planner's judgement.
- Walking minutes are a rank, not a route. They ignore fences, private land and unmapped trails.
- Access is not read. A way tagged `access=private` in OpenStreetMap is a candidate like any other, and nothing in the answer says it is private. Check before you send a team.
- A divided road can come back as two candidates of the same name, one per carriageway. Each carriageway is its own OpenStreetMap way, and the two never meet end to end.
- Lines run to the staged ground's edge, corridors are clipped to the area. Stage a larger area to be offered more of a clipped way.
- Sweep width assumes moderate vegetation density. Walking speed comes from the vegetation type, not its density.
- Overlap facts date from `created_at`. A set is measured again once the map changes.
- A boundary flag says "unusual on these maps", not "wrong".
- `describe_boundary`'s drainage and ridge ids are ranked over the whole staged raster. They are not the subject-clipped ids of `terrain_metrics` or `identify_features`.
- The corpus combined drainage and waterway; here they are separate classes.
- OpenStreetMap lacks many social trails and ranch roads, so "no mapped feature" on an edge often means an unmapped one.

## Python use

Both are plain functions that take the server context first. A script passes a typed target.

```python
from sar_geo_mcp.config import CaltopoConfig
from sar_geo_mcp.context import ServerContext
from sar_geo_mcp.components.staging import prepare_area
from sar_geo_mcp.features.hasty import hasty_candidates
from sar_geo_mcp.features.boundary import BoundaryTarget, describe_boundary

ctx = ServerContext.build(CaltopoConfig.from_env())
area = prepare_area(ctx, center_latitude=37.4244, center_longitude=-122.3151,
                    radius_m=1500, map_id="ABC1234")
handle = area["handle"]

hc = hasty_candidates(ctx, handle, limit=10)
first = hc["candidates"][0]["id"]
print(describe_boundary(ctx, handle, BoundaryTarget(candidate=first))["norm_flags"])
```

A direct call is not validated against the schema the way an MCP call is: pass `include` as a list of the three names, and `corridor_widths_m` as a `sar_geo_mcp.features.hasty.CorridorWidths`.

## See also

[[Staging]] · [[Candidates and norms|Candidates-and-norms]] · [[Concepts]] · [[Travel-time rings|Travel-time-rings]] · [[Parking]] · [[plan_initial_response|Plan-initial-response]]
