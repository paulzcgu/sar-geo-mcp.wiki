`coverage_for` turns the GPS tracks on a CalTopo map into coverage of one staged assignment: the share of it swept, the Koopman effort number, the time window, and every gap with the terrain shapes it leaves unsearched. It needs a handle from `prepare_terrain` (one assignment), and for an area assignment `terrain_metrics` called on that handle first, because the sweep width comes from it. It gives no verdict: `effort_coverage` sits beside a searcher's own probability of detection, never in place of it.

## At a glance

| Tool | Question it answers | Needs |
|---|---|---|
| `coverage_for` | What did these tracks cover in this assignment, and what did they leave? | assignment handle from `prepare_terrain`, track names, saved `terrain_metrics` (area assignments) |

The scenario [[debrief_assignment|Debrief-assignment]] runs staging, `terrain_metrics`, this tool and `identify_features` in one call, and fails its coverage section with a clear reason when the metrics it needs are missing.

## How it works

Feature wrapper: `src/sar_geo_mcp/features/coverage.py`. Domain: `src/sar_geo_mcp/coverage/` (`metrics.py`, `tracks.py`, `teams.py`, `swath.py`, `corridor.py`).

1. **One map read.** The handle is revalidated against the map, and the tracks come from that same map state. When the boundary could not be checked, the tracks could not be read either, and the tool raises `cannot read the map's tracks: ...` rather than compute without them.
2. **Select tracks by name, then by ground.** Each entry in `track_names` selects the lines whose names match it; only a line that enters the assignment (or, for an area, half a sweep width beyond its edge) counts.
3. **Rate each name match** (`coverage/teams.py`).
   - **Strong:** the team digits match and nothing in the title argues against them (`DE-101-Doe`, `101 XY`, `T101`).
   - **Weak:** a unit or ordinal follows the digits (`50% (1.2mi)`, `15th`), or the title holds a word like FLIGHT, DRONE or AIRDATA.
   - Strong matches win. When only weak ones exist they are used and a warning names them; a weak line set aside beside a strong one is named too, when it reaches the assignment.
