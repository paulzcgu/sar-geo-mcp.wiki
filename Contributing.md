How to change SAR Geo and ship it. The authoritative copy of these rules is `AGENTS.md` in the repository; [[Architecture]] explains the layers every change must respect.

## Ground rules

- **A wrong coordinate is worse than no coordinate.** Refuse rather than guess.
- **Claims and computations are recorded side by side, never merged.**
- **No logic lives in an adapter.** A tool's MCP wrapper only calls its plain function.
- **Read-only.** Nothing writes to CalTopo.
- **stdout is the MCP protocol.** Nothing may print there; log to stderr.
- **No real search data, anywhere** (see below).

## Set up a clone

```bash
git clone https://github.com/paulzcgu/sar-geo-mcp.git
cd sar-geo-mcp
python3 -m venv .venv
.venv/bin/pip install -e ".[mcp,dev]"
git config core.hooksPath .githooks
```

The last line turns on the repository's git hooks, once per clone.

## Tests

```bash
.venv/bin/python -m pytest -q -m "not live"
```

Live tests hit the network and are opt-in. These tests hold the architecture in place:

| Test | What it holds |
|---|---|
| `tests/test_layering.py` | Imports point down the layers only; infra loads no domain module |
| `tests/test_tool_registration.py` | Every wrapper has its function's parameters, forwards each by keyword, and is registered under the tool's name with its layer tag |
| `tests/test_plain_functions.py` | A direct call answers as the MCP call does |
| `tests/test_source_contract.py` | Every data source has complete info, an endpoint that can be overridden, a key that never shows, and an answer of its kind's shape |
| `tests/test_source_pins.py` | Every source's cache file names and the Overpass query text, pinned |
| `tests/test_network_access.py` | No module outside infra sends an HTTP request |
| `tests/conftest.py` | Any test not marked `live` that reaches the network fails, even if the code swallowed the error |

## No real search data

The repository is public, and so are its CI logs. Never put real search data in code, tests, fixtures, commit messages, PRs or release notes: no subject or team member names, no incident numbers, no real CalTopo map ids, no real places last seen, finds or landing zones. Use made-up values.

`scripts/check_sensitive.py` refuses real data and credentials at every step:

| Where | How | What it reads |
|---|---|---|
| Commit | `.githooks/pre-commit`, `.githooks/commit-msg` | Staged lines, the commit message |
| Push | `.githooks/pre-push` | Every commit the remote lacks |
| Pull request, push to master | `.github/workflows/check.yml` | The diff, every commit message, the PR title and body |
| Release | `scripts/release.py` | Commits since the last tag, the release notes |
| Claude Code | `scripts/claude_pr_guard.py` (`.claude/settings.json`) | Text a `gh pr`, `gh issue` or `gh release` command would publish |

It runs three sets of rules:

- **Generic rules, in the repository.** A coordinate more than 250 m from every point in `tests/fixture_points.py` is refused, as is any MGRS or UTM reference or CalTopo map id not listed there, and any data file (GPX, KML, GeoJSON, GeoTIFF, a staged `manifest.json`, `cache/`, `exports/`, credentials). To use a made-up value, add it to `tests/fixture_points.py`, or mark its line `fixture-ok`.
- **A private denylist, outside the repository.** Real names, incident numbers, map ids and places. Keep it at `~/.config/sar_geo/denylist.txt` or point `SAR_SENSITIVE_DENYLIST` at it; for CI, put its text in the repository secret `SAR_DENYLIST`. Nothing excuses a denylist hit, and a finding names the line, never the text it matched.
- **Credentials.** The real values on the machine (from `cts.ini`, `.env` and the `ZA_*` token and key variables), known token formats (GitHub, PyPI, Google, Mapbox, AWS, Slack, Anthropic, OpenAI, JWTs, private keys), a password in a URL, a long random value given to a secret-named setting, and key files. `fixture-ok` does not excuse a real credential.

Check any text by hand before you publish it:

```bash
.venv/bin/python scripts/check_sensitive.py --text notes.md --label notes.md
```

