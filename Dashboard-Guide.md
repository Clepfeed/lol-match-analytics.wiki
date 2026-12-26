# Dashboard Guide

The local dashboard is a modular Flask backend (`dashboard/app.py`, `store.py`, `cpi.py`, `jobs.py`) plus a Vanilla JS + Chart.js 4.4 frontend (`dashboard/static/`). It reads CSV files from `exports/` and opens at `http://127.0.0.1:8765` by default. `create_app(exports_dir=None, params_file=None)` supports isolated temporary directories for API tests.

![Dashboard overview](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/dashboard_overview.png)

## Datasets

The dataset selector can show three kinds of entries:

- **Individual CSV** — any CSV from `exports/` (excluding tiny files, `temp_backup.csv`, and `__merge_tmp` files).
- **All CSV (deduped)** (`__all__`) — combines every CSV and removes duplicate `match_id` rows, preferring the row with more non-null fields and then the newer source file.
- **Main account (all CSVs)** (`__main__`) — combines and deduplicates only exports belonging to the `riot_id` configured in `params.txt` (compared case-insensitively).

### Main account (all CSVs) — `__main__`

`dashboard/store.py` builds the main-account dataset automatically:

1. Reads `riot_id` from the active `params.txt` (for example `Tester#1234`).
2. Lists all valid CSVs in `exports/` and derives the account from each filename with `account_from_filename()`.
3. Supports:
   - current date-range names: `stats_<Name>_<Tag>_<queue>_from_<YYYYMMDD>[_<timestamp>].csv` for **all** queue tokens `solo`, `ranked`, `normal`, `both`, `all`;
   - legacy date-range names (with or without queue/end-date/time tokens);
   - count-mode names: `stats_<Name>_<Tag>_<YYYYMMDD_HHMMSS>.csv` (repeated trailing timestamps are stripped);
   - custom-named exports, which fall back to the `riot_id` from `params.txt` when the filename does not start with `stats_`.
4. Matches the parsed account against `params.txt` `riot_id` **case-insensitively** (including the tag).
5. Merges all matching files with `combine_frames()`: deduplicates by `match_id` (more non-null fields wins, then newer `source_mtime`), sorts by `game_start_timestamp` descending, and recomputes session metrics (`game_number_in_session`, `minutes_since_last_game`) chronologically across the merged history.

This lets a single `Main account (all CSVs)` dataset combine count-mode history with multiple date-range exports and queue modes, even when older exports have a slightly different filename convention.

## Profile and summary

- Winrate, total score, KDA, kill participation, CS/min, vision/min, and recent form.
- Responsive W/L form pills in the sidebar: the number of pills adapts to sidebar width (up to two rows) and updates when the window or panel is resized.
- Ranked card with rolling chart, average score, and streak.

## Telemetry overview

Below the main summary cards the dashboard renders three telemetry overview cards (computed from the current filtered selection):

- **Давление на линиях 0–15м** — lane balance, ally/enemy jungler and support presence on your lane, support roam, jungle lane pressure.
- **Ранний темп и механика (10м / Challenges)** — 10-minute lane/jungle CS, max CS/level lead, laning advantages, control-ward river/enemy-half coverage, skillshot dodge/land, effective heal/shield, saves, and AFK-teammate share.
- **Цена смертей, ресеты и макро** — dead time, opponent CS/gold gained during your deaths, 1400g hoarding, estimated recalls, first dragon/voidgrubs presence, enemy-half presence after 15m, average distance to nearest ally, and bounty totals.

The `?` button opens the **Как читать телеметрию** reference modal. Old CSVs without the new columns render `—` without errors.

## Charts

Performance charts switch between winrate, KDA, CS/min, damage, CPI, **Telemetry**, champions, and roles, with configurable rolling window and number of recent matches. The Telemetry tab has sub-tabs for lane balance, support roam, jungle pressure, dead time, ward river/enemy coverage, 1400g hoarding, enemy-half presence, distance to nearest ally, and recalls.

## Aggregated stats

Sortable tables for champions, roles, opponents, and queues. Clicking a row applies it as a filter. A separate **Champion stats** page opens from the champion header or the **All champions →** button, with period tabs, sorting, multi-select CSV export (games/wins/losses + stats), a **CSV** selector (**Всё вместе** = all columns including CPI, **Без CPI** = all columns except CPI and CPI pillars, **Только CPI + чемпион** = `Champion,CPI`), and an all-statistics toggle for numeric/boolean export columns.

