**SAR Geo** (`sar-geo-mcp`) is an MCP server of read-only geospatial tools for search and rescue planning over [CalTopo](https://caltopo.com) maps. It measures ground; the planner judges it. Nothing it does writes to CalTopo.

This wiki describes version **0.43.0**: 47 tools in three layers - 30 components, 13 features and 4 scenarios. Start with a scenario page if you have a situation, a feature page if you have one question, and [[Install and keys|Install-and-keys]] if you have neither yet.

## Getting started

| Page | What it covers |
|---|---|
| [[Install and keys\|Install-and-keys]] | The Claude Desktop extension, installing from source, which keys unlock what, where files go |
| [[Architecture]] | The three tool layers, the rules they follow, where each tool lives |
| [[Concepts]] | Handles, staged ground, the answer envelope, candidate sets, units, unknown-is-null, data sources |
| [[Data sources\|Data-sources]] | Every map and data source the tools read, what each is used for, and its limits |
| [[Scenario conventions\|Scenario-conventions]] | What every scenario shares: sections, `include`, `overrides`, exports, the summary |

## Scenarios - one call for a whole situation

| Page | Situation | Sections |
|---|---|---|
| [[plan_medevac\|Plan-medevac]] | A patient at a known point: where to land, the way out, the nearest hospitals | LZ, egress, medical |
| [[plan_initial_response\|Plan-initial-response]] | A place last seen and no assignments yet | hasty, parking, travel rings, LZ, medical, export |
| [[plan_urban_search\|Plan-urban-search]] | A subject missing in town | urban blocks and assignments, parking, medical, export |
| [[debrief_assignment\|Debrief-assignment]] | A team is back: what did they cover, and on what ground | metrics, coverage, features |

## Features - one planning question each

| Page | Question it answers | Tools |
|---|---|---|
| [[Hasty lines and boundaries\|Hasty-lines-and-boundaries]] | Which trails and roads can the first teams run? What does a boundary follow? | `hasty_candidates`, `describe_boundary` |
| [[Parking]] | Where do teams park? | `parking_candidates` |
| [[Landing zones\|Landing-zones]] | Where can a helicopter put down? | `lz_candidates` |
| [[Egress]] | What is the quickest way out, on foot or by litter? | `egress_routes` |
| [[Travel-time rings\|Travel-time-rings]] | How far can a subject walk in 15, 30 or 60 minutes? | `travel_time_rings` |
| [[Medical facilities\|Medical-facilities]] | Which hospital and trauma center is nearest by road and by air? | `nearest_medical_facilities` |
| [[Urban search blocks\|Urban-search-blocks]] | Which streets hold houses, as assignments of one size? | `populated_areas`, `urban_assignments` |
| [[Search coverage\|Search-coverage]] | What did the tracks cover, and where are the gaps? | `coverage_for` |
| [[Relief and slope\|Relief-and-slope]] | What does the ground look like, and does CalTopo's slope agree with the DEM? | `shaded_relief`, `slope_shading` |
| [[Unmarked roads and trails\|Unmarked-roads-and-trails]] | Which roads and trails exist but are not on the map? | `unmarked_paths` |

## Components - building blocks

| Page | Question it answers | Tools |
|---|---|---|
| [[CalTopo map reads\|CalTopo-map-reads]] | What is on this map, and how old is that answer? | `list_assignments`, `get_assignment`, `list_map_features` |
| [[Coordinates]] | What point did the person mean, in every format? | `parse_coordinate`, `convert_coordinate`, `distance_bearing` |
| [[Geometry]] | Is this inside that, how far from the edge, how wide a ribbon? | `point_in_geometry`, `geometry_bounds`, `boundary_clearance`, `buffer_geometry` |
| [[Staging]] | Get the ground once, and get a handle for it | `prepare_terrain`, `prepare_area` |
| [[Ground facts\|Ground-facts]] | What is this assignment's ground like? | `terrain_metrics`, `site_facts`, `list_feature_kinds`, `identify_features`, `slope_stats`, `elevation_profile` |
| [[Candidates and norms\|Candidates-and-norms]] | What do real assignments look like? One candidate in full; a file CalTopo imports | `assignment_norms`, `get_candidate`, `caltopo_export` |
| [[Offline cache\|Offline-cache]] | Will this ground still be here with no signal? | `prefetch_map`, `cache_status`, `evict_cache` |
| [[Setup and files\|Setup-and-files]] | Are my keys working, am I up to date, where is my file? | `key_status`, `check_for_update`, `save_export` |
| [[Data source tools\|Data-source-tools]] | What does one source hold for this area, as it gives it? Raw data, without the planning tools' checks | `list_data_sources`, `fetch_raster`, `query_features` |

## One planning session, end to end

```mermaid
flowchart LR
  MAP([Map id]) --> READS[CalTopo map reads] --> STAGE[Staging]
  PLS([Place last seen]) --> COORDS[Coordinates] --> STAGE
  STAGE --> IR{{plan_initial_response}} & MV{{plan_medevac}} & US{{plan_urban_search}}
  IR --> HASTY[Hasty lines] & PARK[Parking] & RINGS[Travel-time rings] & LZ[Landing zones] & MED[Medical facilities]
  MV --> LZ & EGRESS[Egress] & MED
  US --> URBAN[Urban search blocks] & PARK & MED
  HASTY --> CAND[Candidates and norms]
  URBAN --> CAND
  BACK([Team returns]) --> DB{{debrief_assignment}} --> COV[Search coverage] & GROUND[Ground facts]
  CACHE[Offline cache] -.tiles.-> STAGE
```

## What the server will not do

- **Write to CalTopo.** `caltopo_export` saves a GeoJSON file; a person imports it, and every assignment arrives as a DRAFT.
- **Decide.** No tool returns a verdict, a priority or a likelihood. The radius, the resources, the wording and the order of search belong to the planner; whether a zone is landable belongs to the pilot.
- **Guess.** Where an input was missing the answer says unknown (null), never zero or "none".

## Elsewhere

- [README](https://github.com/paulzcgu/sar-geo-mcp#readme) - the short version
- [AGENTS.md](https://github.com/paulzcgu/sar-geo-mcp/blob/master/AGENTS.md) - the full contributor reference
- [Releases](https://github.com/paulzcgu/sar-geo-mcp/releases) - what changed in each version
- [[Contributing]] - tests, the data check, releasing
