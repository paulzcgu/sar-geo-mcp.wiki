There are two ways to run SAR Geo: the Claude Desktop extension, for people who do not code, and an install from PyPI or source for any MCP client. Every key is optional. Without any, public CalTopo maps, terrain, OpenStreetMap, parking, hasty lines, egress, travel rings and hospitals all work.

## At a glance

| You want | Do this |
|---|---|
| SAR Geo in Claude Desktop, no coding | Install `sar-geo.mcpb` (below) |
| SAR Geo in Claude Code or another MCP client | `pip install "sar-geo-mcp[mcp]"`, then add the `sar-geo-mcp` command as a stdio server |
| The Python library only | `pip install sar-geo-mcp` |
| To know which keys are set | Ask Claude "what's my sar-geo key status?" ([[key_status\|Setup-and-files]]) |
| To know if you are up to date | Ask Claude "am I on the latest sar-geo?" ([[check_for_update\|Setup-and-files]]) |

## Claude Desktop extension

`sar-geo.mcpb` is a one-file install for the Claude desktop app on macOS and Windows. It is attached to each [GitHub Release](https://github.com/paulzcgu/sar-geo-mcp/releases).

1. Open `sar-geo.mcpb` and click **Install** in Claude Desktop. Claude warns that the extension is not verified by Anthropic; that is expected for anything not in Anthropic's directory.
2. Fill in any keys you have (all optional; see [Keys](#keys)) and save. Claude Desktop keeps them in the system keychain.
3. Change them later in Claude Desktop → Settings → Extensions → SAR Geo → Configure, then turn the extension off and on.

**It updates itself.** The file holds only a small launcher. Each time Claude Desktop starts it, the launcher asks PyPI for the newest `sar-geo-mcp` and runs it with `uv`. So every release reaches you on your next Claude restart. The first start after an update can take a minute.

| Launch mode | When | What runs |
|---|---|---|
| `latest` | PyPI answered | the newest release |
| `offline` | PyPI could not be reached | the copy already on this computer |
| `pinned` | **Pin version** is set | the version you typed, for example `0.42.0` |

Set **Pin version** to stay on one version, for example during an operation. Clear it to go back to the newest. `check_for_update` reports which mode started the server.

### Extension settings

| Setting | Passed as | Notes |
|---|---|---|
| CalTopo WMS token | `ZA_WMS_TOKEN` | Optional; see [Keys](#keys) |
| CalTopo credential ID | `ZA_CALTOPO_ID` | Optional; private and team maps only |
| CalTopo credential key | `ZA_CALTOPO_KEY` | Goes with the ID |
| CalTopo account ID | `ZA_CALTOPO_ACCOUNT_ID` | Only for printing PDFs through CalTopo |
| Mapbox token | `ZA_MAPBOX_TOKEN` | Optional LZ imagery |
| Google Maps key (advanced) | `ZA_GOOGLE_MAPS_KEY` | Optional LZ imagery; read the terms note below |
| Exports folder | `SAR_GEO_EXPORTS_DIR` | Default `Documents/sar_geo` |
| Cache folder (advanced) | `ZA_CACHE_DIR` | Leave blank: the system cache folder is used |
| Pin version | `SAR_GEO_PIN_VERSION` | Blank runs the newest release |

## Install from PyPI or source

SAR Geo needs Python 3.12 or newer. The `mcp` extra pulls in `fastmcp`; without it the library works, and only the server entry point is unavailable.

```bash
pip install "sar-geo-mcp[mcp]"
```

From a clone of the repository:

```bash
pip install -e ".[mcp]"
```

Then point an MCP client at the `sar-geo-mcp` command. For Claude Code:

```bash
claude mcp add sar-geo -- sar-geo-mcp
```

Transport is stdio: the client starts the server as a subprocess on your own machine. There is no port to open and nothing to host.

### Command-line flags

| Flag | Same as | What it does |
|---|---|---|
| `--caltopo-host HOST` | `ZA_CALTOPO_HOST` | The CalTopo host, for team subdomains. Default `caltopo.com`. |
| `--norms PATH` | `ZA_ASSIGNMENT_NORMS` | Replaces the shipped assignment norms with another agency's JSON file. |

With another norms file, a candidate set the norms decide - hasty lines, flagged against their bands, and urban assignments sized to their median - is made afresh under a new set id rather than read back from the cache. A set or candidate id you already hold still fetches the set it named, as it was measured then: ask for the set again to have it read against the new norms.

## Keys

Every key is optional. Values are never returned by any tool, never logged and never put in a warning; `key_status` reports only whether each is set.

| Key | Variable | Turns on | Without it | Where to get it |
|---|---|---|---|---|
| CalTopo credential | `ZA_CALTOPO_ID` and `ZA_CALTOPO_KEY`, or a `cts.ini` file | Private and team maps (`public=false`) | Public maps still work | CalTopo → your name → Your Account → Credentials. A read-only team credential is enough. |
| CalTopo account ID | `ZA_CALTOPO_ACCOUNT_ID` | PDF printing through CalTopo | Maps read fine | CalTopo → Your Account |
| CalTopo WMS token | `ZA_WMS_TOKEN` | `shaded_relief`, `slope_shading`, the canopy panel, CalTopo imagery chips and tree checks for landing zones, lot lines and buildings for urban blocks, basemap panels in `prefetch_map` | Those tools say no token is configured; `lz_candidates`, `populated_areas` and `urban_assignments` refuse. Elevation, OpenStreetMap and everything else still work. | CalTopo → your name → Your Account → API Access: the characters between `/api/` and `/wms` in the WMS link. Needs a paid CalTopo plan or team. |
| Mapbox token | `ZA_MAPBOX_TOKEN` | Mapbox satellite chips in `lz_candidates` | No Mapbox chips; CalTopo chips still work | account.mapbox.com → Tokens (the free tier is enough) |
| Google Maps key | `ZA_GOOGLE_MAPS_KEY` | Google satellite chips in `lz_candidates` | No Google chips; CalTopo chips still work | Google Cloud console → APIs & Services → Credentials, with the Maps Static API enabled |

### The CalTopo credential

Public maps need no credential: `public=true` (the default) uses CalTopo's unauthenticated endpoint. For a private or team map, give the credential one of two ways:

- **Environment variables** `ZA_CALTOPO_ID` and `ZA_CALTOPO_KEY` (the extension passes these). When both are set they are used instead of any file. Only one of the two set counts as not set.
- **A `cts.ini` file** next to where you run the server (or at `ZA_CALTOPO_CONFIG_PATH`):

```ini
[account]
id = <your credential id>
key = <your credential key>
```

A read-only team key is all SAR Geo ever needs, since it never writes to CalTopo. Keep `cts.ini` out of version control; the repository's `.gitignore` already lists it.

A handle remembers how its map was read. If you staged ground with `public=true` on a private map, a later `prepare_terrain` or `prepare_area` call with `public=false` on the same ground switches it to the account from then on, without staging again.

### Imagery chips and attribution

Each landing-zone candidate gets a 200 m imagery chip from every source that could be had: CalTopo imagery and NAIP through the WMS token, then Mapbox and Google when their keys are set. Every chip carries an `attribution` field, and **any page or report that shows a chip must show its attribution beside it**:

| Source | `attribution` |
|---|---|
| CalTopo imagery | `CalTopo` |
| CalTopo NAIP | `CalTopo, USDA NAIP` |
| Mapbox | `© Mapbox © OpenStreetMap © Maxar` (the Mapbox logo stays on the image) |
| Google | `Imagery © Google` (Google also draws its own logo and credit on the image) |

**Google's terms of service restrict how its static-image tiles may be used and displayed.** A deployment that sets `ZA_GOOGLE_MAPS_KEY` must satisfy itself of those terms first. A static image is held in memory only; the outlined chip under `lz/` in the staged directory is the one file written. A failed fetch is reported by exception type and status only, so neither key nor token ever reaches a log or a warning.

## Other settings

| Variable | Default | What it does |
|---|---|---|
| `ZA_CALTOPO_HOST` | `caltopo.com` | CalTopo host, for team subdomains |
| `ZA_CALTOPO_CONFIG_PATH` | `cts.ini` | Where the credential file is read from |
| `ZA_ASSIGNMENT_NORMS` | the shipped corpus | Another agency's norms file |
| `ZA_CACHE_DIR` | see below | Where tiles, map state and staged ground live |
| `SAR_GEO_EXPORTS_DIR` | `~/Documents/sar_geo` | Where `save_export` puts files |
| `ZA_OVERPASS_URLS` | public Overpass servers | Your own OpenStreetMap mirror(s) |
| `ZA_OSRM_URL`, `ZA_HOSPITALS_URL`, `ZA_US_STATES_URL`, `ZA_NAIP_URLS` | public services | Replace the routing, hospital, state boundary or NAIP endpoint |

The package does not read a `.env` file by itself. When running from source, export the variables in the shell that starts the client, or put them in the client's server configuration.

## Where files go

| What | Where | Why |
|---|---|---|
| Files you ask to save (exports, chips) | `~/Documents/sar_geo/<chat folder>`, one subfolder per chat (`SAR_GEO_EXPORTS_DIR`) | Somewhere you can find them. See [[save_export\|Setup-and-files]]. |
| Downloaded terrain, under the extension | `~/Library/Caches/sar_geo` on macOS, `%LOCALAPPDATA%\sar_geo\cache` on Windows | It can grow to a few GB and is downloaded again if deleted, so it stays out of Documents, which many people sync to the cloud |
| Downloaded terrain, from source | `ZA_CACHE_DIR`, or `./cache` in the directory the server starts in | |
| Inside the cache | One folder per data source (`usgs_3dep/`, `osm/`, `caltopo_wms/` ...), plus `staged/` and `caltopo-state/` | Since 0.43.0; an older cache is moved in on first use, not downloaded again |

The cache directory is always made absolute, with `~`, `${HOME}` and `${DOCUMENTS}` filled in, so every path a tool returns names a real place. Tools write their files (export GeoJSON, chips) inside the cache; `save_export` copies one out to the exports folder. See [[Offline cache|Offline-cache]] for filling and trimming the cache.

## For developers: stdout is the protocol

Under stdio, the MCP client reads JSON-RPC on the server's stdout. **Anything a dependency prints there corrupts the stream.** The CalTopo library's own log handler did exactly that, so the server moves every stdout log handler to stderr before it starts and suppresses the startup banner. If you add a dependency, keep it off stdout. Log to stderr.

Building the extension, releasing and the repository checks are on [[Contributing]].

## See also

[[Home]] · [[Setup and files|Setup-and-files]] · [[Offline cache|Offline-cache]] · [[Architecture]] · [[Landing zones|Landing-zones]]
