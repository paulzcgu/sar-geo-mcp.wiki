The four scenario tools - [[plan_medevac|Plan-medevac]], [[plan_initial_response|Plan-initial-response]], [[plan_urban_search|Plan-urban-search]] and [[debrief_assignment|Debrief-assignment]] - each run several feature tools in one call. They share one set of rules, kept in one module (`src/sar_geo_mcp/scenarios/_sections.py`). This page explains those rules once, so the scenario pages can describe only what is their own.

A scenario holds no logic of its own about the ground. It stages ground, calls the feature functions directly (never through MCP), and summarises what they return. It decides nothing: the order of any list is the feature's own order, such as nearest first.

## At a glance

| Rule | What it means for a caller |
|---|---|
| One section per feature | Each feature's answer comes back as its own section, with its own `status`. One failure does not sink the others. |
| Refused before any work | A caller's mistake raises an error at once, before anything is staged or fetched. |
| `include` | Pick the sections to run. A section left out is `skipped` and stages nothing. |
| `overrides` | Pass keyword arguments to the feature behind a section. Values are read as the feature's own schema reads them. |
| Staging | The scenario stages each ground it needs once, at the resolution each feature needs, and shares it. |
| Compact output | Points come back, never polygons, routes or rings. Every call carries a `detail_call` that returns the full answer. |
| Export | What was found goes into CalTopo-importable GeoJSON files. Nothing is sent to CalTopo. |
| `summary` | The top-line facts to read first, one block per section. |
| Unknown is null | A count whose input was missing is null, never 0. |

## Sections and status

Every section is a JSON object with at least these fields:

| Field | Meaning |
|---|---|
| `status` | `ok`, `failed`, or `skipped` (left out of `include`). |
| `error` | Null when ok. Otherwise `"<ExceptionType>: <message>"`, with any credential the server holds blanked out. |
| `warnings` | The feature's own warnings, as it gave them. |
| `ground` | The ground the section stands on, as `staging` names it (for sections that need ground). |
| `detail_call` | `{tool, arguments}`: the exact feature call that returns the full answer. |

An answered section also holds its compact facts (see each scenario page).

A section is run inside a guard. Any `Exception` it raises is recorded as that section's failure, so it never stops another section. (A `KeyboardInterrupt` or `SystemExit` still stops the call.)

Some sections make more than one call. Such a section is `failed` when any call failed, but it keeps the calls that answered:

- egress in `plan_medevac` makes one call per mode, each under `modes` with its own `status`;
- urban in `plan_urban_search` draws the blocks and then groups them. When the grouping raises, the blocks stay under `blocks`.

The overall `status` is:

| Overall | When |
|---|---|
| `ok` | Every section asked for is ok. |
| `failed` | Every section asked for failed with nothing to show. |
| `partial` | Anything else. |

Skipped sections count neither way. Nor does an `export` section: it finds nothing of its own, and every problem it has is a warning. So a full disk never turns `ok` into `partial`. A section that holds an answer in part (an egress mode that answered, urban blocks that were drawn) counts as something to show, so the overall status reads `partial`, not `failed`.

## Refused before any work

A caller's mistake is not a section failure. These raise a `ValueError` before any ground is staged or any service is asked, so the caller hears at once rather than after minutes of staging:

- bad coordinates;
- a radius `prepare_area` would refuse. The check runs `prepare_area`'s own area builder on the very circle it would stage, so a radius of exactly 4,500 m is refused (it is a hair over the 9,000 m limit on `prepare_area`'s own circle);
- a `radius_unit` the tool does not know, or a unit other than metres beside `radius_m`;
- an unknown or empty `include`, or an `include` that names only `export`;
- a bad `overrides` - an unknown section, a keyword the feature does not take, a keyword the scenario sets itself, or a value the feature would refuse (see below);
- an egress keyword whose default differs by mode, when both modes run;
- a limit that is not a whole number from 0;
- `medical_per_category` outside 1 to 10;
- ring times the rings tool would refuse;
- a hasty `corridor_widths_m` that is not a set of corridor widths, including a misspelt class;
- a walking-model override the rings tool would refuse;
- an export `label_prefix` `caltopo_export` would refuse, or a blank export `resource_type`;
- a `target_acres` not above zero;
- an urban block rule or house-marker colour (null included) the urban tools would refuse, and a search circle too wide to read lot lines over;
- a blank map id or assignment label;
- track names that are not a list of names, or none while coverage is asked for;
- a feature kind `identify_features` does not know.

### A radius under 50 m is warned of, not refused

`radius` is read in `radius_unit`, which is metres unless given. So `radius=0.5` alone is half a metre, not half a mile. A search radius under 50 m is not refused, but every scenario that takes a `radius_unit` adds a top-level warning. Without it, an empty hasty section would read as "no lines here". Half a mile is `radius=0.5, radius_unit="mi"`.

