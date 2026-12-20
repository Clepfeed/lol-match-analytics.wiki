# Architecture & Data Flow

Detailed Mermaid diagrams live on dedicated pages: **[Data Collection Diagrams](Data-Collection-Diagrams)**, **[CPI Pipeline Diagrams](CPI-Pipeline-Diagrams)**, and **[Dashboard Flow Diagrams](Dashboard-Flow-Diagrams)**.

```text
Riot API (account-v1, match-v5)
        |
        v
Account Cache (.cache/accounts.json, 24h TTL)
        |
        v
Rate Limiter & Cache  <---- Data Dragon assets (.cache/ddragon, 24h version TTL)
(1s / 120s windows)
        |
        v
Raw Match + Timeline JSON (.cache/matches, .cache/timelines)
        |
        v
Timeline / Metrics / CPI Pipeline (main.py, main_date_range.py)
        |
        v
CSV / XLSX exports (exports/, backups/)
        |
        v
Flask Dashboard + Chart.js (dashboard/app.py, dashboard/static/)
```

## Exporter components

`main_date_range.py` is organized into testable units:

- `build_argument_parser`, `load_config_params`, `resolve_queue_mode`, `resolve_region_override`, `resolve_date_range`;
- `resolve_account_identity` — resolves `puuid` + region with 24h cache;
- `RiotRateLimiter` / `RiotApiClient` — sliding-window limiter, retries, Data Dragon loading;
- `FrameLookup` — binary-search timeline frame lookup by timestamp;
- `parse_timeline_extended` — timeline events, snapshots, deaths, bounties, objectives;
- `build_match_row` — flattens match + timeline payloads into one export row;
- `save_match_export` — tilt metrics, CSV/XLSX export.

## Caching and reliability

- **Account cache**: `.cache/accounts.json`, atomic writes, 24h TTL; region overrides update the cached region.
- **JSON cache**: match, timeline, and Data Dragon files are written via temp file + `os.replace`.
- **Data Dragon versions**: refreshed once per 24h; stale local cache is used as fallback if the network fails.
- **Rate limiting**: 18 requests per 1s and 94 requests per 120s, with `429 Retry-After` support and network/server retries with backoff.
- **Backups**: `backups/temp_backup_<filename>_<timestamp>_<pid>.csv` every 25 exported matches, removed after a successful export.
- **Interrupted runs**: `Ctrl+C` saves collected rows as `<name>_partial.csv/.xlsx`.

## Queue fallback behavior

If the queue-filtered match-ID request returns nothing for a date range, the exporter does not automatically fall back to an unfiltered query. Pass `--allow-unfiltered-fallback` to opt in; this prevents downloading and discarding unrelated queues.

## Dashboard backend

`dashboard/app.py` loads CSVs from `exports/`, computes CPI columns (`attach_cpi_columns`), exposes dataset/data/export/CPI-export/settings/fetch APIs, and serves the static frontend. The frontend is a single-page Vanilla JS app using Chart.js 4.4.

## Repository layout

```text
lol-match-analytics/
├── main.py
├── main_date_range.py
├── params.example.txt
├── requirements.txt
├── LICENSE
├── README.md
├── run.bat / run_date_range.bat / run_silent.vbs
├── .github/workflows/tests.yml
├── dashboard/
│   ├── app.py
│   ├── run_dashboard*.bat / .vbs
│   ├── stop_dashboard.bat
│   └── static/
│       ├── index.html
│       ├── app.js
│       ├── styles.css
│       ├── xayah.ico
│       └── vendor/chart.umd.min.js
├── tests/
│   ├── conftest.py
│   ├── test_config.py
│   ├── test_timeline.py
│   ├── test_cpi.py
│   └── test_date_range.py
└── docs/images/
```
