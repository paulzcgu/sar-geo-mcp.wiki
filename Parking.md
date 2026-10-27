`parking_candidates` answers the question a first operational period always asks: where does everyone park? It lists public parking lots and public hardstand around a staged area, nearest the centre first. It reads the OpenStreetMap data staged with the handle, so it costs no extra network traffic. Nothing is hidden for being awkward: a private, permit-only or fee lot comes back with a flag. It gives no verdict: which lot to stage in is the planner's call.

## At a glance

| Tool | Question it answers | Needs |
|---|---|---|
| `parking_candidates` | Where can teams park, and what is awkward about each lot? | an area handle |

- `plan_initial_response` and `plan_urban_search` call this tool as their `parking` section.
- Typical flow: `prepare_area` → `parking_candidates(handle)` → the planner picks a lot. `distance_bearing` measures from a lot's `point` to anywhere else; `egress_routes` also ends exits in lots.

## How it works

Domain module: `planning/parking.py`. The sites themselves are fetched at staging time by `sources/osm.py` and classified by `terrain/linear.py`.

- **Two kinds.** `parking` is a lot OpenStreetMap has mapped as parking. `hardstand` is a public site whose parking OpenStreetMap has not mapped: a school, place of worship, community centre, park, sports centre, sports pitch, recreation ground, picnic site, or rest area.
- **Hardstand only where no lot is mapped.** A hardstand that contains a mapped lot is not offered: the lot is the better answer, and two rows for one place sends two teams to the same asphalt.
- **Residential parking never appears.** A resident's parking space is somebody's home. It is the one exclusion.
- **Everything else is flagged, not hidden.** A locked commercial gate is a phone call a search manager can make; a lot they never see is one they cannot make that call about.
- **A point inside the lot.** Each row's `point` is the pole of inaccessibility, guaranteed to lie inside the polygon. A centroid of an L-shaped lot can land in the trees; this point is on the lot.
- **A name for the lot.** OpenStreetMap rarely names a car park. Each row carries `nearest_way`: the named trail, track or road nearest the lot's own outline (not its point), within 150 m. Nearest wins whatever the class, so a trailhead lot beside a named trail is described by the trail. A fence, creek or shoreline never names a lot.
- **Order.** Geodesic distance and bearing from the area's centre to the `point`. Sorted by distance, then name, then id. `max_distance_m` is applied first, then `limit`.

### Flags

| Flag | Meaning |
|---|---|
| `fee` | The lot charges a fee. |
| `permissive` | Access is by the owner's leave. |
| `access_private`, `access_no`, `access_permit`, `access_customers` | The OpenStreetMap access tag. A locked gate is a phone call to make. |
| `access_unknown` | No access tag, or one this tool does not understand. |
| `covered_deck` | A parking structure: no aircraft, poor radio. |
| `parking_unverified` | Always on a hardstand: a place with room, not a known surface. |
| `node_only` | OpenStreetMap maps the lot as a point, with no outline. |

## parking_candidates

### Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `handle` | string | required | A handle from `prepare_area`. |
| `limit` | integer | `0` | Keeps the nearest that many. `0` returns every site. |
| `max_distance_m` | number or null | null | Drops sites farther than this from the centre. Applied before `limit`. |

### Output

