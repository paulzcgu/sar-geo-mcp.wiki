`egress_routes` answers the question after the find: what is the way out on the ground? From a location — where a subject was found, where a team is — it returns the quickest exit a 2WD vehicle can reach and the quickest a 4x4 can, on foot (`walk_out`) or by litter (`carry_out`). It needs a handle from `prepare_area` staged at `resolution_m=10.0`, centred on the location. It reads no CalTopo map and calls no network service. It gives no verdict: the minutes are a rank between two exits, and the team leader decides.

## At a glance

| Tool | Question it answers | Needs |
|---|---|---|
| `egress_routes` | What is the quickest exit a 2WD and a 4x4 can reach from here, on foot or by litter? | a 10 m area handle centred on the location, the location, a mode |

- `plan_medevac` calls this tool as its `egress` section, once per mode, on its own 10 m ground. When a mode's answer has `trail_beyond`, it stages the ground again re-centred along the trail and asks once more.
- Typical flow: `prepare_area(center, radius_m=3000, resolution_m=10.0)` → `egress_routes(handle, same center, mode)`.

## How it works

Domain modules: `planning/egress.py`, `planning/egress_graph.py`, `planning/egress_roads.py`, `planning/walking.py`; the walking model is `terrain/movement.py`.

- **Ground size.** Ground over 1,800 × 1,800 cells is refused as staged too fine, naming the re-stage at `resolution_m=10.0`. The default 3,000 m radius plus the 1,000 m planning buffer is 800 cells a side at 10 m. A location more than a cell outside the ground is refused.
- **Roads.** OpenStreetMap is read from the staged `osm.json`. Ground with no OpenStreetMap data is refused: with no roads there is nothing to exit to.
- **Exit cells.**
  - **2WD:** a mapped parking lot, or a mapped road that is not surfaced dirt (paved, gravel, compacted or untagged). Motorways, motorway ramps and pedestrian streets do not count.
  - **4x4:** a track, or a road surfaced dirt, ground, earth, unpaved, sand, mud or grass. A stacked surface such as `dirt;gravel` counts as dirt when any part is.
  - Busways, raceways, rest areas and other highways are walked faster but are never exits. Unbuilt ways, via ferratas and guideways are plain ground.
- **Graph.** A directed 8-neighbour graph. Each step costs its ground length over a speed: Tobler's hiking speed on the step's signed grade, `6 × exp(−3.5 × |grade + 0.05|)` km/h, times the ground factor of the cell stepped into. Fastest on a gentle downhill, so up and down cost differently, and a far exit along the contour can beat a near one over a ridge.
- **Closures.** A gap in the elevation model is never crossed. A motorway is never walked along or across, except where another way crosses it on a bridge or meets a ramp at its terminal. The mode adds its own (table below).
- **Stays on the trails (0.32.0).** The route walks freely from the location to its first mapped way. After that, a step off every way counts 1 / `leave_way_factor` times its minutes (default 0.1, so ten times) in choosing the route. It leaves a trail only where the trail's way round is ten times longer than the ground cut across. An exit's own cells (a lot beside the road) never count over. The reported `minutes` are plain walking minutes.
- **Search.** Dijkstra from the location. The cheapest cell of each exit kind is taken, the route traced back, smoothed to about a cell, and measured.
- **Vehicle end.** The road the exit lies on, its access and gate, the lot, and the gates the route crosses are described. Gates and private roads are reported, never avoided.

### The two modes

| Mode | On a way | Off a way | Grade limit | Sees vegetation and water |
|---|---|---|---|---|
| `walk_out` | 1.0 | 0.6 × LANDFIRE vegetation factor (brush 0.4, timber 0.8, grass 0.9) | none by default | yes: the shared walking ground |
| `carry_out` | 0.25 (about 1.3 km/h on flat trail) | 0.08 (about 0.4 km/h) | 0.40 (40 %) either way | no: ways and motorways only |

- **`walk_out`** walks the same ground `travel_time_rings` and hasty candidates' minutes walk: 5 minutes to get into a creek; rivers, canals, lake and coast shores, open water and ground over 45° closed except within a cell of a mapped way across them. An exit's own cells are never closed.
- **`carry_out`** takes no step steeper than `max_grade` either way, and does not enter ground whose own slope is over it, so a face cannot be climbed by zigzagging.
- **Steep trail (0.33.0).** A mapped way is exempt from the ground's slope rule (a benched trail reads steep on a 10 m model). A step *along* a way (both ends on it) is also exempt from the per-step limit: a pitch of trail steeper than 40 % is belayed, never walked round over open ground. `steep_pitch_m` says how many metres, and a warning says to belay them. The minutes do not count the belay.

