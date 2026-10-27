Three tools around candidate sets and the numbers behind them. `assignment_norms` gives what real assignments look like, from a corpus of 4,673 assignments: the source of every default and every norm flag. `get_candidate` returns one saved candidate in full, geometry included. `caltopo_export` writes a candidate set as a GeoJSON file that CalTopo imports as DRAFT assignments. None of them sends anything to CalTopo, and none gives a verdict: a person checks and issues every assignment.

## At a glance

| Tool | Question it answers | Needs |
|---|---|---|
| `assignment_norms` | What sizes, widths and boundaries do real assignments have? | nothing; optionally a resource type |
| `get_candidate` | What is in this one candidate, geometry included? | handle, candidate id |
| `caltopo_export` | How do I get this set into CalTopo as draft assignments? | handle, a set id or candidate ids |

- `plan_initial_response` and `plan_urban_search` call `caltopo_export` in their `export` section, on the set their hasty or urban section made.
- `hasty_candidates`, `describe_boundary` and `urban_assignments` read the norms for their defaults and norm flags.
- Typical flow: `hasty_candidates` or `urban_assignments` → a `set_id` and candidate ids → `get_candidate` for the shortlist → `caltopo_export` → a person imports the file in CalTopo → `save_export` to copy it where they can find it.

## How it works

Component modules: `components/norms.py` and `components/candidates.py`. The domain is `planning/norms.py` (`load_norms`, `norms_in_acres`, `target_area_range_acres`), `planning/candidates.py` (sets, ids, staleness) and `planning/export.py` (`export_set`, `caltopo_collection`).

### Candidate sets

- Three tools save candidate sets beside the staged ground, under `candidates/`: `hasty_candidates` (`hasty-...`), `populated_areas` (`populated-...`) and `urban_assignments` (`urban-...`).
- A set id is the tool name plus 6 hex characters of a hash of the call's parameters, so the same call on the same ground gives the same ids, and a repeated call reads the saved set back. A candidate id is `<set_id>.<n>`, such as `hasty-3f9a2c.4`.
- A set persists for the life of the handle. Parking and landing-zone answers are not saved sets: their ids (`parking-...`, `hardstand-...`, `lz_1`) are not accepted by `get_candidate` or `caltopo_export`.
- A set records the manifest it was made on. When the ground is re-staged or topped up after that, the set reports stale.

### The norms corpus

- The shipped corpus is 65 real searches: 4,673 assignments (4,528 polygons, 145 lines) and 7,400 tracks, analysed on 3DEP elevation resampled to 10 m. The searches are not named.
- The corpus file keeps hectares. Every area a tool answers is converted to acres on the way out (since 0.41.0).
- A resource type has only a median. Its range is the overall quartile ratios applied to that median: p25 = 0.42 × median, p75 = 2.15 × median.
- Start the server with `--norms <file>` or `ZA_ASSIGNMENT_NORMS` to use another agency's numbers.

## assignment_norms

Returns what real assignments look like: sizes, corridor widths and how much of a boundary follows a mapped feature, with the corpus's provenance. Use it to tell a person where a default came from, and to read a norm flag on a candidate or a boundary.

### Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `resource_type` | string | `""` | Optional: `GROUND`, `GROUND_1`, `GROUND_2`, `GROUND_3`, `DOG`, `DOG_HRD`, `DOG_TRAIL`, `DOG_AREA`, `UAV`. Adds that resource's target area range. Case and surrounding spaces are ignored. |

### Output

| Field | Type | Meaning |
|---|---|---|
| `provenance` | object | `analysed_on`, counts (`maps`, `assignments`, `polygons`, `lines`, `tracks`), `dem`, `line_sources`, `limits`, `crosswalk`. |
| `tolerances_m` | object | How close a boundary must run to count as following a road, trail, waterway, drainage, ridge, barrier, water edge or shared edge. |
| `polygon_area_acres` | object | Area assignments: p10, p25, p50, p75, p90, in acres. |
| `area_acres_by_resource` | object | The median area per resource type, in acres, and the ratio rule. |
| `corridor_width_m` | object | Corridor widths p10, p50, p90, and `by_axis` (trail, road, waterway, drainage, ridge). |
| `line_length_m` | object | Line assignments: p10, p50, p90, and the share on a trail or road. |
| `boundary` | object | How much of a boundary follows a mapped feature, by feature, with shared and straight edges. |
| `corridor_share_pct` | object | Share of assignments that are corridors, by axis. |
| `grid_cell_m` | object | Grid block size: min, default, max. |
| `coverage_within_20m_pct` | object | How much of an assignment lay within 20 m of a track, for corridors and blocks. |
| `resource_type` | string | Only with `resource_type`: the type, stripped and upper-cased. |
| `target_area_acres` | object | Only with `resource_type`: `p25`, `p50`, `p75` and `source`. |