| Field | Type | Meaning |
|---|---|---|
| `candidates[]` | list | One site each, nearest first. |
| `candidates[].id` | string | `parking-` or `hardstand-` plus the OpenStreetMap type letter and id. Not a candidate set id. |
| `candidates[].kind` | string | `parking` or `hardstand`. |
| `candidates[].name` | string or null | The OpenStreetMap name, when it has one. |
| `candidates[].point` | object | `latitude`, `longitude`: a point inside the polygon, for a marker. |
| `candidates[].area_m2` | number or null | Ground area of the polygon. Null for a lot mapped only as a point (`node_only`). |
| `candidates[].surface`, `capacity` | string or null | From OpenStreetMap. `capacity` is free text, not a number. |
| `candidates[].flags` | list | The flags in the table above. |
| `candidates[].distance_from_center_m`, `bearing_from_center_deg` | number | Geodesic, from the area's centre to `point`. |
| `candidates[].nearest_way` | object or null | `{name, route_type, distance_m}` of the nearest named trail, track or road within 150 m of the lot. Null when nothing named is that close. |
| `candidates[].geometry` | GeoJSON | The lot or site outline in WGS84, for a caller that wants to draw it. |
| `candidates[].warnings` | list | The site's own warnings. |
| `summary` | object | `count`; `total_before_limit`, counted after `max_distance_m`; `truncated_to`, null when no limit cut the list. |
| `query_version` | integer | The OpenStreetMap query version the ground was staged with. Below 3 holds no parking. |
| `center` | object | The point distances are measured from. Null when the staged ground has no readable subject. |
| `warnings` | list | Missing `osm.json`, an old query version, no readable subject. |
| `staleness`, `map_provenance` | object | See [[Concepts]]. |

### Example call

The five nearest sites:

```json
{ "handle": "<handle from prepare_area>", "limit": 5 }
```

Every site within 1,200 m of the centre:

```json
{ "handle": "<handle from prepare_area>", "max_distance_m": 1200, "limit": 0 }
```

In the second call, `summary.total_before_limit` counts the sites inside 1,200 m, and `truncated_to` is null because no limit cut the list.

A row to read: a `hardstand` with `["access_unknown", "parking_unverified"]` and a `nearest_way` of a residential street is a school or church yard nobody has mapped a lot in. A `parking` row with `["access_customers"]` is a shop's lot: still offered, because the owner can be asked.

### Nulls, unknowns and warnings

- **No `osm.json`.** Parking is unknown, not absent. The list is empty and a warning says so.
- **Old ground.** Ground staged at OpenStreetMap query version 1 or 2 holds no parking. A warning says so rather than report "no lots here". Calling `prepare_area` again on the same area tops up the OpenStreetMap half of staging (one Overpass fetch per tile, never the elevation or vegetation), so the lots appear. The warning's own text names `force=True`, which re-stages everything.
- **Versions 3 and later** hold parking. Version 4 added distribution power lines and version 5 road class, access and gates. This tool reads none of those, so they do not affect it.
- **No subject.** When the staged ground has no readable subject, distance and bearing cannot be measured: the list is empty, `center` is null and a warning says why.
- `nearest_way` null means nothing named within 150 m of the lot. Tell such rows apart by distance and bearing.

## Limits

- The tool knows nothing about gates, opening hours or the road in. `egress_routes` reads gates on its exits.
- Residential parking never appears.
- A hardstand is a place with room, not a known surface.
- The ids are OpenStreetMap ids, not a saved set: `get_candidate` and `caltopo_export` do not take them.
- OpenStreetMap coverage decides what is found. An unmapped lot is not seen.

## Python use

```python
from sar_geo_mcp.config import CaltopoConfig
from sar_geo_mcp.context import ServerContext
from sar_geo_mcp.components.staging import prepare_area
from sar_geo_mcp.features.parking import parking_candidates

ctx = ServerContext.build(CaltopoConfig.from_env())
area = prepare_area(ctx, center_latitude=37.5072, center_longitude=-122.2605, radius_m=1000)
lots = parking_candidates(ctx, area["handle"], limit=5)
for lot in lots["candidates"]:
    print(lot["kind"], round(lot["distance_from_center_m"]), lot["flags"], lot["nearest_way"])
```

## See also

[[Staging]] · [[Concepts]] · [[Egress]] · [[Landing zones|Landing-zones]] · [[Hasty lines and boundaries|Hasty-lines-and-boundaries]] · [[plan_initial_response|Plan-initial-response]] · [[plan_urban_search|Plan-urban-search]]