### When the location is awkward

- **A litter that cannot leave the location (0.32.0).** When `carry_out` finds the location itself too steep to carry off, each exit's carry starts from the nearest ground from which a litter can reach that exit (found over the elevation model without the grade limit, a stand-in for the rope team's way). `litter_start` gives that point, and a warning says the patient must first be moved there by a technical or low-angle rope evacuation, which nothing here counts. Only when no such ground exists is the exit unreachable, naming a rope evacuation or a landing zone.
- **A walker the maps put in water or on a cliff (0.33.0).** When `walk_out` finds the location's own cell closed (open water on the 30 m land cover, a mapped shoreline or river, or ground over 45°), the straight line to the nearest open ground is opened. `closed_start` says how far, with a warning to check that first stretch.
- **A trail that runs off the ground (0.33.0).** The staged ground is a square round the location, and a trailhead can lie past its edge. When no exit is reached without leaving a trail for more than 100 m after joining one (or none is reached at all), and the route can follow a trail to the edge, `trail_beyond` says where it leaves and gives a `recentre` point. Stage there with `prepare_area` at the same radius and resolution, and call again from the same location. `plan_medevac` does this itself.

## egress_routes

### Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `handle` | string | required | A handle from `prepare_area` at `resolution_m=10.0`, centred on the location. |
| `center_latitude` | number | required | The location to leave from. |
| `center_longitude` | number | required | Longitude of the same location. |
| `mode` | `"walk_out"` or `"carry_out"` | `"walk_out"` | On foot (a team or an ambulatory subject), or by litter. |
| `on_way_factor` | number or null | null | Speed factor on a mapped trail, track or road. Null is 1.0 (walk) or 0.25 (carry). Must be above zero. |
| `off_way_factor` | number or null | null | Speed factor off a way. Null is 0.6 (walk, before the vegetation factor) or 0.08 (carry). Must be above zero. |
| `max_grade` | number or null | null | Steepest step allowed, as a fraction. Null is 0.40 for `carry_out` and no limit for `walk_out`. |
| `leave_way_factor` | number or null | null | Weight on leaving a trail once on one. Null is 0.1 (a step off every way counts ten times in choosing the route). Above zero and at most 1; 1 turns it off. |

### Output

| Field | Type | Meaning |
|---|---|---|
| `exits` | list | Always two: `2wd` then `4x4`. |
| `exits[].kind` | string | `2wd` or `4x4`. |
| `exits[].reachable` | boolean | False when no exit of that kind can be reached. |
| `exits[].reason` | string | Only when not reachable: none mapped in the area; the litter grade limit; a `walk_out` given its own `max_grade`; the location too steep to carry off (rope evacuation or a landing zone); the location on a gap in the elevation model; the ground between cut off; lots unknown on old ground. |
| `exits[].exit_point` | GeoJSON Point | The vehicle end, WGS84. |
| `exits[].route` | GeoJSON LineString | Location (or `litter_start`) to exit, smoothed to about a cell. |
| `exits[].minutes` | number | Walking or carrying time on the model. |
| `exits[].distance_m` | number | Length along the route. |
| `exits[].gain_m`, `loss_m` | number | Climb and descent, rises under 1 m ignored. |
| `exits[].on_trail_share`, `off_trail_m` | number | Share of the route on a mapped way, and metres off one. |
| `exits[].off_trail_after_joining_m` | number | The part of `off_trail_m` after the route first joins a way: a trail left, not the walk to one. |
| `exits[].steep_pitch_m` | number or null | Metres of trail steeper than `max_grade`, to belay. Null with no grade limit. |
| `exits[].max_grade_pct` | number | The steepest step on the route. |
| `exits[].road` | object or null | The way the exit lies on: `name`, `route_type`, `highway`, `surface`, `access`, `gate_on_road`. Null for a lot with no road beside it. |
| `exits[].parking_lot` | object, null or `"unknown"` | `{id, off}` for a lot touching the exit cell; `off` names the road it opens onto. |
| `exits[].gates_crossed` | list | Each `{geometry, barrier, access}`: a gate on a way the route walks for two or more cells. |
| `exits[].litter_start` | object or null | `carry_out` only, when the carry could not start at the location: `point`, `distance_m`, `bearing_deg`, `drop_m` (positive when lower), `direction`. |
| `exits[].warnings` | list | For example: a route more than half off trail, a pitch to belay, a rope evacuation first. |
| `closed_start` | object or null | `walk_out` only, when the location's own cell was closed: `point`, `distance_m`, `bearing_deg`, `drop_m`, `direction` of the nearest open ground. Always null for `carry_out`. |
| `trail_beyond` | object or null | `point` on the edge, `way_name`, `minutes`, `distance_m`, `bearing_deg`, `problems` (what is wrong with the exits here) and `recentre` `{latitude, longitude}`. |
| `mode`, `center`, `resolution_m` | — | The call as solved. |
| `assumptions` | object | Every rule and factor used: Tobler, the ground factors, the exit definitions, the closures, the walking model. |
| `warnings` | list | Ground-level warnings: no LANDFIRE, old OpenStreetMap query version, unknown gates or lots, a trail beyond the edge. |
| `staleness` | object | The handle check; an area never goes stale. There is no `map_provenance`: no CalTopo map is read. |

