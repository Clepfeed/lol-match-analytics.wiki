# Architecture & Data Flow

Detailed Mermaid diagrams live on dedicated pages: **[Data Collection Diagrams](Data-Collection-Diagrams)**, **[CPI Pipeline Diagrams](CPI-Pipeline-Diagrams)**, and **[Dashboard Flow Diagrams](Dashboard-Flow-Diagrams)**.

```text
Riot API (account-v1, match-v5)
        |
        v
Account cache (.cache/accounts.json, 24h TTL)
        |
        v
match_core/config.py + match_core/riot_api.py
(RiotRateLimiter, RiotApiClient, Data Dragon cache 24h TTL)
        |
        v
Raw Match + Timeline JSON (.cache/matches, .cache/timelines)
        |
        v
match_core/timeline.py -> match_core/exporter.py (process_matches)
        |
        v
195-column rows validated by match_core/schema.py
        |
        v
CSV / XLSX exports (exports/, _partial on Ctrl+C)
Progressive atomic backups every 25 rows (backups/)
        |
        v
dashboard/store.py (normalize + Store) -> dashboard/cpi.py (CPI)
        |
        v
dashboard/app.py (Flask routes + create_app) -> dashboard/static/ (Chart.js UI)
```

## Shared core (`match_core/`)

`main.py` and `main_date_range.py` are thin CLI wrappers over five shared modules:

| Module | Responsibility |
| --- | --- |
| `match_core/schema.py` | Single source of truth for the **195-column** export schema: `EXPORT_COLUMNS`, `SESSION_COLUMNS` (2 tilt/session columns), `BASE_EXPORT_COLUMNS` (193 match fields), `NUMERIC_COLUMNS`, `BOOL_COLUMNS`, `LEGACY_HIDDEN_COLUMNS`, `COLUMN_RENAMES`, `UI_DETAIL_HIDDEN_COLUMNS`, plus `validate_row_columns()` / `order_match_row()` |
| `match_core/config.py` | `params.txt` parsing (`load_params_file`, `discover_params_file`), aliases (`PARAM_ALIASES`, `KNOWN_PARAMS`), API-key normalization, `.env`/env reading, local-date parsing, and dashboard settings read/validation/write (`read_params`, `current_settings`, `validate_settings`, `update_params_file`) |
| `match_core/riot_api.py` | `RiotRateLimiter`, `RiotApiClient`, atomic JSON cache helpers, Data Dragon cache (24h versions TTL, stale fallback on network error), account cache (`.cache/accounts.json`, 24h TTL), `resolve_account_identity`, `get_puuid_global`, `detect_match_region`, `iter_match_ids`, `iter_match_ids_with_fallback` |
| `match_core/timeline.py` | Shared constants (`ROLE_MAP`, `QUEUE_NAMES`, `SPELL_MAP`, `SR_RANKED_QUEUES`, `SR_NORMAL_QUEUES`, `SR_ALL_QUEUES`, `QUEUE_MODE_IDS`), `FrameLookup`, `format_duration`, `classify_sr_zone`, lane-presence/event-KP helpers, death-cost/reset/macro helpers, and `parse_timeline_extended` with 15m/31m snapshots, death analysis, item spikes, kill/team/objective bounties, and new telemetry metrics |
| `match_core/exporter.py` | `resolve_duration_seconds`, `build_role_to_pids`, `calculate_tilt_metrics`, `build_match_row`, `resolve_output_filename`, `write_dataframe_csv_atomic`, `save_match_export`, `make_backup_path`, and the shared `process_matches(...)` download/filter/parse/progress/backup loop used by both exporters |

The CLI wrappers keep the user-facing argparse definitions and re-export the core functions (`discover_params_file`, `load_params_file`, `normalize_api_key`, `resolve_output_filename`, `parse_timeline_extended`, `RiotRateLimiter`, `RiotApiClient`, `resolve_account_identity`, `iter_match_ids_with_fallback`, `get_cached_json`, `build_match_row`, `calculate_tilt_metrics`, `save_match_export`, etc.) for compatibility. When `main()` calls `process_matches(...)`, it passes its current module-level collaborators explicitly (`get_cached_json`, `build_match_row`, `save_match_export`), so test monkeypatching works through the wrappers.