4. **A name with no digits** (a call sign, a surname, or by slip an assignment's letters) matches as a whole word only: `Echo` finds `101 Echo` and `Echo-3`, never `Echoes`. Because such a word, an assignment's letters above all, can select every team's lines on it, a warning names every line such a name alone chose.
5. **Area assignment.** Burn each track into a grid at the sweep width from `terrain_metrics`. The grid is 2 m, finer (down to 0.5 m) when the sweep width is under 6 m.
6. **Close GPS-noise slivers** between adjacent sweep lanes, record each one in `closed_gaps`, then measure `covered_fraction` and the gaps.
7. **Effort.** `effort_coverage` is Koopman C = (track length inside the zone x sweep width) / zone area. Closing slivers does not change it.
8. **Line assignment.** Measure coverage along a corridor whose full width is the terrain sweep width. With no saved metrics it is a 10 m default, with a warning. Gaps shorter than 25 m are not gaps; `effort_coverage` and `zone_area_m2` are null.
9. **Attribute gaps.** For each gap, list the terrain shapes saved by `terrain_metrics` that it leaves unsearched, as a fraction of each shape's **own** extent. Shapes under 10 % inside a gap are left out.

## coverage_for

Coverage and gaps for a staged assignment, from named GPS tracks. The answer carries the same `staleness` block as every computation: coverage against a boundary that has moved would report ground as searched that nobody walked.

### Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `handle` | string | required | A staged handle, normally from `prepare_terrain` (one assignment). For an area assignment, call `terrain_metrics` on it first. |
| `track_names` | list of strings | required | Team ids or track names, for example `101`, `101TL`. Each selects the lines whose names match it. |

### Output

| Field | Type | Meaning |
|---|---|---|
| `schema_version` | string | Coverage format version (`1.1.0`). |
| `assignment_label` | string | The assignment. |
| `assignment_kind` | string | `area` (swept-area maths) or `line` (corridor maths). |
| `teams` | list | The names the selection went by. |
| `effective_sweep_width_m` | number | Sweep width used: from `terrain_metrics`, or the corridor width on a line. |
| `covered_fraction` | number | Share of the assignment inside the swept area, 0 to 1. |
| `effort_coverage` | number or null | Koopman C. Null for a line. |
| `zone_area_m2` | number or null | Assignment area in square metres. Null for a line. |
| `line_length_m` | number or null | Line length. Null for an area. |
| `tracks` | list | Each counted track: `name`, `length_in_zone_m`, `length_total_m`, `in_zone_fraction`, `time_entered`, `time_exited` (ISO UTC; null without timestamps). |
| `gaps` | list | Each unsearched region: `id`, `area_m2` (area) or `length_m` (line), `geometry` (EPSG:3857), `dominant_vegetation` and `mean_slope_deg` (both null today), `unsearched_shapes` (`id`, `kind`, `fraction_in_gap`, largest first). |
| `closed_gaps` | list | Slivers folded into covered as GPS noise: `id`, `area_m2` or `length_m`, `max_lateral_m` (line only), `geometry`. Never in `gaps`, never silently dropped. |
| `warnings` | list | What to check before you trust the numbers. See below. |
| `time_entered`, `time_exited` | string or null | Earliest entry and latest exit over every track. |
| `time_searching_hours` | number or null | Hours between them. All three are null together when no track has timestamps. |
| `staleness` | object | `current`, `checked`, fingerprints and `provenance`. See [[Concepts]]. |

Exactly one of `area_m2` / `length_m` is filled on a gap, matching `assignment_kind`: a null there is honest, never a zero.

### Example call

Stage assignment `A1` on map `ABC1234`, measure it, then ask for team 101's coverage:

```json
{ "map_id": "ABC1234", "label": "A1" }
```

(that is `prepare_terrain`; then `terrain_metrics` on its handle), then:

```json
{ "handle": "<handle from prepare_terrain>", "track_names": ["101"] }
```

Two teams on one assignment:

```json
{ "handle": "<handle from prepare_terrain>", "track_names": ["101", "102"] }
```

How to read an answer: `tracks[].length_in_zone_m` and the time window say how much of each track was in the assignment, and when. `covered_fraction` is what the swath covers on the ground; `effort_coverage` is the effort put in. Each gap's `unsearched_shapes` turns "gap_0" into a question a debriefer can ask: "39 % of the steep band was not searched - did you see it?"

### Warnings

- **Names.** A weak match used for want of a strong one, a line set aside that reaches the assignment, or a name with no team number (which selected its lines by a word alone).
- **Mostly outside.** A track with 10 % or less of its length inside gets a "transit recording?" warning. It still counts.
- **Closed slivers.** How many were closed and their total area or length; see `closed_gaps`.
- **Default corridor.** A line assignment with no saved metrics uses the 10 m default corridor. The warning's advice to call `terrain_metrics` first is the one to follow (it also mentions a command-line flag from the debrief app, which an MCP caller cannot pass).
- An **empty** `warnings` list does not mean every team has a track here. A team with no line reaching the assignment is not warned of: read `tracks`.

### Errors

- **No saved metrics on an area assignment.** The call is refused: `terrain_metrics.json not found. Call the terrain_metrics tool on this handle first - coverage needs the computed sweep width.` The message begins with the server's local path to that file. The fix is the `terrain_metrics` tool on the same handle.
- **No track named for the team.** Refused, listing a sample of the named lines on the map, so you can pass the number the way this agency writes it.
- **Tracks found but none in the assignment.** Refused: check the team number, and that the track is from this assignment and on this map. A set-aside line that does reach it is named.
- **Boundary not checked.** `cannot read the map's tracks: ...`.

## Limits

- An area assignment needs `terrain_metrics` first; there is no fallback sweep width.
- The sweep width is always the vegetation-based ground value. A drone, dog or vehicle track is measured as if a ground searcher walked it.
- Nothing is excluded for lying mostly outside; it is only warned of.
- The name matching cannot decide that a track is a drone: a team may really be called `FLIGHT 3`. It reports how each name matched and leaves the call to the operator.
- `dominant_vegetation` and `mean_slope_deg` on a gap are not filled yet.
- Gap and sliver geometry is EPSG:3857 metres, like the terrain shapes `terrain_metrics` saves. Every other GeoJSON this package returns is WGS84.
- `effort_coverage` is not a probability of detection.

## Python use

```python
from sar_geo_mcp.config import CaltopoConfig
from sar_geo_mcp.context import ServerContext
from sar_geo_mcp.components.staging import prepare_terrain
from sar_geo_mcp.components.ground import terrain_metrics
from sar_geo_mcp.features.coverage import coverage_for

ctx = ServerContext.build(CaltopoConfig.from_env())
staged = prepare_terrain(ctx, map_id="ABC1234", label="A1")
handle = staged["handle"]
terrain_metrics(ctx, handle)
cover = coverage_for(ctx, handle, ["101"])
print(cover["covered_fraction"], cover["effort_coverage"])
for gap in cover["gaps"]:
    print(gap["id"], gap["area_m2"], [s["id"] for s in gap["unsearched_shapes"]])
```

The payload is the digest only. The dense track geometry stays out of it on purpose; a Python caller who wants it for drawing can call `sar_geo_mcp.coverage.metrics.compute_coverage(directory, teams, features)` on the staged directory and the map's features, whose result carries `track_geojson` beside `metrics`.

## See also

[[Home]] · [[Architecture]] · [[Concepts]] · [[Staging]] · [[Ground facts|Ground-facts]] · [[CalTopo map reads|CalTopo-map-reads]] · [[debrief_assignment|Debrief-assignment]]
