Every tool page uses the same few ideas. A **handle** names staged ground. Each answer carries an **envelope** that says how fresh it is and what went wrong. A feature saves a **candidate set** that you drill into by id. Missing input is **null, never zero**. Read this page once and the tool pages make sense.

## Handles

A handle is an opaque key for one staged directory. The server issues it; a caller never builds a path. See [[Staging]] for the two tools that issue them.

| Kind | Issued by | Form | Example | Goes stale? |
|---|---|---|---|---|
| Assignment handle | `prepare_terrain` | `<map id>_<label>` | `ABC1234_A1` | Yes. Every computation re-reads the assignment and compares its fingerprint. |
| Area handle | `prepare_area` | `aoi-` + 16 hex characters | `"<handle from prepare_area>"` | No. The input is a fixed circle or polygon. Only the map context is re-read. |

- The area hash covers the request, the 1,000 m planning buffer, the resolution and the map. The same request gives the same handle. A different resolution stages new ground under a new handle.
- One place can have several handles. A scenario stages one ground per resolution it needs: 2 m for landing zones, 10 m for walking (egress and travel rings), the default for the rest.
- A radius given in another unit is the same request: `radius=0.5, radius_unit="mi"` and `radius_m=804.672` give one handle.
- A handle that was never issued is refused: `not an area handle: 'aoi-nothere'. Use the handle prepare_area returned.` A well-formed handle with nothing staged is refused with `nothing staged for handle ...`, naming the tool to call first.

## The binding rule

> A listing may be stale if it says so. A computation may not be stale at all.

A CalTopo assignment can move during an operation. Ground staged from the old boundary would report coverage for ground nobody walked. So every computation on an assignment handle re-reads the map with `max_age_seconds=0` and compares the boundary fingerprint before it answers (`handles.py`).

- The fingerprint covers the geometry, rounded to about 1 cm, and the assignment's letter and number. A retitled assignment, or a new description or status, keeps its ground. A moved boundary does not.
- The tiles under a moved boundary stay in the cache, so re-staging costs compute, not bandwidth.
- When the map cannot be read (offline, say), the check is reported as not made - `checked: false`, `current: null` - never as passed.

## What a staged directory holds

Staged ground lives under `<cache dir>/staged/<handle>/`. You never need these paths; tools return any file you should see, and [[Setup and files|Setup-and-files]] copies one to your Documents folder.

| Path | Written by | Read by |
|---|---|---|
| `subject.json` | staging | every computation: the assignment or area itself |
| `assignment.json` | `prepare_terrain` only | the debrief app |
| `manifest.json` | staging, last | provenance, fingerprint, buffer, access path, warnings |
| `access.json` | a later prepare call that read the map by the other path | every later map read on this ground |
| `dem.tif` | staging, from USGS 3DEP | slope, hydrology, features, LZ, walking |
| `evt.tif` | staging, from LANDFIRE | vegetation, sweep width, walking speed |
| `osm.json` | staging, and its OpenStreetMap top-up | lines, parking, power lines, gates, egress roads |
| `terrain_metrics.json` | `terrain_metrics` | `slope_stats`, `elevation_profile`, `coverage_for` |
| `candidates/<set id>.json` | `hasty_candidates`, `populated_areas`, `urban_assignments` | `get_candidate`, `caltopo_export`, `describe_boundary` |
| `exports/*.geojson` | `caltopo_export`, `unmarked_paths`, scenario exports | a planner, who imports the file into CalTopo |
| `lz/*.png` | `lz_candidates` | imagery chips with the patch outlined |
| `panels/` | CalTopo WMS panel fetches | canopy, structures, slope bands |
| `rasters/*.png` | `shaded_relief`, `slope_shading` | the images those tools return |
| `agency_ways.json`, `imagery/naip_*.tif` | `unmarked_paths` | `unmarked_paths` on the next call |

- A re-stage deletes `terrain_metrics.json`, so no tool reads metrics for ground that changed.
- When the OpenStreetMap query grows (a new query version), `prepare_area` tops up an old `osm.json` the next time it reuses the directory: one Overpass fetch per tile, never the elevation or vegetation. The top-up says so in `warnings`, and every candidate set saved on that ground reports stale afterwards.

## The answer envelope

Most answers carry some of these blocks beside their own fields.

