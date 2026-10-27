Two raster tools on staged ground. `shaded_relief` shows what the ground looks like and measures **lineaments** - linear features in the elevation that no mapped way explains. `slope_shading` puts CalTopo's slope-angle shading beside this package's own slope and returns the patches where CalTopo reads **steeper**. Both take any staged handle. Neither gives a verdict: a lineament is somewhere to look, not a road, and which slope disagreement matters is the agency's call.

## At a glance

| Tool | Question it answers | Needs |
|---|---|---|
| `shaded_relief` | What does this ground look like, and which linear features has OpenStreetMap not got? | any handle; the WMS token only for CalTopo's own relief images |
| `slope_shading` | Where does CalTopo's slope shading read steeper than the elevation model? | any handle and the CalTopo WMS token |

No scenario calls either. Their natural neighbours: [[Unmarked roads and trails|Unmarked-roads-and-trails]] reads the same benches as an experimental source; a `steeper_in_caltopo` patch goes straight into `site_facts` or `identify_features` (`cliff_pitch`) on [[Ground facts|Ground-facts]].

## How it works

Feature wrapper: `src/sar_geo_mcp/features/relief.py`. Domain: `src/sar_geo_mcp/planning/rasters.py`, with `terrain/hillshade.py`, `terrain/lineaments.py` and `caltopo/shading.py`.

### shaded_relief

1. Render a local multi-azimuth hillshade from the staged elevation: azimuths 315, 0, 45 and 90 degrees, sun at 30 degrees.
2. Paint the staged OpenStreetMap ways, and a coordinate grid, over a copy. Anything linear that is not painted is a candidate. The clean copy is unmarked on purpose: a grid sits right on top of the faint grades you are looking for. Look at the clean one; locate on the annotated one.
3. With a WMS token, fetch CalTopo's rendered relief (`r`, `r2` or `r3`) for the same extent and paint a copy of it the same way.
4. Find lineaments in the elevation itself (`terrain/lineaments.py`). A cut road or a bench is a run of ground locally flatter than the hillside round it: neighbourhood slope minus local slope, connected runs traced along their main axis. A run too winding for one axis (a hairpin, a road with spurs) is split into centreline branches.
5. Keep a lineament whose mean width is 0.5 to 4 times `track_width_m`, and drop every one within `known_tolerance_m` of a mapped way. What is left is what OpenStreetMap has not got.
6. Report the density over the **whole staged raster**, in true ground square kilometres, beside a noise floor of 60 per km2.

### slope_shading

1. Fetch CalTopo's slope-shading panel (`sf`) for the staged extent, nearest-neighbour, on the same pixel grid as the elevation.
2. Decode its colours to slope bands with the legend (`caltopo/shading.py`).
3. Bin the staged elevation's own slope into the same bands.
4. Compare band for band, over **comparable** pixels: inside the footprint, decoded to a known CalTopo band, and with a DEM slope.
5. Keep each patch where CalTopo reads at least one band steeper, as `steeper_in_caltopo`, in WGS84.
6. Rank the patches by band difference, then by vertical extent, never by area: a vertical face is narrow in plan, and ranking by square metres hides exactly the ground worth finding.

Why it exists: the elevation under every other tool is a dynamic mosaic. Ask for 1 m over ground flown at 10 m and it returns a smooth interpolation, with nothing saying so. A second, independently rendered slope source over the same ground is the cheap way to notice.

## shaded_relief

Returns images to look at and lineaments that are measured. Nothing here is a road: a fault scarp, a pipeline cut, a cattle terrace, an old railbed and a logging grade look the same to this method.

### Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `handle` | string | required | Any staged handle. |
| `layer` | string | `"r3"` | CalTopo relief layer for the rendered image: `r`, `r2` or `r3`. Another value is refused. |
| `returns` | `"data"`, `"image"` or `"both"` | `"both"` | `data`: lineaments only. `image`: images only, no lineament search. `both`: the two. |
| `track_width_m` | number | `4.0` | Expected tread of a cut road or bench. A lineament is kept when its mean width is 0.5 to 4 times this. |
| `known_tolerance_m` | number | `15.0` | A lineament this close to a mapped way is dropped as already mapped. |
| `limit` | integer or null | `null` | How many lineaments to list, longest first. Null is 50; 0 is every one. |

### Output

| Field | Type | Meaning |
|---|---|---|
| `layer` | string | The relief layer used. |
| `georeference` | object | `crs` (EPSG:3857), `north_up`, `width_px`, `height_px`, `ground_m_per_px`, `bbox_wgs84`, `bbox_3857`, `corners_wgs84`: pixel-to-coordinate arithmetic you can check. |
| `images` | object | Local PNG paths under the staged directory's `rasters/`: `hillshade`, `hillshade_osm`, and with a token `relief` and `relief_osm` (`relief_<layer>_osm.png`). Null when not asked for or not fetched. |
| `azimuths_deg`, `sun_altitude_deg` | list, number | The hillshade lighting. |
| `lineaments` | list or null | Each: `id`, `length_m`, `end_to_end_bearing_deg`, `sinuosity`, `mean_width_m`, `traced_by`, `clipped_from_m`, `mapped_share`, `geometry` (WGS84 LineString), `nearest_known_way` (`name`, `distance_m`). |
| `lineament_summary` | object | `count`, `total_before_limit`, `truncated_to`, `per_km2`, `ground_km2`, `noise_floor_per_km2`. |
| `assumptions` | object | Method, thresholds, `status` ("unverified"), the false-positive note, and what the density and a null mean. |
| `warnings` | list | Truncation, no token, a relief panel that could not be fetched, density at the noise floor, `returns="image"`. |
| `staleness` | object | See [[Concepts]]. |

