`unmarked_paths` lists roads and trails the land agencies have **on record** that the map does not show. It reads the Forest Service, BLM and USGS inventories for the staged box, keeps what lies off every mapped way, checks each line against NAIP aerial imagery, and ranks the lines by how many independent sources saw each. It needs a staged handle, and the network on the first call. Nothing here is a verified route: an agency line is where a road was surveyed, perhaps decades ago.

"Unmarked" means not in the staged OpenStreetMap ways, which nearly every map app draws, CalTopo's base layers included. It does not mean absent from every map.

## At a glance

| Tool | Question it answers | Needs |
|---|---|---|
| `unmarked_paths` | Which roads and trails do the agencies have on record that this map lacks, and who saw each? | any staged handle; network on the first call |

No scenario calls it. Use it beside [[Hasty lines and boundaries|Hasty-lines-and-boundaries]] (a closed road a lost person may walk) and [[Egress]] (a way out the map does not draw). Judge a candidate by eye on `shaded_relief`'s images ([[Relief and slope|Relief-and-slope]]).

## How it works

Feature wrapper: `src/sar_geo_mcp/features/unmarked_paths.py`. Domain: `src/sar_geo_mcp/planning/unmarked_paths.py`, with `sources/agency.py` (the inventories), `sources/naip.py` and `planning/imagery.py` (the imagery check), `terrain/unmarked.py`, `terrain/bridges.py` and `terrain/lineaments.py`.

1. **Fetch the agency layers** for the staged box and cache them with the ground (`agency_ways.json`). A source that answered is reused until `refresh=True`; a failed one is asked again next call.
2. **Keep what is unmarked.** Each agency piece farther than 25 m from every mapped trail, track or road for at least `min_length_m` is kept. An agency road under a mapped power line is still unmarked: only ways a person travels count as mapped.
3. **Terrain, only when named.** With `terrain` in `sources`, find benches in the elevation as `shaded_relief` does, farther than 15 m from any mapped way, and add a warning that the source is experimental.
4. **Fuse.** Pieces from different sources along the same ground (within the tolerance for at least half their length) become one candidate.
5. **Count lineages, not layers.** The National Map republishes other agencies' lines, so each USGS record counts under the agency that made it. One survey never counts twice.
6. **Check on imagery.** With `imagery`, test each candidate on NAIP for a corridor barer (lower NDVI) than the ground 8 m either side, the way a dirt road reads. This is reported as `imagery.bare` and **never** counted as a sighting: it changes no tier and no order.
7. **Bridges.** Join a line's end across flat ground to the nearest other line or mapped way within 40 m, where a line fades out at a junction or landing.
8. **Rank** by tier, then by number of independent sources; within that, a line hugging a mapped way goes last, then longest first. Return `limit` of them and write every one to the CalTopo file.

### Sources

| Source | What it reads | Lineage |
|---|---|---|
| `usfs_roads` | Forest Service road inventory: system roads and those closed to motorized use. A closed road (maintenance level 1) is often still a walkable bench and often missing from OSM. | `usfs` |
| `usfs_trails` | Forest Service system trails. | `usfs` |
| `blm` | BLM Ground Transportation Linear Features, public display service, all eight layers (roads and trails by what each is managed for). | `blm` |
| `usgs_trails`, `usgs_roads` | The National Map's trails, 4WD roads and closed roads. | the agency that made the line, read from its originator field |
| `imagery` | USGS NAIP aerial imagery: a check on every line found, not a line source. | none (never a sighting) |
| `terrain` | **Experimental, only when named.** Benches in the elevation model. | `terrain` |

With `sources` null, the call reads every agency source plus `imagery`, and not `terrain`. None needs a credential.

**BLM routes.** The kind (road or trail) and `detail.managed_for` come from the layer a route was read from: public motorized, limited public motorized, public non-motorized, public non-mechanized, public use, or not assessed for public use. A route managed for limited public motorized use, or not assessed for public use, says so in `status`, beside any access restriction BLM records ("Unknown" and "All" are no restriction). The public display is not known to carry routes BLM has designated closed.

### Tiers

