# Dashboard Guide

The local dashboard is a Flask backend (`dashboard/app.py`) plus a Vanilla JS + Chart.js 4.4 frontend (`dashboard/static/`). It reads CSV files from `exports/` and opens at `http://127.0.0.1:8765` by default.

![Dashboard overview](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/dashboard_overview.png)

## Datasets

- Choose an individual CSV in `exports/`.
- Or use **All CSV (deduped)** — combines every CSV and removes duplicate `match_id` rows.

## Profile and summary

- Winrate, total score, KDA, kill participation, CS/min, vision/min, and recent form.
- Responsive W/L form pills in the sidebar: the number of pills adapts to sidebar width (up to two rows) and updates when the window or panel is resized.
- Ranked card with rolling chart, average score, and streak.

## Charts

Performance charts switch between winrate, KDA, CS/min, damage, CPI, champions, and roles, with configurable rolling window and number of recent matches.

## Aggregated stats

Sortable tables for champions, roles, opponents, and queues. Clicking a row applies it as a filter. A separate **Champion stats** page opens from the champion header or the **All champions →** button.

## Match history

- Filter by champion, role, queue, result, patch, date, and numeric metrics.
- Operators: `=`, `!=`, `>`, `>=`, `<`, `<=`, `contains`, `not contains`.
- Multi-field sorting like a database table.
- Text search across champion, opponent, and match ID.
- Date range filters and quick last-N selections.
- Filter panel field bindings use the correct `field` property, so editing existing filters works as expected.

## Match drill-down

Click any match to expand it:

![Match details with CPI breakdown](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/match_details_cpi.png)

The expanded view contains:

- match header with champion, queue, duration, KDA, CS/min, KP, items, opponent, and CPI ring;
- five-pillar CPI bars plus modifiers: weak-link penalty, team context, **Bounty / clutch impact** (`cpi_bounty_adj`), and DGR;
- both team compositions with champion icons;
- final inventory note and items;
- CPI score card with every modifier;
- grouped metric cards: combat, economy, vision, objectives, deaths & mistakes, tempo & spikes, lane & team, and session context.

## Exports

- Download selected, filtered, or all matches as CSV/XLSX with CPI columns.
- Export a date range.
- **CPI export**: extended CSV (`match_id,cpi,L,E,C,D,O,weak_link_pen,team_ctx`), simple `match_id,cpi`, or TXT `match_id -- CPI`, followed by an explanation window with a copy button.

## Fetch from the dashboard

**Новая подкачка** opens a modal for `api_key`, `riot_id`, `count`, `queue`, `output` and saves them to `params.txt`.

Two modes are supported:

- **By count** — latest N matches via `main.py`;
- **By date range** — all matches for `start_date`..`end_date` via `main_date_range.py`.

The mode is stored in `params.txt` as `fetch_mode` (`count` / `date_range`). Progress is shown in the dashboard and datasets reload automatically when the export finishes.

## Appearance

- Palettes: **Violet** (default), Blue, Emerald, Amber, Rose, and Custom color picker.
- Palette choice is saved in the browser.
- Metric colors are semantic: KDA uses a fixed red → green scale, CPI uses accent/green/gold/red, winrate/KP use a fixed red → gold → green scale, and wins/losses stay green/red regardless of palette.

## Visual walkthrough

### Charts

![CPI trend chart](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/charts_cpi.png)

*CPI chart with pillar sub-tabs: Score, Laning, Economy, Combat, Discipline, Objectives.*

![Roles chart](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/charts_roles.png)

*Games and winrate by role.*

### Filtering & sorting

![Filters panel](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/filters_panel.png)

*Multiple filter conditions: Champion = Xayah, Result = Win, CPI score ≥ 60.*

![Filtered results](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/filtered_results.png)

*Filtered match list with summary cards recalculated for the active selection.*

![Sort panel](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/sort_panel.png)

*Multi-field sort priority: damage to champions ↓, KDA ↓, date ↓.*

![Sorted results](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/sorted_results.png)

*Match list sorted by the configured multi-level sort.*

### Match drill-down

![Match details lower metrics](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/match_details_metrics.png)

*Lower part of the expanded match: tempo & spikes, lane & team context, session fields, and the "Other stats" table with raw values.*

### Champion pages

![Champion stats list](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/champion_stats_list.png)

*Champion stats page: summary cards, period tabs, sortable champion list.*

![Champion detail](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/champion_stats_detail.png)

*Champion detail: trend chart, matchups table, and recent matches.*

### CPI export

![CPI export modal](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/cpi_export_modal.png)

*CPI export configuration: scope, format, and dates.*

![CPI export explanation](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/cpi_export_explanation.png)

*Explanation modal after export with formula and per-match breakdown.*

### Fetch modal

![Fetch modal — count mode](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/fetch_modal_count.png)

*"New fetch" modal — by count mode.*

![Fetch modal — date range mode](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/fetch_modal_date_range.png)

*"New fetch" modal — by date range mode.*

### Palette

![Palette modal](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/palette_modal.png)

*Palette picker with built-in palettes and custom accent color.*

See the full [Screenshot Gallery](Screenshot-Gallery) and [Dashboard Flow Diagrams](Dashboard-Flow-Diagrams).