## include

`include` is a list of the scenario's section names. Null (the default) runs every section. A section left out is `skipped` and stages nothing, so leaving out a section is also how to save time.

A skipped section has `status`, `error` and `warnings` only.

## overrides

`overrides` maps a section name to keyword arguments for the feature behind it. They are passed to every call that section makes:

```json
{
  "lz": { "max_slope_deg": 6 },
  "medical": { "search_radius_km": 200 }
}
```

The `overrides` schema is an untyped mapping, so nothing converts a value on the way in. The scenario therefore reads every value the way the feature tool's own MCP schema would read it:

- A value the schema converts is passed on converted: `"6"` becomes 6.0, `"false"` becomes false (read as given, `"false"` is truthy). The converted value is what appears in the `detail_call`.
- A value the schema refuses - text for a number, a null slope, a hasty kind that is not one, a bare string where a list goes - is refused, naming the keyword.
- A value the feature's own range checks would refuse once staged is refused now: a `max_slope_deg` above `marginal_slope_deg`, a negative egress `max_grade`, a `search_radius_km` past 400, a hasty `min_length_m` of 0.
- A number that is not finite (`"nan"`, `"inf"`) is refused, though the schema would take it. NaN passes every range check, and the section would answer `ok` with nothing found.

These are refused too, each with a reason:

| Mistake | What the refusal says |
|---|---|
| A section the scenario does not have | The sections it has. |
| A keyword the feature does not take | The keywords it does take, read from the real function. |
| A keyword the scenario sets itself | The scenario's own argument to use instead, such as `lz_limit` for `limit`. |