## Single Source of Truth (`match_core/schema.py`)

`EXPORT_COLUMNS` in `match_core/schema.py` defines the exact **195 column names and order**:

- **193 per-match fields** built by `build_match_row()`; the returned row is validated and ordered against `BASE_EXPORT_COLUMNS`.
- **2 session/tilt columns** (`minutes_since_last_game`, `game_number_in_session`) added by `calculate_tilt_metrics()`, which then orders the full row against `EXPORT_COLUMNS`.

Both exporters call the same `build_match_row()`, `calculate_tilt_metrics()`, and `process_matches()` pipeline, so count-mode and date-range CSVs always have identical schema and metric semantics.

The same schema module feeds the entire stack:

- `dashboard/store.py` imports `NUMERIC_COLUMNS`, `BOOL_COLUMNS`, `COLUMN_RENAMES` (`enemy_cc_subtracted_time` → `total_cc_dealt_sec`), and `LEGACY_HIDDEN_COLUMNS` (`pick_order_turn`, `is_blind_pick`) for CSV normalization.
- `dashboard/app.py` re-exports `NUMERIC_COLUMNS` / `BOOL_COLUMNS` for compatibility and tests.
- `tests/test_export_schema.py` uses `match_core.schema.EXPORT_COLUMNS` directly as its expected schema (no manually duplicated column list); it checks key order from `build_match_row`, real CSV columns from `main.py`, and dashboard ingestion of full + legacy CSVs.
- `dashboard/static/app.js` places every export column either in a labeled `DETAIL_GROUPS` section or in `DETAIL_HIDDEN_COLUMNS` (mirroring `match_core.schema.UI_DETAIL_HIDDEN_COLUMNS`). `tests/test_ui_schema_sync.py` parses the JS and asserts 100% coverage, no overlap, and no dead keys.

## Shared export pipeline (`process_matches`)

Both CLI modes enter `match_core.exporter.process_matches(...)`:

1. Fetch Match-v5 JSON via `get_cached_json` (`.cache/matches/<id>.json`), optionally check the local-date range (date-range mode), check allowed queue IDs, and skip early surrenders or games shorter than 300 seconds.
2. Locate the player participant, fetch Timeline-v5 JSON (`.cache/timelines/<id>.json`), and call `build_match_row()` (which calls `parse_timeline_extended`).
3. Append rows, increment the rate-limiter counter, print progress (both modes keep parseable `[current/total]` / `[current] checked N` log formats for dashboard jobs).
4. Every **25 exported matches** (`BACKUP_EVERY_N_MATCHES = 25`) write an atomic CSV backup to `backups/temp_backup_<filename>_<timestamp>_<pid>.csv`; remove it after a successful final export (or when no rows were collected).
5. On `KeyboardInterrupt`, keep collected rows and save them to `<name>_partial.csv/.xlsx`; on normal completion save to `<name>.csv/.xlsx`.
6. `save_match_export()` runs `calculate_tilt_metrics()`, writes CSV atomically via temp file + `os.replace`, then tries XLSX; an Excel failure keeps the CSV and logs a warning.

## Configuration sources and precedence

Priority order in both exporters: **CLI arguments → `params.txt` / `riot_params.txt` (or `--config`) → environment (`.env` loaded via `python-dotenv`) → interactive prompt**. With `--non-interactive`, missing required values exit instead of prompting.

| Layer | Details |
| --- | --- |
| CLI | `--api-key`, `--riot-id`, `--count`, `--queue`, `--region`, `--output`, `--config` / `--params`, `--non-interactive`, `--allow-unfiltered-fallback`; date-range adds `--start-date` / `--end-date` |
| Parameter file | `key=value` (or `key: value`), `#`/`;` comments, quoted values, lowercase/`-` → `_` keys, aliases including `apikey`/`key`/`riot_api_key`, `summoner`, `matches`/`n`, `mode`/`match_type`, `filename`/`file`, `cluster`/`match_region`/`region`, `from_date`/`since`, `until_date`/`to_date`; unknown keys are warned and ignored |
| Environment / `.env` | `RIOT_API_KEY`, `DEFAULT_RIOT_ID` (`.env` loads automatically when `python-dotenv` is installed) |
| Prompt | Interactive fallback only when not `--non-interactive` |

