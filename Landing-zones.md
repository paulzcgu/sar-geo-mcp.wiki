`lz_candidates` answers the medevac question: where near this point can a helicopter put down? It finds open, flat patches on staged ground and grades each `preferred`, `minimal` or `marginal` the way the CalTopo First Response safety course grades a landing zone, nearest the given point first. It needs an area staged at `resolution_m=2.0` and a CalTopo WMS token for the canopy panel. Each zone also says what is near it — the nearest power line, road and parking lot — and comes with imagery chips for a person or a vision model to check. It gives no verdict: be conservative, and the pilot decides.

## At a glance

| Tool | Question it answers | Needs |
|---|---|---|
| `lz_candidates` | Where can a helicopter land near this point, and what is near each zone? | an area handle staged at 2 m; a WMS token (`ZA_WMS_TOKEN`) unless the ground already holds the canopy panel |

- `plan_medevac` calls this tool as its `lz` section, on ground it stages at 2 m, with `whole_ground: true`.
- `plan_initial_response` calls it as its `lz` section, on 2 m ground, inside the circle only.
- Typical flow: `prepare_area(center, radius_m, resolution_m=2.0)` → `lz_candidates(handle, same center)` → look at the chips → `nearest_medical_facilities` for where the patient goes.

## How it works

Domain module: `planning/lz.py`. The tree check is `terrain/trees.py`; the keyed imagery requests are `sources/static_imagery.py`.

- **Pixel size.** Ground coarser than 3 m per pixel is refused, naming the pixel size. At the default raster (about 3.9 m) a 25 m circle is a handful of cells and the fit is noise.
- **Canopy.** It reads the CalTopo NAIP false-colour (CIR) panel, fetching it through the WMS when the ground lacks it. A cell is vegetated on the proxy `(R−G)/(R+G)`. One- and two-cell specks are ignored for fitting.
- **Closures.** Four kinds of ground are closed before any footprint is fitted, so a clearing split by a wire or a house is graded on what is left (table below).
- **Patches.** The open, flat cells are split into patches, at 0 to `max_slope_deg` and again at 0 to `marginal_slope_deg`.
- **Fit.** In each patch the largest clear circle is found with a distance transform. The touchdown is the cell farthest from every edge. The `preferred_width_m` × `preferred_length_m` rectangle is tried at six angles, 0° to 150°.
- **Grade and measure.** Each patch is graded. One whose footprint is more than `max_canopy` vegetated is dropped. Slope, canopy and aspect are measured over the clear circle at the touchdown, not the whole patch.
- **Near it.** The nearest power line, road and lot are looked up for each touchdown.
- **Order.** Sorted by distance from the given point, then grade, then size. `limit` applies, and the chips are cut for the zones that remain.

### Grades

| Grade | Rule, at the defaults |
|---|---|
| `preferred` | A 25 m circle AND a 45 × 60 m rectangle fit in open ground at 0–5°. |
| `minimal` | Only the circle fits at 0–5°. |
| `marginal` | The circle fits only at 0–7°. Offered only for a patch holding no better pocket. |

The course's own numbers: 0–5° slope (7° if desperate), 0–20 % canopy, 75 ft across at the least, and 150 × 200 ft for a medium aircraft.

### Closures, before any footprint is fitted

| Closure | Source | When the source is missing |
|---|---|---|
| Ground within `powerline_clearance_m` of a power line | OpenStreetMap `power=line` (transmission) and `power=minor_line` (distribution) | Unknown lines close nothing. |
| Ground within `structure_clearance_m` of a building | CalTopo's structures layer | A warning; `assumptions.structures` is `"not checked"`. Grading still runs. |
| Trees: a cast shadow, and a green crown within 6 m of one | True-colour NAIP (CalTopo layer `n3`), no speck forgiveness | A warning; `assumptions.trees` is `"not checked"`. |
| Open water | LANDFIRE open water (30 m) and every OpenStreetMap lake, reservoir or coast shoreline, the ring filled | A warning that water was not checked; only the chips check it. |

- A power-line clearance of 0 closes nothing. A structure clearance of 0 still closes the footprint itself. A negative clearance is refused.
- The tree check exists because the CIR canopy proxy misses dark conifers. A wet meadow is green but throws no shadow, so it stays open.
- Water is closed because a lake is flat and treeless and would otherwise grade as the best zone on the map.

## lz_candidates

Pass the point the planner asked about as the centre, so distance and bearing are from what they typed.

### Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `handle` | string | required | A handle from `prepare_area` staged at `resolution_m=2.0` (3 m per pixel at the most). |
| `center_latitude` | number | required | The point to measure distance and bearing from. |
| `center_longitude` | number | required | Longitude of the same point. |
| `limit` | integer | `10` | Keeps the nearest that many. `0` returns all. |
| `max_slope_deg` | number | `5.0` | Slope limit for `preferred` and `minimal`. |
| `marginal_slope_deg` | number | `7.0` | Relaxed slope limit for `marginal`. |
| `max_canopy` | number | `0.2` | Drops a zone whose footprint is more than this fraction vegetated. |
| `min_diameter_m` | number | `25.0` | The clear circle a zone must hold. |
| `preferred_width_m` | number | `45.0` | Width of the `preferred` rectangle. |
| `preferred_length_m` | number | `60.0` | Length of the `preferred` rectangle. |
| `powerline_notice_m` | number | `150.0` | Reports the nearest power line and the nearest road within this distance of the touchdown. |
| `powerline_clearance_m` | number | `60.0` | Closes ground this close to a mapped power line. |
| `structure_clearance_m` | number | `30.0` | Closes ground this close to a mapped building. |
| `whole_ground` | boolean | `false` | Grade every staged cell, the 1,000 m planning buffer included, instead of only the planner's circle (or the assignment). For a patient, whose nearest zone may lie just past the circle. The tree, canopy and structure checks then cover the buffer too, at the cost of more imagery. |

### Output

| Field | Type | Meaning |
|---|---|---|
| `candidates[]` | list | One zone each, nearest first. |
| `candidates[].id` | string | `lz_1`, `lz_2`, … in this answer. Not a saved set. |
| `candidates[].grade` | string | `preferred`, `minimal` or `marginal`. |
| `candidates[].touchdown` | GeoJSON Point | Centre of the largest clear circle the patch holds. |
| `candidates[].clear_diameter_m` | number | That circle's diameter. |
| `candidates[].preferred_fit` | object | `fits`, and `angle_deg`: the rectangle's long axis, anticlockwise from east on a north-up map. |
| `candidates[].slope_mean_deg`, `slope_max_deg`, `canopy_fraction` | number | Over the clear circle. |
| `candidates[].elevation_m` | number | At the touchdown. |
| `candidates[].aspect` | string or null | Null on ground too flat or too mixed to have one. |
| `candidates[].distance_m`, `bearing_deg` | number; number or null | Geodesic from the given point. `bearing_deg` is null when the touchdown is underfoot. |
| `candidates[].powerline` | object, null or `"unknown"` | See below. |
| `candidates[].road` | object, null or `"unknown"` | See below. |
| `candidates[].parking_lot` | object, null or `"unknown"` | See below. |
| `candidates[].geometry` | GeoJSON Polygon | The patch, WGS84. |
| `candidates[].chips[]` | list | `{source, label, path, attribution}`: 200 m imagery squares around the touchdown with the patch outlined. |
| `candidates[].chip_path` | string or null | The first chip's path; null when there is none. |
| `candidates[].warnings` | list | The zone's own warnings, a missing chip included. |
| `summary` | object | `count`, `total_before_limit`, `truncated_to`, and `grades`: each grade counted before the limit. |
| `center`, `resolution_m` | object, number | The point and the ground's pixel size. |
| `assumptions` | object | Every threshold, the canopy and tree methods, and what was checked (below). |
| `warnings` | list | Missing structures, trees, water, OpenStreetMap or chips. |
| `staleness` | object | The handle check. There is no `map_provenance`: a zone reads nothing from the CalTopo map. |

### Power line, road and lot: said, never used

None of these three closes, flags or regrades anything except the power-line clearance above. They are facts for the planner.

**`powerline`** is one of three things, never collapsed:

- `{distance_m, name, power}` — the nearest staged power line within `powerline_notice_m` of the touchdown; `power` is `line` or `minor_line`.
- `null` — no mapped wire that close. Never read it as "no wire".
- `"unknown"` — OpenStreetMap could not be read for this ground, or the ground was staged before barriers were fetched or before wires were labelled. Calling `prepare_area` with `force=True` re-stages it.

**`road`** is the nearest mapped road, track or other vehicle way within `powerline_notice_m`: `{name, route_type, highway, surface, distance_m, on_road}`.

- `on_road` is true when the way comes within half `clear_diameter_m` of the touchdown: anywhere inside the clearing, however wide. A road 40 m off in a 195 m field is on that zone, and it needs traffic control. False means beside it.
- Unbuilt roads (proposed, under construction, abandoned), via ferratas and bus guideways are left out. A motorway is kept.
- Null when none is that close; `"unknown"` with no OpenStreetMap.
- On ground staged before OpenStreetMap query version 5, `highway` is null and `assumptions.road_class` is `"unknown"`. An unbuilt road cannot be told from a built one there.

**`parking_lot`** is `{id, off}` when the touchdown lies inside a mapped parking lot's outline. `off` names the road the lot opens onto, the same name `parking_candidates` gives it. Hardstand and point-only lots do not count. Null means "in no mapped lot", never "in no lot". `"unknown"` with no OpenStreetMap, or on ground staged before parking was fetched (query version 3).

### What `assumptions` says was checked

