`plan_initial_response` lays out the first operational period of a wilderness search from a place last seen, in one call: the trails and roads a hasty team can run, where to park and stage, how far a walker could have got, where a helicopter could land, and the nearest hospitals - with the hasty lines drafted as CalTopo assignments. It runs `hasty_candidates`, `parking_candidates`, `travel_time_rings`, `lz_candidates` and `nearest_medical_facilities` from the place last seen, then `caltopo_export` on the hasty set, and returns their facts one section each. It stages up to three grounds with no credentials, and needs the network for hospitals and landing-zone imagery. It gives no verdict: it chooses no assignment, staging area, landing zone or hospital.

Module: `src/sar_geo_mcp/scenarios/initial_response.py`. Shared rules: [[Scenario conventions|Scenario-conventions]].

## At a glance

| Question | Section | Feature tool | Page |
|---|---|---|---|
| Which trails and roads can the first teams run? | `hasty` | `hasty_candidates` | [[Hasty lines and boundaries|Hasty-lines-and-boundaries]] |
| Where do teams park and stage? | `parking` | `parking_candidates` | [[Parking]] |
| How far could a walker have got in 15, 30 or 60 minutes? | `travel_rings` | `travel_time_rings` | [[Travel-time rings|Travel-time-rings]] |
| Where can a helicopter land? | `lz` | `lz_candidates` | [[Landing zones|Landing-zones]] |
| Which hospital is nearest by road? | `medical` | `nearest_medical_facilities` | [[Medical facilities|Medical-facilities]] |
| How do the hasty lines get onto the map? | `export` | `caltopo_export` on the hasty set, plus a markers file | [[Candidates and norms|Candidates-and-norms]] |

| | |
|---|---|
| Needs | The place last seen. A search radius (default 1,500 m). A CalTopo WMS token for landing zones. Network access. Optionally a `map_id`, to measure overlap with existing assignments. |
| Writes | Two GeoJSON files: the draft hasty assignments, and `exports/initial_response.geojson`. Nothing is sent to CalTopo. |
| Decides | Nothing. Hasty lines are ordered by distance, a fact and not a ranking. |

## Sections

Three grounds are staged, each centred on the place last seen, and only for the sections asked for:

| Ground | Size | Resolution | Used by |
|---|---|---|---|
| `search` | the search radius (default 1,500 m) | `prepare_area`'s default 1,024-pixel raster (1,500 m plus the buffer is about 4.9 m a pixel) | `hasty`, `parking` |
| `rings` | sized for the longest ring, at most 4,499 m | 10 m | `travel_rings` |
| `lz` | 1,000 m | 2 m | `lz` (the same ground `plan_medevac` stages by default, so a medevac planned later from this point reuses it) |

### hasty - trails and roads

