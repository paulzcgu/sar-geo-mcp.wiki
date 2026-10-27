`nearest_medical_facilities` answers "where does a patient go from here, and how long does it take?" For one point it finds the closest acute-care hospitals, adult trauma centers and pediatric trauma centers, ranked by **road time**, with a ready-made table and CalTopo markers. It needs no map and no staged ground, only the network. It is **not a destination decision**: it tells you whom to call, not where to send the patient.

## At a glance

| Tool | Question it answers | Needs |
|---|---|---|
| `nearest_medical_facilities` | Which hospitals are nearest by road, and how long by air? | a point (WGS84), network |

Three scenarios call it as their `medical` section: [[plan_medevac|Plan-medevac]], [[plan_initial_response|Plan-initial-response]] and [[plan_urban_search|Plan-urban-search]]. The scenarios take `medical_per_category` (1 to 10) for `per_category`, and put the hospital markers in their own export file.

## How it works

Domain module: `src/sar_geo_mcp/planning/medical.py`. Feature wrapper: `src/sar_geo_mcp/features/medical.py`. Data sources: `sources/hifld.py` (hospitals), `sources/osrm.py` (road times), `sources/tigerweb.py` (is the point in the US) and `sources/osm.py` (helipads).

1. **Check the inputs.** A point outside -90..90 / -180..180, or a parameter outside its range, is refused before any network call (`check_params`).
2. **Is the point in the US?** One query to the US Census TIGERweb States layer (states, DC, Puerto Rico and the island areas). The hospital list is US-only, so a point outside gets a warning first.
3. **Fetch open hospitals** within `search_radius_km` from the HIFLD Hospitals list (the FEMA-maintained copy on ArcGIS Online). Psychiatric, rehabilitation and long-term care hospitals are left out.
4. **Merge one campus listed twice.** Records with the same street address in the same city, or the same name within 1,000 m, are one hospital (`also_listed_as` keeps the other names).
5. **Sort into categories** (table below). A children's hospital is never offered as an adult trauma center, even where its record claims one; the dropped designation is kept in `trauma.raw` and a row note.
6. **Widen once.** A category with nothing in range is searched again out to 400 km.
7. **Route by road.** The nearest few of each category by straight line (at least 6, or twice `per_category`) are routed in one OSRM `table` request: free-flow car time over OpenStreetMap roads, from where the point joins the road network (`road_start`).
8. **Rank** each category by road time. A hospital the router cannot reach goes after every routed one, by straight-line distance.
9. **Helipads.** HIFLD's helipad flag is cross-checked against OpenStreetMap `aeroway=helipad|heliport` within 300 m of each returned hospital. Either source saying yes is a `Y`.
10. **Air time** where there is a helipad: straight-line distance at `helicopter_speed_kmh`, plus `air_overhead_minutes`.
11. **Build** the Markdown table, the rows and the CalTopo markers.

| Category | Rule |
|---|---|
| `medical_center` | An open hospital of type GENERAL ACUTE CARE, CRITICAL ACCESS or CHILDREN, or any open hospital holding a trauma designation. |
| `trauma_center` | An adult trauma level I to V, or a state's own trauma designation (kept as written, for example `State-designated (CTH)`). |
| `pediatric_trauma_center` | A pediatric trauma designation. |

| Helipad | Meaning |
|---|---|
| `Y` | HIFLD says yes, or OpenStreetMap maps a helipad or heliport within 300 m. |
| `N` | HIFLD says no and OpenStreetMap shows none. |
| `unknown` | HIFLD does not say and OpenStreetMap shows none. No air time is given. |

### Sources

