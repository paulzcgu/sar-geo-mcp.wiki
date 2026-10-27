Three components that hand over what one external data source holds for an area, as the source gives it: an elevation grid, a vegetation map, a CalTopo map panel, NAIP or Mapbox imagery, OpenStreetMap ways with their tags, the land agencies' road records, hospitals. New in 0.43.0.

**Raw data, not an answer.** These carry none of the checks the planning tools make: no closures, no unknown-is-null reading, nothing about what was not looked at. An empty OpenStreetMap answer is not "no trail here". When a planning tool answers the question - `hasty_candidates`, `lz_candidates`, `unmarked_paths`, `nearest_medical_facilities` - use it; use these for what no tool asks, or to look at the evidence behind an answer. Every answer says so in its `note`.

## At a glance

| Tool | Question it answers | Needs |
|---|---|---|
| `list_data_sources` | What sources are there, can I use each now, and which tool pulls it? | Nothing |
| `fetch_raster` | What does this source's image of the area look like? | A staged handle, or a centre and radius; a key for keyed sources |
| `query_features` | What features does this source have over the area? | A staged handle, or a centre and radius |

No scenario calls these. Each source is described on [[Data sources|Data-sources]].

## How it works

Module: `components/sources.py`, over the source classes in `sources/` (see [[Architecture]]).