**Null is not empty.** `lineaments` is null under `returns="image"`: nothing was looked for, and a warning says so. An empty list means looked for and none found. The two are different claims about the ground.

**Read the density before the list.** Undisturbed rough ground reports about 60 lineaments per km2 by this method. When `lineament_summary.per_km2` reaches `noise_floor_per_km2`, a warning says to read the list as a noise floor, not as a set of tracks. The density is over the whole staged raster (the area plus its 1,000 m planning buffer), not the search circle.

### Example call

Data only, the five longest, on an area staged round a wildland point:

```json
{ "handle": "<handle from prepare_area>", "returns": "data", "limit": 5 }
```

Images only, CalTopo's `r` relief layer:

```json
{ "handle": "<handle from prepare_area>", "returns": "image", "layer": "r" }
```

The images are files on the machine running the server. To hand one to the person asking, copy it out with `save_export` (see [[Setup and files|Setup-and-files]]).

## slope_shading

Puts CalTopo's slope shading beside this package's own and returns where they differ. `steeper_in_caltopo` is the deliverable: WGS84 polygons ready for `site_facts` or `identify_features`.

### Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `handle` | string | required | Any staged handle. |
| `geometry` | object or null | `null` | A WGS84 Polygon. Restricts every fraction and patch to that footprint. Null reads the whole staged extent. |
| `layer` | string | `"sf"` | CalTopo slope-shading layer. |
| `returns` | `"data"`, `"image"` or `"both"` | `"data"` | `image` and `both` also write the panel and a disagreement image. Another value is refused. |

### Output

| Field | Type | Meaning |
|---|---|---|
| `layer` | string | The layer used. |
| `raster` | object | The same georeference block as `shaded_relief`. |
| `caltopo` | object | `bands` (fractions over comparable pixels, summing to 1), `unmatched_fraction` and `below_legend_fraction` (over the whole footprint). Null figures without a token. |
| `dem` | object or null | `bands` and `below_legend_fraction` over comparable pixels; `mean_deg`, `p90_deg`, `max_deg` from the staged elevation. |
| `agreement_fraction` | number or null | Share of comparable pixels where the two put the same band. |
| `steeper_in_caltopo` | list or null | Each: `id`, `geometry` (WGS84), `area_m2`, `caltopo_band`, `dem_band`, `band_delta`, `vertical_extent_m`. Ranked as above. |
| `legend` | object | `edges_deg`, `labels` (for example `27_30`, `30_35` ... `50_90`), and `provenance`: whether the legend has been verified. |
| `assumptions` | object | The comparison, the ranking, what null means, and the denominators. |
| `warnings` | list | No token, a panel that could not be fetched, more than 10 % of the panel unmatched, nothing comparable. |
| `images` | object | `panel` and `disagreement` PNG paths, or null. |
| `staleness` | object | See [[Concepts]]. |

**Null is not empty.** `steeper_in_caltopo` is null when nothing was compared (no token, or the panel could not be fetched). An empty list means compared, and nothing reads steeper - on a cliff band, the opposite answer.

### Example call

The whole staged extent of an assignment:

```json
{ "handle": "<handle from prepare_terrain>", "returns": "data" }
```

One footprint, with images:

```json
{
  "handle": "<handle from prepare_area>",
  "returns": "both",
  "geometry": {
    "type": "Polygon",
    "coordinates": [[[-122.3160, 37.4238], [-122.3142, 37.4238],
                     [-122.3142, 37.4250], [-122.3160, 37.4250], [-122.3160, 37.4238]]]
  }
}
```

How to read it: look at `legend.provenance` and `caltopo.unmatched_fraction` first. Then `agreement_fraction`, then the patches. A very low agreement with an unverified legend says more about the legend than about the ground, and the tool gives no warning for low agreement alone.

## Limits

- **Lineaments are unverified.** The false-positive rate on real ground has not been measured (`assumptions.status: "unverified"`). Treat each as somewhere to look.
- A density near `noise_floor_per_km2` means the list found the noise floor, not tracks.
- `shaded_relief` needs no credential: without a WMS token only the two CalTopo relief images are absent, with a warning. The hillshade, its overlay and the lineaments come from ground already staged.
- The CalTopo relief panel can come back blank (fully transparent) with no warning. Check `relief` before relying on it; `hillshade` is drawn from the elevation.
- **The slope legend is unverified** until `scripts/derive_sf_palette.py` has been run against a tile CalTopo rendered; `legend.provenance` says so. A high `caltopo.unmatched_fraction` usually means the legend is wrong, not that the ground is odd.
- `slope_shading` has no fallback: with no WMS token every CalTopo figure is null, `steeper_in_caltopo` included.
- Neither tool sees vegetation, rock or water: they read elevation and rendered images only.

## Python use

```python
from sar_geo_mcp.config import CaltopoConfig
from sar_geo_mcp.context import ServerContext
from sar_geo_mcp.features.relief import shaded_relief, slope_shading

ctx = ServerContext.build(CaltopoConfig.from_env())
handle = "<handle from prepare_area>"

relief = shaded_relief(ctx, handle, returns="data", limit=0)
s = relief["lineament_summary"]
print(s["per_km2"], "per km2 against a floor of", s["noise_floor_per_km2"])

slopes = slope_shading(ctx, handle)
for patch in (slopes["steeper_in_caltopo"] or [])[:5]:
    print(patch["id"], patch["caltopo_band"], patch["dem_band"], patch["vertical_extent_m"])
```

Called directly, `returns` is not checked by a schema, but both functions refuse a value other than `data`, `image` or `both` with a `ValueError`.

## See also

[[Home]] · [[Architecture]] · [[Concepts]] · [[Staging]] · [[Ground facts|Ground-facts]] · [[Unmarked roads and trails|Unmarked-roads-and-trails]]
