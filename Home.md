# LoL Match Analytics Wiki

Welcome to the documentation for **LoL Match Analytics** — a local-first toolkit for collecting, enriching, and exploring League of Legends match history.

The project:

- fetches matches through the Riot API (`account-v1` + `match-v5`) with polite rate limiting and local caching;
- computes 140+ per-match metrics, including timeline snapshots, objective and bounty tracking;
- calculates a role-aware **CPI** (Composite Performance Index) score;
- exports CSV/XLSX reports safely and serves an interactive Flask + Chart.js dashboard;
- ships with 23 offline tests and a GitHub Actions CI workflow.

## Screenshots

![Dashboard overview](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/dashboard_overview.png)

*Dashboard overview: profile summary, performance charts, aggregated champion/role stats, and filters.*

![Match details with CPI breakdown](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/match_details_cpi.png)

*Match details: CPI breakdown with bounty/clutch impact, team compositions, inventory, and timeline-derived metrics.*

**17 screenshots covering the full UI are in the [Screenshot Gallery](Screenshot-Gallery).**

## Wiki pages

| Page | What is inside |
| --- | --- |
| [Getting Started](Getting-Started) | Installation, `params.txt`, CLI usage, exports, Windows launchers |
| [Dashboard Guide](Dashboard-Guide) | Datasets, charts, filters, exports, match drill-downs, palettes, fetch modal |
| [Screenshot Gallery](Screenshot-Gallery) | Every dashboard screen with captions: charts, filters, sorting, champions, CPI export, fetch, palette |
| [CPI & Metrics](CPI-and-Metrics) | CPI formula, role weights, pillars, metric groups |
| [Patch Notes](Patch-Notes) | Initial CPI and all scoring/analytics patches |
| [Architecture](Architecture) | Data flow, caching, atomic writes, backups, rate limiting |
| [Testing & CI](Testing-and-CI) | Test suite coverage and GitHub Actions workflow |

## Process diagrams

Dedicated pages with Mermaid flowcharts and sequence diagrams:

| Page | Diagrams |
| --- | --- |
| [Data Collection Diagrams](Data-Collection-Diagrams) | CLI config resolution, account cache/region lookup, queue fallback, per-match timeline pipeline, rate limiter/retries, export & interruption handling |
| [CPI Pipeline Diagrams](CPI-Pipeline-Diagrams) | CSV → CPI enrichment, per-match CPI algorithm, Laning/Economy/Combat/Objectives pillars, CPI export explanation flow |
| [Dashboard Flow Diagrams](Dashboard-Flow-Diagrams) | Component overview, page load/render, filtering/sorting, match drill-down, CPI export, dashboard-initiated fetch, shutdown |

## Repository

- Source code: [Clepfeed/lol-match-analytics](https://github.com/Clepfeed/lol-match-analytics)
- Main README: [README.md](https://github.com/Clepfeed/lol-match-analytics#readme)
