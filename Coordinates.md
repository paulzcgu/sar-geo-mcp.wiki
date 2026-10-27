Three stateless tools for coordinates: read one a person wrote or said, print a point in every format a team uses, and measure distance and bearing between two points. They need no map, no staged ground and no network. Use `parse_coordinate` whenever a coordinate comes from a person, a radio log or a form, and pass it the words exactly as given.

## At a glance

| Tool | Question it answers | Needs |
|---|---|---|
| `parse_coordinate` | What point did this person mean? | the text, and a reference point when you have one |
| `convert_coordinate` | How do I say this point in DD, DDM, DMS, UTM and MGRS? | latitude, longitude |
| `distance_bearing` | How far, and in which direction, from A to B? | two points |

- Every scenario takes its centre as latitude and longitude. Get them from `parse_coordinate`, never from a conversion done by hand.
- Typical flow: `parse_coordinate(text, near)` → if `parsed`, `convert_coordinate` to read it back to the team, or `distance_bearing` to a known point; if not parsed, record the words.

## How it works

Component module: `components/coords.py`. The parsers and formatters are in `coords.py` (`parse_location`, `parse_pair`, `parse_angle`, `parse_mgrs`, `parse_utm`, `format_ddm`, `format_dms`, `format_utm`, `format_mgrs`).

- **Grid formats first.** MGRS/USNG is tried, then UTM, then a latitude/longitude pair. The grid shapes are the more distinctive, so a loose match on a pair never beats an exact grid match.
- **A pair is split** on a comma, semicolon, slash or two spaces. With no separator, it is split at the hemisphere letters: `37 25.464 N 122 18.906 W` and `N37.4244 W122.3151` both work.
- **Hemisphere letters** may come after the number (`37.4244N`) or before it, as many GPS units display (`N37°25.464'`). This was fixed in 0.31.12: before it, a letters-first form came back not parsed. A letter wins over a sign that contradicts it.
- **The reference point** (`near_latitude`, `near_longitude`) is used for two guesses that are otherwise refused or left alone: restoring a dropped western minus, and choosing the order of a swapped pair. Order and sign are resolved together, choosing the reading closest to the reference.
- **A grid reference far from the reference is refused.** A grid reference more than half a degree from the reference point is a decode error (a wrong 100 km square, a mistyped zone, a dropped digit), not a distant landmark. A lat/lon pair far from the reference is kept, with `near_reference: false`, because a team can name a distant trailhead.
- **MGRS precision follows the digits.** Ten digits is 1 m, eight is 10 m, and so on. `convert_coordinate` truncates MGRS digits (a grid reference names the square a point is in) and rounds UTM to the metre.
- **Geodesic distance.** `distance_bearing` uses `pyproj.Geod` on the WGS84 ellipsoid. A flat measure on a Web Mercator map reads long by 1/cos(latitude), about a quarter at California latitudes.

## parse_coordinate

Reads a coordinate that a person wrote or said: decimal degrees, degrees and decimal minutes, degrees-minutes-seconds, UTM and MGRS/USNG.

### Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `text` | string | required | The words as the person gave them. Never convert first. |
| `near_latitude` | number or null | null | Latitude of a point the coordinate should be near, such as the assignment's centre. |
| `near_longitude` | number or null | null | Longitude of the same point. Both or neither are used. |

### Output

| Field | Type | Meaning |
|---|---|---|
| `parsed` | boolean | `true` when the text is a coordinate that can be trusted. |
| `stated` | string | The text exactly as given. |
| `latitude`, `longitude` | number | WGS84 decimal degrees. Only when `parsed` is true. |
| `near_reference` | boolean | Within half a degree of the reference point in both latitude and longitude. Only when `parsed` is true and a reference was given. |
| `reason` | string | Why the text was not read. Only when `parsed` is false. |

`parsed: false` is a complete answer, not an error. Record the person's words, such as "the second creek crossing".

### Example call

A position read off a handheld that shows the hemisphere letter first:

```json
{
  "text": "N 37° 25.464' W 122° 18.906'",
  "near_latitude": 37.4244,
  "near_longitude": -122.3151
}
```

The answer is `parsed: true`, latitude 37.4244, longitude -122.3151, `near_reference: true`.

### Forms checked on 0.42.0

Each was parsed with the reference point 37.4244, -122.3151.

| Text | Result |
|---|---|
| `37.4244, -122.3151` | parsed |
| `37.4244, 122.3151` (minus dropped) | parsed; the western minus is restored |
| `-122.3151, 37.4244` (pair swapped) | parsed |
| `37 25.464 N, 122 18.906 W` | parsed |
| `37°25'27.8"N 122°18'54.4"W` | parsed |
| `N37°25.464' W122°18.906'` (letter first) | parsed |
| `N37.4244 W122.3151` (letter first) | parsed |
| `W122.3151 N37.4244` (longitude first, letters first) | parsed |
| `10S EG 61234 41234` (MGRS) | parsed, 37.41588, -122.30801 |
| `10S 561234 4141234` (UTM) | parsed, the same point |
| `37.4244 122.3151` (minus dropped, one space) | not parsed |
| `37.4244 -122.3151` (one space, no comma) | not parsed |
| `N37.4244N W122.3151` (a letter on both sides) | not parsed |
| `N37.4244 122.3151` (letters first, second value bare) | not parsed |
| `the second creek crossing` | not parsed |

