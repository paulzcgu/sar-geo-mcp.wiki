A command post is often somewhere with no signal, and finding that out at the trailhead is too late. Three component tools manage the local cache: `prefetch_map` fills it before signal is lost, `cache_status` reports what it holds, and `evict_cache` trims it under a size ceiling. The two that can download or delete only report until you pass `execute=true`.

## At a glance

| Tool | Question it answers | Needs |
|---|---|---|
| [`prefetch_map`](#prefetch_map) | What would it cost to cache this map's ground - and then fetch it? | a map id; the WMS token for basemap panels |
| [`cache_status`](#cache_status) | What does this machine hold, by tier and by layer? | nothing |
| [`evict_cache`](#evict_cache) | What would go to bring the cache under a ceiling - and then remove it? | a ceiling |

No scenario calls these tools. All three live in `src/sar_geo_mcp/components/cache.py`.

```mermaid
flowchart LR
  M([Map id, on wifi]) --> P1["prefetch_map, execute=false"]
  P1 --> Q{estimate OK?}
  Q -->|yes| P2["prefetch_map, execute=true"]
  P2 --> C[(cache)]
  C --> S[cache_status]
  S --> T{too big?}
  T -->|yes| E["evict_cache, execute=false, then true"]
  C -.->|elevation tiles from disk| ST[prepare_terrain]
```

## How it works

- **The cache directory** is `ZA_CACHE_DIR`. From source it defaults to `./cache` where the server starts; under the Claude Desktop extension it is the system cache folder (`~/Library/Caches/sar_geo` on macOS, `%LOCALAPPDATA%\sar_geo\cache` on Windows). See [[Install and keys|Install-and-keys]].
- **One folder per source** (since 0.43.0): `usgs_3dep/`, `landfire_evt/`, `osm/`, `caltopo_wms/` and the rest, each named for its source, beside `staged/` (staged ground) and `caltopo-state/` (map reads). A cache from an older release is moved into these folders the first time each source is used - a rename, never a download. See [[Data sources|Data-sources]].
- **An index** (`cache/index.py`, an SQLite file in the cache) records each file's tier, layer, size and last use. The index is metadata, not truth: a broken index never fails a download; the cost is a slightly wrong size report.
- **Two tiers:**

| Tier | What | Expires | Evicted by |
|---|---|---|---|
| `static` | elevation, vegetation, OpenStreetMap, basemap and imagery tiles | never; keyed by geography and shared between assignments | `evict_cache`, least recently used first |
| `mutable` | CalTopo map state | by age, because a map changes during an operation | never by `evict_cache`: it is kilobytes, and offline it may be the only copy of the map there is |

- **Prefetch planning** (`prefetch.py`) clusters the map's features, decides which ground needs which tiles, and checks which tiles are already on disk.
- **Eviction** (`cache/evict.py`) is plumbing. It does not know which tiles staged ground rests on; `staging.tiles_in_use` works that out, and `evict_cache` hands those keys over as protected.

## prefetch_map

Walks a map, works out which ground its features sit on, and pulls those tiles down. The first call is an estimate and downloads nothing. Nothing here silently pulls a gigabyte down a tethered phone.

Features within 2,000 m of each other are one cluster: one piece of country. A cluster with no assignment and more than 25,000 m from every cluster that has one is skipped and listed in `skipped` with the reason - that is somebody's hospital pin or a staging area two counties away, not search ground. Only assignments get elevation tiles.

### Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `map_id` | string | required | The CalTopo map id. |
| `public` | boolean | `true` | Read the map by the public endpoint. `false` reads through the CalTopo credential. |
| `execute` | boolean | `false` | `false` estimates only. `true` downloads. |
| `budget_mb` | number | `500.0` | With `execute`, stop once this many MB are written to disk. |
| `include_panels` | boolean | `true` | Also cache CalTopo basemap panels (topo, slope, imagery, vegetation, contours, roads). Needs `ZA_WMS_TOKEN`; elevation needs none. |

### Output with `execute=false`

| Field | Type | Meaning |
|---|---|---|
| `map_id` | string | The map. |
| `tiles_missing`, `tiles_already_cached` | integer | Tile counts over every layer. |
| `estimated_bytes`, `estimated_mb` | number | Estimated download, from measured average tile sizes. |
| `clusters[]` | list | Each kept cluster: `labels` (first 12), `feature_count`, `span_m`, `has_assignment`. |
| `skipped[]` | list | Each cluster left out: `labels` (first 12) and `reason`. |
| `by_layer` | object | `missing`, `cached`, `estimated_mb` per layer name. See [Limits](#limits). |
| `executed` | boolean | `false`. |
| `panels_included` | boolean | `true` when a WMS token is configured and `include_panels` is true. |
| `note` | string | Only when panels were asked for and no WMS token is configured. |

### Output with `execute=true`

| Field | Type | Meaning |
|---|---|---|
| `map_id` | string | The map. |
| `tiles_fetched`, `bytes_written`, `mb_written` | number | What was downloaded. |
| `stopped_early` | boolean | `true` when the budget was reached. Never silent. |
| `budget_bytes` | integer | The budget. |
| `failures`, `failure_count` | list, integer | Up to 20 failed fetches (layer, tile and exception type - never the URL), and how many failed. One bad tile does not stop the rest. |
| `cache_total_bytes` | integer | Cache size after the run. |
| `executed` | boolean | `true`. |

### Example call

First the estimate:

```json
{ "map_id": "ABC1234", "execute": false }
```

Read `estimated_mb` and `skipped`. If the estimate is acceptable, download with a budget:

```json
{ "map_id": "ABC1234", "execute": true, "budget_mb": 200 }
```

### Notes

- The estimate uses average tile sizes. The budget is enforced against bytes actually written.
- The WMS token travels in the request URL. It is never logged, put in a filename or returned.

## cache_status

What this machine has cached: file count, size, and the split by tier and by layer.

### Inputs

None.

### Output

| Field | Type | Meaning |
|---|---|---|
| `files`, `bytes`, `mb` | number | Totals in the index. |
| `by_tier` | object | `static` and `mutable`, each with `files` and `bytes`. |
| `by_layer` | object | `files` and `bytes` per layer: for example `dem`, `dem-mosaic`, `evt`, `osm`, `caltopo-state`, and `wms:<layer>` / `wms-panel:<layer>` for CalTopo raster layers. |
| `cache_dir` | string or null | The cache directory, as an absolute path. Null, with a `note`, when caching is off. |

### Example call

```json
{}
```

Elevation (`dem`, `dem-mosaic`) and NAIP imagery (`wms:n3`, `wms-panel:n3`) usually hold most of the space.

### Notes

- It reports what the index has seen. A file written before the index existed is on disk but not counted.

## evict_cache

Brings the static tier back under a size ceiling, least recently used first. It reports by default and deletes only with `execute=true`: removing cached ground from a laptop that may be about to lose connectivity is not something to do on a guess.

### Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `ceiling_mb` | number | `5000.0` | The size the static tier must fit under. |
| `execute` | boolean | `false` | `false` reports what would go. `true` deletes it. |

### Output

| Field | Type | Meaning |
|---|---|---|
| `would_evict` | integer | Files that go (or would go). |
| `mb_freed`, `mb_remaining` | number | Space freed, and the size left. |
| `protected_by_staged_assignments` | integer | Tiles kept because staged ground rests on them. |
| `unindexed_files_left_alone` | integer | Files the index has never seen; never touched. |
| `examples` | list | Up to 10 file names that go. |
| `ceiling_mb` | number | The ceiling. |
| `executed` | boolean | Whether anything was deleted. |
| `removed` | integer | With `execute=true` only: files actually deleted. A file already gone or locked is skipped, not an error. |

### Example call

A dry run against a 500 MB ceiling:

```json
{ "ceiling_mb": 500, "execute": false }
```

Then, after reading `examples` and `mb_freed`:

```json
{ "ceiling_mb": 500, "execute": true }
```

`unindexed_files_left_alone` can change between two calls when other tools are staging ground at the same time.

## Limits

- **Only assignments get elevation tiles.** Markers, lines and shapes away from assignments are not cached as terrain. Tiles for every feature on a busy map would mostly be for markers no tool renders.
- **`by_layer` in a prefetch estimate keeps one entry per layer name.** Several basemap panel sets share the name `panel` (imagery sets are `panel-imagery`), so only the last of them survives in `by_layer`. Read `tiles_missing` and `estimated_mb` for the totals.
- **Only the static tier is evicted.** Map state is never evicted by size.
- **Tiles under staged ground are never evicted.** Deleting them would turn the next question on that handle into a refetch, or an error mid-debrief.
- **A file with no index entry is never evicted.** It has no last-use time, so there is no honest basis for ranking it.
- **Prefetch fetches elevation and basemap panels only.** Vegetation (LANDFIRE) and OpenStreetMap are fetched when ground is first staged, and hospitals, road routing and agency inventories when a tool asks for them. To have everything offline, also stage the ground you expect to need (`prepare_terrain`, `prepare_area`) while there is still signal; staged ground is then answered from disk.

## Python use

```python
from sar_geo_mcp.config import CaltopoConfig
from sar_geo_mcp.context import ServerContext
from sar_geo_mcp.components.cache import prefetch_map, cache_status, evict_cache

ctx = ServerContext.build(CaltopoConfig.from_env())
plan = prefetch_map(ctx, "ABC1234")                 # estimate only
if plan["estimated_mb"] < 200:
    done = prefetch_map(ctx, "ABC1234", execute=True, budget_mb=200)
    print(done["mb_written"], done["stopped_early"])

print(cache_status(ctx)["mb"])
print(evict_cache(ctx, ceiling_mb=2000)["would_evict"])  # dry run
```

## See also

[[Home]] · [[Concepts]] · [[CalTopo map reads|CalTopo-map-reads]] · [[Staging]] · [[Install and keys|Install-and-keys]]