The keywords a scenario always sets are the handle, the centre, and the keywords each section helper passes (`limit`, `mode`, `minutes`, `per_category`, the export's `set_id` and `candidate_ids`).

### Sections that call two tools

The urban section calls `populated_areas` and then `urban_assignments`. Both take `max_distance_m`, so a flat mapping could not say which call it is for. Its overrides are given by tool:

```json
{
  "urban": {
    "populated_areas": { "max_distance_m": 600 },
    "urban_assignments": { "max_distance_m": 600 }
  }
}
```

A flat mapping there is refused with the shape it needs.

### Overrides for a section left out

An override for a section left out of `include` is accepted, because leaving a section out is not a mistake. No call takes it, and a top-level warning says so.

### An override reaches its own section only

Where two sections measure one thing, an override can part them. For example, a `travel_rings` walking-model override (`speed_factor`, `off_way_factor`, `creek_crossing_minutes`, `cliff_slope_deg`, `vegetation_factors`) changes the rings, but `hasty_candidates` takes no pace and walks its `travel_minutes_from_center` on the default model. `plan_initial_response` adds a top-level warning when it shows the two side by side.

## Staging and grounds

Each feature needs its own ground. A scenario stages each distinct ground (a radius round its point, at a resolution) once through the [[prepare_area|Staging]] component, and shares the handle among the sections that can use it.

| Feature | Ground |
|---|---|
| `lz_candidates` | `resolution_m=2.0` (it grades nothing coarser than 3 m a pixel) |
| `egress_routes`, `travel_time_rings` | `resolution_m=10.0`, centred on the point (they refuse ground over 1,800 x 1,800 cells) |
| `hasty_candidates`, `parking_candidates`, `populated_areas`, `urban_assignments` | `prepare_area`'s default 1,024-pixel raster |
| `nearest_medical_facilities` | none: it asks HIFLD, OSRM and OpenStreetMap over the network |

Staging needs no credentials for public ground. The handle is a hash of the request, so ground already on disk is reused for the cost of a file read.

- A ground that cannot be staged is a failed record in `staging`. Only the sections standing on it fail, and their errors name the ground.
- Every handle comes back in `handles` (null when it could not be staged), for drilling down with other tools.
- `plan_initial_response` sizes the rings ground for the longest ring, by the rings tool's own rule, capped at 4,499 m.
- `debrief_assignment` stages one CalTopo assignment through `prepare_terrain` instead of a circle.

### A section can stand on another section

In `debrief_assignment`, coverage of an area assignment takes its sweep width from the metrics `terrain_metrics` saves. When the metrics section fails, coverage of an area fails too, naming that failure. With metrics left out of `include`, coverage reads the width an earlier call saved on that ground; with none saved it fails and says to add `"metrics"` to `include`. A line assignment has a fallback width and still runs, with a warning saying which width.

### The boundary check, once

Every computation on an assignment handle re-checks the boundary against the live map and returns a `staleness` block. The scenario keeps these off the sections and returns the latest one at the top level. All sections stand on the same staged ground, so when the boundary moved or could not be checked, one warning names every section that answered.

## Compact output and detail_call

A scenario answer is read by a planner or a model first. So sections return points - a touchdown, an exit, a hospital, a point inside a coverage gap - and never a polygon, route, ring or outline.

Every call a section makes carries a `detail_call`:

```json
{ "tool": "lz_candidates",
  "arguments": { "handle": "<handle from prepare_area>",
                 "center_latitude": 37.4244, "center_longitude": -122.3151, "limit": 5 } }
```

Make that call to get the full answer with geometry. Overrides appear in it, converted, so the drill-down repeats the same work. A call that raised keeps its `detail_call` on the failed section, so it can be retried. A section whose ground could not be staged made no call; its ground's `staging` record carries the `prepare_area` call instead.

A section that saves a candidate set (hasty lines, urban assignments) returns its `set_id` and candidate ids. Use [[get_candidate|Candidates-and-norms]] with the section's `handle` to fetch one candidate's geometry.

## Export files

What a scenario found goes into GeoJSON files that CalTopo imports (Import, choose the file). Nothing is sent to CalTopo.

- Files are written under `exports/` in the staged directory of the scenario's primary ground. The paths come back in `exports`. Under the Claude Desktop extension, ask `save_export` to copy a file to your Documents folder (see [[Setup and files|Setup-and-files]]).
- Every file puts all its features in one CalTopo Folder, `SAR Geo <what> <date time>`, so an import lands as one group to move or delete.
- A scenario that drafts a candidate set (`plan_initial_response`, `plan_urban_search`) writes two files: the set through `caltopo_export` as DRAFT assignments, and a markers file with everything else found.
- Every marker or line says what was not checked there. An egress route line says its vehicle end: the road, its access, and its gates (crossed, on the exit's stretch of road, or unknown). A line silent about a gate would read as open, so unknown is always said.
- An export failure is a warning, never a failed section. The `export` section stays `ok` with a null path, and the top-level warnings say either that nothing was found to draw, or which file was not written.
- A scenario's own file has a fixed name. A later call on the same ground replaces it. A call that writes none leaves the earlier call's file in place, and a top-level warning names it as an earlier call's, not this answer's.
- Drafts given a resource type the assignment corpus has no median for (such as `DOGS` for `DOG`) carry it as given, and the export section warns.
- `debrief_assignment` draws nothing new, so its `exports` is always empty.

## summary

`summary` holds the facts a planner reads first: distances, minutes, counts, and an exit's vehicle end. It has one block per section asked for, null when that section did not answer. The export has no block; its paths are in `exports`.

The summary never holds a recommendation. A fact read off a fallback says so beside it, because the summary carries no warnings. For example, the nearest trauma center has `ranked_by`: `"road_time"`, or `"straight_line"` when no road time was found.

## Unknown is null, never zero

A feature whose input was not staged answers an empty list and a warning. The section keeps the warning, but the summary does not. A 0 in the summary would read as ground that was read and holds nothing. So each count the summary copies is null when its input was missing:

| Where | Null when |
|---|---|
| Parking `total_before_limit` and summary `count` | No lots could be read: no OpenStreetMap on the ground, or OpenStreetMap fetched before parking was asked for. |
| Hasty `by_axis` | Each OpenStreetMap axis asked for (trail, road, waterway) on ground with no OpenStreetMap. |
| Hasty `by_kind` | `line` when trail or road was asked for; `corridor` when waterway was the only corridor axis asked for, on the same ground. |
| Hasty `total_before_limit` and summary `count` | No axis asked for could be read. |
| Debrief feature counts | A kind whose detector says its input was missing (a clearing with no vegetation panel, a route with no OpenStreetMap). |
| Debrief `ingress_points` | The ground has no OpenStreetMap. |

A count that read part of its input counts what it read; the nulls beside it say what it could not. A count whose input was read stays a number, 0 included: that is a real "none here".

One field still reads 0 for unknown: hasty's `existing_assignments` when no map was read. The summary does not copy it.

## No verdict

Every scenario returns a `note` that says, in a few sentences, what it does not decide: the pilot picks the landing zone, the team leader the exit, the receiving facility and local EMS policy the hospital, and the planner the assignments. Show it beside any answer.

## See also

[[Architecture]] · [[Concepts]] · [[Staging]] · [[Candidates and norms|Candidates-and-norms]] · [[Setup and files|Setup-and-files]] · [[plan_medevac|Plan-medevac]] · [[plan_initial_response|Plan-initial-response]] · [[plan_urban_search|Plan-urban-search]] · [[debrief_assignment|Debrief-assignment]]
