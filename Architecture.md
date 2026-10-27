SAR Geo (`sar-geo-mcp`) is a read-only CalTopo hub for search and rescue: 44 MCP tools over stdio, on a Python library that does all the work. Every tool belongs to one of three layers - component, feature or scenario - and every tool is a plain Python function first, so a script gets exactly what an MCP client gets.

This page is for people who read or change the code. The authoritative copy of these rules is `AGENTS.md` in the repository.

## Ground rules

- A wrong coordinate is worse than no coordinate.
- Claims and computations are recorded side by side, never merged.
- No logic lives in an adapter. The MCP server only wraps functions.
- Read-only: nothing writes to CalTopo (see [What is deliberately missing](#what-is-deliberately-missing)).
- stdout is the MCP protocol: nothing may print there.

## Five layers

Three layers are MCP tools. Two layers below them are plain Python that is never exposed as a tool.

```mermaid
flowchart TD
  S["Scenario - 4 tools"] -->|calls the plain functions| F["Feature - 13 tools"]
  F --> C["Component - 27 tools"]
  C --> D["Domain - SAR logic"]
  D --> I["Infra - plumbing"]
  subgraph MCP tools
    S
    F
    C
  end
  subgraph Internal libraries
    D
    I
  end
```

| Layer | What belongs here | Package | Example |
|---|---|---|---|
| Scenario | A whole planning situation that needs several features at once | `scenarios/` | `plan_medevac` |
| Feature | A multi-step answer to one planning question; usually returns a candidate set | `features/` | `lz_candidates` |
| Component | A building block with one purpose; cheap and predictable | `components/` | `parse_coordinate` |
| Domain | The SAR logic: what a ridge is, how an LZ is graded, how fast a walker moves | `terrain/`, `coverage/`, `planning/`, `staging.py`, `prefetch.py`, `handles.py`, `coords.py` | `planning/lz.py` |
| Infra | Plumbing with no SAR knowledge | `sources/` (every external data source), `net.py`, `net_errors.py`, `config.py`, `cache/`, `tiles.py`, `geo.py`, `updates.py`, CalTopo session, state, reader and WMS transport | `sources/osm.py` |

The tool counts in version 0.43.0 are 30 components, 13 features and 4 scenarios. `tests/test_layering.py` holds the authoritative `INFRA` set. Everything else outside the tool layers and the wiring (`server`, `context`) is domain.

## Data sources

Every external service is a class in `sources/`, built on `sources/base.py`. A source fetches, caches and returns the service's own data; what that data means for a search stays in domain. There are three kinds, by the shape of the answer:

| Kind | Method | Returns | Sources |
|---|---|---|---|
| Raster | `fetch(area, width_px, height_px)` | A georeferenced image file | `usgs_3dep`, `landfire_evt`, `caltopo_wms`, `usgs_naip`, `mapbox_satellite`, `google_satellite` |
| Features | `query(area, filters, limit)` | GeoJSON features | `osm`, `agency_ways`, `hifld_hospitals` |
| Service | `call(**params)` | JSON | `osrm`, `tigerweb_states` |

Each class carries a `SourceInfo`: its name, provider, endpoint and the environment variable that overrides it, the key variable (never the key), attribution, coverage, and whether Claude may pull it directly. A failure raises `SourceUnavailable`, which names the failure's type and status, never a URL or a key, and is never an empty answer. See [[Data sources|Data-sources]] for what each one is used for, and [[Contributing]] for adding one.

Two tests keep it that way: `tests/test_network_access.py` fails when a module outside infra sends an HTTP request, and `tests/conftest.py` fails any test (not marked `live`) that reaches the network.

## The rules

| Rule | What it means | Enforced by |
|---|---|---|
| 1. A tool is a plain function first | Each tool is a module-level function of its own name. It takes `ServerContext` first, then the tool's arguments, and returns the whole payload, envelope fields (`staleness`, `warnings`, `map_provenance`) included. `register(mcp, ctx)` wraps it; the wrapper only calls it. | `tests/test_tool_registration.py`, `tests/test_plain_functions.py` |
| 2. Dependencies point down only | scenario → feature → component → domain → infra. A scenario calls feature functions directly, never through MCP. Features do not call other features' tools; logic two features share moves down into domain. | `tests/test_layering.py` |
| 3. Every tool carries its layer as a tag | Tags are `component`, `feature`, `scenario`, so a client can filter by layer. The layer is not part of the tool name: renames break clients, and a prefix costs tokens. | `context.mcp_tool` |
| 4. Scenarios summarise | One section per feature, each with its own status, so one failed section does not sink the rest. Candidate ids, not geometry. Defaults plus an `overrides` mapping. | `scenarios/_sections.py` |
| 5. Naming | Components: a plain verb or noun (`parse_coordinate`). Features: what they produce (`lz_candidates`). Scenarios: `plan_<situation>` or the action (`debrief_assignment`). | review |

### Rule 1 in detail

The wrapper is named `_<tool>_tool` in the source, because a wrapper of the tool's own name would shadow the function inside `register`. It is registered through `context.mcp_tool`, not `mcp.tool` directly. `mcp_tool` passes `name=` and also sets the wrapper's `__name__` to the tool's name. Pydantic names the function in every validation error, so without the rename a bad argument would be reported against `_lz_candidates_tool`, a tool that does not exist.

The wrapper carries the operator-facing description and the signature MCP builds the schema from, and nothing else. Its parameters are the function's after `ctx` - names, order, annotations and defaults - and it passes each one by keyword.

```python
# features/lz.py (shape only)
def lz_candidates(ctx: ServerContext, handle: str, center_latitude: float,
                  center_longitude: float, limit: int = 10, ...) -> dict[str, Any]:
    resolved = ctx.staged(handle)
    payload = lz_candidates_impl(resolved.directory, ...)
    payload["staleness"] = resolved.status
    return payload

def register(mcp, ctx) -> None:
    @mcp_tool(mcp, name="lz_candidates", tags={"feature"})
    def _lz_candidates_tool(handle: str, center_latitude: float,
                            center_longitude: float, limit: int = 10, ...) -> dict[str, Any]:
        """Where a helicopter can put down ... (the full description)"""
        return lz_candidates(ctx, handle=handle, center_latitude=center_latitude,
                             center_longitude=center_longitude, limit=limit, ...)
```

**A direct call is not checked against the schema.** The caller is Python and passes the declared types. Nothing checks a `Literal` value on the way in, so the domain functions behind `Literal` parameters refuse an unknown value with `ValueError` (egress `mode`, hasty `include`, unmarked `sources`, relief and slope `returns`). A new one must do the same, or a typo in a scenario becomes a quietly reduced answer. A direct payload can also share objects with what the server holds: treat it as read-only. `assignment_norms` returns a copy for that reason.

### Rule 2 in detail

`tests/test_layering.py` fails on any import that points up the layers. It also imports every infra module in a fresh interpreter and fails if that loads a domain module, which catches a package `__init__` doing the importing. Its `KNOWN_EXCEPTIONS` set is empty: since 0.27.1 infra imports nothing from domain. A debt taken on deliberately goes into that set and into a table in `AGENTS.md` saying how it will be paid off; the test fails again once the debt is fixed but still listed.

The tool layers import `context` to name the type of `ctx` and for `mcp_tool`. Domain and infra never import it, and nothing imports `server`.

## One request, end to end

```mermaid
sequenceDiagram
  participant Client as MCP client
  participant W as Wrapper (features/lz.py)
  participant F as lz_candidates (plain function)
  participant Ctx as ServerContext
  participant H as handles.py
  participant P as planning/lz.py
  Client->>W: call lz_candidates(handle, centre, ...)
  W->>F: lz_candidates(ctx, handle=..., ...)
  F->>Ctx: ctx.staged(handle)
  Ctx->>H: resolve and revalidate
  H-->>F: staged directory + staleness
  F->>P: grade the ground
  P-->>F: candidates, summary, warnings
  F-->>Client: payload + staleness
```

A Python caller skips the client and the wrapper. It calls the plain function with a `ServerContext` and gets the same payload.

```python
from sar_geo_mcp.config import CaltopoConfig
from sar_geo_mcp.context import ServerContext
from sar_geo_mcp.components.staging import prepare_area
from sar_geo_mcp.features.lz import lz_candidates

ctx = ServerContext.build(CaltopoConfig.from_env())
area = prepare_area(ctx, center_latitude=37.4244, center_longitude=-122.3151,
                    radius_m=1000, resolution_m=2.0)
answer = lz_candidates(ctx, area["handle"], 37.4244, -122.3151, limit=5)
```

The library also works without the server. `pip install sar-geo-mcp` without the `mcp` extra gives the modules; only the server entry point needs `fastmcp`.

```python
from sar_geo_mcp.coords import parse_location, format_mgrs
parse_location("10S EG 61234 41234", near=(37.40, -122.32))
```

## Shared state: ServerContext

`ServerContext` (`src/sar_geo_mcp/context.py`) is built once by `server.build_server` and handed to each layer's `register`, which hands it to every wrapper. A scenario passes the one it was given straight on to the feature and component functions it calls.

| Member | What it is |
|---|---|
| `config` | `CaltopoConfig`: host, CalTopo credential (`cts.ini` or the `ZA_CALTOPO_*` variables), cache directory, exports directory, WMS token, optional imagery keys, norms path |
| `reader` | The one `MapReader`. It holds the prior map read in memory, and one session per private map for the life of the process. |
| `norms` | The assignment norms: the shipped corpus, or the file given with `--norms` / `ZA_ASSIGNMENT_NORMS` |
| `state(map_id, public, max_age_seconds)` | A map read, by the public or the authenticated path |
| `staged(handle)` | A staged directory, revalidated against the live assignment (see [[Concepts]]) |
| `ServerContext.build(config)` | Builds the reader and loads the norms |

Why one session per map: the CalTopo library behind the reader leaves a thread behind for every session ever constructed. The server never opens a second one. A Python consumer that reads a private map repeatedly should use `sar_geo_mcp.caltopo.reader.MapReader` for the same reason.

## Where each tool lives

| Layer | Module | Tools | Page |
|---|---|---|---|
| component | `components/caltopo.py` | `list_assignments`, `get_assignment`, `list_map_features` | [[CalTopo map reads\|CalTopo-map-reads]] |
| component | `components/coords.py` | `parse_coordinate`, `convert_coordinate`, `distance_bearing` | [[Coordinates]] |
| component | `components/geometry.py` | `point_in_geometry`, `geometry_bounds`, `boundary_clearance`, `buffer_geometry` | [[Geometry]] |
| component | `components/staging.py` | `prepare_terrain`, `prepare_area` | [[Staging]] |
| component | `components/ground.py` | `terrain_metrics`, `site_facts`, `list_feature_kinds`, `identify_features`, `slope_stats`, `elevation_profile` | [[Ground facts\|Ground-facts]] |
| component | `components/norms.py` | `assignment_norms` | [[Candidates and norms\|Candidates-and-norms]] |
| component | `components/candidates.py` | `get_candidate`, `caltopo_export` | [[Candidates and norms\|Candidates-and-norms]] |
| component | `components/cache.py` | `prefetch_map`, `cache_status`, `evict_cache` | [[Offline cache\|Offline-cache]] |
| component | `components/setup.py` | `key_status`, `check_for_update` | [[Setup and files\|Setup-and-files]] |
| component | `components/sources.py` | `list_data_sources`, `fetch_raster`, `query_features` | [[Data source tools\|Data-source-tools]] |
| component | `components/files.py` | `save_export` | [[Setup and files\|Setup-and-files]] |
| feature | `features/hasty.py` | `hasty_candidates` | [[Hasty lines and boundaries\|Hasty-lines-and-boundaries]] |
| feature | `features/boundary.py` | `describe_boundary` | [[Hasty lines and boundaries\|Hasty-lines-and-boundaries]] |
| feature | `features/parking.py` | `parking_candidates` | [[Parking]] |
| feature | `features/lz.py` | `lz_candidates` | [[Landing zones\|Landing-zones]] |
| feature | `features/egress.py` | `egress_routes` | [[Egress]] |
| feature | `features/travel_rings.py` | `travel_time_rings` | [[Travel-time rings\|Travel-time-rings]] |
| feature | `features/medical.py` | `nearest_medical_facilities` | [[Medical facilities\|Medical-facilities]] |
| feature | `features/urban.py` | `populated_areas`, `urban_assignments` | [[Urban search blocks\|Urban-search-blocks]] |
| feature | `features/coverage.py` | `coverage_for` | [[Search coverage\|Search-coverage]] |
| feature | `features/relief.py` | `shaded_relief`, `slope_shading` | [[Relief and slope\|Relief-and-slope]] |
| feature | `features/unmarked_paths.py` | `unmarked_paths` | [[Unmarked roads and trails\|Unmarked-roads-and-trails]] |
| scenario | `scenarios/medevac.py` | `plan_medevac` | [[plan_medevac\|Plan-medevac]] |
| scenario | `scenarios/initial_response.py` | `plan_initial_response` | [[plan_initial_response\|Plan-initial-response]] |
| scenario | `scenarios/urban_search.py` | `plan_urban_search` | [[plan_urban_search\|Plan-urban-search]] |
| scenario | `scenarios/debrief.py` | `debrief_assignment` | [[debrief_assignment\|Debrief-assignment]] |

What every scenario shares - sections, `include`, `overrides`, staging, exports, the summary - lives in `scenarios/_sections.py` and is described on [[Scenario conventions|Scenario-conventions]].

## Package map

| Path | What it holds |
|---|---|
| `server.py` | The MCP adapter: builds the context, registers the three layers, moves stdout logging to stderr |
| `context.py` | `ServerContext` and `mcp_tool`, the one way a wrapper is registered |
| `components/` | 30 component tools in 11 modules |
| `features/` | 13 feature tools in 11 modules, plus `_sets.py` (shared candidate-set helpers) |
| `scenarios/` | 4 scenarios and `_sections.py`, the shared scenario helpers |
| `sources/` | Infra: one class per external data source - elevation, vegetation, CalTopo layers, NAIP, Mapbox, Google, OpenStreetMap, agency inventories, hospitals, road router, state lookup - each with its own cache folder |
| `planning/` | Domain: areas, candidate sets, boundaries, corridors, parking, LZ, egress, site, rasters, rings, populated and urban blocks, export, medical ranking, the bare-corridor test |
| `terrain/` | Domain: hydrology, slope, vegetation read against the DEM, way classification, feature detectors, lineaments, trees, the movement model, unmarked paths |
| `coverage/` | Domain: GPS tracks to swept area and coverage |
| `caltopo/` | CalTopo map reader, session, state and WMS (infra); assignment parsing (domain) |
| `cache/` | Infra: atomic writes, the age and size index, eviction, one folder per source (`layout.py`) |
| `staging.py`, `prefetch.py`, `handles.py`, `coords.py` | Domain: stage ground, prefetch a map, resolve handles, read coordinates |
| `config.py`, `net.py`, `net_errors.py`, `tiles.py`, `geo.py`, `updates.py` | Infra: settings, retries, tile grid, coordinate maths, version checks |

## Running the server

Transport is stdio: a subprocess on your own laptop. There is no port, no certificate and no new attack surface. Remote transport would be a separate decision with its own threat model, not a flag. See [[Install and keys|Install-and-keys]] for installing, keys and settings.

**stdout is the protocol.** Under stdio, one log line on stdout corrupts the JSON-RPC stream. The CalTopo library's own log handler did exactly that once. `server.redirect_logging_to_stderr` moves every stdout handler to stderr before the first message, and the startup banner is suppressed. A new dependency must stay off stdout.

## What is deliberately missing

- **No writes to CalTopo.** The write tier is designed, but it needs its governance kit first: a staging folder so proposals are visually separate from human-authored features, an ownership ledger so the hub can only edit what it created, dry-run, a map allowlist, and a separate write-capable credential. Shipping writes before that would put an agent's mistakes onto a map that live teams navigate by. `caltopo_export`, `unmarked_paths` and the scenario exports only write a GeoJSON file; a person imports it, and every assignment arrives as a DRAFT.
- **No terrain for loose geometry.** Only an assignment on a map, or a planner's fixed area (`prepare_area`), is staged. Describe any other polygon against an area with `describe_boundary`.
- **No reading the debrief app's files.** The dependency points one way: the app uses this package, never the reverse.

## Release history

Release notes are not kept on this wiki. Each release's notes are on [GitHub Releases](https://github.com/paulzcgu/sar-geo-mcp/releases), written from the `# <version>:` block above `version = ...` in `pyproject.toml` (see [[Contributing]]).

## See also

[[Home]] · [[Concepts]] · [[Scenario conventions|Scenario-conventions]] · [[Install and keys|Install-and-keys]] · [[Contributing]]