Queue priority for `main_date_range.py` is `--queue` → file `queue` → `ranked`; `main.py` defaults to `solo` in non-interactive mode (or offers a menu interactively). The dashboard stores its fetch mode under `fetch_mode` because CLI `mode` is a legacy alias for `queue`. Duplicated `RGAPI-` API-key prefixes are collapsed automatically.

## Caching, rate limiting and reliability

- **Account cache**: `.cache/accounts.json`, written atomically (`write_json_atomic`), TTL `24h` (`ACCOUNT_CACHE_TTL_SECONDS = 86400`, entries older than 24h invalid; small clock skew tolerated). A `region_override` updates the cached region. `account-v1` tries account clusters `europe`, `americas`, `asia` (a `sea` override maps to `asia` for account-v1); match regions are `europe`, `americas`, `asia`, `sea`.
- **Data Dragon**: `.cache/ddragon/versions.json` refreshed with a `24h` TTL (`DDRAGON_VERSIONS_TTL_SECONDS = 86400`); stale local cache is used if the network fails. Item prices/completed-item flags, rune names, and summoner spells are loaded from the versioned cache directory.
- **JSON cache**: matches, timelines, and Data Dragon files are written atomically via temp file + `fsync` + `os.replace`.
- **Rate limiting**: `RiotRateLimiter` enforces 18 requests per 1 second and 94 requests per 120 seconds, printing a countdown and waiting for window reset; `RiotApiClient.request()` retries up to 5 attempts, honors `429 Retry-After` (default 10s), retries network/5xx errors with exponential backoff, returns `None` on 404, and exits on 401/403.
- **Queue fallback (opt-in)**: `iter_match_ids_with_fallback` only retries without the server queue filter when `--allow-unfiltered-fallback` is passed (opt-in on **both** exporters since the architecture refactor). Otherwise an empty filtered result is reported and no unrelated queues are downloaded.
- **Backups and interruption**: both `main.py` and `main_date_range.py` use the unified `backups/` mechanism every 25 matches (replacing the old `exports/temp_backup.csv` in count mode); `Ctrl+C` saves `<name>_partial.csv/.xlsx`; Excel failure does not prevent CSV export.

## Dashboard backend (`dashboard/`)

| Module | Responsibility |
| --- | --- |
| `dashboard/app.py` | Guarantees the repository root is on `sys.path` before local imports (works for `python dashboard/app.py`, `python -m dashboard.app`, and Windows launchers); defines `create_app(exports_dir=None, params_file=None)`, Flask routes, Data Dragon metadata helpers, server/tray entry point, and test-compatible re-exports |
| `dashboard/store.py` | `read_csv_file`, `combine_frames`, `list_csv_files`, `Store`, `account_from_filename`, `region_from_match_id`, `dataset_meta`, `queue_short`, `dataframe_to_records`, CSV/XLSX/CPI export helpers; resolves `EXPORTS_DIR`/`PARAMS_FILE` dynamically so tests can patch them |
| `dashboard/cpi.py` | `ROLE_CONFIG`, `calculate_match_cpi`, `attach_cpi_columns`, `build_cpi_explanation` and CPI helpers |
| `dashboard/jobs.py` | `EXPORT_JOBS`, `EXPORT_LOCK`, `DASHBOARD_JOBS_DIR`, `build_export_command`, `run_export_job` (subprocess lifecycle, progress parsing from CLI logs, status tracking) |

### HTTP routes