### Key numbers in the shipped corpus

| Quantity | Value |
|---|---|
| Polygon area, p10 / p25 / p50 / p75 / p90 | 4.9 / 9.4 / 22.5 / 48.4 / 76.6 acres |
| Median area, GROUND | 24.7 acres |
| Median area, UAV | 58.6 acres |
| Median area, DOG | 13.3 acres |
| Corridor width p10 / p50 / p90 | 20 / 44 / 118 m |
| Corridor width by axis | trail 12, road 30, waterway 30, drainage 30, ridge 44 m |
| Line length p10 / p50 / p90 | 593 / 4,632 / 14,254 m; 77 % on a trail or road |

### Example call

```json
{ "resource_type": "GROUND" }
```

`target_area_acres` comes back as p25 10.4, p50 24.7, p75 53.1, with `source` `area_ha_by_resource`.

### Notes

- A resource type with no median in the corpus gets the overall polygon quartiles, with `source: "polygon_area_ha"` and no warning. `DOGS` gives p25 9.4, p50 22.5, p75 48.4. Read `source` to know which rule applied. (`source` names the corpus field, which is still in hectares; the numbers are acres.)
- The old field names (`polygon_area_ha`, `area_ha_by_resource`, `target_area_ha`) were replaced in 0.41.0. A script must use the acre names.
- A direct Python call returns a copy, so changing it never changes the norms the server reads.

## get_candidate

Returns one candidate in full, geometry included, by the id a generating tool returned.

### Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `handle` | string | required | The handle the set was generated on. |
| `candidate_id` | string | required | `<set_id>.<n>`, from `hasty_candidates`, `populated_areas` or `urban_assignments`. |

### Output

| Field | Type | Meaning |
|---|---|---|
| `id`, `kind`, `axis`, `axis_ids`, `sources`, `name` | mixed | What the candidate is. `kind` is `line`, `corridor` or `block`; `axis` is, for hasty, `trail`, `road` or `waterway`. |
| `geometry` | object | GeoJSON in WGS84. |
| `facts` | object | The generating tool's measurements. For a hasty line: length, distance and bearing from the centre, travel minutes, slope, gain and loss, effort, overlap with existing assignments, and for a corridor `width_m` and `area_acres`. For an urban block or assignment: streets, lots, buildings, `area_acres`. |
| `norm_flags` | list | Departures from the corpus band. |
| `warnings` | list | The candidate's own warnings. |
| `markers` | list | Only for a block or assignment asked for with house markers. |
| `set_id` | string | The set it belongs to. |
| `created_at` | string | When the set was measured. |
| `facts_note` | string | Says that the facts date from `created_at`, not now. |
| `staleness` | object | The handle's check now. `map_provenance` is the map as read now. |
| `set_warnings` | list | Empty: the set matches the current staging. One warning: the set predates a re-stage, or recorded no staging so the check could not be made. Only the empty list means the geometry is known to be current. |

### Example call

```json
{ "handle": "<handle from prepare_area>", "candidate_id": "hasty-3f9a2c.4" }
```

### Notes

- An id from a set never generated on this handle is refused: `no candidate set '...' in this staged directory; run the generating tool again`.
- Overlap with existing assignments is as the map stood at `created_at`. A set is regenerated, not reused, once the map changes.
- Fetch geometry only for what will be shown or issued. The generating tools return summaries without it.

## caltopo_export

Writes a candidate set as a GeoJSON file that CalTopo imports as DRAFT assignments. Nothing is sent to CalTopo. The file is written beside the staged ground; a planner imports it (in CalTopo: Import, then choose the file), checks every assignment and issues it.

### Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `handle` | string | required | The handle the set was generated on. |
| `set_id` | string or null | null | Export every candidate of the set, in order. |
| `candidate_ids` | list or null | null | Export these candidates, in this order. All must come from one set. Give `set_id` or `candidate_ids`, not both. |
| `label_prefix` | string | `U` | 1 to 6 letters or digits; a hyphen is allowed, as in `DIV-A`. Labels are the prefix, a number and the name: `U03 Main Street +2`. |
| `resource_type` | string | `GROUND` | CalTopo `resourceType` on every draft, stripped and upper-cased. Blank means `GROUND`. |
| `include_area` | boolean | `true` | For an area handle: add the search area as a Shape (the range circle) and a Marker on its centre. |
| `include_markers` | boolean | `true` | Add the house markers a set carries as CalTopo Markers. |

