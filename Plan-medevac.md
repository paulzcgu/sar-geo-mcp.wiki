`plan_medevac` answers the three questions a medevac turns on, for a patient at a point - a subject found, or a searcher hurt: where can a helicopter put down nearby, what is the way out on the ground, and which hospitals are nearest. One call runs `lz_candidates`, `egress_routes` (once per mode) and `nearest_medical_facilities` from the patient and returns their facts, one section each. It stages its own ground with no credentials, and needs the network for hospitals and landing-zone imagery. It gives no verdict: it chooses no landing zone, exit or hospital.

Module: `src/sar_geo_mcp/scenarios/medevac.py`. Shared rules: [[Scenario conventions|Scenario-conventions]].

## At a glance

| Question | Section | Feature tool | Page |
|---|---|---|---|
| Where can a helicopter put down near the patient? | `lz` | `lz_candidates` | [[Landing zones|Landing-zones]] |
| What is the way out on the ground, by litter and on foot? | `egress` | `egress_routes`, once per mode | [[Egress]] |
| Which hospital, trauma center and pediatric trauma center is nearest by road? | `medical` | `nearest_medical_facilities` | [[Medical facilities|Medical-facilities]] |

Use it when a subject is found or a searcher is hurt. It replaces two `prepare_area` calls and up to four feature calls.

| | |
|---|---|
| Needs | The patient's latitude and longitude. A CalTopo WMS token for landing zones (see Limits). Network access. |
| Writes | One GeoJSON file, `exports/medevac.geojson`. Nothing is sent to CalTopo. |
| Decides | Nothing. The pilot picks the landing zone, the team leader the exit, the receiving facility and local EMS policy the hospital. |

## Sections

### lz - landing zones

- **Calls** `lz_candidates(handle, center_latitude, center_longitude, limit=lz_limit, whole_ground=true)`.
- **Ground** `lz`: `lz_radius_m` (default 1,000 m) round the patient at `resolution_m=2.0`. With the 1,000 m planning buffer that is 4,000 m a side, 2,000 pixels.
- **Whole ground.** `plan_medevac` grades every staged cell, the buffer included, so landing zones are found out to 2,000 m by default. Pass `{"lz": {"whole_ground": false}}` to keep to the circle.
- **Section facts:** `handle`, `candidates` nearest first (each `id`, `grade`, `touchdown` Point, `clear_diameter_m`, `slope_mean_deg`, `slope_max_deg`, `canopy_fraction`, `distance_m`, `bearing_deg`, `powerline`, `road`, `parking_lot`, `chips`, `chip_path`, `warnings`), `grades` (counted before the limit), `total_before_limit`, `truncated_to`, `resolution_m`, and `checks` (structures, trees, water sources, power-line kinds, road class: what was and was not checked). The patch outline is left out.
- **Summary:** `nearest_any`, `nearest_preferred` (each `id`, `grade`, `distance_m`, `bearing_deg`, `clear_diameter_m`), `preferred_beyond_limit` and `preferred_detail_call`.

`powerline`, `road` and `parking_lot` are each a fact, null, or `"unknown"`, as on [[Landing zones|Landing-zones]]: null is "nothing mapped that close", never "nothing there". Show each chip's `attribution` beside it.

`lz_candidates` orders by distance before grade, so the nearest few zones are often minimal or marginal. When the limit leaves every preferred zone out, `nearest_preferred` is null, `preferred_beyond_limit` counts the preferred zones beyond the limit, and `preferred_detail_call` is the `lz_candidates` call (with `limit: 0`) that lists them all. That call cuts an imagery chip for every zone, so it costs more. A null `nearest_preferred` with `preferred_beyond_limit` 0 means no preferred zone on the ground at all.

### egress - the way out

