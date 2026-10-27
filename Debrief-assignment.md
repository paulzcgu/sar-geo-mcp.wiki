`debrief_assignment` answers what a planner asks when a team comes back from an assignment: what the ground was, how much of it their GPS tracks covered and where the gaps are, and which terrain features to ask them about. One call stages the CalTopo assignment with `prepare_terrain`, then runs `terrain_metrics`, `coverage_for` with the team's tracks, and `identify_features`, and returns their facts one section each. It needs the map, and public services on new ground. It writes no file. It gives no verdict: it judges neither the search nor the team, and coverage is geometry, not a probability of detection.

Module: `src/sar_geo_mcp/scenarios/debrief.py`. Shared rules: [[Scenario conventions|Scenario-conventions]].

## At a glance

| Question | Section | Tool | Page |
|---|---|---|---|
| What was the ground: size, relief, slope, vegetation, drainages, ways in? | `metrics` | `terrain_metrics` | [[Ground facts|Ground-facts]] |
| How much did the team's GPS tracks cover, and where are the gaps? | `coverage` | `coverage_for` | [[Search coverage|Search-coverage]] |
| Which steep bands, drainages and cliff bands should we ask them about? | `features` | `identify_features` | [[Ground facts|Ground-facts]] |

| | |
|---|---|
| Situation | A team has returned from an assignment; the planner debriefs them. |
| One call replaces | `prepare_terrain`, `terrain_metrics`, `coverage_for`, `identify_features`. |
| Needs | `map_id`, the assignment `label`, and the team's `track_names` on the same map. |
| Writes | Nothing. `exports` is always empty: the assignment and tracks are already on the map. |
| Decides | Nothing. Which gaps to search again, by whom and how, is the planner's call. |

There is no medical section: a debrief is about ground already searched. Use [[plan_medevac|Plan-medevac]] or `nearest_medical_facilities` for where a patient would go.

## Sections

One ground is staged, `assignment`: the assignment plus 200 m round it, at `prepare_terrain`'s fixed 1,024-pixel raster, with elevation, vegetation and roads from public services. When the ground on disk is already the assignment as it now stands, staging costs one map read; a moved boundary is staged afresh.

The sections run in order - metrics first, because coverage of an area reads the sweep width the metrics save.

### metrics - what the ground is

- **Calls** `terrain_metrics(handle)`.
- **Section facts:** `area_m2`, `dem_resolution_m`; `elevation` (min, max, relief); `slope` (mean, 90th percentile and max degrees, share of ground in each band); `aspect` (dominant direction, share facing each way); `landform` (share of ridge, valley, bench and slope, and the number of cliff bands); `hydrology` (`drainage_count`, `upstream_truncated`, and each drainage ranked by contributing area: length inside the assignment and in full, contributing area, bank-top depth, sidewall slope, transect count); `vegetation` (LANDFIRE lifeform shares, the dominant one, the commonest types); `traverse` (walking rate before and after vegetation, `effective_sweep_width_m`, hours for one pass); `access` (OpenStreetMap routes counted by type, their names, and `ingress_count`); `shapes` (how many shapes of each feature kind the metrics identified).
- **Summary:** `area_m2`, `relief_m`, `slope_mean_deg`, `slope_p90_deg`, `dominant_lifeform`, `density_class`, `effective_sweep_width_m`, `sweep_time_hours_per_pass`, `drainages`, `cliff_bands`, `ingress_points`.

Notes:

- `upstream_truncated` is true when a drainage enters through the edge of the staged ground, so contributing areas are understated.
- Ground `prepare_terrain` stages has no vegetation panel. So canopy fraction and `density_class` are null, a warning says density is unknown, and the sweep width assumes moderate density.
- `ingress_count` (and the summary's `ingress_points`) is null when the ground has no OpenStreetMap - never "no routes".
- The section also saves the metrics beside the ground. Coverage, `slope_stats` and `elevation_profile` read them.

### coverage - tracks and gaps

- **Calls** `coverage_for(handle, track_names=track_names)`.
- **Section facts:** `assignment_kind` (`area` or `line`), `teams` (the names given), `tracks` (each selected track's name, length inside the assignment and in all, share inside, and when it entered and left - null without GPS timestamps), `effective_sweep_width_m`, `covered_fraction`, `effort_coverage`, `zone_area_m2` or `line_length_m`, `time_entered`, `time_exited`, `time_searching_hours`, `gaps`, `gap_count`, `gap_area_m2`, `gap_length_m` and `closed_gaps`.
- **Each gap**, largest first: `id`, `area_m2` (an area's; null for a line) or `length_m` (a line's), `unsearched_shapes` (an area's only), `point` (a WGS84 Point inside the gap, or on it for a line), and `dominant_vegetation` and `mean_slope_deg`, which are null today.
- **Summary:** `assignment_kind`, `covered_fraction`, `effort_coverage`, `tracks` (a count), `gaps` (a count), `gap_area_m2`, `gap_length_m`, `largest_gap` (`id`, `area_m2`, `length_m`, `point`; null with no gap), `time_searching_hours`.

What the numbers mean:

| Field | Meaning |
|---|---|
| `covered_fraction` | The share of the area, or of the line's length, within half a sweep width of a track. Not a probability of detection. |
| `effort_coverage` | Track length inside times sweep width, over the area: the Koopman coverage. Null for a line. |
| `effective_sweep_width_m` | An area's comes from the metrics. A line's is its corridor width. |
| `unsearched_shapes` | Terrain shapes with at least a tenth of their own extent inside the gap: each `id`, `kind` and that fraction. Never "the gap contains it". They can be of any kind the metrics count in `shapes`, ridges and routes included, and `slope_stats` takes their ids. |
| `closed_gaps` | Slivers between sweep lanes (or short stretches of a line) folded into covered ground as GPS noise, with their count and total. Not gaps, not unsearched. |

Gaps under 500 m2 (an area) or 25 m (a line) are not reported. `gap_count`, `gap_area_m2` and `gap_length_m` are 0 when no gap was found, and null for the measure the assignment lacks. A track mostly outside the assignment is warned of, never dropped.

**Tracks are chosen by name.** A team number such as `"101"` finds the lines named for that team. A line whose name only loosely reads as the team's - a drone flight, a probability ring - is used only when nothing is plainly named for it, and a coverage warning names it. One reaching the assignment that is set aside beside a plainly named track is named in a warning too. A name with no number in it, such as a call sign, finds only lines where it stands as a word of its own, and a warning names the lines it alone found. The assignment's own label, passed by mistake, would find every team's lines on it.

**Coverage needs the sweep width.** An area's sweep width comes from the metrics:

| Situation | Area assignment | Line assignment |
|---|---|---|
| Metrics ran and answered | Runs on that width. | Runs on the width saved. |
| Metrics section failed | Does not run; its error names the metrics failure. | Runs on the width saved before, or the 10 m default corridor, with a warning. |
| Metrics left out, width saved by an earlier call | Runs on the saved width. | Runs on the saved width. |
| Metrics left out, none saved | Does not run; its error says to add `"metrics"` to `include`. | Runs on the 10 m default corridor, with a warning. |

A re-staging discards saved metrics.

### features - what to ask the team about

- **Calls** `identify_features(handle, kinds=kinds)`.
- **Section facts:** `kinds`: per kind `count`, `ids` (the same ids the metrics' shapes carry, which gaps cite and `slope_stats` takes), `summary` (the kind's own single facts, such as whether drainages are cut by the edge of the staged ground, or the tallest cliff pitch's drop), and `warnings`. Shapes are left out.
- **Summary:** the count of each kind, null for a kind whose input is missing.

`kinds` defaults to `steep_band`, `drainage` and `cliff_band`: the ground that slowed or stopped the team, and the channels a subject follows and a team crosses. Any kind `list_feature_kinds` describes can be named. Left out by default:

| Kind | Why it is not a default |
|---|---|
| `clearing` | Read off a vegetation panel, which ground `prepare_terrain` stages has not got, so it comes back unknown with a warning. |
| `route`, `ingress` | The metrics already count routes by type and the ways in. |
| `ridge` | The metrics already count ridges in `shapes`, and a gap cites their ids; listing them costs a second flow-routing pass. |
| `cliff_pitch` | The drop you could rig on: a rope-rescue question. |

A count is null - never 0 - when an input the kind reads is missing (a clearing with no vegetation panel, a route or way in with no OpenStreetMap). Empty shapes on good input are a real 0. The section's warnings are the kinds', each once, prefixed with the kinds that gave it unless every kind did.

## Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `map_id` | string | required | The CalTopo map id, such as `ABC1234`. Must not be blank. |
| `label` | string | required | The assignment as CalTopo shows it or as a person says it. Must not be blank. |
| `track_names` | list of strings | required | The team's GPS tracks on the same map, as `coverage_for` takes them. Must not be empty while coverage is asked for. |
| `public` | boolean | `true` | Read the map without credentials. `false` reads it through the server's CalTopo account, for a private map. |
| `kinds` | list of `steep_band`, `clearing`, `drainage`, `cliff_band`, `route`, `ingress`, `ridge`, `cliff_pitch` | `["steep_band", "drainage", "cliff_band"]` | Feature kinds for the `features` section. Must not be empty while features is asked for. |
| `include` | list of `metrics`, `coverage`, `features`, or null | null (all three) | Sections to run. |
| `overrides` | object or null | null | Accepted for the shared shape; see below. |

A label is matched as a person says it: exactly first, then without a bracketed team number, then by prefix. So `A`, `a`, `A (101)`, `a-101` and `A101` can all find an assignment labelled `A (101)`, and an exact label always wins over one that merely starts the same way. A label that could be several fails every section, naming them; when the map gives several assignments the same label, the error lists their CalTopo ids, which can be passed as `label` instead.

### Overrides

`overrides` has the same shape as in the other scenarios, but today none of the three tools takes a keyword the scenario does not set itself (the handle, `track_names`, `kinds`). So every keyword is refused, saying there is nothing to override:

```json
{ "map_id": "ABC1234", "label": "A1", "track_names": ["101"],
  "overrides": { "coverage": { "track_names": ["102"] } } }
```

This is refused: `debrief_assignment` sets `track_names` from its own argument; pass that instead. Also refused before the map is read: a section the tool does not have, a value that is not a mapping, a blank `map_id` or `label`, an unknown or empty `include`, `track_names` that is not a list of names, and an unknown feature kind.

## Output

| Field | Meaning |
|---|---|
| `status` | `ok`, `partial` or `failed`. Skipped sections count neither way. |
| `assignment` | `{map_id, label}`: what the call was made for. |
| `summary` | `metrics`, `coverage`, `features` blocks; null for a section that did not answer. |
| `sections` | `metrics`, `coverage`, `features`. Each asked for has `ground` (`"assignment"`), and once answered its `handle`, compact facts and `detail_call`. |
| `staging` | One record, `assignment`: `status`, `error`, `handle`, `map_id`, `label`, `staged` (false when the ground on disk was already current), `reason`, the boundary `fingerprint`, `warnings`, and the `prepare_terrain` call as `detail_call`. |
| `handles` | `{"assignment": <handle>}`, null when it could not be staged. |
| `staleness` | The latest section's boundary check (null when no section answered). |
| `exports` | Always empty. |
| `warnings` | The call's own: unused overrides, and the boundary warnings `staleness` describes. |
| `note` | The no-verdict note, to show beside any answer. |

### staleness

Each section re-checks the boundary against the live map. The answer gives the latest check once, at the top level. Every section stands on the same staged ground, so what it says holds for all of them:

- `current` false: the boundary moved after staging. A warning says every section that answered describes the OLD polygon. Call again, and `prepare_terrain` re-stages it.
- `checked` false: the boundary could not be checked at all - a different fact from checked and current. A warning says so. Coverage cannot read the tracks then, and fails.
- A move an earlier check found is warned of too. When the latest check found the boundary as staged again, the warning says it may be being edited.

### Drill down

| To get | Use |
|---|---|
| The full metrics, every drainage measured | `sections.metrics.detail_call` (`terrain_metrics`) |
| Gap outlines and all gap facts | `sections.coverage.detail_call` (`coverage_for`). Outlines are in Web Mercator (EPSG:3857) metres, not GeoJSON a map takes as it stands; the gap `point` here is WGS84. |
| Every shape with geometry | `sections.features.detail_call` (`identify_features`) |
| The slope inside one shape a gap cites | `slope_stats(handles.assignment, "<shape id>")` |
| How steep a drainage channel is | `elevation_profile(handles.assignment, "<drainage id>")` |
| The assignment's outline | `get_assignment(map_id, label)` |

## Export files

None. A debrief draws nothing new for CalTopo - the assignment and the tracks are already on the map - so `exports` is always empty.

## Limits

- **No verdict.** It judges neither the search nor the team.
- **Coverage is geometry.** It is ground within half a modelled sweep width of a GPS track: where the receiver was, not where eyes went. Set `covered_fraction` beside the searchers' own account of what they saw.
- **Sweep width is a table** by lifeform and density, not a detection experiment. With no vegetation panel, density is unknown and the width assumes moderate density.
- **Tracks are chosen by name.** A mislabelled line counts, or a team's real track is missed. Check `tracks` and the coverage warnings.
- **Small gaps are not reported.** `dominant_vegetation` and `mean_slope_deg` of a gap are null today.
- **Raster resolution.** The terrain is read off a 1,024-pixel elevation raster; a feature smaller than it resolves is not there.
- **Unknown is null.** `ingress_points` and a kind's count are null, never 0, when their input is missing.
- **An assignment that cannot be staged** (map not readable, a label naming none or several) fails every section asked for, with that reason. Nothing is raised.
- **Cost.** First staging time on new ground was not measured for this tool: allow minutes, not seconds. On ground already staged, the computing took under 3 seconds for all three sections (measured 2026-10-22 on a cached assignment of about 110 acres); add one map read for staging and one per section.

## Python use

```python
from sar_geo_mcp.config import CaltopoConfig
from sar_geo_mcp.context import ServerContext
from sar_geo_mcp.scenarios.debrief import debrief_assignment

ctx = ServerContext.build(CaltopoConfig.from_env())
answer = debrief_assignment(ctx, map_id="ABC1234", label="A1", track_names=["101"])
print(answer["summary"]["coverage"], answer["staleness"])
```

## See also

[[Scenario conventions|Scenario-conventions]] · [[Ground facts|Ground-facts]] · [[Search coverage|Search-coverage]] · [[Staging]] · [[CalTopo map reads|CalTopo-map-reads]] · [[plan_urban_search|Plan-urban-search]]