### Example call

Walk out from a location:

```json
{
  "handle": "<handle from prepare_area at resolution_m 10.0>",
  "center_latitude": 37.4244,
  "center_longitude": -122.3151,
  "mode": "walk_out"
}
```

The same location by litter, with a gentler grade limit:

```json
{
  "handle": "<handle from prepare_area at resolution_m 10.0>",
  "center_latitude": 37.4244,
  "center_longitude": -122.3151,
  "mode": "carry_out",
  "max_grade": 0.3
}
```

The two modes often reach the same exits at very different minutes: the litter's off-way factor of 0.08 pulls the carry onto the trails. Compare `minutes`, `on_trail_share` and `steep_pitch_m` side by side.

If the answer has `trail_beyond`, stage again centred on its `recentre` point at the same radius and resolution, then call again with the *original* location.

### Nulls, unknowns and warnings

- On ground staged at OpenStreetMap query version 4 or earlier, road class, access and gates are unknown: `highway`, `access` and `gate_on_road` are null, never false, and `gates_crossed` is empty. A warning says so, and that a motorway cannot be told from another road there. Re-stage with `force=True`.
- On ground staged before parking was read (query version 1 or 2), `parking_lot` is `"unknown"`, and an unreachable 2WD exit says lots are unknown, never that none is mapped.
- A route more than half off trail says so on the exit.

## Limits

- The minutes are a rank between two exits, not a promise or an arrival time. The model does not see fences, private land or trails OpenStreetMap lacks. The team leader decides.
- An exit is reported through a gate or onto a private road. Read `gate_on_road`, `access` and `gates_crossed` before sending a vehicle.
- `gate_on_road` covers the exit's road within the staged ground only, not the road in beyond it, and not a gate up a side driveway.
- `gates_crossed` can list a gate on a trail the route crosses at a shallow angle (under about 45°), although the team does not pass it.
- `carry_out` does not see vegetation or water. Only `walk_out` walks the shared walking ground.
- A belayed pitch and a rope evacuation to `litter_start` are not counted in the minutes.

## Python use

```python
from sar_geo_mcp.config import CaltopoConfig
from sar_geo_mcp.context import ServerContext
from sar_geo_mcp.components.staging import prepare_area
from sar_geo_mcp.features.egress import egress_routes

ctx = ServerContext.build(CaltopoConfig.from_env())
area = prepare_area(ctx, center_latitude=37.4244, center_longitude=-122.3151,
                    radius_m=3000, resolution_m=10.0)
for mode in ("walk_out", "carry_out"):
    answer = egress_routes(ctx, area["handle"], 37.4244, -122.3151, mode=mode)
    for exit_ in answer["exits"]:
        if exit_["reachable"]:
            print(mode, exit_["kind"], exit_["minutes"], exit_["off_trail_m"], exit_["road"])
        else:
            print(mode, exit_["kind"], "not reachable:", exit_["reason"])
```

A direct call is not checked against the schema: `mode` must be `"walk_out"` or `"carry_out"`, and any other value raises `ValueError`.

## See also

[[Staging]] · [[Concepts]] · [[Travel-time rings|Travel-time-rings]] · [[Landing zones|Landing-zones]] · [[Parking]] · [[plan_medevac|Plan-medevac]]