| What | Source | Override |
|---|---|---|
| Hospitals, trauma level, helipad, phone, address | HIFLD Hospitals (ORNL / DHS), FEMA-maintained copy | `ZA_HOSPITALS_URL` |
| Road distance and time | OSRM `table` service, car profile (the OSRM project's public demo by default) | `ZA_OSRM_URL` |
| Helipad cross-check | OpenStreetMap through the Overpass mirrors staging uses | `ZA_OVERPASS_URLS` |
| In the US at all | US Census TIGERweb States layer | `ZA_US_STATES_URL` |

None needs a credential. The public OSRM demo is fine for an occasional planning call; an agency that calls it often should run its own and set `ZA_OSRM_URL`. `assumptions` reports each source by host only, never a full URL.

## nearest_medical_facilities

Returns the nearest hospitals of each category as a table to show as-is, the same data as rows, and a GeoJSON FeatureCollection that imports into CalTopo as Markers. Nothing is written to CalTopo.

### Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `latitude` | number | required | Latitude of the point, WGS84. |
| `longitude` | number | required | Longitude of the point, WGS84. |
| `per_category` | integer | `3` | Hospitals per category, nearest by road first. 1 to 10. |
| `search_radius_km` | number | `100.0` | First search radius, 1 to 400. A category with none inside it is searched again out to 400 km. |
| `helicopter_speed_kmh` | number | `240.0` | Air speed for air time, 50 to 400. 240 km/h is about 130 knots. |
| `air_overhead_minutes` | number | `5.0` | Added to every air time for lift-off, climb, approach and landing. 0 to 60. |
| `check_osm_helipads` | boolean | `true` | Cross-check helipads against OpenStreetMap within 300 m. |

### Output

| Field | Type | Meaning |
|---|---|---|
| `point` | object | `latitude`, `longitude`, `in_us` (false outside the US, null when it could not be checked), `us_state`. |
| `road_start` | object or null | Where the road route starts (`latitude`, `longitude`) and `distance_from_point_m`. The walk, carry or drive to it is not counted. Null when the router could not be reached. |
| `table` | string | A Markdown table, one row per hospital per category: category, rank, hospital, trauma level, helipad, road distance (km and miles), road time, air time, phone, address. |
| `rows` | list | The same as data, one per hospital per category. |
| `rows[].category`, `rank`, `name`, `also_listed_as`, `facility_type` | | Which list, its place in it, and the hospital. |
| `rows[].trauma` | object | `adult_level` (1 to 5), `pediatric_level`, `pediatric`, `state_designation`, `label` ("Level II", "Level I Pediatric", "None"), `raw` (HIFLD's text). |
| `rows[].helipad`, `helipad_source`, `helipad_osm_name` | string | `Y`, `N` or `unknown`, which source said so, and the OSM helipad's name. |
| `rows[].road_distance_m`, `road_minutes` | number or null | The OSRM route from `road_start`. Null when no route was found or the router was down. |
| `rows[].air_minutes`, `faster` | number or null, string or null | Air time where there is a helipad; `air` or `road`, whichever is quicker, when both are known. |
| `rows[].straight_line_m`, `latitude`, `longitude` | number | Distance from the point, and the hospital's position. |
| `rows[].phone`, `address`, `hifld_id`, `validated`, `notes` | | Contact, record id, the date HIFLD last checked the record, and notes (for example a dropped adult level). |
| `markers` | GeoJSON FeatureCollection | A blue `point` marker for the point and one red `firstaid` marker per hospital. See below. |
| `searched_radius_km` | object | The radius each category was finally searched to (100 or 400 by default). |
| `data_validated` | object or null | `earliest` and `latest` validation dates among the rows. |
| `note` | string | The "not a destination decision" sentence. |
| `warnings` | list of strings | See below. |
| `assumptions` | object | Sources (by host), category rules, the road, air and helipad rules, and the ranking. |

**Markers.** A hospital chosen for two categories gets one marker carrying both (`categories`, and "Medical center #1, Trauma center #1" in its description). CalTopo keeps only a marker's title and description, so the description holds the whole table row: trauma level, helipad, road distance and time, air time, phone, address and the HIFLD validation date. The point's marker says how the hospitals were ranked: by road time, by straight-line distance when the router could not be reached or found no road, or nothing when no hospital is drawn. When the road starts more than 200 m away, it says so too.

### Example call

A point on wildland ground, two hospitals per category:

```json
{ "latitude": 37.4244, "longitude": -122.3151, "per_category": 2 }
```

The answer has up to six rows (two per category) and one marker per distinct hospital plus the point. A hospital that is both the nearest medical center and the nearest trauma center appears twice in `table` and `rows` but once in `markers`. Expect a call to take tens of seconds: every source is a network request.

To compare a slower helicopter with no OpenStreetMap cross-check:

```json
{
  "latitude": 37.4244, "longitude": -122.3151,
  "helicopter_speed_kmh": 200, "air_overhead_minutes": 8, "check_osm_helipads": false
}
```

### Warnings, nulls and unknowns

- **Outside the US.** When `point.in_us` is false, the first warning says that the hospital list is US-only and a closer hospital in another country may exist. When the check itself failed, `in_us` is null and the warning says it could not be checked.
- **Far from a road.** When `road_start.distance_from_point_m` is over 200 m, a warning says the road time starts there and the walk or carry to it is not counted, nor whether it can be reached at all.
- **Router down.** Road distance and time are null on every row, each category is ranked by straight-line distance, and a warning says so.
- **No route to a hospital.** It is listed after the routed ones, by straight-line distance, and named in a warning.
- **A hospital plotted more than 500 m from any road** gets a warning that its position, and so its road time, may be wrong.
- **HIFLD says no helipad but OSM maps one:** shown as `Y`, with a warning to confirm before flying there.
- **Helipad `unknown`** on any row adds a warning that no air time is given for it.
- **A category with nothing found**, even at 400 km, gets a warning.
- A failed road or helipad lookup is a warning. A failed hospital lookup is an error: there is no answer without the list.

## Limits

- **Not a destination decision.** Trauma designations, helipads and phone numbers are as HIFLD last validated them. Read `validated` on each row and `data_validated` for the range. Emergency-department status and diversion are unknown here. Confirm with the receiving facility and follow local EMS destination policy.
- **US only.** HIFLD lists US hospitals only (50 states, DC and territories).
- **Road time is free-flow car time** over OpenStreetMap roads: no traffic, no lights and sirens. It starts at `road_start`.
- **Air time is the transport leg alone:** straight-line distance plus a fixed overhead. Dispatch, the flight to the scene, loading, weather, terrain and night are not counted.
- **Helipad** is a record and a map tag, not a check that the pad is usable now.
- The default OSRM server is a public demo with a light-use policy.

## Python use

```python
from sar_geo_mcp.config import CaltopoConfig
from sar_geo_mcp.context import ServerContext
from sar_geo_mcp.features.medical import nearest_medical_facilities

ctx = ServerContext.build(CaltopoConfig.from_env())
answer = nearest_medical_facilities(ctx, 37.4244, -122.3151, per_category=2)
print(answer["table"])
for warning in answer["warnings"]:
    print("!", warning)
```

The domain function needs no context at all:

```python
from sar_geo_mcp.planning.medical import nearest_medical_facilities
answer = nearest_medical_facilities(37.4244, -122.3151, per_category=2)
```

To check parameters the way a scenario does before any network call, use `sar_geo_mcp.planning.medical.check_params(per_category=..., ...)`. It raises `ValueError` naming the first value out of range.

## See also

[[Home]] · [[Architecture]] · [[Concepts]] · [[Landing zones|Landing-zones]] · [[Egress]] · [[plan_medevac|Plan-medevac]] · [[plan_initial_response|Plan-initial-response]] · [[plan_urban_search|Plan-urban-search]]