A single space is not a separator, because `37 25.464` is one value in degrees and minutes. A pair written with one space and no letters is refused rather than guessed.

### Without a reference point

- A swapped pair is still put right when it is unambiguous: a first value beyond 90 can only be a longitude.
- A dropped western minus is **not** restored. `37.4244, 122.3151` comes back as longitude +122.3151, in the eastern hemisphere. Give the reference point whenever you have one.
- A grid reference is decoded but cannot be checked against a wrong 100 km square.

## convert_coordinate

Prints one point in every format a team can need. Each form parses back with `parse_coordinate`.

### Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `latitude` | number | required | WGS84 latitude. |
| `longitude` | number | required | WGS84 longitude. |

### Output

| Field | Type | Meaning |
|---|---|---|
| `decimal_degrees` | string | `lat, lon` to 5 places. |
| `degrees_decimal_minutes` | string | What most handhelds display, such as `37 25.464 N, 122 18.906 W`. |
| `degrees_minutes_seconds` | string | The paper map margin and dispatch-log form, to a tenth of a second, such as `37°25'27.8"N 122°18'54.4"W`. |
| `utm` | string or null | Zone and band, easting, northing to the metre, in the form `10S 561234 4141234`. Null above 84° N or below 80° S. |
| `mgrs` | string or null | MGRS/USNG (CalTopo calls it USNG), ten digits, in the form `10S EG 61234 41234`. Null where UTM is null. |

### Example call

```json
{ "latitude": 37.4244, "longitude": -122.3151 }
```

The answer's `decimal_degrees` is `37.42440, -122.31510`, `degrees_decimal_minutes` is `37 25.464 N, 122 18.906 W`, and `degrees_minutes_seconds` is `37°25'27.8"N 122°18'54.4"W`, with `utm` and `mgrs` in the forms above.

### Notes

- UTM is rounded to the metre and MGRS is truncated, so the two can differ by a metre in their last digit. Both are correct: MGRS names the 1 m square the point is in.
- The Norway and Svalbard zone exceptions are not implemented. Check any point above 56° N against a real grid.

## distance_bearing

Ground distance and initial bearing between two points, geodesic on the WGS84 ellipsoid.

### Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `from_latitude` | number | required | Start point latitude. |
| `from_longitude` | number | required | Start point longitude. |
| `to_latitude` | number | required | End point latitude. |
| `to_longitude` | number | required | End point longitude. |

### Output

| Field | Type | Meaning |
|---|---|---|
| `metres` | number | Geodesic ground distance. |
| `kilometres` | number | The same distance in km. |
| `bearing_degrees` | number | Initial bearing from the start, true north, 0 to 360. |

### Example call

```json
{
  "from_latitude": 37.4244, "from_longitude": -122.3151,
  "to_latitude": 37.4100, "to_longitude": -122.3390
}
```

The answer is about 2,651 m on an initial bearing of about 233°, south-west.

### Notes

- The bearing is true, not magnetic. Apply the local declination for a compass.
- The bearing is the initial bearing. Over a few kilometres it barely changes along the line.

## Limits

- `parse_coordinate` never invents a position. When in doubt it answers `parsed: false`, and the words are kept.
- A lat/lon pair far from the reference point is still returned. Read `near_reference`.
- `near_reference` is a box of half a degree each way (about 55 km north-south), not a tight check.
- Every format is read and written on WGS84. There is no datum parameter: a position a person read on a unit set to another datum (NAD27, say) is taken as WGS84.
- These tools do not know where the assignment is. Pass its centre (from `list_assignments` or `get_assignment`) as the reference point.

## Python use

These three tools ignore `ctx`, so a script can pass `None`.

```python
from sar_geo_mcp.components.coords import (
    convert_coordinate, distance_bearing, parse_coordinate)

point = parse_coordinate(None, "37.4244, 122.3151",
                         near_latitude=37.4244, near_longitude=-122.3151)
if point["parsed"]:
    forms = convert_coordinate(None, point["latitude"], point["longitude"])
    print(forms["mgrs"], forms["degrees_decimal_minutes"])
    print(distance_bearing(None, point["latitude"], point["longitude"], 37.4100, -122.3390))
```

The library underneath is also usable directly: `from sar_geo_mcp.coords import parse_location, format_mgrs`.

## See also

[[Concepts]] · [[Geometry]] · [[CalTopo map reads|CalTopo-map-reads]] · [[Staging]]
