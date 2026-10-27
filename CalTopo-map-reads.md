Three read-only tools return what is on one CalTopo map now: its assignments, one assignment in full, and every other feature. Each answer carries a `provenance` block that says where the data came from and how old it is. A public map needs no credentials. A private map needs a CalTopo account key. Nothing here writes to CalTopo.

## At a glance

| Tool | Question it answers | Needs |
|---|---|---|
| `list_assignments` | Which assignments are on this map, and where is each? | map id |
| `get_assignment` | What is the full record of one assignment, geometry included? | map id, label |
| `list_map_features` | What else is on the map: markers, lines, polygons, tracks? | map id |

- `debrief_assignment` and `prepare_terrain` read the map the same way, through the same reader.
- Typical flow: `list_assignments` → pick a label → `get_assignment` → `point_in_geometry` (is a clue inside?) or `prepare_terrain` (stage its ground). `list_map_features` with `feature_class` `Shape` lists the track names that `coverage_for` and `debrief_assignment` take.

## How it works

Component module: `components/caltopo.py`. The reads go through `caltopo/reader.py` (`MapReader`) and `caltopo/state.py`; label matching is `caltopo/assignment.py` (`find_assignment`).

- **One reader.** The server builds one `MapReader` at start-up. All three tools, staging and the scenarios share it.
- **Filter and reshape only.** The tools pick features by CalTopo class and reshape them. They add no SAR logic.
- **Centre.** An assignment's `center` is the centre of its bounding box, taken in Web Mercator. `geometry_bounds` reports the same centre.
- **Public maps** (`public=true`, the default) are read through CalTopo's public endpoint. A cached copy is checked with a small `since/<token>` change probe. An empty reply means nothing changed; any change triggers a full fetch, so a merge never keeps a deleted feature. A full fetch runs at least every 900 s anyway, so deletions are seen.
- **Private maps** (`public=false`) are read through one held CalTopo session per map, synced every 30 s, for the life of the server process. The server never opens a second session for the same map.

### Freshness and provenance

Every answer carries `provenance`. Read it before you act on a boundary.

| Field | Meaning |
|---|---|
| `fetched_at` | Epoch seconds when the data was fetched. |
| `age_seconds` | Now minus `fetched_at`, to 0.1 s. |
| `source` | `network` (fetched now), `cache-revalidated` (cached copy, checked unchanged now), `cache` (cached copy inside the `max_age_seconds` window, not checked), `watched` (private map, held session). |
| `membership_age_seconds` | Age of the last full fetch. Deletions are known only as of this time. |
| `stale`, `reason` | Present only when the answer is old or the map could not be reached. |

| | `public=true` (default) | `public=false` |
|---|---|---|
| Credentials | none | a CalTopo account key: `cts.ini`, or `ZA_CALTOPO_ID` and `ZA_CALTOPO_KEY`. A read-only team key is enough. |
| How it reads | change probe, then a full fetch when anything changed | one held session per map, synced every 30 s |
| `max_age_seconds` | a cached copy younger than this is served without a probe | not used; the snapshot age is reported |
| Full fetch | at least every 900 s | the session's own sync |
| Offline | the cached copy, with `stale: true` and a reason | the last snapshot, marked stale while disconnected |

`max_age_seconds` defaults to 300. Pass `0` to force a check before you act on a time-sensitive boundary. On a moving incident, an assignment drawn five minutes ago may not be the one on screen now.

## list_assignments

Lists the search assignments on a map: label, geometry kind and centre. Use the label with `get_assignment`.

### Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `map_id` | string | required | CalTopo map id, such as `ABC1234`. |
| `public` | boolean | `true` | `true` reads through the public endpoint. `false` reads a private map with the account key. |
| `max_age_seconds` | number | `300` | How old a cached copy may be before it is checked again. `0` forces a check. |

### Output

| Field | Type | Meaning |
|---|---|---|
| `assignments[]` | list | One entry per CalTopo `Assignment` feature. |
| `assignments[].label` | string | Letter plus number, as CalTopo shows it. |
| `assignments[].geometry_kind` | string | `Polygon`, `LineString`, or `unknown`. |
| `assignments[].title` | string | The assignment's title. |
| `assignments[].center` | object or null | `latitude`, `longitude` of the bounding-box centre. Null when the geometry is not usable. |
| `provenance` | object | Source and age of the map data. |

### Example call

```json
{ "map_id": "ABC1234", "max_age_seconds": 0 }
```

### Notes

- An assignment with no usable geometry is still listed, with `center: null`. Its label is what you look it up by.
- `source: "cache"` means nothing was checked on this call. Pass `max_age_seconds: 0` when that matters.

## get_assignment

One assignment in full: every field the planner filled in CalTopo, the geometry, and the centre.

The label match is tiered: exact first, then without brackets, then by prefix. Case and spacing are ignored. So an assignment labelled `A1 (201)` is found by `A1`, `a1`, `A1 (201)`, `a1-201` and `A1201`, and `B7` finds one whose letter is `B` and number `7`. An exact match wins over a prefix, so `A1` finds `A1` even where `A10` exists. A bare `A` on a map with `A1` and `A10` is refused as ambiguous. A CalTopo feature id is also accepted as the label.

### Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `map_id` | string | required | CalTopo map id. |
| `label` | string | required | The label as CalTopo shows it, case-insensitive, or the feature id. |
| `public` | boolean | `true` | Public or private read, as above. |
| `max_age_seconds` | number | `300` | As above. Use `0` before acting on the boundary. |

### Output

| Field | Type | Meaning |
|---|---|---|
| `id` | string | CalTopo feature id. |
| `letter`, `number`, `title` | string | Label parts and title. |
| `description` | string | The planner's instructions. |
| `resource_type` | string | `GROUND`, `UAV`, `DOG` and so on, as set in CalTopo. |
| `priority`, `status` | string | As set in CalTopo, such as `LOW` or `DRAFT`. |
| `operational_period_id` | string | The CalTopo operational period. |
| `responsive_pod`, `unresponsive_pod`, `clue_pod` | string | Planner-entered probability of detection. |
| `team_size`, `time_allocated`, `transportation`, `previous_efforts` | string | Planner-entered values, as text. Empty when not filled. |
| `geometry` | GeoJSON | The full Polygon or LineString, WGS84. |
| `center` | object or null | Bounding-box centre. |
| `provenance` | object | Source and age of the geometry. |

The planner-entered fields come back as text, exactly as typed. A later tool reads them rather than estimate what a person already decided.

### Example call

```json
{ "map_id": "ABC1234", "label": "A1", "max_age_seconds": 0 }
```

### Refusals

- A label that is not on the map is refused, and the error lists the labels that are: `assignment 'Z9' not found. Available: ...`.
- An ambiguous label is refused with the list of matches. The tool never picks one.
- When two assignments share one full label, the refusal names their CalTopo ids. Ask again by id.
- An assignment with no label cannot be found by name. The not-found error counts how many there are.

## list_map_features

Every feature on a map, one summary line each. Geometry is reduced to its type, because one track can hold thousands of points and would swamp a model's context. A marker also carries its symbol and its point.

### Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `map_id` | string | required | CalTopo map id. |
| `public` | boolean | `true` | Public or private read. |
| `feature_class` | string | `""` | Keep only one CalTopo class, such as `Marker`, `Shape`, `Assignment`, `Folder`, `OperationalPeriod` or `ConfiguredLayer`. Empty keeps all. The match is exact. |
| `max_age_seconds` | number | `300` | As above. |

### Output

| Field | Type | Meaning |
|---|---|---|
| `features[].id` | string | CalTopo feature id. |
| `features[].class` | string | CalTopo class name. |
| `features[].title` | string | Free text. A track's title is the name `coverage_for` and `debrief_assignment` take. |
| `features[].folder` | string or null | Folder id. |
| `features[].geometry_kind` | string or null | `Point`, `LineString`, `Polygon`, or null for a feature with no geometry. |
| `features[].marker_symbol` | string or null | What a marker means: a command post, a clue, a gate, and so on. |
| `features[].point` | object or null | `latitude`, `longitude` of a `Point`. Null for every other kind. |
| `provenance` | object | Source and age. |

### Example call

```json
{ "map_id": "ABC1234", "feature_class": "Marker" }
```

### Notes

- No geometry comes back except a marker's point. Use `get_assignment` for an assignment's geometry.
- A title is free text that somebody typed. Filter markers by `marker_symbol`, not by title.

## Limits

- Read-only. Nothing is ever written to CalTopo.
- `provenance` says how old the data is; it does not make it current. Use `max_age_seconds: 0` before acting on a boundary.
- A public read with `source: "cache"` was not checked on this call.
- Deletions are known only as of `membership_age_seconds`.
- A private map read with `public: true` fails. The error is the answer: call again with `public: false`.

## Python use

The tools are plain functions that take the server context first and return the same payload an MCP caller gets.

```python
from sar_geo_mcp.config import CaltopoConfig
from sar_geo_mcp.context import ServerContext
from sar_geo_mcp.components.caltopo import get_assignment, list_assignments

ctx = ServerContext.build(CaltopoConfig.from_env())
listing = list_assignments(ctx, map_id="ABC1234", max_age_seconds=0)
for entry in listing["assignments"]:
    print(entry["label"], entry["geometry_kind"], entry["center"])
a1 = get_assignment(ctx, map_id="ABC1234", label="A1", max_age_seconds=0)
print(a1["provenance"]["source"], a1["geometry"]["type"])
```

A Python consumer that reads a private map many times should keep one `ServerContext` (or one `sar_geo_mcp.caltopo.reader.MapReader`). Each new CalTopo session leaves a thread behind.

## See also

[[Concepts]] · [[Install and keys|Install-and-keys]] · [[Geometry]] · [[Staging]] · [[Search coverage|Search-coverage]] · [[debrief_assignment|Debrief-assignment]] · [[Offline cache|Offline-cache]]