Opening a champion shows the detailed view: summary cards, a winrate/KDA/CS trend chart, **Runes** (games, winrate, KDA, CS/M, pick rate per primary rune), **Summoner spells** (the same stats per spell pair with spell icons), **Opponents**, and recent matches. The tables follow the active period tab (all time, 7/30/90 days, patch, or custom dates).

Clicking any row in **Runes**, **Summoner spells**, or **Opponents** opens the same champion detail view filtered to matches matching that row. A filter bar displays the active selection with a reset button, and all summary cards, charts, and tables recompute for the filtered matches.

## Match history

- Filter by champion, role, queue, result, side, patch, lane opponent, game mode, date, and numeric metrics — including all new telemetry metrics (lane presence, Challenges, death cost/macro) and boolean filters for `had_afk_teammate`, `first_dragon_presence`, `first_voidgrubs_presence`.
- Quick **Скрыть 4v5 с АФК** checkbox hides matches where `had_afk_teammate == True`; matches with an AFK teammate also show a `[4v5 AFK]` badge.
- Operators: `=`, `!=`, `>`, `>=`, `<`, `<=`, `contains`, `not contains`.
- Multi-field sorting like a database table.
- Text search across champion, opponent, match ID, team compositions, queue, and patch.
- Date range filters and quick last-N selections.
- Filter panel field bindings use the correct `field` property, so editing existing filters works as expected.

## Match drill-down

Click any match to expand it:

![Match details with CPI breakdown](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/match_details_cpi.png)

The expanded view contains:

- match header with champion, queue, local date/time, session game number, duration, KDA, CS/min, KP, lane balance / dead time / ward coverage columns, items, opponent, and CPI ring;
- five-pillar CPI bars plus modifiers: weak-link penalty, team context, **Bounty / clutch impact** (`cpi_bounty_adj`), and DGR;
- **Давление на линиях 0–15м** — presence table for ally/enemy JG/SUP by TOP/MID/BOT, `my_lane_support_balance_15_pct`, `*_my_lane_presence_15_pct` (mirrors the corresponding lane presence for laners), event-based `*_my_lane_kp_15`, support roam and jungle pressure. Role-specific fields that are `None` for the current role show an inline hint (`только для SUPPORT`, `только для JUNGLE`, `только для лайнеров`) instead of a bare dash;
- **Ранний темп и Механика (10м / Challenges)** — 10m CS, max CS/level lead, laning advantages, control-ward coverage, skillshots, heal/shield, saves, steals, and AFK flag;
- **Цена смертей, Ресеты и Макро** — dead time, opponent CS/gold during deaths, 1400g hoarding, estimated recalls, first dragon/voidgrubs presence, enemy-half presence after 15m, ally distance, and cluster bounties;
- both team compositions with champion icons;
- final inventory note and items;
- CPI score card with every modifier;
- grouped metric cards defined in `DETAIL_GROUPS`: **CPI score**, **Combat**, **Economy**, **Vision**, **Objectives**, **Deaths & mistakes**, **Tempo & spikes**, **Lane & team**, **Lane pressure 0–15m**, **Early tempo & mechanics**, **Death cost, resets & macro**, **Runes & spells**, and **Session**.

### Clean "Other stats" grouping

All 195 export columns are accounted for in `dashboard/static/app.js` by either a labeled group in `DETAIL_GROUPS` or the explicit `DETAIL_HIDDEN_COLUMNS` list (mirrored by `match_core.schema.UI_DETAIL_HIDDEN_COLUMNS`). Raw inventory IDs `item0..item7`, team lineups `my_team` / `enemy_team`, and duplicate/service fields (`champion`, `win`, `duration_formatted`, `game_start_timestamp`, `queue_id`, `summoner_spell_1`, `summoner_spell_2`) are intentionally hidden from "Other stats" because they are already shown in the match header/inventory/compositions or are redundant. Remaining useful columns such as `cs_at_31`, `gold_at_31`, `level_at_31`, `reached_31m`, `gold_diff_at_15/31`, `cs_diff_at_15/31`, `level_diff_at_15/31`, `primary_rune`, and `summoner_spells` are placed in labeled groups with human-readable captions. `tests/test_ui_schema_sync.py` enforces this sync.

## Exports

- Download selected, filtered, or all matches as CSV/XLSX (regular downloads keep the clean export schema without CPI helper columns).
- Export a date range.
- **CPI export**: extended CSV (`match_id,cpi,L,E,C,D,O,weak_link_pen,team_ctx`), simple `match_id,cpi`, or TXT `match_id -- CPI`, followed by an explanation window with a copy button.
- Excel exports strip timezone info only for the output copy; CSV is written UTF-8 with BOM.