- **Calls** `hasty_candidates(handle, limit=hasty_limit, include=["trail", "road"])` on the `search` ground.
- **By default it lists trails and roads only**, each a line drawn end to end, nearest the place last seen first. Waterway corridors come back only when asked for (see Overrides). Drainages and ridges are not offered at all. The default `include` is shown in the section's `detail_call`.
- **Section facts:** `handle`, `set_id`, `created_at`, `reused` (read back rather than measured again), `candidates`, `by_axis`, `by_kind`, `total_before_limit`, `truncated_to`, `dropped_beyond_max_distance`, `existing_assignments` and `overlap_reason`.
- **Each candidate:** `id` (for `get_candidate` with the section's `handle`), `kind` (line or corridor), `axis` (trail, road or waterway), `name` (null when unnamed), `length_m`; a line's `branches` (more than 1 means it is not one walk end to end) and `clipped_at_edge` (the way runs on past the staged ground); a corridor's `width_m` and `area_acres`; `distance_from_center_m` and `bearing_from_center_deg` (null when it passes through the place last seen); `travel_minutes_from_center`; `overlap_existing_pct` and `overlap_labels`; `flags` (where its length or width falls outside what real assignments look like - unusual, not wrong); and `warnings`.
- **Summary:** `count`, `by_kind`, `by_axis`, `total_before_limit`.

`travel_minutes_from_center` is the walking time to the line on the rings' default walking model, null when the walk never reaches it. `overlap_existing_pct` is null when no map was read: unknown, not zero. `overlap_reason` says once why.

On ground staged with no OpenStreetMap (`osm_available` false), each OpenStreetMap axis asked for is null in `by_axis`, and `line` (or `corridor`) is null in `by_kind`, as [[Scenario conventions|Scenario-conventions]] describes. `count` and `total_before_limit` are null when no axis asked for could be read.

### parking - where to park and stage

- **Calls** `parking_candidates(handle, limit=parking_limit)` on the `search` ground.
- **Section facts:** `handle`, `candidates` (each `id`, `kind` - `parking` for a mapped lot, `hardstand` for a school, church or ballfield with room - `name`, `point` inside the lot, `area_m2`, `surface`, `capacity`, `flags`, `distance_from_center_m`, `bearing_from_center_deg`, `nearest_way`, `warnings`), `total_before_limit`, `truncated_to`. Outlines are left out.
- **Summary:** `count`, `total_before_limit`, and the `nearest` site (`id`, `kind`, `name`, distance, bearing, `flags`).

An awkward lot (fee, private, permit, customers only, a deck, unverified hardstand) is flagged, never hidden. `total_before_limit` is 0 when OpenStreetMap was read and maps none, and null when no lots could be read. The section passes no `max_distance_m`, so it counts sites on the whole staged ground, the 1,000 m buffer included.

### travel_rings - walking reach

- **Calls** `travel_time_rings(handle, center_latitude, center_longitude, minutes=ring_minutes)` on the `rings` ground.
- **Ground size.** The rings ground is sized for the longest ring: the farthest anyone walks in that time at the model's top speed (6 km/h on a trail), less the buffer, rounded up to 250 m - 2,000 m for 30 minutes - and at most 4,499 m. With the buffer that largest ground reaches about 5,500 m, 55 minutes on a good trail. So the default 60-minute ring stages the largest ground (1,100 cells a side) and may still be cut at its edge along a long trail or road; the ring then says `reaches_edge`. Fewer or shorter rings stage less. A `speed_factor` override scales the size; an `off_way_factor` or `vegetation_factors` override that makes open ground quicker than a trail sizes it for that ground.
- **Section facts:** `handle`, `rings` (each `minutes`, `parts`, `area_acres`, `equivalent_radius_m`, `max_reach_m`, `max_reach_bearing_deg`, `farthest_point`, `reach_by_direction_m` for N to NW, and `reaches_edge`), `resolution_m`, `speed_factor`, and `ground_facts` (vegetation shares, mapped water by kind, share of ground closed). Ring polygons, outlines and routes are left out.
- **Summary:** per ring `minutes`, `area_acres`, `equivalent_radius_m`, `max_reach_m`, `reaches_edge`.

The minutes are walking time at a steady pace, not time since last seen. See [[Travel-time rings|Travel-time-rings]].

### lz - landing zones

- **Calls** `lz_candidates(handle, center_latitude, center_longitude, limit=lz_limit)` on the `lz` ground.
- **Unlike `plan_medevac`**, this scenario does not set `whole_ground`, so zones are graded within the 1,000 m circle only. Pass `{"lz": {"whole_ground": true}}` to grade the buffer too.
- **Section facts and summary:** as on [[plan_medevac|Plan-medevac]] - `candidates`, `grades`, `total_before_limit`, `truncated_to`, `resolution_m`, `checks`; summary `nearest_any`, `nearest_preferred`, `preferred_beyond_limit`, `preferred_detail_call`.

### medical - hospitals

- **Calls** `nearest_medical_facilities(latitude, longitude, per_category=medical_per_category)`. No ground.
- **Section facts and summary:** as on [[plan_medevac|Plan-medevac]] - `in_us`, `road_start`, `categories`, `table`; summary `nearest_trauma_center` with `ranked_by`.

### export - the CalTopo files

- **Calls** `caltopo_export(handle, set_id=<the hasty set>, include_area=true)`, and writes a second, markers file.
- **Section facts:** `path`, `set_id`, `assignments` (how many drawn), `features` (a count by CalTopo class), `labels` (each draft label with the candidate it came from), `area_included`, `warnings`, `detail_call`, `markers_path` and `markers` (a count by CalTopo class).
- **Summary:** no block. The paths are in `exports`.

## Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `latitude` | number | required | The place last seen, WGS84. |
| `longitude` | number | required | The place last seen, WGS84. |
| `radius` | number or null | null | Search radius in `radius_unit`. Give this or `radius_m`, not both. |
| `radius_unit` | `m`, `km`, `ft`, `yd`, `mi` | `m` | Unit of `radius`. Half a mile is `radius=0.5, radius_unit="mi"`. |
| `radius_m` | number or null | null | Search radius in metres. Default (neither given): 1,500 m. Must be under 4,500 m. |
| `map_id` | string | `""` | Optional map context. Hasty overlap with existing assignments is measured against it. |
| `public` | boolean | `true` | Read the map by the public path. `false` reads it through the server's CalTopo account. |
| `include` | list of `hasty`, `parking`, `travel_rings`, `lz`, `medical`, `export`, or null | null (all six) | Sections to run. `export` alone is refused. |
| `ring_minutes` | list of numbers | `[15.0, 30.0, 60.0]` | Walking minutes, one ring each. At most 8, each above zero. |
| `hasty_limit` | integer | `20` | Hasty candidates listed, nearest first; 0 for every one. |
| `parking_limit` | integer | `5` | Parking sites listed; 0 for every one. |
| `lz_limit` | integer | `5` | Landing zones listed; 0 for every one. |
| `medical_per_category` | integer | `3` | Hospitals per category, 1 to 10. |
| `overrides` | object or null | null | `{section: {keyword: value}}` for the feature behind a section. |

A search radius under 50 m is warned of at the top level: `radius=0.5` with no unit is half a metre, and an empty hasty section would say nothing of the lines nearby.

### Overrides

```json
{
  "latitude": 37.4244,
  "longitude": -122.3151,
  "radius": 1,
  "radius_unit": "mi",
  "overrides": {
    "hasty": { "include": ["trail", "waterway"], "corridor_widths_m": { "waterway": 40 } },
    "travel_rings": { "speed_factor": 0.5 },
    "export": { "label_prefix": "H" }
  }
}
```

Which hasty axes are listed:

| `overrides` | Hasty axes listed |
|---|---|
| none | `trail`, `road` |
| `{"hasty": {"include": null}}` | every axis: `trail`, `road`, `waterway`, named in full in the call |
| `{"hasty": {"include": ["trail", "waterway"]}}` | the axes named |

Rules specific to this scenario:

- It sets `limit`, `minutes` and `per_category` itself: use `hasty_limit`, `parking_limit`, `lz_limit`, `ring_minutes` and `medical_per_category`. The export's `set_id` and `candidate_ids` are its own too.
- `corridor_widths_m` takes `waterway` only. Given with no corridor axis in the hasty `include` (as with the default trail-and-road list), it changes nothing, and a top-level warning says so.
- A walking-model override the rings tool would refuse - a `speed_factor` or `off_way_factor` not above zero, an unknown vegetation lifeform - is refused before anything is staged.
- **Hasty pace warnings.** `hasty_candidates` takes no pace, so its `travel_minutes_from_center` is always walked on the default model. When a `travel_rings` override changes the walking model (`speed_factor`, `off_way_factor`, `creek_crossing_minutes`, `cliff_slope_deg`, `vegetation_factors`) and the hasty section answered, a top-level warning says a line's minutes cannot be read against a ring. With `speed_factor` alone, it says to divide a line's minutes by that factor. With any other keyword, it says the lines may come in another order. With `cliff_slope_deg`, it adds that a line with null minutes may be reachable on the rings' walk, and the reverse.
- An export `label_prefix` must be 1 to 6 letters or digits (the default draft labels start with `U`).

Everything else follows [[Scenario conventions|Scenario-conventions]].

## Output

| Field | Meaning |
|---|---|
| `status` | `ok`, `partial` or `failed`. Skipped sections and `export` count neither way. |
| `place_last_seen` | `{latitude, longitude}`: the point the call was made for. |
| `radius_m` | The search radius in metres, converted once from `radius` and `radius_unit` (or the default). |
| `summary` | One block per section asked for, except `export`; null when a section did not answer. |
| `sections` | `hasty`, `parking`, `travel_rings`, `lz`, `medical`, `export`. |
| `staging` | One record per ground (`search`, `rings`, `lz`): `status`, `error`, `handle`, `radius_m`, `resolution_m`, `dem_resolution_m`, `staged`, `osm_available`, `warnings`, and the `prepare_area` call as `detail_call`. |
| `handles` | Ground name to handle, null when it could not be staged. |
| `exports` | The files written, the draft assignments first. |
| `warnings` | The call's own: a radius under 50 m, unused overrides, hasty minutes on another model than the rings, unused corridor widths, and the export's. |
| `note` | The no-verdict note, to show beside any answer. |

### Drill down

| To get | Use |
|---|---|
| A hasty line's geometry | `get_candidate(handles.search, "<candidate id>")` |
| What a candidate's edges follow | `describe_boundary(handles.search, {"candidate": "<candidate id>"})` |
| Waterways as well | the call again with `overrides={"hasty": {"include": null}}` |
| More or farther hasty candidates | `sections.hasty.detail_call` with a larger `limit`, or a `max_distance_m` |
| Ring polygons and routes to the farthest ground | `sections.travel_rings.detail_call` |
| Lot outlines | `sections.parking.detail_call` |
| Every landing zone | `summary.lz.preferred_detail_call`, or `sections.lz.detail_call` with `limit: 0` |
| The way out from the place last seen | `egress_routes(handles.rings, latitude, longitude)` - the rings ground is at 10 m |
| A medevac from here | `plan_medevac` at the same point reuses the `lz` ground |

## Export files

Both files are written beside the `search` ground (or, without it, beside the `rings` or `lz` ground). Each puts its features in one CalTopo Folder.

| File | Holds |
|---|---|
| `exports/<hasty set_id>.geojson` (`sections.export.path`) | Each hasty candidate kept as a DRAFT assignment, labelled `U01 <name>` onward (a candidate in pieces becomes `U05a`, `U05b`), the search circle as a Shape and its centre as a Marker. |
| `exports/initial_response.geojson` (`markers_path`) | The place last seen as a blue dot; each parking site as a grey dot; each ring's outline as a cyan line (lightest for the shortest ring); each landing zone as a Marker (green preferred, yellow minimal, orange marginal); each hospital as a red first-aid cross. |

Every description carries its facts and what was not checked there.

- A later call on the same ground replaces both. A call with `export` asked for that writes no markers file leaves the earlier `initial_response.geojson` in place, and a top-level warning names it as an earlier call's.
- `markers_path` is null, with no warning, when there was nothing for it: the place last seen alone is not written.
- With `hasty` left out or failed, there are no drafts (`path` null, with a warning) but the markers file is still written.
- An export failure is a warning, never a failed section. The top-level warnings say either that nothing was found to draw, or which file was not written.
- With `export` left out of `include`, nothing is written.

## Limits

- **No verdict.** A hasty line's order is distance, not a ranking. Which lines are run is the planner's judgement. Check every draft on the map before issuing it.
- **One draft per candidate.** The export writes each listed candidate, or each part of one, as its own draft. It never joins pieces into a team-sized route.
- **Nearest first is not a plan.** The default 20 are the 20 nearest lines. Raise `hasty_limit`, or pass `max_distance_m` and `min_length_m` overrides, on a large area.
- **Trails and roads only, by default.** Drainages and ridges are not offered as hasty candidates at all, so a gully a subject may follow is never on the list. Name `waterway` for creek corridors.
- **Fire roads count as roads.** OpenStreetMap tags most open-space fire roads `highway=track`, so many "trails" come back with axis `road`.
- **Overlap needs a map.** Without `map_id`, `overlap_existing_pct` is null and `overlap_reason` says why, but `existing_assignments` reads 0, which means "no map read".
- **Rings are walking time at a steady pace**, not time since last seen. No lost-person behaviour or likelihood is modelled. Read `reaches_edge`.
- **Parking knows nothing of gates, hours or the road in.**
- **Landing zones need a WMS token**, unless the ground already carries a canopy panel. Without it the `lz` section fails; the rest still answer.
- **Road times start at the nearest road the router knows** (`road_start`).
- **Cost on new ground.** Measured on 2026-10-22: the default rings ground took about a minute and a half to stage, as did the landing-zone ground; the hospital lookup 25 to 35 seconds; the hasty lines about 5. With the landing-zone ground already on disk the whole call took a little over two minutes, so a first call on new ground takes several.

## Python use

```python
from sar_geo_mcp.config import CaltopoConfig
from sar_geo_mcp.context import ServerContext
from sar_geo_mcp.scenarios.initial_response import plan_initial_response

ctx = ServerContext.build(CaltopoConfig.from_env())
answer = plan_initial_response(
    ctx, latitude=37.4244, longitude=-122.3151, radius=1, radius_unit="mi",
    include=["hasty", "parking", "travel_rings", "export"],
    overrides={"travel_rings": {"speed_factor": 0.5}})
print(answer["summary"]["hasty"], answer["warnings"])
```

## See also

[[Scenario conventions|Scenario-conventions]] · [[Hasty lines and boundaries|Hasty-lines-and-boundaries]] · [[Parking]] · [[Travel-time rings|Travel-time-rings]] · [[Landing zones|Landing-zones]] · [[Medical facilities|Medical-facilities]] · [[Candidates and norms|Candidates-and-norms]] · [[plan_medevac|Plan-medevac]]
