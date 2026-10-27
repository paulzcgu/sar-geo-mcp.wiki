`travel_time_rings` draws rings of equal walking time round a location: the travel-time counterpart of a radius circle round a place last seen. Each ring is the ground a walker reaches within so many walking minutes (15, 30 and 60 by default), so every point on its outline is, to the model, the same time away. A ring stretches along trails, pulls in at cliffs and unbridged rivers, and shrinks in brush. It needs a handle from `prepare_area` staged at `resolution_m=10.0`, centred on the location, and calls no network service. It is not a prediction: the minutes are walking time, not time since last seen, and no likelihood is modelled.

## At a glance

| Tool | Question it answers | Needs |
|---|---|---|
| `travel_time_rings` | What ground can a walker reach from here in each of these times, and which way does it stretch? | a 10 m area handle centred on the location, the location, ring times |

- `plan_initial_response` calls this tool as its `travel_rings` section. It sizes the ring ground for the longest ring, up to 4,499 m radius.
- The ring minutes, `egress_routes` walk-out minutes and hasty candidates' `travel_minutes_from_center` come from one movement model. At the default pace the same cell gets the same minutes in all three. Rings drawn at another pace (`speed_factor` and the like) walk a different model, and `plan_initial_response` warns when it shows the two side by side.
- Typical flow: `prepare_area(center, radius_m, resolution_m=10.0)` → `travel_time_rings(handle, same center)`.

## How it works

Domain modules: `planning/travel_rings.py`, `planning/walking.py`; the model is `terrain/movement.py`.

- **Ring times.** Sorted, duplicates dropped. An empty list, a time not above zero, and more than 8 rings are refused.
- **Model.** Built from the defaults and the call's overrides. Bad overrides are refused before any work.
- **Walking ground.** Read once: mapped ways, LANDFIRE lifeform, mapped water, slope.
- **Closures.** Rivers, canals, tidal channels, lake, reservoir and coast shorelines, and LANDFIRE open water are closed, except within a cell of a mapped way across them (a bridge or ford). A creek in a culvert is no crossing. Ground off a way steeper than `cliff_slope_deg` is closed. Motorways are closed as in `egress_routes`.
- **One walk.** Dijkstra outward from the location, once, on the directed 8-neighbour graph.
- **Rings.** The walk is cut at each ring time. Each ring's polygon, outline, holes and farthest ground in eight 45° sectors are traced, and the quickest route to each sector's farthest point is split into trail and off-trail minutes.

### The movement model (defaults)

| Ground | Speed |
|---|---|
| A mapped trail, track or road | Tobler on the step's signed grade × 1.0 |
| Off a way | Tobler × 0.6 (`off_way_factor`) × the LANDFIRE lifeform factor |
| Lifeform factors | Tree 0.8 · Shrub 0.4 · Herb 0.9 · Sparse 0.9 · Barren 0.7 · Agriculture 0.8 · Developed 1.0 · Snow-Ice 0.5 |
| Into a creek (OSM stream, brook, ditch, drain) | + 5 minutes to get in (`creek_crossing_minutes`) |
| River, canal, tidal channel, shoreline, open water | closed, except at a mapped way across |
| Off a way, steeper than 45° (`cliff_slope_deg`) | closed — on a 10 m model, a cliff |

Tobler's speed is `6 × exp(−3.5 × |grade + 0.05|)` km/h, so climbing out of a canyon costs more than walking down into it. A trail cuts through the brush beside it, so vegetation never slows a walker on a way. `speed_factor` scales every speed and divides the creek time. Every number is a starting value, not a calibration against tracks. The answer states all of them in `assumptions`.

## travel_time_rings

### Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `handle` | string | required | A handle from `prepare_area` at `resolution_m=10.0`, centred on the location. |
| `center_latitude` | number | required | The location, usually the place last seen. |
| `center_longitude` | number | required | Longitude of the same location. |
| `minutes` | list of numbers or null | null (= `[15, 30, 60]`) | Ring times in walking minutes. Each above zero; at most 8. |
| `speed_factor` | number | `1.0` | Multiplies every speed and divides the creek time. `0.5` is a subject who walks at half pace. Above zero. |
| `off_way_factor` | number or null | null (= 0.6) | Off-way factor, before the vegetation factor. Above zero. |
| `creek_crossing_minutes` | number or null | null (= 5) | Minutes to get into a creek. Zero or more. |
| `cliff_slope_deg` | number or null | null (= 45) | Ground off a way steeper than this is closed. Between 0 and 90. |
| `vegetation_factors` | object or null | null | Replace a lifeform factor by name, for example `{"Shrub": 0.3}`. Names are the LANDFIRE lifeforms above. Each factor above zero. Water takes no factor: it is closed, not slowed. |

### Output

