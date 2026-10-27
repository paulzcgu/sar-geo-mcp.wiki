`plan_urban_search` plans a search in a town or suburb round a place last seen, in one call: the populated blocks, grouped into street-bounded assignments of about one size, where to park and stage, and the nearest hospitals - with the assignments drafted as CalTopo assignments. It runs `populated_areas` and `urban_assignments` (the `urban` section), `parking_candidates` and `nearest_medical_facilities`, then `caltopo_export` on the assignments, and returns their facts one section each. It stages one ground, needs network access, and needs the server's CalTopo WMS token for the blocks. Use it in town only: rural ground has big lots and yields no blocks. It gives no verdict: the order of the assignments is distance from the centre, a fact and not a priority.

Module: `src/sar_geo_mcp/scenarios/urban_search.py`. Shared rules: [[Scenario conventions|Scenario-conventions]].

## At a glance

| Question | Section | Feature tool | Page |
|---|---|---|---|
| Where do people live here, cut into team-sized assignments? | `urban` | `populated_areas`, then `urban_assignments` | [[Urban search blocks|Urban-search-blocks]] |
| Where do teams park and stage? | `parking` | `parking_candidates` | [[Parking]] |
| Which hospital is nearest by road? | `medical` | `nearest_medical_facilities` | [[Medical facilities|Medical-facilities]] |
| How do the assignments get onto the map? | `export` | `caltopo_export` on the assignment set, plus a markers file | [[Candidates and norms|Candidates-and-norms]] |

| | |
|---|---|
| Situation | A subject missing in a town or suburb; the first hour of an urban search. |
| Needs | The place last seen. A radius (default half a mile). The server's CalTopo WMS token (`ZA_WMS_TOKEN`) for the `urban` section. Network access. |
| Writes | Two GeoJSON files beside the staged ground. Nothing is sent to CalTopo. |
| Decides | Nothing. Which blocks are searched, by whom and in what order is the planner's call. |

## Sections

One ground is staged, `search`: the search circle round the place last seen at `prepare_area`'s default raster. The blocks need no finer, because lot lines and roofs are read from CalTopo's own panels at 1 m, and parking is read from the staged OpenStreetMap. Half a mile plus the 1,000 m planning buffer is about 3.6 km a side.

### urban - blocks and assignments