| Block | Where | Fields | Meaning |
|---|---|---|---|
| `provenance` | map reads (`list_assignments`, `get_assignment`, `list_map_features`) | `fetched_at`, `age_seconds`, `source`, `membership_age_seconds`; `stale` and `reason` when the read fell back | How old the map data is. `source` is `network`, `cache` or `cache-revalidated`. A deleted feature is visible only as of `membership_age_seconds`. |
| `staleness` | every computation on a handle | assignment: `current`, `checked`, `fingerprint`, `live_fingerprint`, `provenance`, and `reason` when it moved. Area: `current`, `checked`, `reason`, `map`, and `map_provenance` or `map_reason` | `current: false`: the boundary moved since staging - stage again. `checked: false` (`current: null`): the boundary could not be verified, which is not the same as verified. On an area, `map` is `read`, `none` (staged without a map) or `unreadable`. |
| `map_provenance` | answers that compare against the map (`hasty_candidates`, `parking_candidates`, `describe_boundary`) | as `provenance` | How old the map was that existing assignments or neighbours were read from. Null when the handle has no readable map. |
| `warnings` | nearly every tool | list of strings | Inputs that were missing, edges reached, fallbacks used. Read them before the numbers. |
| `assumptions` | features | thresholds, methods, sources | The values the answer rests on, so a person can say where a number came from. |

Example `staleness` on an assignment handle (values made up):

```json
{
  "current": true,
  "checked": true,
  "fingerprint": "<32 hex characters>",
  "live_fingerprint": "<the same 32 hex characters>",
  "provenance": { "fetched_at": 1790000000.0, "age_seconds": 0.1,
                  "source": "cache-revalidated", "membership_age_seconds": 95.0 }
}
```

Example `staleness` on an area handle staged with `map_id` `ABC1234`:

```json
{
  "current": true,
  "checked": true,
  "reason": "area input is immutable",
  "map": "read",
  "map_provenance": { "fetched_at": 1790000000.0, "age_seconds": 0.1,
                      "source": "cache-revalidated", "membership_age_seconds": 95.0 }
}
```

No warning names a local path, a URL or a credential. A failed fetch is reported by exception type and HTTP status, never by its message.

## Candidate sets

Three features save their choices as a set: `hasty_candidates`, `populated_areas` and `urban_assignments`. Each saves the set inside the staged directory and returns summaries without geometry.

```mermaid
flowchart LR
  G["hasty_candidates / populated_areas / urban_assignments"] -->|set id + summaries| S[("candidates/<set id>.json")]
  S -->|candidate id| GC[get_candidate]
  S -->|set id or candidate ids| EX[caltopo_export]
  S -->|candidate id| DB[describe_boundary]
```

| Rule | Detail |
|---|---|
| Set id | `<tool kind>-<6 hex>`, a hash of the call's parameters (`planning/candidates.py`). The same call on the same ground gives the same id. |
| Candidate id | `<set id>.<n>`, one-based, for example `hasty-1a2b3c.1`. Valid for the life of the handle. |
| Reuse | A set is read back (`reused: true`) only while the staging, the map version and the norms still match. Otherwise it is made again. A set the norms decide (hasty lines, urban assignments) is made afresh under a new set id when the norms file changes. |
| Dated facts | Overlap with existing assignments is measured once, at `created_at`, against `map_version`. |
| Unknown set | Refused: `no candidate set 'hasty-000000' in this staged directory; ...` - run the generating tool again. |

Fetch geometry with `get_candidate` only for what will be shown or issued. `caltopo_export` writes a set as a GeoJSON file CalTopo imports as DRAFT assignments, all in one CalTopo folder named `SAR Geo <what> <date time>`. See [[Candidates and norms|Candidates-and-norms]].

## Answers, warnings and refusals

| Outcome | How it arrives | Example |
|---|---|---|
| An answer | the payload | `parse_coordinate` → `parsed: true` |
| A complete "no" | the payload, with a reason | `parse_coordinate` → `parsed: false` for "the second creek crossing" |
| A degraded answer | the payload plus `warnings`; missing input is null or an empty list, never a zero | `site_facts` vegetation without a canopy panel is null, not 0.0 |
| A refusal | an MCP tool error (`is_error: true`) with one sentence | `prepare_area` with both `radius` and `radius_m`: give the radius once |

A scenario adds one more outcome: a section can fail while the others answer. Bad scenario arguments are refused before anything is staged. See [[Scenario conventions|Scenario-conventions]].

## Unknown is null, never zero

A 0 reads exactly like ground that was read and holds nothing. So when an input could not be read, the number is null and a warning says why.