| Field | Type | Meaning |
|---|---|---|
| `rings` | list | One ring per time, shortest first. |
| `rings[].minutes` | number | The ring time. |
| `rings[].geometry` | GeoJSON Polygon or MultiPolygon | The reachable ground, with holes where ground inside cannot be reached in time (a cliff band, a lake). |
| `rings[].outline` | GeoJSON LineString | The largest part's outer boundary: the loop to draw. |
| `rings[].parts` | integer | Number of separate parts. |
| `rings[].area_acres` | number | The ring's area, in acres. |
| `rings[].equivalent_radius_m` | number | The radius of a circle with the same area. |
| `rings[].max_reach_m`, `max_reach_bearing_deg`, `farthest_point` | number, number, Point | The farthest reachable ground. |
| `rings[].reach_by_direction_m` | object | Farthest reach in each 45° sector, `N` to `NW`. Beside a circle's radius it shows where the ground stretches and where it is pinched. |
| `rings[].routes_by_direction` | object | Per sector, the quickest route to that farthest ground, or null where nothing is in reach. |
| `…routes_by_direction.<sector>` | object | `reach_m`, `bearing_deg`, `minutes`, `trail_minutes`, `off_trail_minutes`, `leaves_trail_at`, `trail` `{name, route_type, highway}`, `point`, `route`. |
| `rings[].reaches_edge` | boolean | True when the ring is cut by the edge of the staged ground. |
| `center`, `resolution_m`, `speed_factor` | — | The call as solved. |
| `ground` | object | `vegetation`: lifeform shares; `water`: mapped water counted by kind; `closed_share`: the share of measured ground closed. |
| `assumptions` | object | Every rule and factor used. |
| `warnings` | list | A ring cut at the edge, no OpenStreetMap, no LANDFIRE, old waterway data. |
| `staleness` | object | The handle check. There is no `map_provenance`: no CalTopo map is read. |

A route's step counts as on a trail when it enters a mapped way's cell. Creek crossings count as off-trail time. `leaves_trail_at` is the last trail point before the route goes off for good; null when the route never uses a trail or ends on one. A sector can then read, for instance, "22 minutes on the trail, then 8 down the slope": a subject who walks the trail and strikes off into rougher ground is exactly what draws the outline.

### Example call

The default rings, 15, 30 and 60 minutes:

```json
{
  "handle": "<handle from prepare_area at resolution_m 10.0>",
  "center_latitude": 37.4244,
  "center_longitude": -122.3151
}
```

A subject at half pace, in thick brush:

```json
{
  "handle": "<handle from prepare_area at resolution_m 10.0>",
  "center_latitude": 37.4244,
  "center_longitude": -122.3151,
  "minutes": [15, 30],
  "speed_factor": 0.5,
  "vegetation_factors": {"Shrub": 0.3}
}
```

At `speed_factor: 0.5` with the default factors, the 30-minute ring is the full-pace 15-minute ring: halving the pace doubles every time. A call with 9 ring times is refused: the most one call draws is 8.

To read a ring, compare `reach_by_direction_m` with `equivalent_radius_m`. A ring that reaches 400 m in one sector and 1,000 m in another is not the circle its area suggests, and the sector's `routes_by_direction` says why: a trail, or a cliff.

### Nulls, unknowns and warnings

- **The edge.** The largest area `prepare_area` stages (about 4,500 m radius) reaches about 5,500 m from its centre, roughly an hour on good trail. A longer ring is cut there: `reaches_edge` is true, and a warning names the radius that would hold it, or says none does. The area it encloses is then a lower bound.
- **No OpenStreetMap.** No trail, river or creek is seen, and a warning says so.
- **No LANDFIRE.** Brush slows no one and the rings are too large in thick vegetation; a warning says so.
- **Old ground.** On ground staged before 0.21.0 every waterway reads as a creek, so a river stops nobody. A warning says to re-stage with `force=True`.
- **Refusals.** Ground over 1,800 × 1,800 cells is refused as staged too fine. A location more than a cell outside the ground, or on a gap in the elevation model, is refused.

## Limits

- The minutes are walking time at a steady pace, not time since the subject was last seen. A lost person stops, rests and backtracks. Turning elapsed time into walking time is the planner's call.
- No lost-person behaviour and no likelihood are modelled. Read the rings as the shape of the reachable ground, not a line the subject cannot be beyond.
- Fences, private land and unmapped trails are not seen.
- Canopy density is not read. Speed comes from the vegetation type only.
- The factors are starting values, not a calibration.

## Python use

```python
from sar_geo_mcp.config import CaltopoConfig
from sar_geo_mcp.context import ServerContext
from sar_geo_mcp.components.staging import prepare_area
from sar_geo_mcp.features.travel_rings import travel_time_rings

ctx = ServerContext.build(CaltopoConfig.from_env())
area = prepare_area(ctx, center_latitude=37.4244, center_longitude=-122.3151,
                    radius_m=3000, resolution_m=10.0)
rings = travel_time_rings(ctx, area["handle"], 37.4244, -122.3151, minutes=[15, 30, 60])
for ring in rings["rings"]:
    print(ring["minutes"], ring["area_acres"], ring["equivalent_radius_m"],
          ring["reach_by_direction_m"], ring["reaches_edge"])
```

## See also

[[Staging]] · [[Concepts]] · [[Egress]] · [[Hasty lines and boundaries|Hasty-lines-and-boundaries]] · [[plan_initial_response|Plan-initial-response]]