- **Calls** `populated_areas(handle, max_distance_m=<radius>, building_markers=...)`, then `urban_assignments(handle, target_acres=..., resource_type=..., max_distance_m=<radius>, building_markers=...)`, both on the `search` ground.
- **Blocks.** `populated_areas` draws one block per street: the built-up lots on both sides and the street between, from cross street to cross street. A lot is built-up with at least 30 m2 of roof on it, and urban or suburban when no bigger than an acre. An apartment complex, school or shopping centre over an acre and mostly roof is a block of its own.
- **Assignments.** `urban_assignments` merges blocks, smallest first, along the streets that join them (a cul-de-sac into the road it opens onto). It never merges two blocks that only back onto each other unless one is left under 30 % of the target. It groups toward `target_acres`, never past 140 % of it, and never across an arterial (an OpenStreetMap motorway, trunk, primary or secondary road). Small groups still left over pair across water, two at most. So every team has both sides of its streets, and its edges are back fences or streets.
- **Edges snap to the streets**, as on a hand-drawn CalTopo plan: two assignments either side of a street meet on its centreline, and ground up to 90 m wide between two assignments with no street through it is split down its middle. There is no gap and no overlap between assignments. `area_acres` includes the street ground taken.
- **The circle.** Both calls keep every block any part of which is within the search radius, whole: the edge goes out to the back fences beyond the nearest street, never cut through a block. Lot lines are read 200 m past the circle, and again twice as far while a kept block runs into the edge of what was read, up to the 1,000 m planning buffer. A block wholly outside the circle is never drawn.
- **Section facts:** `handle`, `set_id`, `created_at`, `reused`, `assignments`, `count`, `target_acres`, `target_source`, `area_acres` (min, median, max, total; null with no assignment), `parcels`, `buildings`, `parcels_left_out` (built-up lots in runs too short to be a block), `markers` (with `building_markers`), `blocks`, and `detail_call`.
- **Each assignment**, nearest the centre first: `id` (for `get_candidate` with the section's `handle`), `name` (the main street and "+N" others), `streets`, `blocks` (how many), `parcels`, `buildings`, `area_acres`, `point` (inside it), `distance_from_center_m`, `bearing_from_center_deg`, `parts` (over 1: the outline is in pieces, drafted as one assignment each), `water_links` (parts joined across water by a strip drawn for the map only - travel between them by road), `markers` (how many house markers, with `building_markers`), and `warnings`.
- **`blocks`** is `populated_areas`' answer as counts: its own `set_id`, `created_at`, `reused`, `count`, `total_before_limit`, `truncated_to`, `parcels_built_up`, `parcels_in_blocks`, `parcels_left_out`, `large_parcels`, the warnings the assignments do not already give, and its own `detail_call`, which lists every block with its id and name.
- **Summary:** `count`, `target_acres`, `area_acres` (min, median, max - the spread of sizes round the target - and total), `parcels`, `buildings`.

**The target.** `target_acres` defaults to the corpus median for `resource_type` - 25 acres for GROUND. Hand-drawn door-to-door assignments run 2.5 to 10 acres, so pass about 6 for teams of that size. `target_source` says where the target came from. A resource type the corpus has no median for (a typo such as `DOGS`) is sized by the median of every assignment, 22.5 acres in the shipped corpus, and a warning names the type.

**Nothing found is not a failure.** Ground with no populated block in the circle - rural lots, or no lot lines drawn - answers `ok` with `assignments` empty, `count` 0 and `area_acres` null, and a warning says which. Without OpenStreetMap on the ground, lots are grouped by adjacency alone, streets are unnamed and arterials unknown, and the warnings say so.

**Answered in part.** When `urban_assignments` raises after the blocks were drawn, the section fails with its error and `detail_call` but keeps `blocks`. The blocks are saved and still answer, so the overall status reads `partial`, not `failed`. The summary has no urban block then: there are no assignments to count.

### House markers

House markers are off unless asked for. Pass `building_markers=true` only when the user asks for the houses to be marked. Each assignment then holds one CalTopo house Marker per building, standing on its roof, white unless the `marker_color` override says otherwise. This answer gives only how many (`markers`); the draft file and `get_candidate` carry the markers themselves. It names a different set, so the blocks and assignments are drawn afresh.

The drafts take the assignments' colour. A `marker_color` given to `populated_areas` alone colours only the blocks' markers, and a section warning says so.

### parking - where to park and stage

- **Calls** `parking_candidates(handle, limit=parking_limit)` on the `search` ground.
- **Section facts and summary:** as on [[plan_initial_response|Plan-initial-response]] - each site's `id`, `kind`, `name`, `point`, `area_m2`, `surface`, `capacity`, `flags`, distance and bearing, `nearest_way`, `warnings`; summary `count`, `total_before_limit`, `nearest`.
- The section passes no `max_distance_m`, so `total_before_limit` counts the whole staged ground, the 1,000 m buffer included. Override `{"parking": {"max_distance_m": 600}}` to count nearer.

### medical - hospitals

- **Calls** `nearest_medical_facilities(latitude, longitude, per_category=medical_per_category)`. No ground.
- **Section facts and summary:** as on [[plan_medevac|Plan-medevac]] - `in_us`, `road_start`, `categories`, `table`; summary `nearest_trauma_center` with `ranked_by`.

### export - the CalTopo files

- **Calls** `caltopo_export(handle, set_id=<the assignment set>, include_area=true, resource_type=<resource_type>, include_markers=<building_markers>)`, and writes a markers file.
- **Section facts:** `path`, `set_id`, `assignments` (how many drawn - an assignment in pieces is one per piece), `features` (a count by CalTopo class), `labels` (each label with the candidate it came from), `area_included`, `warnings`, `detail_call`, `markers_path`, `markers`.
- **Summary:** no block. The paths are in `exports`.

## Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `latitude` | number | required | The place last seen, WGS84. |
| `longitude` | number | required | The place last seen, WGS84. |
| `radius` | number or null | null | Search radius in `radius_unit`. Give this or `radius_m`, not both. |
| `radius_unit` | `m`, `km`, `ft`, `yd`, `mi` | `m` | Unit of `radius`. `radius=0.5` alone is half a metre. |
| `radius_m` | number or null | null | Search radius in metres. Default (neither given): half a mile, 804.672 m. |
| `target_acres` | number or null | null | Assignment size to group toward. Null is the corpus median for `resource_type`. Must be above zero. |
| `resource_type` | string | `"GROUND"` | CalTopo resource type. Sizes the default target and is drafted into the export as given. |
| `building_markers` | boolean | `false` | One house Marker per building. Only when the user asks for it. Must be true or false, not text. |
| `map_id` | string | `""` | Optional map context, passed to `prepare_area`. |
| `public` | boolean | `true` | Read the map by the public path. |
| `include` | list of `urban`, `parking`, `medical`, `export`, or null | null (all four) | Sections to run. `export` alone is refused. |
| `parking_limit` | integer | `5` | Parking sites listed; 0 for every one. |
| `medical_per_category` | integer | `3` | Hospitals per category, 1 to 10. |
| `overrides` | object or null | null | `{section: {keyword: value}}`; the urban section's by tool. |

**Radius limits.** It must be under 4,500 m, the most `prepare_area` stages. With `urban` asked for it must also be under about 4,035 m: `populated_areas` reads lot lines at 1 m, coarsening to no worse than 2 m to stay within 4,096 pixels a side, so it refuses a circle over about 8 km across. Both are checked before anything is staged. A radius under 50 m is warned of: it holds a lot or two, not a neighbourhood.

### Overrides

```json
{
  "latitude": 37.5072,
  "longitude": -122.2605,
  "radius": 0.25,
  "radius_unit": "mi",
  "target_acres": 6,
  "overrides": {
    "urban": {
      "populated_areas": { "max_distance_m": 300 },
      "urban_assignments": { "max_distance_m": 300 }
    },
    "parking": { "max_distance_m": 600 },
    "export": { "label_prefix": "T" }
  }
}
```

Rules specific to this scenario:

- **The urban section's overrides are by tool**, `{"urban": {"populated_areas": {...}, "urban_assignments": {...}}}`, because both take `max_distance_m` and `marker_color`. A flat mapping is refused with the shape it needs.
- **`max_distance_m` can only narrow the search.** One past the radius, or null, adds at most the blocks straddling the circle's edge, and a section warning says so. To search wider, pass a larger radius.
- **Block rules go to `populated_areas` only**: `limit`, `pixel_m`, `max_parcel_area_m2`, `min_building_m2`, `large_parcel_min_cover`, `bridge_m`, `min_parcels`. `urban_assignments` draws its own blocks by the default rules, so a block rule never changes the assignments. A block rule, or a `max_distance_m` given to only one tool, makes the blocks counted differ from the blocks grouped, and a section warning says so.
- **Set by the scenario:** `target_acres`, `resource_type` and `building_markers` (also the export's `resource_type` and `include_markers`), the export's `set_id` and `candidate_ids`, and `limit` and `per_category` (use `parking_limit` and `medical_per_category`).
- **Refused before any work:** a block rule out of range, a marker colour CalTopo cannot read (null included), a `target_acres` not above zero, a `building_markers` that is not true or false, an export `label_prefix` that is not 1 to 6 letters or digits.

Everything else follows [[Scenario conventions|Scenario-conventions]].

## Output

| Field | Meaning |
|---|---|
| `status` | `ok`, `partial` or `failed`. Skipped sections and `export` count neither way. An urban section that kept its blocks counts as `partial`. |
| `place_last_seen` | `{latitude, longitude}`. |
| `radius_m` | The search radius in metres, converted once. |
| `summary` | `urban`, `parking`, `medical` blocks; null for a section that did not answer. |
| `sections` | `urban`, `parking`, `medical`, `export`. |
| `staging` | One record, `search`: `status`, `error`, `handle`, `radius_m`, `resolution_m`, `dem_resolution_m`, `staged`, `osm_available`, `warnings`, and the `prepare_area` call as `detail_call`. |
| `handles` | `{"search": <handle>}`, null when it could not be staged. |
| `exports` | The files written, the draft assignments first. |
| `warnings` | The call's own: a radius under 50 m, unused overrides, the export's. |
| `note` | The no-verdict note, to show beside any answer. |

### Drill down

| To get | Use |
|---|---|
| One assignment's polygon, block names and house markers | `get_candidate(handles.search, "<assignment id>")` |
| Every block with its id and name | `sections.urban.blocks.detail_call` (`populated_areas`) |
| All assignments with geometry | `sections.urban.detail_call` (`urban_assignments`) |
| Every parking site with its outline | `sections.parking.detail_call` |
| The full hospital answer | `sections.medical.detail_call`, or show `sections.medical.table` |
| Drafts of chosen assignments only | `caltopo_export(handles.search, set_id, candidate_ids=[...])` |
| How an assignment's edges follow streets | `describe_boundary(handles.search, {"candidate": "<assignment id>"})` |

## Export files

Both files are written beside the `search` ground, each with its features in one CalTopo Folder.

| File | Holds |
|---|---|
| `exports/<urban set_id>.geojson` (`sections.export.path`) | Each assignment as a DRAFT assignment of `resource_type`, labelled `U01 <main street> +N` onward (a multi-part assignment becomes `U05a`, `U05b`), the search circle as a Shape, its centre as a Marker, and the house markers when `building_markers` is true. |
| `exports/urban_search.geojson` (`markers_path`) | The place last seen as a blue dot, each parking site as a grey dot, each hospital as a red first-aid cross. |

Every description carries its facts and what was not checked there. A `resource_type` the corpus has no median for is drafted as written, and the export section warns, since CalTopo would show the typo.

- A later call on the same ground replaces both files. A call with `export` asked for that writes no markers file leaves the earlier `urban_search.geojson` in place, and a top-level warning names it as an earlier call's.
- `markers_path` is null, with no warning, when parking and medical found nothing or were left out.
- With `urban` left out or failed there are no drafts; the markers file is still written.
- An export failure is a warning, never a failed section.

## Limits

- **No verdict.** An assignment's order is distance, not priority. Sizes follow the streets, so an arterial-bound pocket stays small. Check every draft before issuing it.
- **Three public layers.** Blocks come from CalTopo lot lines and building footprints, and OpenStreetMap streets. A house CalTopo has not drawn leaves its lot reading vacant; a missing lot line joins two lots. Gates, fences, dogs, yards and building interiors are not seen.
- **A corner lot can land on the street its address is not on.** A lot belongs to the named street it has the most edge along.
- **WMS token required.** Without it the urban section fails with `populated_areas`' reason; parking and the hospitals still answer.
- **No OpenStreetMap.** Lots are grouped by adjacency alone, streets are unnamed and arterials unknown. Parking `count` and `total_before_limit` are null: unknown, not none.
- **Parking knows nothing of gates, hours or the road in.**
- **Hospitals** are as HIFLD last validated them; confirm with the receiving facility.
- **Cost.** A wider read takes longer: since 0.40.0, about 14 to 32 s for the blocks and assignments over half a mile in the towns it was measured in. The hospital lookup takes 35 to 45 seconds. Staging a quarter mile took about 45 seconds on new ground (measured 2026-10-22), and longer when OpenStreetMap cannot be reached (it retries first). The same blocks and assignments on staged ground are read back rather than drawn again (`reused`).

## Python use

```python
from sar_geo_mcp.config import CaltopoConfig
from sar_geo_mcp.context import ServerContext
from sar_geo_mcp.scenarios.urban_search import plan_urban_search

ctx = ServerContext.build(CaltopoConfig.from_env())
answer = plan_urban_search(ctx, latitude=37.5072, longitude=-122.2605,
                           radius=0.25, radius_unit="mi", target_acres=6.0)
for row in answer["sections"]["urban"].get("assignments", []):
    print(row["id"], row["name"], row["area_acres"])
```

## See also

[[Scenario conventions|Scenario-conventions]] · [[Urban search blocks|Urban-search-blocks]] · [[Parking]] · [[Medical facilities|Medical-facilities]] · [[Candidates and norms|Candidates-and-norms]] · [[Staging]] · [[plan_initial_response|Plan-initial-response]]
