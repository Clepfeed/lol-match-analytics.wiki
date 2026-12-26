# Getting Started

## Prerequisites

- **Python 3.11+**
- A **Riot API key** from the [Riot Developer Portal](https://developer.riotgames.com/). Development keys expire every 24 hours.
- Optional: **Node.js 20+** to run the same JS syntax check as CI (`node --check dashboard/static/app.js`).

## 1. Install dependencies

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS / Linux: source .venv/bin/activate
pip install -r requirements.txt
```

## 2. Configure `params.txt`

```bash
cp params.example.txt params.txt
# Windows: copy params.example.txt params.txt
```

Minimal configuration:

```ini
api_key=<YOUR_RIOT_API_KEY>
riot_id=Player#TAG
count=20
queue=solo
# region=europe   # optional: europe / americas / asia / sea
```

`params.txt` and `riot_params.txt` are ignored by Git and must never be committed. The scripts auto-discover either file in the working directory, or you can pass `--config <file>` / `--params <file>`. Unknown keys are reported and ignored; a duplicated `RGAPI-` prefix in `api_key` is normalized automatically.

### Configuration priority

Both exporters resolve settings in this order:

**CLI arguments → `params.txt` / `riot_params.txt` → environment (`.env`) → interactive prompt**

- `.env` is loaded automatically when `python-dotenv` is installed (it is in `requirements.txt`).
- Environment variables: `RIOT_API_KEY`, `DEFAULT_RIOT_ID`.
- With `--non-interactive`, missing required values exit with an error instead of prompting.
- Supported aliases include `apikey` / `key` / `riot_api_key`, `summoner` / `summoner_name` / `riot`, `matches` / `n` / `number`, `mode` / `match_type` (→ `queue`), `filename` / `file` (→ `output`), `cluster` / `match_region` / `region`, `from_date` / `since` (→ `start_date`), and `until_date` / `to_date` (→ `end_date`).
- The dashboard's fetch mode is stored as `fetch_mode` in `params.txt`, because CLI `mode` is a legacy alias for `queue`.

### Queue modes

| Value | Queues included |
| --- | --- |
| `solo` | Ranked Solo/Duo (420) |
| `ranked` | Ranked Solo/Duo + Flex (420, 440) |
| `normal` | Normal Draft/Blind/Quickplay (400, 430, 490) |
| `both` | All Summoner's Rift queues |
| `all` | No queue filter |

For `main_date_range.py`, queue priority is: `--queue` → `queue` from `params.txt` → `ranked`. For `main.py`, non-interactive default is `solo` when no queue is supplied (interactive mode offers a menu).

### Account cache and region

Resolved `puuid` + match-region pairs are cached for **24 hours** in `.cache/accounts.json` (atomic writes). Set `region=` in `params.txt` or pass `--region` to skip region auto-detection. Allowed match clusters: `europe`, `americas`, `asia`, `sea`. `account-v1` uses clusters `europe`, `americas`, `asia` (`sea` maps to `asia` for account lookup, while match-v5 requests use `sea` when selected/detected).

## 3. Run the CLI

Collect the latest N matches:

```bash
python main.py --config params.txt
```

Collect all matches in a date range (inclusive, local dates):

```bash
python main_date_range.py --config params.txt --start-date 2026-08-27 --end-date 2026-12-15 --queue ranked
```

### CLI options

Both scripts are thin wrappers over `match_core/`; flags are parsed in each wrapper and then passed to shared core functions.

| Option | `main.py` | `main_date_range.py` | Description |
| --- | --- | --- | --- |
| `--api-key` | Yes | Yes | Riot API key (CLI overrides file/env) |
| `--riot-id` | Yes | Yes | Riot ID in `Name#TAG` format |
| `-n`, `--count` | Yes | Optional | `main.py`: number of matches to export (default `20` in non-interactive mode). `main_date_range.py`: optional safety limit; `count` from `params.txt` is ignored in date-range mode and prints an info note |
| `-q`, `--queue` | Yes | Yes | `solo`, `ranked`, `normal`, `both`, `all` |
| `--region` | Yes | Yes | Match cluster: `europe`, `americas`, `asia`, `sea`; skips auto-detection |
| `--start-date` | — | Yes | Inclusive start date, local time: `YYYY-MM-DD` or `DD.MM.YYYY` |
| `--end-date` | — | Yes | Inclusive end date, local time (`YYYY-MM-DD` or `DD.MM.YYYY`); default: today end-of-day local time |
| `--allow-unfiltered-fallback` | Yes (opt-in) | Yes (opt-in) | If the server queue filter (`type=ranked` / `type=normal`) returns zero IDs, retry without that filter. **Disabled by default** in both scripts so empty filtered ranges do not download unrelated queues |
| `-o`, `--output` | Yes | Yes | Output base filename (without `.csv` / `.xlsx`) |
| `-c`, `--config`, `--params` | Yes | Yes | Path to a `key=value` parameters file; otherwise auto-discovers `params.txt` / `riot_params.txt` |
| `--non-interactive` | Yes | Yes | Never prompt; fail if required parameters are missing |
| `--help` / `-h` | Yes | Yes | Show usage and exit |

The unfiltered retry is **opt-in** in both modes. Queue filtering still applies client-side (`allowed_queue_ids`) after IDs are returned.

### Output files

Results are written to `exports/` as `.csv` and `.xlsx`. When `output` / `--output` is omitted, default names differ by mode:

| Mode | Default base name | Example in `exports/` |
| --- | --- | --- |
| Count (`main.py`) | `stats_<Name>_<Tag>_<YYYYMMDD_HHMMSS>` | `stats_Player_TAG_20261221_101500.csv` / `.xlsx` |
| Date range (`main_date_range.py`) | `stats_<Name>_<Tag>_<queue>_from_<YYYYMMDD>_<YYYYMMDD_HHMMSS>` | `stats_Player_TAG_ranked_from_20260827_20261221_101500.csv` / `.xlsx` |

- `<Name>` and `<Tag>` come from `riot_id` (`Player#TAG` → `Player` and `TAG`).
- The timestamp suffix is appended automatically for default untitled exports, and also when a custom `output` name already exists as `.csv` or `.xlsx`; otherwise a custom `output` name is used exactly as given.
- `.csv` and `.xlsx` extensions in a custom `output` value are stripped before resolving the final base name.
- Both exporters write the same **195-column** clean telemetry schema (193 per-match fields + 2 session/tilt columns), including lane pressure 0–15m, Challenges-based early tempo/mechanics, and death-cost/reset/macro metrics. No `cpi`, `score`, or `L/E/C/D/O` columns are written to `stats_*.csv`; CPI is calculated only in the dashboard and exported via CPI export.

### Backups, atomic writes and interruption

Both exporters share `match_core.exporter.process_matches(...)` and the same reliability rules:

- **Progress backups**: every **25 exported matches**, an atomic CSV backup is written to `backups/temp_backup_<final_filename>_<YYYYMMDD_HHMMSS>_<pid>.csv`; the backup is removed after a successful final export or when no rows were collected.
- **Atomic JSON/CSV writes**: JSON caches use temp file + `fsync` + `os.replace`; CSV export uses temp file + `os.replace`.
- **Interrupting with `Ctrl+C`** saves collected matches as `<name>_partial.csv/.xlsx` instead of losing them.
- **Remakes/short games**: early surrenders (`gameEndedInEarlySurrender`) and games shorter than `300` seconds are skipped during collection.
- **Excel failure** does not prevent the CSV from being saved.

## 4. Run the dashboard

```bash
python dashboard/app.py
# or module mode from the repository root:
python -m dashboard.app
```

`dashboard/app.py` inserts the repository root into `sys.path` before importing `match_core` and `dashboard.*`, so both launch styles and the Windows launchers work identically.

The dashboard reads every CSV in `exports/`, serves the UI at `http://127.0.0.1:8765` by default, and opens it in the browser unless `--no-browser` is passed.

Useful flags: `--port 8765`, `--no-browser`, `--tray` (tray icon, suitable for `pythonw`), `--hidden` (redirect output to `logs/dashboard.log`).

- Raw cache and PID file live in `.cache/`
- Logs go to `logs/`
- Stop from the dashboard header, the tray icon, or `dashboard\stop_dashboard.bat`

See the [Dashboard Guide](Dashboard-Guide) for everything the UI can do, including the `Main account (all CSVs)` dataset and `fetch_mode` fetch modal.

## 5. Windows launchers

The `.bat` and `.vbs` files are Windows-only convenience wrappers:

| File | Purpose |
| --- | --- |
| `run.bat` | Interactive CLI count export |
| `run_date_range.bat` | Date-range CLI export |
| `run_silent.vbs` | Silent run with completion/error dialogs |
| `dashboard\run_dashboard.bat` | Dashboard with a visible console |
| `dashboard\run_dashboard_hidden.bat` | Tray mode without a console window (`pythonw dashboard\app.py --tray`) |
| `dashboard\run_dashboard_hidden.vbs` | Hidden VBS wrapper around the hidden launcher |
| `dashboard\stop_dashboard.bat` | Stop the background dashboard via `.cache/dashboard.pid` |

On macOS and Linux, invoke `python main.py`, `python main_date_range.py`, and `python dashboard/app.py` directly.

## 6. Run tests

```bash
python -m pytest -q
node --check dashboard/static/app.js
```

See [Testing & CI](Testing-and-CI) for the full test matrix and Mermaid diagrams for the data pipeline in [Data Collection Diagrams](Data-Collection-Diagrams).