- **The area** is a staged `handle` (its manifest's box, the planning buffer included) or `center_latitude`, `center_longitude` and `radius_m`, at most 4,500 m - the largest `prepare_area` stages. Give one or the other, not both.
- **Files, not pixels.** A raster is saved under the source's own cache folder (`<cache>/<source name>/`) and the answer gives its path and a short summary. Features come back inline up to `limit` (at most 200), and all of them go into a GeoJSON file. [[save_export|Setup-and-files]] hands either file to the person.
- **Pullable or not.** A source whose terms restrict how its data may be used is not offered: Google Satellite is used for landing-zone chips only. A source that needs a key refuses until the key is set, naming the variable.
- **Failure is an error.** A source that cannot be reached is refused with its type and status, never answered as empty. For the agency inventories, one inventory failing while others answer is a warning.
- **Attribution travels with the data.** Every answer carries the source's `attribution`; show it beside anything drawn from it.

## list_data_sources

### Inputs

None.

### Output

`sources`, one per source, and `note`:

| Field | Meaning |
|---|---|
| `name` | What `fetch_raster` and `query_features` take as `source` |
| `title`, `provider`, `coverage` | What it is, who publishes it, where it has data |
| `kind` | `raster`, `features` or `service` |
| `attribution` | The credit to show beside anything drawn from it |
| `native_resolution_m` | The source's own pixel size, or null |
| `key` | The environment variable its key is read from; null when none is needed. Never the key |
| `url_override`, `endpoint_overridden` | The variable that replaces its endpoint, and whether it is set |
| `ready`, `not_ready_because` | Whether it can be used now, and if not, which variable to set |
| `pullable` | False when its terms keep it to the tools that use it |
| `shared_service` | A public, rate-limited service: keep requests few |
| `notes` | What it cannot tell you; for `caltopo_wms`, its layers |
| `pull_with` | `fetch_raster`, `query_features`, or null for a service (a road router, a state lookup) the planning tools call themselves |

### Example call

```json
{}
```

## fetch_raster

### Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `source` | `usgs_3dep` \| `landfire_evt` \| `caltopo_wms` \| `usgs_naip` \| `mapbox_satellite` | required | The raster source |
| `handle` | string | null | A staged handle; or give the centre and radius |
| `center_latitude`, `center_longitude` | number | null | The centre, WGS84 |
| `radius_m` | number | null | Above 0, at most 4,500 |
| `pixel_m` | number | the source's own | Ground metres per pixel. A side is capped at 2,048 px, with a warning |
| `layer` | string | null | For `caltopo_wms` only, and required there: a CalTopo layer key such as `sf` (slope shading), `imagery`, `n3`, `parcel`, `structures`, `mbt` |

LANDFIRE and NAIP have one pixel size - the service's own - so `pixel_m` does not change them.

### Output

| Field | Meaning |
|---|---|
| `path` | The saved file, under `<cache>/<source name>/` |
| `bbox_3857`, `crs` | The box the image covers, in Web Mercator |
| `width_px`, `height_px`, `pixel_m` | Its size, and the ground size of a pixel as fetched |
| `summary` | A GeoTIFF's format, bands and type, with band 1's min, max and mean; for `landfire_evt`, the ten commonest vegetation classes with their lifeform, name and share; for a PNG or JPEG, its format alone |
| `attribution`, `area`, `warnings`, `note` | As above |

### Example call

```json
{
  "source": "usgs_3dep",
  "center_latitude": 37.4244,
  "center_longitude": -122.3151,
  "radius_m": 800,
  "pixel_m": 5
}
```

A CalTopo slope-shading panel over staged ground:

```json
{ "source": "caltopo_wms", "handle": "<handle from prepare_area>", "layer": "sf" }
```

## query_features

### Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `source` | `osm` \| `agency_ways` \| `hifld_hospitals` | required | The feature source |
| `handle`, `center_latitude`, `center_longitude`, `radius_m` | | null | The area, as for `fetch_raster` |
| `filters` | object | null | By source, below |
| `limit` | integer | 200 | How many features come back inline, 0 to 200. The file holds them all |

**Filters by source:**

- `osm`: tag to value - `true` for any value, a string, or a list of strings. Only the tags the staging query fetches are there: highways, waterways, water edges, power lines, railways, barriers, pipelines, reservoirs, parking, gates and public sites. It reads the tiles staging cached, so over staged ground it costs Overpass nothing.
- `agency_ways`: `{"source": [...]}` from `usfs_roads`, `usfs_trails`, `blm`, `usgs_trails`, `usgs_roads`; all when not given.
- `hifld_hospitals`: `{"where": "<ArcGIS where clause>"}`; open hospitals by default. The search reaches the corners of the area's box.

### Output

| Field | Meaning |
|---|---|
| `total` | Every feature found |
| `features` | The first `limit`, as GeoJSON in WGS84. OSM features carry `osm_type`, `osm_id` and `tags`; agency records their inventory's own detail and `lineage`; hospitals HIFLD's attributes |
| `returned` | How many came back inline |
| `path` | All of them, as one GeoJSON file |
| `attribution`, `area`, `filters`, `warnings`, `note` | As above |

### Example call

Tracks and paths around a point:

```json
{
  "source": "osm",
  "center_latitude": 37.4244,
  "center_longitude": -122.3151,
  "radius_m": 1000,
  "filters": { "highway": ["track", "path"] },
  "limit": 50
}
```

Gates on staged ground:

```json
{ "source": "osm", "handle": "<handle from prepare_area>", "filters": { "barrier": true } }
```

## Limits

- Raw data: none of the planning tools' checks, and absence is not proof.
- OpenStreetMap through `query_features` holds only what the fixed staging query fetches, and an area not staged before costs one Overpass fetch per tile.
- Areas are at most 4,500 m in radius, and rasters at most 2,048 px a side.
- A summary is a few numbers about band 1; read the file for more.

## Python use

The tools are thin over the source classes, which any Python code can use directly:

```python
from sar_geo_mcp.sources import Area, get

area = Area.around(37.4244, -122.3151, 800)
dem = get("usgs_3dep")(cache_dir="cache").fetch(area, 320, 320)
ways = get("osm")(cache_dir="cache").query(area, filters={"highway": "track"})
print(dem.path, ways.total, ways.attribution)
```

Or the tools as plain functions: `from sar_geo_mcp.components.sources import fetch_raster, query_features`, each taking a `ServerContext` first.

## See also

- [[Data sources|Data-sources]] - every source, what it is used for and its limits
- [[Architecture]] - the `sources/` package and how to add a source
- [[Setup and files|Setup-and-files]] - `key_status` and `save_export`
- [[Offline cache|Offline-cache]] - where each source's files are kept