| Tier | Meaning | Colour in the CalTopo file |
|---|---|---|
| `corroborated` | Two or more independent lineages saw it. | magenta |
| `agency_record` | One land agency's inventory only. | orange |
| `terrain_only` | A bench in the elevation only (only when `terrain` was named). Read the noise floor first. | gold |
| bridge | A join across flat ground, never a detection. | green |

## unmarked_paths

### Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `handle` | string | required | Any staged handle. |
| `sources` | list or null | `null` | Any of `usfs_roads`, `usfs_trails`, `blm`, `usgs_trails`, `usgs_roads`, `terrain`, `imagery`. Null is every agency source plus `imagery`; `terrain` is read only when named. Any other value is refused. |
| `known_tolerance_m` | number or null | `null` | Distance from a mapped way within which a line counts as mapped. Null uses 25 m for agency lines and 15 m for benches. Must be positive. |
| `track_width_m` | number | `4.0` | Tread width the bench finder looks for (terrain only). `1.0` on 1 m ground may find a deeply cut game trail, with more noise. |
| `min_length_m` | number | `50.0` | Shortest unmarked run kept. Must be positive. |
| `limit` | integer or null | `null` | Candidates returned. Null is 50; 0 returns all. The file is bounded separately. |
| `refresh` | boolean | `false` | Fetch the agency layers and imagery again instead of reading the cache. |
| `write_geojson` | boolean | `true` | Write the CalTopo file `exports/unmarked-paths.geojson` beside the staged ground. |
| `geojson_limit` | integer | `0` | Candidates in the file. 0 writes every one. |
| `bridges` | boolean | `true` | Join line ends across flat ground. |

### Output

| Field | Type | Meaning |
|---|---|---|
| `candidates[]` | list | Ranked as above. Fields below. |
| `candidates[].id`, `tier`, `kind`, `name`, `ref`, `status` | | `kind` is `road`, `trail` or `bench`. Agency lines carry their own name, number and status (for example "closed (maintenance level 1)", "limited public motorized use"). |
| `candidates[].length_m` | number | Length of the unmarked line. |
| `candidates[].independent_sources` | list | The lineages that saw it. |
| `candidates[].sightings[]` | list | Every source's piece: `source`, `lineage`, `layer`, `kind`, `name`, `ref`, `status`, `coverage` (share of the line it covers). |
| `candidates[].detail` | object or null | The record's own detail. Forest Service roads: `maintenance_level`, `surface`, `open_to`, `route_status`. Trails: class, type, tread width. BLM: `managed_for`, `mode`, `surface`, `accuracy_ft`. Benches: `sinuosity`, `mean_width_m`, `end_to_end_bearing_deg`, `traced_by`. |
| `candidates[].imagery` | object or null | `bare`, `along_ndvi`, `flank_ndvi`, `coverage`. Null when `imagery` was not asked for; `bare: null` means NOT LOOKED AT. |
| `candidates[].nearest_mapped`, `median_distance_to_mapped_m`, `close_to_mapped` | | The nearest mapped way and its distance. `close_to_mapped` true (median under 60 m) means it may be that way, drawn elsewhere by another survey. |
| `candidates[].points` | object | `start`, `middle`, `end` to navigate to. |
| `candidates[].bridged_to`, `geometry` | | Bridge ids at its ends; the line, WGS84. |
| `bridges[]` | list | The bridges touching the candidates returned: `id`, `from`, `end`, `to`, `to_mapped`, `length_m`, `steepest_deg`, `p80_deg`, `imagery`, `geometry`. |
| `summary` | object | `count`, `total_before_limit`, `bridges` (all found), `by_tier`, `truncated_to`, `osm_available`, `terrain` (null unless named: `lineaments`, `per_km2`, `noise_floor_per_km2`, `ground_km2`). |
| `sources` | object | One entry per source asked: `status` (`ok`, `partial` for imagery, `failed`), `reason`, `features`, `km_on_ground`, `km_unmarked`, `pieces`, `fetched_at`. Imagery: `tiles`, `missing`, `pixel_m`, `checked`, `bare`, `not_looked_at`. |
| `export` | object or null | `path`, `features`, `bridges`, `how_to_import`. Null with `write_geojson: false`. |
| `georeference` | object | The staged raster's CRS, size, pixel size and corners. |
| `assumptions` | object | Tolerances, tiers, the independence rule, default sources, the imagery role and test, bridge method, game trails. |
| `warnings` | list | A failed source or imagery tiles, terrain experimental, the limit, missing OSM. |
| `staleness` | object | See [[Concepts]]. |

