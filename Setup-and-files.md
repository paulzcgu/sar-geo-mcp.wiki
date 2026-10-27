Three component tools answer the questions a user asks about the install itself, not the ground: which keys are set (`key_status`), whether this is the newest version (`check_for_update`), and where a file a tool wrote can be found (`save_export`). None of them ever returns a key's value. They were added in 0.38.0 and 0.39.0, with the Claude Desktop extension.

## At a glance

| Tool | Question it answers | Needs |
|---|---|---|
| [`key_status`](#key_status) | Which optional keys are set, what each unlocks, and where do I get it? | nothing |
| [`check_for_update`](#check_for_update) | Am I on the newest version, and how do I update? | network to reach PyPI (offline is an answer, not an error) |
| [`save_export`](#save_export) | Put the file a tool reported somewhere I can open it | a `path` another tool returned |

No scenario calls these tools. `key_status` and `check_for_update` live in `src/sar_geo_mcp/components/setup.py`; `save_export` lives in `src/sar_geo_mcp/components/files.py`.

## How it works

- **Keys** are read from the server's `CaltopoConfig` (`config.py`), which reads the environment once at start. Under the Claude Desktop extension the settings form passes them as environment variables; see [[Install and keys|Install-and-keys]].
- **Versions** come from `updates.py` (infra): the installed package version, PyPI's JSON for `sar-geo-mcp`, and `SAR_GEO_LAUNCH_MODE`, which the extension's launcher sets before starting the server.
- **Files** are only ever copied out of the server's cache directory, never moved, and only file types a tool writes.

## key_status

Call it when a tool says a key or token is missing, when imagery or a private map will not load, or when the user asks how SAR Geo is set up.

### Inputs

None.

### Output

| Field | Type | Meaning |
|---|---|---|
| `keys[]` | list | One entry per optional key, in this order: `caltopo_credential`, `wms_token`, `mapbox_token`, `google_maps_key`. |
| `keys[].key` | string | The key's name. |
| `keys[].set` | boolean | Whether it is configured. Never its value. |
| `keys[].setting` | string | The Claude Desktop extension setting to type it into. |
| `keys[].env` | string | The environment variable(s) when running from source. |
| `keys[].enables` | string | What it turns on. |
| `keys[].without` | string | What still works without it. |
| `keys[].where` | string | Where to get one. |
| `keys[].note` | string | Only when there is more to say (see below). |
| `missing` | list | The names of the unset keys. |
| `cache_dir` | string or null | The cache directory, or null when caching is off. |
| `exports_dir` | string | Where `save_export` puts files by default. |
| `how_to_change` | string | How to change a key: the extension's Configure dialog, or the environment variables. |
| `note` | string | Every key is optional; values are never shown. |

The CalTopo credential has three notes:

- Both `ZA_CALTOPO_ID` and `ZA_CALTOPO_KEY` set, but no account ID: set, with a note that PDF printing through CalTopo needs `ZA_CALTOPO_ACCOUNT_ID`.
- Only one of the ID and key set: **not** set, with a note that both are needed.
- Neither set, but a `cts.ini` exists: set, with a note saying which file it was read from.

### Example call

```json
{}
```

## check_for_update

Compares the version running with the newest release on PyPI, and says how to update.

### Inputs

None.

### Output

| Field | Type | Meaning |
|---|---|---|
| `running` | string or null | The installed version. Null for an uninstalled source checkout. |
| `latest` | string or null | The newest version on PyPI. Null when PyPI could not be reached. |
| `released` | string or null | When the newest version was released. |
| `release_url` | string | The newest release's page. Present only when PyPI answered. |
| `status` | string | `up_to_date`, `update_available`, `ahead` (a development build newer than PyPI) or `unknown` (offline, or an uninstalled checkout). |
| `launch_mode` | string or null | How the Claude Desktop extension started the server: `latest`, `offline` or `pinned`. Null outside the extension. |
| `launch_mode_meaning` | string or null | The launch mode in words. |
| `error` | string or null | Why PyPI could not be checked (exception type only), or that the package is not published yet. |
| `how_to_update` | string | The instruction to give the user. |

What `how_to_update` says:

| Situation | Instruction |
|---|---|
| Nothing newer | Nothing to do. |
| Newer, extension pinned | Clear **Pin version** in the extension's settings, then turn the extension off and on. |
| Newer, extension not pinned | Quit Claude Desktop completely and open it again; the first start after an update can take a minute. |
| Newer, not under the extension | `pip install -U 'sar-geo-mcp[mcp]'` (or `git pull` in a source checkout), then restart the MCP client. |
| PyPI unreachable | Try again when online. |

### Example call

```json
{}
```

### Notes

- Offline is an answer, not a failure: `status` is `unknown` and `error` says PyPI could not be reached.
- Under the extension, `launch_mode: "offline"` means PyPI was unreachable when the server started, so the copy already on the computer is running. It may be behind.

## save_export

Tools write files - export GeoJSON, imagery chips - inside the cache directory, which a chat cannot attach and a person cannot easily find. `save_export` copies one to the user's exports folder, one subfolder per chat, and shows it in Finder or Explorer. Call it whenever the user wants a file another tool reported in a `path` field, instead of telling them to search their disk.

Files it is meant for: the export GeoJSON of `caltopo_export`, `plan_medevac`, `plan_initial_response`, `plan_urban_search` and `unmarked_paths`, and an `lz_candidates` chip.

### Inputs

| Name | Type | Default | Meaning |
|---|---|---|---|
| `path` | string | required | The file, exactly as the other tool returned it. A path relative to the cache directory is also accepted. |
| `chat_folder` | string | `""` | This chat's subfolder: a short title with its date, such as `"2026-01-15 trailhead medevac"`. Pick it once and pass the same name for every file in the chat. Empty means today's date. |
| `destination` | string | `""` | A folder the user names, replacing the whole location. `~` works; a relative path is taken under the home folder. |
| `show` | boolean | `true` | Open the folder with the file selected. |

### Output

| Field | Type | Meaning |
|---|---|---|
| `saved_to` | string | The full path of the copy. |
| `file_url` | string | The same, as a `file://` URL. |
| `folder` | string | The folder it went into. |
| `bytes` | integer | The size of the copy. |
| `shown` | boolean | Whether the folder was opened. False when `show` was false or opening failed. |
| `source` | string | The file that was copied. |

### Example call

```json
{
  "path": "<path field from caltopo_export>",
  "chat_folder": "2026-01-15 example search"
}
```

### Notes

- The default folder is `~/Documents/sar_geo`, or `SAR_GEO_EXPORTS_DIR` (the extension's **Exports folder** setting).
- A name already taken gets ` (2)`, ` (3)` and so on added; nothing is overwritten.
- The chat folder name is cleaned: path separators and characters Windows refuses are removed, and it is cut to 80 characters.
- Refused: a path outside the cache directory (`... is not a file this server wrote`), a file that does not exist, a file type that is not an export (allowed: `.geojson`, `.json`, `.gpx`, `.kml`, `.png`, `.jpg`, `.jpeg`, `.tif`, `.tiff`, `.csv`), and any call when caching is disabled.
- The server cannot see which chat it serves. The caller names the folder.

## Limits

- `key_status` reports whether a key is set, not whether it works. A mistyped token reads as set; the tool that uses it reports the failure.
- `check_for_update` installs nothing. Under the extension, a restart does the update.
- `save_export` copies; the original stays in the cache, and a later re-stage or eviction of that ground does not touch the copy.

## Python use

```python
from sar_geo_mcp.config import CaltopoConfig
from sar_geo_mcp.context import ServerContext
from sar_geo_mcp.components.setup import key_status, check_for_update
from sar_geo_mcp.components.files import save_export

ctx = ServerContext.build(CaltopoConfig.from_env())
print(key_status(ctx)["missing"])
print(check_for_update(ctx)["status"])
copy = save_export(ctx, "<path field from caltopo_export>",
                   chat_folder="2026-01-15 example search", show=False)
print(copy["saved_to"])
```

## See also

[[Home]] · [[Install and keys|Install-and-keys]] · [[Offline cache|Offline-cache]] · [[Candidates and norms|Candidates-and-norms]] · [[Landing zones|Landing-zones]]
