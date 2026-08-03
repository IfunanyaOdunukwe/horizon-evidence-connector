# horizon-evidence-connector

Bulk-downloads evidence documents from the [Post Office Horizon IT Inquiry](https://www.postofficehorizoninquiry.org.uk/evidence/all-evidence)
archive, filtered the same way you would filter them in the browser, and organises
the result by file format.

The code lives in [`horizon_connector/`](horizon_connector/). See
[`horizon_connector/README.md`](horizon_connector/README.md) for the full reference
(output layout, filters, AWS costs, troubleshooting). This page is the quickstart.

## Requirements

- Python 3.11 or newer
- ~3 GB free disk for a Phase 2 run; ~10-20 GB for the full archive

## Setup

```bash
cd horizon_connector
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

cp config.example.toml config.toml
# Edit config.toml -- at minimum set http.contact to a real email address.
```

The default `config.toml` filters to `Phase 2 Horizon IT System`, which is a
manageable subset for a first run. Remove the `[filters]` section to crawl
everything.

## Usage

Always run from the `horizon_connector` directory.

```bash
# 1. Print the filters the site actually exposes (labels, query params, options).
python -m pohi_connector filters

# 2. Catalogue evidence matching your filters -- metadata only, no downloads.
python -m pohi_connector crawl

# 3. Download a small batch first to check the output looks right.
python -m pohi_connector sync --limit 10

# 4. Download the rest.
python -m pohi_connector sync

# Or do the whole thing in one go.
python -m pohi_connector run
```

| Command   | What it does |
| --------- | ------------ |
| `filters` | Prints every filter on the listing page, its query parameter, and its options |
| `crawl`   | Walks the paginated listing and catalogues every evidence item and file |
| `sync`    | Downloads catalogued files that are not already present, then rebuilds views |
| `views`   | Rebuilds the derived views from the catalogue |
| `verify`  | Re-hashes the content store and reports anything missing or altered |
| `run`     | `crawl`, then `sync`, then views |

Useful flags: `--limit N`, `--force`, `--retry-failed`, `--save-fixtures DIR`,
`-v` (debug logging), `-o DIR` (override output directory).

`crawl` and `sync` are separate on purpose: you get a complete, inspectable
inventory in seconds before committing to gigabytes of downloads, and you can
re-download without re-crawling. Re-running `sync` after a completed run is a
no-op — conditional requests plus stored hashes mean nothing is refetched unless
it changed.

## Filters

Write filters using the labels shown on the page, not query parameter names:

```toml
[filters]
"Phase" = "Phase 2 Horizon IT System"
"Evidence type" = "Witness Statement"
"Search evidence" = "Horizon"
"Evidence uploaded since" = "01/01/2020"
```

Run `python -m pohi_connector filters` to see everything available. Unambiguous
abbreviations resolve (`"Phase 2"` works); ambiguous ones are rejected rather
than guessed.

## Output

```
output/
  store/<URN>/<filename>          # the only copy of each file
  metadata/<URN>.json             # per-item metadata
  catalog.jsonl                   # one record per file
  catalog.csv                     # same, for Excel
  views/by-format/pdf/...         # hardlinks, grouped by format
  state/delta.json                # last run details
```

Views are hardlinks into the content store, so `by-format`, `by-phase` and
`by-type` cost no extra disk. Set them in `[output] views` and run
`python -m pohi_connector views` to rebuild without re-downloading.

## Development

```bash
cd horizon_connector
pip install -r requirements-dev.txt
python -m pytest tests -q
```

The test suite runs entirely offline against HTML fixtures and a local HTTP
server that imitates the site.