## Fetch from the dashboard

**Новая подкачка** opens a modal backed by `GET /api/settings` / `POST /api/settings`. The modal and `params.txt` support these fields:

| Field | Meaning |
| --- | --- |
| `api_key` | Riot API key (normalized on save; duplicated `RGAPI-` prefix collapsed) |
| `riot_id` | Riot ID in `Name#TAG` format |
| `fetch_mode` | Fetch mode: `count` or `date_range`; chosen with the mode tabs and stored in `params.txt` as `fetch_mode` (not `mode`, because CLI `mode` is a legacy queue alias) |
| `count` | Number of matches for count mode (positive integer; ignored in date-range mode) |
| `start_date` | Inclusive start date for date-range mode (`YYYY-MM-DD`) |
| `end_date` | Optional inclusive end date for date-range mode (`YYYY-MM-DD`; defaults to today end-of-day in the CLI) |
| `queue` | `solo`, `ranked`, `normal`, `both`, or `all` |
| `output` | Optional output base filename |

Modes:

- **By count** — latest N matches via `main.py`, spawned as `python main.py --config <params> --non-interactive`;
- **By date range** — all matches for `start_date`..`end_date` via `main_date_range.py`, spawned with `--start-date`, optional `--end-date`, and `--queue` in addition to `--config` and `--non-interactive`.

The dashboard does not pass `--allow-unfiltered-fallback`, so the CLI default (fallback disabled) applies. With "Save" enabled, settings are written to `params.txt` via `match_core.config.update_params_file`; with it disabled, a temporary config is written under `.cache/dashboard_jobs/<job_id>.txt`. Jobs run in a background thread through `dashboard/jobs.py` (`run_export_job`), progress is parsed from CLI logs and exposed by `/api/export/status/<job_id>`, and datasets reload automatically when the export finishes.

## Appearance

- Palettes: **Violet** (default), Blue, Emerald, Amber, Rose, and Custom color picker.
- Palette choice is saved in the browser.
- Metric colors are semantic: KDA uses a fixed red → green scale, CPI uses accent/green/gold/red, winrate/KP use a fixed red → gold → green scale, and wins/losses stay green/red regardless of palette.

## Visual walkthrough

### Charts

![CPI trend chart](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/charts_cpi.png)

*CPI chart with pillar sub-tabs: Score, Laning, Economy, Combat, Discipline, Objectives.*

![Telemetry chart](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/charts_telemetry.png)

*Telemetry chart with sub-tabs: Lane balance, SUP roam, JG pressure, Dead time, Ward river/enemy, Hoarding 1400g, Enemy half 15m+, Dist to ally 15m+, Recalls.*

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

![Match details telemetry blocks](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/match_details_telemetry.png)

*Expanded match: early tempo & mechanics (Challenges), death cost/resets/macro, bounties, teams, inventory, and grouped metric cards.*

![Match details lower metrics](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/match_details_metrics.png)

*Lower part of the expanded match: grouped metrics including tempo & spikes, lane & team context, runes & spells, session fields, and the "Other stats" block (without raw `item0..item7` or duplicate service fields).*

### Champion pages

![Champion stats list](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/champion_stats_list.png)

*Champion stats page: summary cards, period tabs, sortable champion list, multi-select with CSV export, and all-statistics toggle.*

![Champion detail](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/champion_stats_detail.png)

*Champion detail: trend chart, Runes and Summoner spells tables with winrate and pick rate, Opponents, and recent matches.*

![Champion detail filtered by spell combo](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/champion_stats_filtered.png)

*Filtered champion detail after clicking Barrier + Flash: stats, trend chart, and breakdown tables include only matches with that summoner spell pair.*

### CPI export

![CPI export modal](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/cpi_export_modal.png)

*CPI export configuration: scope, format, and dates.*

![CPI export explanation](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/cpi_export_explanation.png)

*Explanation modal after export with formula and per-match breakdown.*

### Fetch modal

![Fetch modal — count mode](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/fetch_modal_count.png)

*"New fetch" modal — by count mode (`fetch_mode=count`) with API key, Riot ID, count, queue, output and save-to-`params.txt` controls.*

![Fetch modal — date range mode](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/fetch_modal_date_range.png)

*"New fetch" modal — by date range mode (`fetch_mode=date_range`) with `start_date` / `end_date`; count is unused.*

### Palette

![Palette modal](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/palette_modal.png)

*Palette picker with built-in palettes and custom accent color.*

See the full [Screenshot Gallery](Screenshot-Gallery) and [Dashboard Flow Diagrams](Dashboard-Flow-Diagrams).
