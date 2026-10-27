Four stateless tools over GeoJSON in WGS84: is a point inside a shape, what box and centre a shape has, how much boundary land surrounds a site, and what ribbon a line search covers. They need no map, no staged ground and no network. The geometry usually comes from `get_assignment` or `get_candidate`. `boundary_clearance` measures land tenure and gives no verdict: what clearance is enough is the agency's call.

## At a glance

| Tool | Question it answers | Needs |
|---|---|---|
| `point_in_geometry` | Is this clue inside the assignment, and how far from its edge? | a point, a polygon |
| `geometry_bounds` | What box and centre does this shape have? | any geometry |
| `boundary_clearance` | How much boundary land surrounds a site, and does the way in stay inside? | a site polygon, a boundary polygon, optionally an access point |
| `buffer_geometry` | What ribbon does a line search of N m each side cover? | a line or polygon, a distance |

- No scenario calls these tools. They are building blocks for an agent or a script.
- Typical flows: `parse_coordinate` → `point_in_geometry` against the geometry from `get_assignment`; a trail line → `buffer_geometry` → `site_facts` on the ribbon; a candidate from `get_candidate` → `boundary_clearance` against a preserve boundary, with a lot from `parking_candidates` as the access point.

## How it works

Component module: `components/geometry.py`. The measurements are in `geo.py` (`distance_to_boundary_m`, `geometry_bounds_wgs84`, `boundary_clearance`, `buffer_geometry_wgs84`).

- **Ground metres everywhere.** No tool here reports raw Web Mercator units, which read long by 1/cos(latitude).
- **Distance to an edge** (`point_in_geometry`) is measured in an azimuthal equidistant projection centred on the point, so it is true in every direction. The nearest edge can be any ring: an outer ring, a hole, or another part of a MultiPolygon.
- **Bounds and centre** (`geometry_bounds`): the WGS84 box, and the centre of that box taken in Web Mercator. `list_assignments` and `get_assignment` report the same centre.
- **Clearance** (`boundary_clearance`) works in Web Mercator scaled to ground metres at the site's latitude. From the centroid of the part of the site inside the boundary, it walks out on eight compass bearings in 10 m steps until it leaves the boundary, up to 2,000 m.
- **Approach.** With an access point, it draws a straight line from that point to the site's centroid and measures how much of the line lies inside the boundary.
- **Buffer** (`buffer_geometry`) is computed in Web Mercator, scaled by 1/cos(latitude) at the geometry's centroid, with round ends and joins: the same scale the hasty corridors use, and the polygon CalTopo's Buffer tool draws.

## point_in_geometry

Says whether a point is inside a GeoJSON geometry, and how far it is from the nearest edge. "Just outside" and "far outside" are different facts, so the distance comes back either way.

### Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `latitude` | number | required | WGS84 latitude of the point. |
| `longitude` | number | required | WGS84 longitude of the point. |
| `geometry` | GeoJSON object | required | A Polygon or MultiPolygon, such as the `geometry` from `get_assignment`. |

### Output

| Field | Type | Meaning |
|---|---|---|
| `inside` | boolean | `true` when the geometry contains the point. |
| `distance_to_boundary_m` | number | Ground metres to the nearest edge, inside or out. |

### Example call

A made-up boundary box about 330 m by 260 m, and a point 200 m south of its centre:

```json
{
  "latitude": 37.4226,
  "longitude": -122.3151,
  "geometry": {
    "type": "Polygon",
    "coordinates": [[[-122.3166, 37.4229], [-122.3136, 37.4229], [-122.3136, 37.4259],
                     [-122.3166, 37.4259], [-122.3166, 37.4229]]]
  }
}
```

The answer is `inside: false`, `distance_to_boundary_m` about 33. The box's own centre, 37.4244, -122.3151, reads `inside: true` and about 133 m from the nearest edge.

### Notes

- A point deep inside one part of a MultiPolygon reads how far inside it is, not 0 m.
- A point off the globe (latitude 95, or not a number) is refused with an error, not answered `false`.

## geometry_bounds

The WGS84 bounding box and the centre of a GeoJSON geometry.

### Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `geometry` | GeoJSON object | required | Any GeoJSON geometry in WGS84. |

### Output

| Field | Type | Meaning |
|---|---|---|
| `west`, `south`, `east`, `north` | number | The bounding box in degrees. |
| `center` | object | `latitude`, `longitude` of the box centre (taken in Web Mercator). |

### Example call

```json
{
  "geometry": {
    "type": "Polygon",
    "coordinates": [[[-122.3166, 37.4229], [-122.3136, 37.4229], [-122.3136, 37.4259],
                     [-122.3166, 37.4259], [-122.3166, 37.4229]]]
  }
}
```

The answer is west -122.3166, south 37.4229, east -122.3136, north 37.4259, and a centre of 37.4244, -122.3151.

## boundary_clearance

Measures how much of a boundary's inside surrounds a site, and whether the way in stays inside the boundary. This is the land-tenure question. A site can pass every terrain and vegetation check and still sit on a thin finger of public land 50 m from the edge, reached by a road and a lot that are both outside it. One clearance number hides that, so the tool reports eight.

### Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `geometry` | GeoJSON object | required | The site: a Polygon or MultiPolygon in WGS84. |
| `boundary` | GeoJSON object | required | The land boundary: a Polygon or MultiPolygon in WGS84. |
| `access_latitude` | number or null | null | Latitude of a gate, trailhead or lot. |
| `access_longitude` | number or null | null | Longitude of the same point. Give both or neither. |

### Output