- A power line distance on a landing zone is a number, null (nothing mapped that close), or `"unknown"` (OpenStreetMap could not be read). Null is never "no wire".
- `site_facts` shrub cover with no vegetation panel is null.
- A count copied into a scenario summary is null when its input was missing: parking's count with no lots readable, a hasty axis with no OpenStreetMap.
- On ground staged by an older release, a field the old staging did not fetch (road class, access, gates) is null, never false, with a warning saying to re-stage.
- A count that read some of its input counts what it read; the nulls beside it say what it could not.

## Units and measures

- **Distances** are true ground metres on the WGS84 ellipsoid. A flat Web Mercator measure reads long by about a quarter in California, and no tool reports one.
- **Areas are in acres** everywhere a tool answers, and the field names say so: `area_acres`, `target_acres`, `target_area_acres`. Since 0.41.0 the old hectare names (`area_ha`, `target_ha`) are gone; a script or override passing `target_ha` must pass `target_acres`. The norms corpus file keeps its hectares internally and is converted on the way out.
- **A radius** is `radius_m`, or `radius` with `radius_unit` (`m`, `km`, `ft`, `yd`, `mi`). Pass what the person said: half a mile is `radius=0.5, radius_unit="mi"`. A unit other than metres beside `radius_m` is refused.
- **Coordinates** in and out are WGS84 latitude and longitude. GeoJSON is `[longitude, latitude]`. Read a spoken or written coordinate with `parse_coordinate` and a nearby point, never by hand (see [[Coordinates]]).
- **Slope** is in degrees unless a field name says `pct` or `grade`.
- **Times** are walking minutes from the shared movement model (`terrain/movement.py`), not time since last seen. See [[Travel-time rings|Travel-time-rings]].

## Where the data comes from

| Source | Gives | Credential |
|---|---|---|
| CalTopo API | assignments, shapes, markers, tracks | none for public maps; a CalTopo credential for private and team maps |
| CalTopo WMS | canopy panel, slope bands, relief, LZ imagery chips, NAIP true colour for tree checks, lot lines (`parcel`), building footprints (`structures`) | `ZA_WMS_TOKEN` |
| USGS 3DEP | elevation | none |
| LANDFIRE LF2024 EVT | vegetation type at 30 m | none |
| OpenStreetMap via Overpass | trails, roads, waterways, parking, gates, power lines, lakes and shorelines | none |
| HIFLD Hospitals | hospitals, trauma levels, helipad flags | none |
| OSRM | road distance and free-flow drive time | none |
| US Census TIGERweb | whether a point is in the US | none |
| Forest Service, BLM, USGS National Map | agency road and trail inventories for `unmarked_paths` | none |
| USGS NAIP (ImageServer) | aerial imagery with near-infrared, for bare-corridor checks | none |
| Vendored corpus | assignment norms from past searches (65 maps, 4,673 assignments) | none |
| Mapbox, Google | optional satellite chips for landing zones | optional keys |

What each source is, and is not, authoritative for:

- **CalTopo** is the live operational map: assignments, their geometry and labels, tracks, markers. It holds no terrain, and nothing here writes to it. The `parcel` layer is authoritative for where CalTopo draws a lot line - not for ownership, addresses or who lives there.
- **3DEP and LANDFIRE** are the terrain and vegetation every measurement rests on. LANDFIRE is a 30 m type map, not a canopy measurement.
- **OpenStreetMap** is volunteer-mapped: good on roads, patchy on trails, and it rarely names a car park. A way it lacks is invisible to every tool that reads it.
- **Agency inventories** say where an agency surveyed a road or trail, possibly decades ago. A closed road may be overgrown, washed out or gated. The USGS National Map republishes other agencies' lines, so `unmarked_paths` counts agreement by lineage: a copy is one sighting, not two. Since 0.42.0 BLM routes are read from the BLM public display service, with each route's managed use. No inventory maps game trails.
- **NAIP** says whether ground is bare right now (as of the flight). A firebreak or a dry creek bed is bare too, and late-summer grass reads bare everywhere. It is a check reported on a line, not a sighting.
- **HIFLD** designations are as HIFLD last validated them; emergency-department status and diversion are unknown.
- **The corpus** describes one agency's practice. Another agency should supply its own norms file with `--norms`.

`docs/DATA-SOURCES.md` in the repository has the endpoints, request patterns and measured limits of each source.

Three habits follow from these limits. Claims and computations are recorded side by side, never merged. Every threshold travels with its answer in `assumptions`. A missing input degrades to a warning, never to silence.

## See also

[[Home]] · [[Architecture]] · [[Staging]] · [[Candidates and norms|Candidates-and-norms]] · [[Scenario conventions|Scenario-conventions]]
