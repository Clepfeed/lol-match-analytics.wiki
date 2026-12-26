# LoL Match Analytics Wiki

Welcome to the documentation for **LoL Match Analytics** — a local-first toolkit for collecting, enriching, and exploring League of Legends match history.

The project:

- fetches matches through the Riot API (`account-v1` + `match-v5`) with polite rate limiting and local disk caching;
- shares one testable core in `match_core/` (`schema.py`, `config.py`, `riot_api.py`, `timeline.py`, `exporter.py`);
- computes a unified **195-column** export schema: 193 per-match fields plus 2 session/tilt columns (`minutes_since_last_game`, `game_number_in_session`), including new lane-pressure 0–15m, Challenges-based early tempo/mechanics, and death-cost/reset/macro telemetry (clean telemetry only — no CPI/score columns in CSV);
- calculates a role-aware **CPI** (Composite Performance Index) in `dashboard/cpi.py`;
- exports CSV/XLSX reports atomically, with backups every 25 matches in `backups/`, opt-in `--allow-unfiltered-fallback`, and `_partial` exports on `Ctrl+C`;
- serves a modular Flask + Chart.js dashboard (`dashboard/cpi.py`, `store.py`, `jobs.py`, `app.py`) with `Main account (all CSVs)` merging, telemetry overview cards, telemetry charts, a **Скрыть 4v5 с АФК** filter, and new match-detail telemetry blocks;
- ships with **69 offline tests (+40 subtests)** and a GitHub Actions CI workflow that runs `pytest` on Python 3.11/3.12 and checks the JS syntax with `node --check dashboard/static/app.js`.

## At a glance

| Area | Current state |
| --- | --- |
| Export schema | **195 columns** = 193 match fields + 2 session/tilt columns, defined in `match_core/schema.py` |
| Exporters | Thin `main.py` (count mode) and `main_date_range.py` (date-range mode) over shared `match_core/exporter.py` |
| Dashboard | Flask app factory in `dashboard/app.py` + `store.py`, `cpi.py`, `jobs.py`, Vanilla JS + Chart.js 4.4 |
| Tests | **69 passed, 40 subtests passed** via `python -m pytest -q` |
| CI | GitHub Actions, Ubuntu, Python 3.11/3.12, `node --check dashboard/static/app.js`, `python -m pytest -q` |
| Local data | `exports/`, `backups/`, `.cache/` (accounts, matches, timelines, Data Dragon), `logs/` |

## Screenshots

![Dashboard overview](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/dashboard_overview.png)

*Dashboard overview: profile summary, telemetry overview cards (lane pressure, early tempo/mechanics, death cost/macro), telemetry chart, aggregated stats, and the **Скрыть 4v5 с АФК** filter.*

![Match details with CPI breakdown](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/match_details_cpi.png)

*Match details: CPI breakdown, lane pressure 0–15m (support/jungler presence, my-lane balance and event KP), early tempo & mechanics, death cost/resets/macro, team compositions, inventory, and grouped timeline-derived metrics.*

**20 screenshots covering the full UI are in the [Screenshot Gallery](Screenshot-Gallery).**

## Wiki pages

| Page | What is inside |
| --- | --- |
| [Getting Started](Getting-Started) | Installation, `params.txt`, shared configuration priority, CLI flags for both scripts, output filenames, backups, Windows launchers |
| [Dashboard Guide](Dashboard-Guide) | Datasets (`__all__` and `__main__`), charts, filters, exports, match drill-downs, palettes, fetch modal (`fetch_mode`) |
| [Screenshot Gallery](Screenshot-Gallery) | Every dashboard screen with captions: charts, filters, sorting, champions, CPI export, fetch, palette |
| [CPI & Metrics](CPI-and-Metrics) | CPI formulas against `dashboard/cpi.py`, role weights, pillars, 195-column metric set (including new telemetry groups), developer checklist |
| [Patch Notes](Patch-Notes) | Initial CPI, scoring/analytics patches, schema unification, architecture refactor, and telemetry expansion notes |
| [Architecture](Architecture) | `match_core/` + `dashboard/` layout, Single Source of Truth, caches/TTLs, rate limiting, atomic writes, backups |
| [Testing & CI](Testing-and-CI) | All 10 test modules, 195-column contract tests, telemetry tests, UI schema sync tests, Flask API tests, GitHub Actions workflow |

## Process diagrams

Dedicated pages with Mermaid flowcharts and sequence diagrams:

| Page | Diagrams |
| --- | --- |
| [Data Collection Diagrams](Data-Collection-Diagrams) | Shared CLI config resolution, account cache/region lookup, opt-in queue fallback, `match_core` per-match pipeline, rate limiter/retries, backups & interruption handling |
| [CPI Pipeline Diagrams](CPI-Pipeline-Diagrams) | CSV → normalization → CPI enrichment, per-match CPI algorithm, Laning/Economy/Combat/Discipline/Objectives pillars, CPI export explanation flow |
| [Dashboard Flow Diagrams](Dashboard-Flow-Diagrams) | Module overview, dataset selection including `Main account (all CSVs)`, page load/render, filtering/sorting, match drill-down, CPI export, `fetch_mode` fetch flow, shutdown |

## Repository

- Source code: [Clepfeed/lol-match-analytics](https://github.com/Clepfeed/lol-match-analytics)
- Main README: [README.md](https://github.com/Clepfeed/lol-match-analytics#readme)

## License & Riot Games notice

The original source code of this project is licensed under [GNU AGPL-3.0](https://github.com/Clepfeed/lol-match-analytics/blob/main/LICENSE) (`AGPL-3.0-only`). The license applies solely to this project's own code; all League of Legends assets, names, icons, trademarks, and data belong to Riot Games, Inc. and are governed by Riot Games' Legal Jibber Jabber policy and API Terms. Any derivative work using Riot Games data or assets must also comply with Riot Games' rules.

LoL Match Analytics was created under Riot Games' "Legal Jibber Jabber" policy using assets owned by Riot Games. Riot Games does not endorse or sponsor this project.