- **Calls** `egress_routes(handle, center_latitude, center_longitude, mode=...)` once for each mode in `egress_modes` (default `carry_out`, then `walk_out`).
- **Ground** `egress`: `egress_radius_m` (default 3,000 m) at `resolution_m=10.0`. With the buffer that is 8,000 m a side, 800 cells.
- **Section facts:** `handle`, and `modes`: per mode its own `status`, `error`, `detail_call`, `trail_beyond`, `recentred`, and `exits`, 2WD first.
- **Each reachable exit:** `kind`, `minutes`, `distance_m`, `gain_m`, `loss_m`, `exit_point`, `road_name`, `road_access`, `gate_on_road`, `parking_lot`, `gates_crossed` (a count), `off_trail_m`, `on_trail_share`, `off_trail_after_joining_m`, `steep_pitch_m`, `litter_start`, `warnings`. An unreachable exit has `reachable: false` and the feature's `reason`. Route lines are left out.
- **Summary:** per mode, the quickest reachable exit: `kind`, `minutes`, `distance_m`, `off_trail_m`, `litter_start` (only when set), and its vehicle end - `road_name`, `road_access`, `gate_on_road`, `parking_lot`. The string `"none reachable"` when the mode answered and neither exit could be reached; null when that mode failed and another answered.

What the exit fields mean:

| Field | Meaning |
|---|---|
| `road_name` | Null when the exit lies on no named road, as an exit in a lot may. |
| `road_access` | The road's OpenStreetMap access, such as `"private"`. Null when untagged or unknown - never "public". |
| `gate_on_road` | True when a gate stands on the exit's road itself. Null - never false - on ground too old to say. |
| `parking_lot` | `{id, off}` for a lot at the exit, `off` the road it opens onto. Null, or `"unknown"` on ground too old to say. |
| `gates_crossed` | How many gates the route crosses. On ground that predates gates it is 0, and a warning says gates are unknown. The summary leaves it out for that reason. |
| `off_trail_m`, `on_trail_share` | How much of the route is off any mapped way. Once on a trail a route stays on the trails, so this is mostly the way from the patient to the first trail. |
| `off_trail_after_joining_m` | The part of that after joining a trail. |
| `steep_pitch_m` | For a carry: metres of trail steeper than the litter's limit, which the team belays rather than leave the trail. |
| `litter_start` | Null, or - when the patient's own spot is too steep to carry off - where the carry starts instead, with its distance, bearing and drop from the patient. Getting there needs a rope evacuation, which no minutes count. |

**A trail that runs off the exit ground is followed.** When a mode's answer says its trail runs off the ground while no exit is reached without leaving a trail, the exit ground is staged once more at the same radius and resolution, re-centred along the trail (the patient kept 500 m inside). It is recorded as `staging.egress_recentred`, and each such mode is asked again there. The second answer is kept when its best exit leaves a trail for less; the mode's `recentred` then gives `{handle, center, because}`, its `detail_call` names the new handle, and a warning says so. Otherwise the first answer stands, with a warning saying why. This happens once only. The section's `handle` stays the first ground's.

The section is `failed` when any mode failed. The modes that answered stay, and the overall status reads `partial`. A section warning that not every mode gave is prefixed with the names of the modes that gave it.

### medical - hospitals