### Example call

The default: every agency source and the imagery check, 50 returned, every one in the file.

```json
{ "handle": "<handle from prepare_area>" }
```

Forest Service roads only, every candidate, no file:

```json
{ "handle": "<handle from prepare_area>", "sources": ["usfs_roads"], "limit": 0, "write_geojson": false }
```

With the experimental benches added, after the agency layers changed:

```json
{
  "handle": "<handle from prepare_area>",
  "sources": ["usfs_roads", "usfs_trails", "blm", "usgs_trails", "usgs_roads", "imagery", "terrain"],
  "refresh": true
}
```

### The CalTopo file

With `write_geojson` (the default), the candidates go to `exports/unmarked-paths.geojson` beside the staged ground. In CalTopo: Import, choose the file. Each candidate arrives as a line Shape coloured by tier, its title built as "Unmarked? Rd <number> <name> (<status>)" ("Bench?" for a terrain line), with the evidence in its description; bridges arrive green. Every feature sits in one CalTopo folder ("SAR Geo Unmarked paths ..."), so an import lands as one group to move or delete. Nothing is sent to CalTopo.

The file holds every candidate by default (`geojson_limit=0`), not only the `limit` returned: a road found in short pieces ranks low, and a planner looking at the map should still see it. To hand the file to the person asking, copy it out with `save_export`.

### Nulls and unknowns

- A failed source is `status: failed` in `sources` with a warning: its lines are NOT LOOKED FOR, never "none here".
- `imagery.bare` null on a line means its tiles could not be read: NOT LOOKED AT. A partial imagery fetch says how many tiles were missing.
- With no `osm.json` staged, nothing is known to be mapped, every line is offered as unmarked, and a warning says so.
- A bridge with `to: null` and `to_mapped: null` ends on a mapped way with no name; the CalTopo file says "mapped way (unnamed)".

## Limits

- **Nothing here is a verified route.** An agency line is where a road was surveyed, not proof it is passable now: a closed road may be overgrown or washed out.
- **Terrain is experimental.** A bench is ground flatter than the slope around it, which a ridge crest or a channel bottom is as much as a cut road. On four public-land areas 82-99 % of its benches sat on a crest or in a channel. Read `terrain_only` lines as places to look, and `summary.terrain` before the list.
- **Imagery agrees, it does not prove.** On a measured test 8 of 10 elevation lines passed it and about 10 % of random lines did. A road under closed canopy, or in late-summer grassland where everything reads bare, can fail it; a firebreak, a fence clearing or a dry creek bed can pass it.
- BLM's public display is not known to carry routes BLM has designated closed - the ones most likely missing from OSM.
- Game trails are in no source, and are mostly too narrow for the elevation model. See `assumptions.game_trails`.
- The first call fetches the agency layers and the imagery tiles (imagery alone about 15-60 s). Later calls read the cache.
- The `bridges` list holds only the bridges touching the returned candidates; `summary.bridges` and the file count all of them.

## Python use

```python
from sar_geo_mcp.config import CaltopoConfig
from sar_geo_mcp.context import ServerContext
from sar_geo_mcp.features.unmarked_paths import unmarked_paths

ctx = ServerContext.build(CaltopoConfig.from_env())
found = unmarked_paths(ctx, "<handle from prepare_area>", limit=0)
for c in found["candidates"]:
    print(c["id"], c["tier"], c["kind"], c["name"], c["status"], c["length_m"])
for name, source in found["sources"].items():
    print(name, source["status"], source.get("reason"))
if found["export"]:
    print(found["export"]["path"])
```

Called directly, `sources` is not checked by the schema; an unknown name is still refused with a `ValueError` listing the ones it knows.

## See also

[[Home]] · [[Architecture]] · [[Concepts]] · [[Staging]] · [[Relief and slope|Relief-and-slope]] · [[Hasty lines and boundaries|Hasty-lines-and-boundaries]] · [[Egress]]