| Method & path | Purpose |
| --- | --- |
| `GET /` | Serves `index.html` |
| `GET /api/datasets` | Lists CSV datasets + special `__all__` (`All CSV (deduped)`) and `__main__` (`Main account (all CSVs)`) with metadata and default selection |
| `GET /api/data?dataset=...` | Returns normalized records, CPI columns, schema metadata, `dataset_meta`, `params_account`, `meta` |
| `POST /api/export` | Exports selected/filtered/range rows as CSV or XLSX using the clean export schema (regular downloads do not include CPI helper columns; use `/api/cpi-export` for CPI outputs) |
| `GET /api/settings` | Reads dashboard settings from `params.txt` |
| `POST /api/settings` | Validates and writes settings (normalizing API key) to `params.txt` |
| `POST /api/export/run` | Validates settings, saves or writes a job config, creates a job, starts `run_export_job` |
| `GET /api/export/status/<job_id>` | Returns job status, progress, logs and output path |
| `POST /api/cpi-export` | Builds CPI export content (`csv_ext`, `csv`, `txt`) plus explanation text |
| `POST /api/shutdown` | Triggers server shutdown |
| `GET /favicon.ico` | Serves `xayah.ico` (or 204) |

Routes use `Cache-Control: no-store` for `/api/*`. `create_app` accepts temporary `exports_dir` and `params_file`, which makes the Flask API testable without network access or touching real data.

## Repository layout

```text
lol-match-analytics/
├── match_core/
│   ├── __init__.py
│   ├── schema.py                  # 195-column schema, numeric/bool lists, UI hidden fields
│   ├── config.py                  # params.txt, aliases, .env/API key, dashboard settings
│   ├── riot_api.py                # rate limiter, Riot API client, caches, account identity
│   ├── timeline.py                # timeline metrics, bounties, shared game constants
│   └── exporter.py                # build_match_row, process_matches, atomic CSV/XLSX/backups
├── main.py                        # Thin CLI wrapper: latest N matches by count
├── main_date_range.py             # Thin CLI wrapper: all matches in a local-date range
├── params.example.txt             # Configuration template
├── requirements.txt               # Python dependencies
├── pyproject.toml                 # pytest configuration
├── LICENSE
├── README.md
├── run.bat                        # Windows launcher (CLI count export)
├── run_date_range.bat             # Windows launcher (date-range CLI)
├── run_silent.vbs                 # Windows silent launcher with dialogs
├── .github/
│   └── workflows/
│       └── tests.yml              # pytest + node --check CI workflow
├── dashboard/
│   ├── app.py                     # Flask app factory, routes, entry point, re-exports
│   ├── cpi.py                     # CPI formula, attachment and explanations
│   ├── store.py                   # CSV store, normalization, export helpers
│   ├── jobs.py                    # Export job tracking and subprocess runner
│   ├── run_dashboard.bat          # Windows visible launcher
│   ├── run_dashboard_hidden.bat   # Windows tray launcher
│   ├── run_dashboard_hidden.vbs   # Windows hidden VBS wrapper
│   ├── stop_dashboard.bat         # Stop dashboard by PID file
│   └── static/
│       ├── index.html
│       ├── app.js                 # Vanilla JS UI logic (DETAIL_GROUPS / hidden columns)
│       ├── styles.css
│       ├── xayah.ico
│       └── vendor/
│           └── chart.umd.min.js   # Chart.js 4.4.1
├── tests/
│   ├── conftest.py
│   ├── test_cli.py                # CLI flags, precedence and fallback opt-in
│   ├── test_config.py             # Config parsing, aliases and filename tests
│   ├── test_timeline.py           # Offline timeline parser tests
│   ├── test_cpi.py                # CPI formula and compatibility tests
│   ├── test_date_range.py         # Frames, bounties, death timing, cache/fallback tests
│   ├── test_export_schema.py      # 195-column schema contract + dashboard ingestion
│   ├── test_telemetry.py          # SR zones, lane presence, Challenges, proportional death/macro, no-CPI CSV, old/new CSV
│   ├── test_ui_schema_sync.py     # 100% UI coverage of EXPORT_COLUMNS / no dead keys
│   ├── test_dashboard_api.py      # Flask API, settings, jobs, legacy CSV
│   └── test_dashboard_datasets.py # Account filename parsing and Main-account merging
└── docs/
    └── images/                    # 20 UI screenshots used in README / Wiki
```
