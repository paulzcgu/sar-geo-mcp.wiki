Two tools for a search in town. `populated_areas` outlines one **block** per street: the built-up lots on both sides, back fence to back fence, and the street between them, from cross street to cross street. `urban_assignments` merges those blocks along the streets that join them into **assignments** of about one size, never across an arterial, with edges snapped to the streets as a planner draws them on CalTopo. A team always gets both sides of its streets. Both need a handle from `prepare_area` over the town and the CalTopo WMS token (`ZA_WMS_TOKEN`). Neither gives a verdict: the order is distance, never priority, and nothing here is issued.

All areas are in **acres** (`area_acres`, `target_acres`).

## At a glance

| Tool | Question it answers | Needs |
|---|---|---|
| `populated_areas` | Which streets hold built-up lots, as one block per street? | area handle under about 8 km across, WMS token |
| `urban_assignments` | How do those blocks group into assignments of one size? | the same handle and token; a target size or a resource type |

`urban_assignments` builds its own blocks: there is no need to call `populated_areas` first. Both save a candidate set (`populated-xxxxxx`, `urban-xxxxxx`) and return summaries without geometry; fetch a polygon with `get_candidate` and write a set for CalTopo with `caltopo_export` (see [[Candidates and norms|Candidates-and-norms]]).

The scenario [[plan_urban_search|Plan-urban-search]] calls both (its `urban` section), then parking, medical and the export.

## How it works

### Blocks (`populated_areas`, `src/sar_geo_mcp/planning/populated.py`)