| Field | Values |
|---|---|
| `powerline_kinds_checked` | `["line", "minor_line"]` on current ground; `["line"]` on ground at OpenStreetMap query version 3 (a warning names the re-stage); `[]` when power lines are unknown. |
| `road_class` | `"checked"` from query version 5, else `"unknown"`. |
| `structures` | `"checked"` (CalTopo's mapped footprints were kept clear of) or `"not checked"`. |
| `trees` | `"checked"` or `"not checked"`; `trees_method` states the rule. |
| `water_sources_checked` | Which of `landfire_open_water` and `osm_shorelines` were read. |
| `searched` | Inside the planner's circle or assignment, or the whole staged ground (`whole_ground`). |
| `chip` | `size_m` (200), `px` (400), and `sources`: the sources asked, a refused one included. |
| `grading` | "a filter on elevation and imagery rasters, not a site survey; be conservative, and the pilot decides". |

### Imagery chips

Each zone gets one 200 m chip per source, in a fixed order. Two sources are two looks at the same ground, from different dates and cameras.

| Order | `source` | When | `attribution` |
|---|---|---|---|
| 1 | `caltopo-imagery` | the server has a WMS token | `CalTopo` |
| 2 | `caltopo-naip` | the server has a WMS token | `CalTopo, USDA NAIP` |
| 3 | `mapbox-satellite` | `ZA_MAPBOX_TOKEN` is set | `© Mapbox © OpenStreetMap © Maxar` |
| 4 | `google-satellite` | `ZA_GOOGLE_MAPS_KEY` is set | `Imagery © Google` |

- **Any page or report that shows a chip must show its `attribution` beside it.** The providers' terms require the credit. The Mapbox chip carries only the Mapbox logo on the image; Google draws its own logo and credit.
- A chip that fails is left out with a warning naming the zone and the source. A failed chip never fails the call.
- A Mapbox or Google source that refuses (401 or 403) or cannot be reached is not asked again for the rest of the call, and one warning says so.
- Neither key nor the token ever reaches a warning: a failure is reported by exception type and status only.
- Google's terms restrict how its imagery may be used. A deployment must satisfy itself on them before configuring that key.
- With no source at all, `chips` is empty and `chip_path` is null on every zone, with a warning.
- A chip is a file beside the staged ground. To hand one to the user, call `save_export` with its `path` (see [[Setup and files|Setup-and-files]]).

### Example call

The ten zones nearest a point, inside the staged circle:

```json
{
  "handle": "<handle from prepare_area at resolution_m 2.0>",
  "center_latitude": 37.4244,
  "center_longitude": -122.3151
}
```

Every zone on the whole staged ground, for a patient, with a stricter wire clearance:

```json
{
  "handle": "<handle from prepare_area at resolution_m 2.0>",
  "center_latitude": 37.4244,
  "center_longitude": -122.3151,
  "limit": 0,
  "whole_ground": true,
  "powerline_clearance_m": 100
}
```

Read `summary.grades` first: it counts every grade before the limit. If no `preferred` zone is among the nearest ten, raise `limit` or pass `0` to see them.

A call on ground staged at the default raster is refused: the message gives the pixel size and asks to stage the area again with `resolution_m=2.0`.

## Limits

- This is a filter on elevation and imagery rasters, not a site survey. Look at the chips for boulders, talus, wires and trees.
- With no canopy panel on the ground and no WMS token, or when the panel fetch fails, the call is refused. A zone graded on slope alone is the false confidence the course warns against.
- The CIR proxy misses dark conifers. The true-colour tree check closes them; without it, a warning says trees were not checked.
- LANDFIRE open water is 30 m, so the water closure may close a little shore.
- `structures: "checked"` means CalTopo's mapped footprints were kept clear of, not that there are no buildings. An unmapped building is for the chip.
- A road or a lot closes, flags and regrades nothing.
- The ids `lz_1`, `lz_2`, … are not a saved set: `get_candidate` and `caltopo_export` do not take them.
- By default only the planner's circle (or the assignment) is graded. Use `whole_ground` to grade the planning buffer too.

## Python use

```python
from sar_geo_mcp.config import CaltopoConfig
from sar_geo_mcp.context import ServerContext
from sar_geo_mcp.components.staging import prepare_area
from sar_geo_mcp.features.lz import lz_candidates

ctx = ServerContext.build(CaltopoConfig.from_env())
area = prepare_area(ctx, center_latitude=37.4244, center_longitude=-122.3151,
                    radius_m=1000, resolution_m=2.0)
zones = lz_candidates(ctx, area["handle"], 37.4244, -122.3151, limit=0)
print(zones["summary"]["grades"])
for zone in zones["candidates"][:3]:
    print(zone["id"], zone["grade"], zone["clear_diameter_m"], zone["powerline"], zone["road"])
```

## See also

[[Staging]] · [[Concepts]] · [[Ground facts|Ground-facts]] · [[Egress]] · [[Parking]] · [[Medical facilities|Medical-facilities]] · [[plan_medevac|Plan-medevac]] · [[plan_initial_response|Plan-initial-response]]