### Output

| Field | Type | Meaning |
|---|---|---|
| `path` | string | The `.geojson` written, at `<staged ground>/exports/<set_id>.geojson`. An absolute path inside the server's cache. |
| `folder` | string | The CalTopo folder every feature sits in: `SAR Geo <set id> <date time>`. |
| `set_id` | string | The set exported. |
| `assignments` | integer | How many assignments were drawn. A multi-part candidate becomes one per part (`U05a`, `U05b`). |
| `features` | object | Count by CalTopo class: `Assignment`, `Shape`, `Marker`. |
| `labels` | list | Each `label` with the `candidate_id` it came from. |
| `area_included` | boolean | Whether the search area went in. |
| `warnings` | list | Includes a warning when the set predates a re-stage, and the handle's own staleness warnings. |

### Example call

```json
{ "handle": "<handle from prepare_area>", "set_id": "urban-1a2b3c", "label_prefix": "U" }
```

### What the file holds

- Each candidate becomes a CalTopo Assignment with `status` DRAFT, the `resourceType`, the label as its `letter`, and a description: its streets, lots, buildings, area in acres or length in metres, distance and bearing from the centre, which candidate and set it came from, and a reminder to check it on the ground before issuing.
- Every feature sits in one CalTopo folder (since 0.39.1), so an import lands as one group the planner can move or delete together.
- CalTopo holds one ring per polygon and one polygon per assignment. A multi-part candidate becomes one assignment per part, and a hole is cut open along a zero-width bridge so it arrives intact.
- Lines become line assignments.

### Notes

- Both or neither of `set_id` and `candidate_ids` is refused: `give exactly one of set_id or candidate_ids`. So are `candidate_ids` from two sets.
- A bad prefix is refused: `label_prefix (...) must be 1 to 6 letters or digits, such as U or DIV-A`.
- A candidate that is neither an area nor a line is left out, with a warning.
- A feature that already carries a folder is refused, since CalTopo has no folder inside a folder.
- The file sits in the server's cache. To hand it to a person, copy it with `save_export`, which puts it in a Documents folder for the chat and shows it in Finder or Explorer. See [[Setup and files|Setup-and-files]].

## Limits

- `caltopo_export` writes a file and nothing else. Writes to CalTopo are not part of this server.
- A resource type the corpus has no median for is written as given, with no warning from this tool. A typo such as `DOGS` for `DOG` reaches CalTopo. The scenarios' export sections warn about it (`resource_type_warnings`); this component does not.
- The norms are one corpus. OpenStreetMap lacks social trails, ranch roads and many fences, so most "no mapped feature" boundary length is that gap (`provenance.limits`). Pooled figures read to about 5 percentage points.
- A candidate's facts date from `created_at`. Read `set_warnings` before issuing its geometry.

## Python use

```python
from sar_geo_mcp.config import CaltopoConfig
from sar_geo_mcp.context import ServerContext
from sar_geo_mcp.components.candidates import caltopo_export, get_candidate
from sar_geo_mcp.components.norms import assignment_norms
from sar_geo_mcp.components.staging import prepare_area
from sar_geo_mcp.features.hasty import hasty_candidates

ctx = ServerContext.build(CaltopoConfig.from_env())
print(assignment_norms(ctx, "GROUND")["target_area_acres"])

handle = prepare_area(ctx, center_latitude=37.4244, center_longitude=-122.3151,
                      radius_m=1500, map_id="ABC1234")["handle"]
lines = hasty_candidates(ctx, handle)
if lines["candidates"]:
    first = lines["candidates"][0]["id"]
    print(get_candidate(ctx, handle, first)["facts"])
    print(caltopo_export(ctx, handle, set_id=lines["set_id"], label_prefix="H")["path"])
```

## See also

[[Concepts]] · [[Hasty lines and boundaries|Hasty-lines-and-boundaries]] · [[Urban search blocks|Urban-search-blocks]] · [[plan_urban_search|Plan-urban-search]] · [[plan_initial_response|Plan-initial-response]] · [[Setup and files|Setup-and-files]] · [[Staging]]