- **Read two CalTopo panels** at `pixel_m` (1 m by default, never coarser than 2 m): `parcel` (the drawn lot lines) and `structures` (roofs). With no token, or a panel that cannot be had, the call is refused.
- **Read past the circle.** Lot lines are first read 200 m past the staged area on every side. When a block the area keeps still runs into the edge of what was read, they are read again twice as far out, up to the 1,000 m planning buffer, and never at a coarser pixel. `assumptions.margin_m` says how far they were read.
- **Regions.** Every 4-connected run of ground between drawn lot lines is one region. A region with almost no roof, over 20 % of which lies within 3 m of an OpenStreetMap road centreline, is street right-of-way.
- **Unit parcels** (a condominium unit's parcel, or one drawn round a building's footprint) fold into the lot around them, never into the street or into ground over about 25 acres.
- **Built-up and urban.** A lot is built-up with at least `min_building_m2` of roof, and urban or suburban when no bigger than `max_parcel_area_m2` (one acre). A bigger lot with roof cover of at least `large_parcel_min_cover` is its own block, `axis` "large_parcel": an apartment complex, a school, a shopping centre.
- **Which street.** Each right-of-way cell votes for the nearest named road within 60 m, and a lot goes to the street whose right-of-way it touches most. This holds where OpenStreetMap draws a centreline 10-15 m off the parcels. A lot touching no right-of-way takes the named street along most of its edge within 20 m, failing that the nearest within 60 m.
- **Outline.** A street's lots are joined with a closing of `bridge_m` (12 m spans a 24 m right-of-way), holes filled, and every lot of another block cut back out, so no house is in two blocks.
- **Cross streets end a run.** A run is cut along every other named street's centreline. A lot is never cut: it goes whole to the piece holding most of it. So a block is a street, both sides, from cross street to cross street.
- **Finish runs the area keeps.** The corner lots and the row facing the cross street at a run's end join the run when their own block is not kept.
- **Short runs and vacant lots.** A run under `min_parcels` houses joins the block whose lots it touches (that block's warnings say so); only a run touching no block is left out, counted in `summary.parcels_left_out`. A vacant lot touching its street's houses is searched with them (`vacant_lots`).
- **One piece each.** Blocks are made final nearest the centre first; a run another block's lots cut in two comes back as two blocks, each with a warning.
- Order by distance from the area's centre and save the set.

### Assignments (`urban_assignments`, `src/sar_geo_mcp/planning/urban.py`)

- Build the blocks as above, with the default block rules.
- **Neighbours:** two blocks within 26 m whose shortest connecting line crosses no **arterial** (an OpenStreetMap motorway, trunk, primary or secondary road, or their links).
- **Street-linked:** neighbours whose streets join - two runs of one street, or a side street meeting the other's within 15 m, both blocks within 40 m of the junction. A cul-de-sac and the road it opens onto are street-linked; blocks that only back onto each other are not.
- **Merge smallest first along the streets.** The smallest group under 60 % of the target joins the street-linked neighbour that keeps the shape most compact, as long as its blocks stay under 140 % of the target and it draws as one piece.
- **Back-to-back, last resort.** A group still under 30 % of the target with no street left to grow along may join a block it backs onto.
- **Across water.** Small groups left over pair across water: more than 26 m and at most 150 m apart, two at most, never across an arterial or a block. A thin strip draws the pair as one polygon, for the drawing only.
- **Outline:** the blocks and a 14 m closing over the streets between them; holes filled unless another group's block is inside. A group mostly inside a larger group's outline (a courtyard or slot) is **hemmed** and joins it.
- **Snap to the streets** (`snap_outlines`). OpenStreetMap centrelines are barriers no ground is given across, so two assignments either side of a street meet on its centreline. An edge or a notch facing a street within 30 m is drawn out to it, straight ahead, with no finger along the street. Centrelines are run on 15 m past their ends to close the gap at a T junction. A boulevard's median goes with the ground beside it. A pocket or slit mostly surrounded by assignments, or the rest of a city block they mostly cover, goes to the nearest. Ground between two assignments up to 90 m apart (`snap_gap_m`) with no street through it is split down its middle. Every outline is simplified as one coverage, so a shared edge is one line: no gap, no overlap. An outer back fence facing no other assignment stays where it is.
- Order by distance from the centre and save the set.

The same parameters on the same handle return the same set, read back rather than rebuilt (`reused: true`). Set ids carry the block `method` (4 since 0.40.0), so a set drawn by an older release is drawn again.

## populated_areas

### Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `handle` | string | required | A handle from `prepare_area` over the town. |
| `pixel_m` | number | `1.0` | Ground metres per pixel of the parcel and structures panels. Above 0, at most 2. |
| `max_parcel_area_m2` | number | `4047.0` | The biggest lot that counts as urban or suburban (one acre). |
| `min_building_m2` | number | `30.0` | Roof on a lot for it to count as built-up. |
| `large_parcel_min_cover` | number | `0.1` | Roof share that makes a lot over the size limit its own block. Above 0, at most 1. |
| `bridge_m` | number | `12.0` | Closing radius that joins lots across the street. |
| `min_parcels` | integer | `3` | Fewest houses in a run for it to be a block of its own. |
| `max_distance_m` | number or null | `null` | Keep every block any part of which is within this distance of the centre, whole. Null keeps every block read. |
| `limit` | integer | `0` | Most blocks returned; 0 is every block. |
| `building_markers` | boolean | `false` | One CalTopo house marker per building. Only when the user asks for houses to be marked. |
| `marker_color` | string | `"#FFFFFF"` | Marker colour, `#RRGGBB`. Anything else is refused. |

### Output

| Field | Type | Meaning |
|---|---|---|
| `set_id`, `tool`, `params`, `handle`, `created_at` | | The `populated-xxxxxx` set and what made it. |
| `summary` | object | `count`, `total_before_limit`, `truncated_to`, `parcels_built_up`, `parcels_in_blocks` (in the blocks listed), `parcels_left_out`, `large_parcels`, `markers` (when asked), `center`. |
| `assumptions` | object | Sources and every rule value used, with `margin_m` (how far past the area lot lines were read) and `pixel_m`. |
| `warnings` | list | Lots left out, rural ground, no staged OpenStreetMap streets. |
| `candidates` | list | Block summaries, nearest first, no geometry. |
| `candidates[].id`, `kind`, `axis`, `name` | string | `populated-xxxxxx.N`, `block`, `street` or `large_parcel`, the street numbered `(1)`, `(2)` when it has several runs. |
| `candidates[].facts` | object | `street`, `parcels` (built-up lots), `vacant_lots`, `buildings`, `area_acres`, `median_parcel_m2`, `roof_cover_pct`, `point` (guaranteed inside the block), `distance_from_center_m`, `bearing_from_center_deg`, `clipped_at_edge`, `holes`, `markers` (a count, when asked). |
| `candidates[].warnings` | list | A short run of another street searched with this block, a run cut in two, a hole, a lot past the ground read. |
| `reused` | boolean | True when the set was read back. |
| `staleness` | object | The handle check. See [[Concepts]]. |

**House markers.** With `building_markers=true`, each block carries one CalTopo Marker per building, standing on the roof: CalTopo's house symbol (`hut`) in `marker_color`. A building is marked once, in the block holding most of its roof, and `facts.buildings` counts by the same rule, so the two agree. Summaries carry only the counts; the markers come back with the block from `get_candidate`. The outline is the same either way.

### Example call

First stage half a mile round the town point with `prepare_area`:

```json
{ "center_latitude": 37.5072, "center_longitude": -122.2605, "radius": 0.5, "radius_unit": "mi" }
```

Then the five nearest blocks:

```json
{ "handle": "<handle from prepare_area>", "limit": 5 }
```

And the same blocks with their houses marked in yellow:

```json
{ "handle": "<handle from prepare_area>", "limit": 5, "building_markers": true, "marker_color": "#FFFF00" }
```

### Notes

- **Rural ground** has big lots and returns no blocks, with a warning that it reads as rural. This tool is for town.
- **No staged OpenStreetMap:** lots are grouped by adjacency, `street` is null and a warning says so.
- **A hole** in a block (another block's lots inside it) is warned of: CalTopo keeps one ring per polygon, so cut it open with `buffer_geometry(single_ring=True)` or draw it as two.
- **`clipped_at_edge`** is true when a lot runs past the ground read, even after widening to 1,000 m.

## urban_assignments

### Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `handle` | string | required | A handle from `prepare_area` over the town. |
| `target_acres` | number or null | `null` | The size to aim for, in acres, above zero. Null takes the corpus median for `resource_type`: 25 acres for GROUND. Hand-drawn door-to-door assignments run 2.5 to 10 acres; pass about 6 for teams that size. |
| `resource_type` | string | `"GROUND"` | Chooses the target when `target_acres` is null. See `assignment_norms`. A type the corpus has no median for is sized by the median of every assignment, with a warning. |
| `max_distance_m` | number or null | `null` | Keep every block any part of which is within this distance of the centre, whole. Pass the search radius to keep the circle's blocks. |
| `building_markers` | boolean | `false` | Carry each block's house markers into its assignment. Only when asked for. |
| `marker_color` | string | `"#FFFFFF"` | Marker colour, `#RRGGBB`. |

### Output

| Field | Type | Meaning |
|---|---|---|
| `set_id`, `tool`, `params`, `handle`, `created_at` | | The `urban-xxxxxx` set. `params` holds `method`, `target_acres`, `resource_type`, `max_distance_m`, and `norms_digest` when the norms chose the target. |
| `summary` | object | `count`, `blocks`, `target_acres`, `area_acres` {`min`, `median`, `max`, `total`}, `parcels`, `buildings`, `parcels_left_out`, `markers` (when asked), `center`. |
| `assumptions.grouping` | object | `target_acres`, `target_source`, `max_acres` (140 %), `settled_acres` (60 %), `fence_acres` (30 %), `neighbour_gap_m`, `close_m`, `water_gap_m`, `snap_gap_m`, `junction_m`, `junction_reach_m`, `arterials` (or `"unknown"`), `rule`. The block rules and `margin_m` sit beside it in `assumptions`. |
| `warnings` | list | Lots left out, a resource type with no median, unknown arterials on old ground. |
| `candidates[].id`, `kind`, `axis`, `name` | string | `urban-xxxxxx.N`, `assignment`, `urban`, the main street and `+N` others. |
| `candidates[].facts` | object | `streets`, `blocks`, `block_names`, `parcels`, `buildings`, `area_acres` (the drawn outline, street ground included), `point`, `distance_from_center_m`, `bearing_from_center_deg`, `water_links`, `parts`, `markers` (when asked). |
| `candidates[].warnings` | list | A water link drawn for the drawing only, an outline in pieces, a hemmed join past the cap. |
| `reused`, `staleness` | | As for `populated_areas`. |

### Example call

The default target on the half-mile area above:

```json
{ "handle": "<handle from prepare_area>" }
```

Door-to-door teams of about 6 acres, kept to the half-mile circle (804.672 m):

```json
{ "handle": "<handle from prepare_area>", "target_acres": 6, "max_distance_m": 804.672 }
```

Then write the set as DRAFT assignments for CalTopo with `caltopo_export`:

```json
{ "handle": "<handle from prepare_area>", "set_id": "<set_id from urban_assignments>", "label_prefix": "U" }
```

The file holds one DRAFT Assignment per candidate, labelled `U01 <street> +N` and onward, the search area as a Shape and its centre as a Marker, all in one CalTopo folder ("SAR Geo ..."), reported as `folder`. A multi-part assignment becomes `U05a` and `U05b`. Nothing is sent to CalTopo: a person imports the file, checks every assignment and issues it.

### Reading the sizes

Sizes follow the streets, so they spread round the target. An arterial-bound pocket stays small, and a short dead-end street with no street-linked neighbour can stay well under it. In a bayside suburb (measured at 0.33.0, before street-joined merging), half a mile round a residential street with a 29-acre target gave 14 assignments of 9.6 to 40 acres from 65 blocks.

A call that has to read lot lines wider takes longer: half a mile across took 14 to 32 s in four test towns.

## Limits

- **A first cut, not a census.** A house CalTopo has not drawn leaves its lot reading as vacant: it is searched only when it touches its street's houses. A lot line CalTopo has not drawn joins two lots.
- A corner lot can land on the street its address is not on.
- **The 140 % cap applies to the blocks' own ground.** `area_acres` measures the outline, with the streets between blocks, the street ground taken by snapping and filled holes. So an assignment can read above `max_acres` with no warning.
- A hemmed join is not held to the cap; when it carries an assignment past it, that assignment's warnings say so.
- A group never crosses an arterial. On ground staged before road classes were kept (OpenStreetMap query version 5), arterials are unknown, `assumptions.grouping.arterials` is `"unknown"` and a warning says so. Re-stage with `force=True`.
- An assignment can be in pieces when another group's ground runs between them (`parts` > 1); the CalTopo export draws each piece as its own assignment.
- The staged area plus the 200 m margin must fit 4,096 pixels a side at no coarser than 2 m: about 8 km across. A wider area is refused.
- **The order is distance, never priority.** Which blocks to search, and in what order, is the planner's call. The planner adjusts the assignments and decides; nothing here is issued.

## Python use

```python
from sar_geo_mcp.config import CaltopoConfig
from sar_geo_mcp.context import ServerContext
from sar_geo_mcp.components.staging import prepare_area
from sar_geo_mcp.features.urban import populated_areas, urban_assignments

ctx = ServerContext.build(CaltopoConfig.from_env())
area = prepare_area(ctx, center_latitude=37.5072, center_longitude=-122.2605,
                    radius=0.5, radius_unit="mi")
handle = area["handle"]

blocks = populated_areas(ctx, handle, limit=5)
plan = urban_assignments(ctx, handle, target_acres=6, max_distance_m=804.672)
for c in plan["candidates"]:
    print(c["id"], c["name"], c["facts"]["area_acres"], "acres")
```

The planning modules underneath (`planning.populated.populated_areas`, `planning.urban.urban_assignments`) take a staged directory instead of a handle and return the polygons as well.

## See also

[[Home]] · [[Architecture]] · [[Concepts]] · [[Staging]] · [[Candidates and norms|Candidates-and-norms]] · [[Parking]] · [[plan_urban_search|Plan-urban-search]]
