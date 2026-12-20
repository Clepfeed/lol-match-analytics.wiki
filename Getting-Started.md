# Getting Started

## Prerequisites

- **Python 3.11+**
- A **Riot API key** from the [Riot Developer Portal](https://developer.riotgames.com/). Development keys expire every 24 hours.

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

`params.txt` is ignored by Git and must never be committed. Configuration can also be passed with `--config <file>` or environment variables such as `RIOT_API_KEY`.

Priority order: **CLI arguments → config file → environment variables → interactive prompts**.

### Queue modes

| Value | Queues included |
| --- | --- |
| `solo` | Ranked Solo/Duo (420) |
| `ranked` | Ranked Solo/Duo + Flex (420, 440) |
| `normal` | Normal Draft/Blind/Quickplay (400, 430, 490) |
| `both` | All Summoner's Rift queues |
| `all` | No queue filter |

For `main_date_range.py`, queue priority is: `--queue` → `queue` from `params.txt` → `ranked`.

### Account cache and region

Resolved `puuid` + match-region pairs are cached for 24 hours in `.cache/accounts.json`. Set `region=` or pass `--region` to skip region auto-detection. Allowed match clusters: `europe`, `americas`, `asia`, `sea`.

## 3. Run the CLI

Collect the latest N matches:

```bash
python main.py --config params.txt
```

Collect all matches in a date range (inclusive, local dates):

```bash
python main_date_range.py --config params.txt --start-date 2026-08-27 --end-date 2026-12-15 --queue ranked
```

Useful options:

| Option | Description |
| --- | --- |
| `--count` / `-n` | Optional safety limit |
| `--queue` / `-q` | `solo`, `ranked`, `normal`, `both`, `all` |
| `--region` | `europe`, `americas`, `asia`, `sea` |
| `--output` / `-o` | Output filename |
| `--config` / `-c` | Path to a `key=value` parameters file |
| `--non-interactive` | Never prompt; fail if required parameters are missing |
| `--allow-unfiltered-fallback` | Retry without the server queue filter if it returns nothing |

The unfiltered retry is **opt-in** so an empty queue-filtered range does not download unrelated queues.

### Output files

Results are written to `exports/` as `.csv` and `.xlsx`. If `output` is not set, the filename includes the account, queue mode, and start date:

```text
exports/stats_Player_TAG_ranked_from_20260827_20261221_101500.csv
exports/stats_Player_TAG_ranked_from_20260827_20261221_101500.xlsx
```

Reliability details:

- JSON caches and CSV exports are written atomically (temp file + replace);
- progress backups are saved every 25 matches to `backups/`;
- interrupting with `Ctrl+C` saves collected matches as a `_partial` export instead of losing them;
- an Excel write failure does not prevent the CSV from being saved.

## 4. Run the dashboard

```bash
python dashboard/app.py
```

The dashboard reads every CSV in `exports/`, serves the UI at `http://127.0.0.1:8765` by default, and opens it in the browser.

Useful flags: `--port 8765`, `--no-browser`, `--tray`.

- Raw cache and PID file live in `.cache/`
- Logs go to `logs/`
- Stop from the dashboard header, the tray icon, or `dashboard\stop_dashboard.bat`

See the [Dashboard Guide](Dashboard-Guide) for everything the UI can do.

## 5. Windows launchers

The `.bat` and `.vbs` files are Windows-only convenience wrappers:

| File | Purpose |
| --- | --- |
| `run.bat` | Interactive CLI export |
| `run_date_range.bat` | Date-range CLI export |
| `run_silent.vbs` | Silent run with completion/error dialogs |
| `dashboard\run_dashboard.bat` | Dashboard with a visible console |
| `dashboard\run_dashboard_hidden.bat` | Tray mode without a console window |
| `dashboard\stop_dashboard.bat` | Stop the background dashboard via `.cache/dashboard.pid` |

On macOS and Linux, invoke `python main.py`, `python main_date_range.py`, and `python dashboard/app.py` directly.