- **Calls** `nearest_medical_facilities(latitude, longitude, per_category=medical_per_category)`.
- **Ground:** none. It asks HIFLD, OSRM and OpenStreetMap over the network.
- **Section facts:** `in_us` (false outside the US, null when that could not be checked), `road_start` (where the road time begins), `categories` (`medical_center`, `trauma_center`, `pediatric_trauma_center`, each up to `medical_per_category` hospitals with `rank`, `name`, `trauma`, `helipad`, `road_minutes`, `air_minutes`, `road_distance_m`, `phone`, `latitude`, `longitude`), and `table` (the feature's Markdown table, to show as it is).
- **Summary:** `nearest_trauma_center` - `name`, `trauma`, `helipad`, `road_minutes`, `air_minutes` and `ranked_by`. Null when none was found.

Hospitals are ranked by road time. A hospital with no road time (the router could not be reached, or found no road) comes after every routed one, by straight-line distance, and a warning says so. `ranked_by` is `"straight_line"` when the nearest trauma center has no road time, so it is the nearest as the crow flies, which may not be the quickest by road.

## Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `latitude` | number | required | The patient, WGS84. |
| `longitude` | number | required | The patient, WGS84. |
| `map_id` | string | `""` | Optional map context, passed to `prepare_area`. |
| `public` | boolean | `true` | Read the map by the public path. `false` reads it through the server's CalTopo account. |
| `include` | list of `lz`, `egress`, `medical`, or null | null (all three) | Sections to run. A section left out is `skipped` and stages nothing. |
| `lz_radius_m` | number | `1000.0` | Radius of the landing-zone ground. Under 4,500 m. |
| `egress_radius_m` | number | `3000.0` | Radius of the exit ground. Under 4,500 m. |
| `egress_modes` | list of `carry_out`, `walk_out` | `["carry_out", "walk_out"]` | One `egress_routes` call per mode. Must not be empty while egress is asked for. |
| `lz_limit` | integer | `5` | Landing zones listed, nearest first; 0 for every one. |
| `medical_per_category` | integer | `3` | Hospitals per category, 1 to 10. |
| `overrides` | object or null | null | `{section: {keyword: value}}` for the feature behind a section. |

Both radii are checked exactly as `prepare_area` checks them, before anything is staged. So is every other argument, whether or not its section runs.

### Overrides

```json
{
  "latitude": 37.4244,
  "longitude": -122.3151,
  "include": ["lz", "medical"],
  "overrides": {
    "lz": { "max_slope_deg": 6 },
    "medical": { "search_radius_km": 200 }
  }
}
```

The override reaches the section's `detail_call` too, so the drill-down repeats the same grading. Rules specific to this scenario:

- `plan_medevac` sets `limit`, `mode` and `per_category` itself: use `lz_limit`, `egress_modes` and `medical_per_category`.
- An egress override of `on_way_factor`, `off_way_factor` or `max_grade` needs exactly one mode in `egress_modes`. Each has a different default per mode (the litter's 40 % grade limit, none on foot), so one value for both is refused. `max_grade` is a fraction: 0.4 is a 40 % grade.
- `whole_ground` may be overridden for `lz` (default true here).

Everything else follows [[Scenario conventions|Scenario-conventions]]: unknown sections and keywords are refused, values are read as the feature's schema reads them, and `"nan"` or `"inf"` is refused.

## Output

| Field | Meaning |
|---|---|
| `status` | `ok`, `partial` or `failed` (see [[Scenario conventions|Scenario-conventions]]). An egress section with one mode answered counts as something to show. |
| `patient` | `{latitude, longitude}`: the point the call was made for. |
| `summary` | One block per section asked for (`lz`, `egress`, `medical`), null when that section did not answer. |
| `sections` | `lz`, `egress`, `medical`, as above. Each has `status`, `error`, `warnings`, `ground` (for `lz` and `egress`) and `detail_call`. |
| `staging` | One record per ground (`lz`, `egress`, and `egress_recentred` when used): `status`, `error`, `handle`, `radius_m`, `resolution_m`, `dem_resolution_m`, `staged` (false when already on disk), `osm_available`, `warnings`, and the `prepare_area` call as `detail_call`. |
| `handles` | Ground name to handle (null when it could not be staged). |
| `exports` | The path of the GeoJSON file written, or empty. |
| `warnings` | The call's own: unused overrides, why no export was written, an earlier call's file left in place. |
| `note` | The no-verdict note, to show beside any answer. |

### Drill down

| To get | Use |
|---|---|
| Every landing zone, patch outlines included | `summary.lz.preferred_detail_call`, or `sections.lz.detail_call` with `limit: 0` |
| One mode's route lines | `sections.egress.modes.<mode>.detail_call` |
| The full hospital answer | `sections.medical.detail_call`, or show `sections.medical.table` as it is |
| Can a team work the touchdown? | `site_facts(handles.lz, ...)` with a small polygon round `touchdown` (see [[Ground facts|Ground-facts]]) |
| Exits with other factors, or how far the patient could have walked | `egress_routes` or `travel_time_rings` on `handles.egress` (it is at 10 m) |

## Export files

One file, `exports/medevac.geojson`, written beside the landing-zone ground (or beside the exit ground when that is the only one staged). Its features sit in one CalTopo Folder, `SAR Geo Medevac <date time>`. It holds:

- the patient, as a blue dot;
- each landing zone listed, as a Marker at its touchdown: green preferred, yellow minimal, orange marginal;
- each reachable exit's route, as a line: purple carry-out, blue walk-out;
- each hospital, as the medical tool's red first-aid cross.

Each marker's description carries its facts and what was not checked there. Each route line says how many metres of it are off any mapped way, and where the vehicle meets the team: the exit road (an unnamed one by its kind), or the lot and the road it opens onto; the road's access as OpenStreetMap tags it, or that it is untagged; and its gates - those crossed, a gate on the exit's stretch of road or none mapped there, and what was not checked. Where the ground cannot say, the line says unknown rather than leave it out. A carry that starts away from the patient says where, and that it needs a rope evacuation to get there.

An exit at the patient itself has no line. What its line would say goes on the patient's marker, which also says how the hospitals were ranked and where the hospital road times start when that is over 200 m away.

- A later call on the same ground replaces the file. A call that writes none leaves the earlier one in place, and a top-level warning names it as an earlier call's.
- With medical alone, no ground is staged, `exports` is empty, and a warning says why.
- A file that cannot be written is a warning, never a failed section.
- Under the Claude Desktop extension, `save_export` copies the file to your Documents folder ([[Setup and files|Setup-and-files]]).

Import it in CalTopo with Import, then choose the file.

## Limits

- **No verdict.** Landing zones are a filter on elevation and imagery rasters, not a site survey: the pilot decides. Exits are walked over a model: the team leader decides. Hospitals are as HIFLD last validated them, with diversion unknown: confirm with the receiving facility and follow local EMS destination policy.
- **Nearest first, not best first.** Landing zones are ordered by distance before grade; read `preferred_beyond_limit`.
- **Exits are walked over a model.** It does not see fences, private land or trails OpenStreetMap lacks. A carry-out does not see brush or water. Read the minutes to compare two exits, not as an arrival time.
- **Old ground.** `gate_on_road` is null, never false, on ground too old to say; `gates_crossed` is 0 there, with a warning.
- **Road time starts at the nearest road the router knows** (`road_start`). The walk or carry to it is not counted.
- **US only.** Outside the US, `in_us` is false and the categories are empty.
- **Landing zones need a WMS token.** Without the server's CalTopo WMS token, the `lz` section is refused for want of the canopy panel, unless the ground already carries one. The exits and hospitals still answer.
- **Cost on new ground.** Measured on 2026-10-22: three and a half to five minutes for a first call (one to two minutes to stage each ground, up to one more for the landing-zone imagery, under one for the hospitals). About a minute when both grounds are on disk, most of it the hospital lookup. A re-centred exit ground adds a minute or two on new ground.
- **One failure stays in its section.** A hospital lookup with no network still leaves the landing zones and exits. A ground that cannot be staged fails only the sections on it.

## Python use

```python
from sar_geo_mcp.config import CaltopoConfig
from sar_geo_mcp.context import ServerContext
from sar_geo_mcp.scenarios.medevac import plan_medevac

ctx = ServerContext.build(CaltopoConfig.from_env())
answer = plan_medevac(ctx, latitude=37.4244, longitude=-122.3151,
                      egress_modes=["walk_out"], lz_limit=3)
print(answer["status"], answer["summary"]["egress"])
```

A direct call returns exactly what an MCP caller gets. Pass the declared types: `egress_modes` is a list, not a string.

## See also

[[Scenario conventions|Scenario-conventions]] · [[Landing zones|Landing-zones]] · [[Egress]] · [[Medical facilities|Medical-facilities]] · [[Staging]] · [[plan_initial_response|Plan-initial-response]]