| Field | Type | Meaning |
|---|---|---|
| `within` | boolean | The site lies wholly inside the boundary. |
| `fraction_inside` | number | Share of the site's area inside the boundary, 0 to 1. |
| `clearance_m` | number | Ground metres from the site to the boundary line when `within`; `0` when the site crosses it. |
| `distance_to_boundary_m` | number | Ground metres from the site to the boundary line, inside or out. |
| `radial_clearance_m` | object | `N`, `NE`, `E`, `SE`, `S`, `SW`, `W`, `NW`: metres from the site's centre to where the boundary is left, in 10 m steps. Null on a bearing means the boundary was not reached within 2,000 m. |
| `approach` | object or null | Only with an access point: `access_latitude`, `access_longitude`, `access_inside_boundary`, `distance_m` (the straight line to the site's centroid) and `fraction_inside` (the share of that line inside the boundary). |
| `assumptions` | object | `radial_limit_m` (2,000), `radial_step_m` (10), what a null means, what the approach is not, and a note on how current a boundary is. |

### Example call

A small made-up site inside the boundary box above, with an access point 200 m south of the box's centre:

```json
{
  "geometry": {
    "type": "Polygon",
    "coordinates": [[[-122.3154, 37.4242], [-122.3148, 37.4242], [-122.3148, 37.4247],
                     [-122.3154, 37.4247], [-122.3154, 37.4242]]]
  },
  "boundary": {
    "type": "Polygon",
    "coordinates": [[[-122.3166, 37.4229], [-122.3136, 37.4229], [-122.3136, 37.4259],
                     [-122.3166, 37.4259], [-122.3166, 37.4229]]]
  },
  "access_latitude": 37.4226,
  "access_longitude": -122.3151
}
```

The answer says `within: true`, `clearance_m` 106, radial clearances of 140 to 190 m, and an approach of 206 m whose access point is outside the boundary, with 84 % of the line inside it.

### Notes

- Only one of `access_latitude` and `access_longitude` is refused: `an access point needs both access_latitude and access_longitude`.
- An empty site or boundary is refused.
- Read `radial_clearance_m`, not `clearance_m` alone: a site can have 60 m on one side and 1.5 km on another.

## buffer_geometry

Widens a line into the polygon CalTopo's Buffer tool draws: `distance_m` ground metres each side, with round ends. A CalTopo line search is such a ribbon, 15 m each side by default.

### Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `geometry` | GeoJSON object | required | A LineString, MultiLineString, Polygon or MultiPolygon in WGS84. |
| `distance_m` | number | required | Ground metres each side. More than 0, at most 1,000. |
| `single_ring` | boolean | `false` | Draw each polygon as one ring. Use it for a result bound for CalTopo. |

### Output

| Field | Type | Meaning |
|---|---|---|
| `geometry` | GeoJSON object | A Polygon, or a MultiPolygon when branches lie farther apart than the width. |
| `distance_m` | number | The distance each side. |
| `width_m` | number | Twice the distance. |
| `area_acres` | number | Ground area of the result, in acres, to 0.01. |

### Example call

A three-point line, 15 m each side:

```json
{
  "geometry": {
    "type": "LineString",
    "coordinates": [[-122.3160, 37.4238], [-122.3151, 37.4244], [-122.3142, 37.4250]]
  },
  "distance_m": 15
}
```

The answer is one Polygon, `width_m` 30, `area_acres` 1.71.

### A closed loop, bound for CalTopo

A loop buffers into a donut: an outer ring and a hole. CalTopo holds one ring per polygon, so on import it drops the hole and fills the middle of the loop. With `single_ring: true` the hole is cut open along a zero-width bridge, so the ribbon arrives as a ribbon. The area is the same either way: a made-up loop about 175 m by 180 m gives 5.21 acres as two rings, or as one.

### Notes

- A Point is refused: a buffered point is a range ring, which CalTopo already draws.
- An empty geometry, one that will not parse, or one with a coordinate that is not a number is refused.
- A distance of 0, below 0, above 1,000 or not a number is refused: `distance_m must be a number of metres between 0 and 1000; got 1500`.
- A latitude beyond 85° is refused with a reminder that GeoJSON is `[longitude, latitude]`: the usual cause is a swapped pair.

## Limits

- The approach in `boundary_clearance` is a straight line. It flags a private-land risk. It does not follow a trail, resolve a parcel line, or know about fences or where a vehicle can stop.
- A boundary is only as current as its source.
- These tools take WGS84 only. The shapes from `terrain_metrics` and `identify_features` are in Web Mercator metres (EPSG:3857) and must be converted first.
- Areas are reported in acres (`area_acres`). Before 0.41.0 the field was `area_ha`, in hectares.

## Python use

These four tools ignore `ctx`, so a script can pass `None`.

```python
from sar_geo_mcp.components.geometry import buffer_geometry, point_in_geometry

trail = {"type": "LineString",
         "coordinates": [[-122.3160, 37.4238], [-122.3151, 37.4244], [-122.3142, 37.4250]]}
ribbon = buffer_geometry(None, trail, distance_m=15, single_ring=True)
print(ribbon["area_acres"])
print(point_in_geometry(None, 37.4244, -122.3151, ribbon["geometry"]))
```

## See also

[[Concepts]] · [[Coordinates]] · [[CalTopo map reads|CalTopo-map-reads]] · [[Ground facts|Ground-facts]] · [[Candidates and norms|Candidates-and-norms]] · [[Parking]] · [[Hasty lines and boundaries|Hasty-lines-and-boundaries]]