`--tree` scans every tracked file, and `--history` every commit on every branch.

Only the pull-request workflow cannot be skipped: `git commit --no-verify` skips the local hooks. A check cannot clean history. If real data was ever pushed, rewrite the history and rotate anything it exposed.

## Release notes: the `# <version>:` rule

Every change that ships gets a comment block directly above `version = ...` in `pyproject.toml`, saying what was wrong and what changed. That block becomes the release notes on [GitHub Releases](https://github.com/paulzcgu/sar-geo-mcp/releases).

```toml
# 0.43.0: one line saying what this release does.
# WHAT WAS WRONG: what a caller saw before, on made-up ground.
# WHAT CALLERS SEE NOW: the new behaviour, field names included.
# NOT CHANGED: what a reader might fear changed but did not.
version = "0.43.0"
```

Areas in notes and answers are in acres; distances in metres.

## Releasing

A tag is a release to everyone with the Claude Desktop extension: their next restart runs it. Tag only what you would hand to a team in the field.

1. Write the `# <version>:` block and bump `version` in `pyproject.toml`.
2. Commit.
3. Run the release script:

```bash
.venv/bin/python scripts/release.py --dry-run   # every check, nothing tagged
.venv/bin/python scripts/release.py             # check, tag, push
```

The script checks that the tree is clean, the tag `v<version>` is new, the notes exist and hold no real data, and the tests pass. It then pushes the branch and an annotated tag. The tag starts `.github/workflows/release.yml`, which tests again, publishes to PyPI, and creates the GitHub Release with the notes and the wheel, sdist and `sar-geo.mcpb` attached.

One-time setup for a new maintainer: on pypi.org, add a trusted publisher for project `sar-geo-mcp`, repository `paulzcgu/sar-geo-mcp`, workflow `release.yml`, environment `pypi`.

### The extension file

`dist/sar-geo.mcpb` holds only a launcher (`extension/src/launcher.py`), which runs the newest release from PyPI. Rebuild it only when something in `extension/` changes:

```bash
.venv/bin/python scripts/build_extension.py
```

## Adding a tool

1. Decide its layer ([[Architecture]]). Logic goes into domain modules, which are tested on their own.
2. Write the tool as a plain function of its own name in `components/`, `features/` or `scenarios/`, taking `ServerContext` first and returning the whole payload with its envelope.
3. Register a wrapper `_<tool>_tool` in the module's `register(mcp, ctx)` with `context.mcp_tool` and the layer tag. The wrapper's docstring is the description an agent reads.
4. A `Literal` parameter's domain function must refuse an unknown value with `ValueError`.
5. Unknown is null, never zero; a missing input is a warning. No warning names a local path, URL or credential.
6. Add the tool to the table in `AGENTS.md` and to the wiki.
7. Add the `# <version>:` block.

## Adding a data source

A new external service is a class in `sources/`, never a request made from a tool or a planning module (`tests/test_network_access.py` refuses that).

1. Pick its kind by what it gives: `RasterSource` (an image of an area), `FeatureSource` (GeoJSON features) or `ServiceSource` (anything else).
2. Write one module in `sources/`: the subclass, its `SourceInfo` (name, provider, default endpoint and override variable, key variable, attribution, coverage, `pullable`), and the kind's one method. Fetch through `sources.base.http_get` or your own retry policy; raise `SourceUnavailable` on failure, never return an empty answer.
3. Keep files in `self.folder()` (`<cache>/<name>/`).
4. Add the module to `sources.MODULES`.
5. Add a `FAKE_CALLS` entry to `tests/test_source_contract.py` that runs it once against a fake transport. The contract test does the rest.
6. Add it to the [[Data sources|Data-sources]] page, with what it is used for and what it cannot tell you.

What the data means for a search belongs in a domain module that reads the source, not in the source.

## See also

[[Home]] · [[Architecture]] · [[Install and keys|Install-and-keys]] · [[Scenario conventions|Scenario-conventions]]
