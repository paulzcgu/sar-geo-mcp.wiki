Every map and data source SAR Geo reads, what each one is used for, and what it cannot tell you. Endpoints are taken from the code at 0.43.0 (`grep -rnoE "https?://[^\"' ]+" src/`).

**Only CalTopo and the optional satellite chips need a key.** Elevation, vegetation, roads, trails, hospitals and agency inventories are public and read without credentials, so a planner can stage ground without anyone issuing them a key. Nothing is ever written to any of these sources.

## At a glance

| Source | What it gives | Key | Used by |
|---|---|---|---|
| [USGS 3DEP](#usgs-3dep--elevation) | Bare-earth elevation | none | Every terrain tool: staging, slope, LZ, egress, rings, hasty minutes, metrics, profiles |
| [LANDFIRE LF2024 EVT](#landfire-lf2024-evt--vegetation-type) | Vegetation type, 30 m | none | Walking speed (rings, egress walk-out, hasty minutes, metrics), sweep width, LZ open water, `site_facts` |
| [OpenStreetMap via Overpass](#openstreetmap-via-overpass--ways-water-parking-power-gates) | Trails, roads, water, parking, power lines, gates, barriers | none | Hasty, parking, LZ, egress, rings, urban streets, boundaries, unmarked paths |
| [CalTopo map API](#caltopo-map-api--the-operational-map) | Assignments, tracks, markers, shapes | CalTopo account for private maps | Map reads, staging by assignment, hasty overlap, debrief, coverage |
| [CalTopo WMS layers](#caltopo-wms-layers--rendered-map-panels) | Rendered panels: imagery, NAIP, CIR, relief, slope shading, structures, parcels, topo | `ZA_WMS_TOKEN` | LZ canopy, trees, buildings and chips; urban lot lines; relief and slope; offline panels |
| [Mapbox Satellite](#mapbox-and-google-satellite--extra-lz-chips) | Static satellite image | `ZA_MAPBOX_TOKEN` (optional) | LZ imagery chips |
| [Google Satellite](#mapbox-and-google-satellite--extra-lz-chips) | Static satellite image | `ZA_GOOGLE_MAPS_KEY` (optional) | LZ imagery chips |
| [USGS NAIP imagery](#usgs-naip-imagery--bare-corridors) | Red, green, blue, near-infrared | none | `unmarked_paths` bare-corridor check |
| [Agency road and trail inventories](#agency-road-and-trail-inventories--what-osm-has-not-got) | Forest Service, BLM and USGS roads and trails | none | `unmarked_paths` |
| [HIFLD Hospitals](#hifld-hospitals--hospitals-trauma-levels-helipads) | Hospitals, trauma level, helipad, phone, address | none | `nearest_medical_facilities`, medical sections |
| [OSRM](#osrm--road-distance-and-drive-time) | Road distance and drive time | none | `nearest_medical_facilities` |
| [US Census TIGERweb](#us-census-tigerweb--is-the-point-in-the-us) | State boundaries | none | `nearest_medical_facilities` (is the point in the US) |
| [Assignment norms corpus](#assignment-norms-corpus--what-real-assignments-look-like) | Measured sizes and shapes of past assignments | none (shipped) | `assignment_norms`, hasty flags, urban `target_acres` |
| [PyPI](#pypi--updates) | Latest released version | none | `check_for_update`, the desktop extension launcher |

## In code: names, cache folders and direct pulls

Since 0.43.0 each source is a class in `sources/` (see [[Architecture]]). Its name is what [[list_data_sources, fetch_raster and query_features|Data-source-tools]] take, and its files are kept in a folder of that name under the cache.

| Source | Name | Kind | Cache folder | Pulled directly with |
|---|---|---|---|---|
| USGS 3DEP | `usgs_3dep` | raster | `usgs_3dep/` | `fetch_raster` |
| LANDFIRE EVT | `landfire_evt` | raster | `landfire_evt/` | `fetch_raster` |
| CalTopo WMS layers | `caltopo_wms` | raster | `caltopo_wms/` | `fetch_raster` with a `layer` |
| USGS NAIP | `usgs_naip` | raster | `usgs_naip/`, and each staged area's `imagery/` | `fetch_raster` |
| Mapbox Satellite | `mapbox_satellite` | raster | `mapbox_satellite/` | `fetch_raster` |
| Google Satellite | `google_satellite` | raster | `google_satellite/` | not pullable: landing-zone chips only |
| OpenStreetMap | `osm` | features | `osm/` | `query_features`, filtered by tag |
| Agency inventories | `agency_ways` | features | `agency_ways/`, and each staged area's `agency_ways.json` | `query_features`, filtered by inventory |
| HIFLD Hospitals | `hifld_hospitals` | features | none | `query_features` |
| OSRM | `osrm` | service | none | through `nearest_medical_facilities` |
| TIGERweb | `tigerweb_states` | service | none | through `nearest_medical_facilities` |

The CalTopo map API (`caltopo-state/`), the norms corpus (shipped in the package) and PyPI are read by their own tools and are not sources in this sense.

**Upgrading from 0.42 or earlier** moves each source's files from the cache root into its folder the first time it is used: a rename on the same disk, never a download. Staged ground (`staged/`) stays where it is. An older release pinned in the extension writes at the old paths again, and the next 0.43 process moves those in too.

## Which tool reads what

| Tool | 3DEP | LANDFIRE | OSM | CalTopo map | CalTopo WMS | Other |
|---|---|---|---|---|---|---|
| `prepare_area`, `prepare_terrain` | yes | yes | yes | for an assignment or map context | - | - |
| `hasty_candidates` | minutes | minutes | ways, waterways | existing assignments | - | norms corpus |
| `parking_candidates` | - | - | lots, hardstand | - | - | - |
| `lz_candidates` | slope | open water | power lines, water, roads, lots | - | `ir`, `n3`, `structures`, `imagery` | Mapbox, Google (optional) |
| `egress_routes` | grade | walk-out speed | ways, gates, water | - | - | - |
| `travel_time_rings` | grade | speed | ways, water | - | - | - |
| `nearest_medical_facilities` | - | - | helipads | - | - | HIFLD, OSRM, TIGERweb |
| `populated_areas`, `urban_assignments` | - | - | streets | - | `parcel`, `structures` | norms corpus (target) |
| `unmarked_paths` | benches (opt-in) | - | mapped ways | - | - | Agency inventories, USGS NAIP |
| `shaded_relief`, `slope_shading` | slope | - | ways overlay | - | `r`/`r2`/`r3`, `sf` | - |
| `terrain_metrics`, `coverage_for` | yes | sweep width, speed | ways | assignment, tracks | canopy panel where present | - |
| `prefetch_map` | yes | - | - | assignments | panel sets | - |

## USGS 3DEP - elevation

| | |
|---|---|
| Service | `elevation.nationalmap.gov/arcgis/rest/services/3DEPElevation/ImageServer/exportImage` |
| Module | `sources/dem.py` |
| Resolution | Best available, mosaicked: 1 m lidar where flown, about 10 m elsewhere |
| Used for | Slope, aspect, landforms, cliffs, LZ grading, walking time (Tobler on each step's grade), litter grade limits, profiles, relief |

**Limits.** It is a dynamic mosaic, so the resolution is what you asked for, not what was flown: 1 m over ground surveyed at 10 m is a smooth interpolation. Anything a few pixels wide is smoothed, so an undercut face reads shallower than it is. Bare earth means no boulders, downed timber or brush. Resolution changes conclusions, not just precision: a rock face a couple of metres wide is invisible at the default raster, which is why `prepare_area(resolution_m=...)` exists.

## LANDFIRE LF2024 EVT - vegetation type

| | |
|---|---|
| Service | `edcintl.cr.usgs.gov/arcgis/rest/services/Landfire_LF2024/LF2024_EVT_CONUS/ImageServer/exportImage` |
| Module | `sources/landfire.py`, code table shipped in `sources/data/lf2024_evt.csv`; read against the DEM in `terrain/evt.py` |
| Resolution | 30 m |
| Used for | Off-trail walking factor by lifeform (brush 0.4, timber 0.8, grass 0.9 ...) in the one movement model; sweep width; open water for LZ closures; vegetation on each footprint in `site_facts` |

**Limits.** Type, not density: nothing here measures understory thickness. A 30 m pixel is coarser than many features worth rigging. Lower 48 states only (CONUS). The code table is a snapshot, because the service's own attribute table comes back empty.

## OpenStreetMap via Overpass - ways, water, parking, power, gates

| | |
|---|---|
| Endpoints | `overpass-api.de`, then `overpass.private.coffee` (override with `ZA_OVERPASS_URLS`) |
| Module | `sources/osm.py` (Overpass, the versioned query, tile cache); `terrain/linear.py` classifies what it fetched |
| Query version | 5, stored with the data; older staged ground is topped up on its next reuse |
| Used for | Trails and roads (hasty lines, egress exits, rings, LZ road fact, urban streets and arterials), waterways and shorelines (creek crossings, closures, LZ water), parking lots and public hardstand, power lines (LZ clearance), gates and access tags (egress), boundary classes |

What each query version added: 3 parking lots and hardstand; 4 distribution power lines; 5 road class, access, tracktype and gates.

**Limits.** OSM lacks many social trails, ranch roads and fences, and is volunteer-authored, so coverage is uneven. Overpass is shared and rate-limited; a failed fetch is a warning, and the answer then says unknown rather than none. A regional mirror can answer fast with an empty result, so any mirror added to `ZA_OVERPASS_URLS` must be checked on ground outside its region first.

## CalTopo map API - the operational map

| | |
|---|---|
| Endpoint | `https://{host}/api/v1/map/{map_id}/since/{token}` (public maps); `caltopo_python` for authenticated reads |
| Host | `caltopo.com`, or a team subdomain with `ZA_CALTOPO_HOST` |
| Credential | None for public maps; a read-only team key (`cts.ini` or `ZA_CALTOPO_ID` / `ZA_CALTOPO_KEY`) for private ones |
| Used for | Assignments and their boundaries, tracks for coverage, markers and shapes, existing assignments that hasty lines overlap, the boundary check behind every `staleness` block |

**Limits.** It holds no terrain. It is the live state of the map, so an answer about it is compared and revalidated, never assumed current.

## CalTopo WMS layers - rendered map panels

| | |
|---|---|
| Endpoint | `https://{host}/api/{wms_token}/wms` |
| Credential | `ZA_WMS_TOKEN`, from the API Access block on the CalTopo account page |
| Module | `caltopo/wms.py`, as the `caltopo_wms` source in `sources/caltopo_wms.py` |

| Layer | CalTopo name | Used for |
|---|---|---|
| `imagery` | Imagery | LZ imagery chip (first source); `prefetch_map` imagery set |
| `n3` | NAIP 2019 to 2021 | Tree detection (cast shadow and green crown) for LZ closures; second LZ chip |
| `ir` | NAIP False Color IR | Canopy proxy (R-G)/(R+G) for LZ grading and debrief canopy |
| `structures` | Structures | LZ building clearance; roofs on lots and house markers in urban search |
| `parcel` | Parcels | Lot lines that urban blocks are built from |
| `r`, `r2`, `r3` | Relief Normal / Enhanced / Terrain | `shaded_relief` |
| `sf` | Slope Angle Shading | `slope_shading`, decoded to bands and compared with the DEM's slope |
| `mbt`, `cm5`, `mbr`, `mvum` | Topo, 5 m contours, roads, MVUM | `prefetch_map` panel sets for offline use |

**Limits.** Panels are rendered images, not data: a lot line CalTopo does not draw joins two lots, and a house missing from the structures layer leaves its lot reading vacant. `sf` is read as categories and resampled nearest-neighbour; its legend is unverified, and each answer says so. Without the token `lz_candidates` and `populated_areas` refuse rather than run on less.

## Mapbox and Google Satellite - extra LZ chips

| | |
|---|---|
| Mapbox | `api.mapbox.com/styles/v1/mapbox/satellite-v9/static/`, with `ZA_MAPBOX_TOKEN` |
| Google | `maps.googleapis.com/maps/api/staticmap`, with `ZA_GOOGLE_MAPS_KEY` |
| Module | `sources/static_imagery.py` |
| Used for | Extra 200 m imagery chips around each landing zone, cut after the CalTopo chips, for a person or a vision model to look for boulders and trees the elevation model cannot see |

Both are optional. Every chip carries an `attribution` field that must be shown beside it: "© Mapbox © OpenStreetMap © Maxar", "Imagery © Google", "CalTopo" or "CalTopo, USDA NAIP". Google's terms restrict how its static images may be used; a deployment must satisfy itself of that before setting the key. A key never appears in a log or warning.

## USGS NAIP imagery - bare corridors

| | |
|---|---|
| Service | `imagery.nationalmap.gov/arcgis/rest/services/USGSNAIPImagery/ImageServer`, then `USGSNAIPPlus` (override with `ZA_NAIP_URLS`) |
| Module | `sources/naip.py`; the bare-corridor test is `planning/imagery.py` |
| Used for | `unmarked_paths`: whether a candidate line runs along a corridor barer than the ground beside it (NDVI from red and near-infrared) |

Since 0.42.0 this is a check reported on each line, not a sighting: it changes no tier or order.

**Limits.** Not a road map: a firebreak or dry creek bed is a bare corridor too, and a road under closed canopy is not. Late-summer grass reads bare everywhere. Slow; a tile that cannot be fetched leaves its lines `bare: null`, not looked at. This is the USGS service, read directly for its near-infrared band; LZ tree detection uses CalTopo's `n3` instead.

## Agency road and trail inventories - what OSM has not got

| Agency | Service |
|---|---|
| Forest Service | `apps.fs.usda.gov/arcx/rest/services/EDW/EDW_RoadBasic_01/MapServer/0` (system roads), `/1` (closed to motorized use); `EDW_TrailNFSPublish_01/MapServer/0` (system trails) |
| BLM | `gis.blm.gov/arcgis/rest/services/transportation/BLM_Natl_GTLF_Public_Display/MapServer`, layers 0-7 (roads and trails by what they are managed for) |
| USGS | `carto.nationalmap.gov/arcgis/rest/services/transportation/MapServer` (trails, 4WD roads, closed roads) |

Module `sources/agency.py`, read by `unmarked_paths`, cached per staged area.

**Used for.** Roads and trails an agency has on record that OpenStreetMap lacks - most usefully a closed Forest Service road that is still a walkable bench. Each record keeps its agency's own detail (maintenance level, surface, what BLM manages it for).

**Limits.** Not current: a line is where a road was surveyed, maybe decades ago. The National Map republishes other agencies' lines, so agreement is counted by lineage, not by service. Placement is good to about 12 m. Each agency's layers stop at its own land. No inventory maps game trails. Closed BLM routes are probably not in the public display.

## HIFLD Hospitals - hospitals, trauma levels, helipads

| | |
|---|---|
| Service | FEMA-maintained copy of the HIFLD Hospitals layer on ArcGIS Online (override with `ZA_HOSPITALS_URL`) |
| Module | `sources/hifld.py`; ranked in `planning/medical.py` |
| Used for | Open acute-care hospitals, adult and pediatric trauma levels, helipad flag, phone and address |

HIFLD Open, the original home, was retired in 2025; this copy keeps the same fields. Helipads are cross-checked against OpenStreetMap `aeroway=helipad|heliport` within 300 m.

**Limits.** Designations are as last validated (each row's `validated`; some records are a decade old). The trauma field is free text, and state-specific codes are kept as written. It has errors: a children's hospital is never offered as an adult trauma center, and one campus listed several times is shown once. Nothing here says whether an emergency department is open or on diversion.

## OSRM - road distance and drive time

| | |
|---|---|
| Service | `router.project-osrm.org` (override with `ZA_OSRM_URL`) |
| Module | `sources/osrm.py` |
| Used for | Road distance and free-flow car time to each hospital, and `road_start`, where the point joins the road network |

**Limits.** Free-flow time: no traffic, closures or lights and sirens. It starts at the nearest routable road, which may be private or across a river; a warning fires when that is over 200 m away. The default host is the OSRM project's public demo, meant for light use; an agency that leans on it should run its own instance.

## US Census TIGERweb - is the point in the US

| | |
|---|---|
| Service | `tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/...` States layer (override with `ZA_US_STATES_URL`) |
| Module | `sources/tigerweb.py` |
| Used for | `point.in_us`: the hospital list is US-only, so a point in Canada, Mexico or offshore is warned of rather than sent to a far US hospital |

**Limits.** State polygons stop at the shoreline, so a point offshore reads as outside. A failed lookup is a warning and `in_us` is null; hospitals are still returned.

## Assignment norms corpus - what real assignments look like

Not a live service: a measured file shipped in the package, `planning/data/assignment_norms.json`. It holds the sizes, shapes, effort and boundary habits of several thousand past assignments, kept in hectares and converted to acres on the way out.

**Used for.** `assignment_norms`; the band flags on hasty candidates; the default `target_acres` of urban assignments (25 acres for a ground team).

**Limits.** It describes one team's practice. Another agency should supply its own file with `--norms` or `ZA_ASSIGNMENT_NORMS` rather than inherit these defaults.

## PyPI - updates

`pypi.org/pypi/sar-geo-mcp/json` tells `check_for_update` and the desktop extension's launcher the newest release. Offline, the launcher runs the copy it already has.

## See also

- [[Concepts]] - unknown is null, staleness and provenance
- [[Install and keys|Install-and-keys]] - setting each key
- [[Staging]] - when each source is fetched and cached
- [[Offline cache|Offline-cache]] - what can be fetched ahead of time
