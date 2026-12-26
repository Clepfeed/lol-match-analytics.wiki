# Screenshot Gallery

All screenshots are captured from the running dashboard using real exported match data. Use the dataset selector to switch between an individual CSV, **All CSV (deduped)** (`__all__`), and **Main account (all CSVs)** (`__main__`), which merges every export of the `riot_id` in `params.txt` across queues and filename formats and recomputes session game numbers chronologically.

Return to [Home](Home) · [Getting Started](Getting-Started) · [Dashboard Guide](Dashboard-Guide)

## Dashboard overview & charts

![Dashboard overview](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/dashboard_overview.png)

*Dashboard overview: profile summary, telemetry overview cards (lane pressure, early tempo/mechanics, death cost/macro), telemetry chart, aggregated champion/role stats, dataset selector (including Main account), and the **Скрыть 4v5 с АФК** filter.*

![CPI trend chart](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/charts_cpi.png)

*Performance charts switched to CPI: Score, Laning, Economy, Combat, Discipline, and Objectives trend tabs.*

![Telemetry chart](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/charts_telemetry.png)

*Performance charts switched to Telemetry: Lane balance, SUP roam, JG pressure, Dead time, Ward river/enemy, Hoarding 1400g, Enemy half 15m+, Dist to ally 15m+, and Recalls.*

![Roles chart](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/charts_roles.png)

*Categorical chart: games and winrate by role.*

## Match drill-down & CPI details

![Match details](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/match_details_cpi.png)

*Expanded match: CPI pillar bars, bounty/clutch modifier, lane pressure 0–15m (support/jungler presence, my-lane balance and event KP), early tempo & mechanics, death cost/resets/macro, teams, inventory, and core metric cards.*

![Match details telemetry blocks](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/match_details_telemetry.png)

*Expanded match (continued): early tempo & mechanics (Challenges), death cost/resets/macro, bounties, teams, inventory, and grouped metric cards.*

![Match details lower metrics](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/match_details_metrics.png)

*Expanded match (continued): grouped metric cards (tempo & spikes, lane & team, runes & spells, session) and "Other stats". Raw `item0..item7`, team lineups, and duplicate/service fields are intentionally hidden from "Other stats" and shown in the header/inventory/team blocks.*

![CPI explanation modal](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/cpi_info_modal.png)

*"How CPI is calculated" reference modal: five pillars, role weights, and current scoring rules.*

## Filtering & sorting

![Filters panel](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/filters_panel.png)

*Query panel and toolbar with the **Скрыть 4v5 с АФК** checkbox, telemetry columns in match rows, and filter conditions.*

![Filtered results](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/filtered_results.png)

*Applied filters: 3 conditions active, 24 winning Xayah games with CPI ≥ 60, updated summary cards.*

![Sort panel](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/sort_panel.png)

*Multi-field sorting: damage to champions ↓, KDA ↓, date ↓.*

![Sorted results](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/sorted_results.png)

*Match history sorted in database-like priority order.*

## Champion analytics

![Champion stats list](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/champion_stats_list.png)

*Full Champion stats page: summary cards, period tabs, sortable champion list, multi-select with CSV export, and all-statistics toggle.*

![Champion stats detail](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/champion_stats_detail.png)

*Champion detail page: stats cards, winrate/KDA/CS trend chart, **Runes** and **Summoner spells** tables (games, winrate, KDA, CS/M, pick rate), **Opponents**, and recent matches.*

![Champion detail filtered by spell combo](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/champion_stats_filtered.png)

*Clicking a table row (for example Barrier + Flash) opens the same champion detail view filtered to only those matches. A filter bar shows the active selection with a reset button, and every card, chart, and table recalculates for that selection.*

## CPI export

![CPI export modal](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/cpi_export_modal.png)

*CPI export dialog: scope (selected / dates / all matches), format (extended CSV / CSV / TXT), and optional date range.*

![CPI export explanation](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/cpi_export_explanation.png)

*After export: generated CPI explanation with formula, pillar weights, and per-match breakdown, ready to copy.*

## Fetch from the dashboard

![Fetch modal count](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/fetch_modal_count.png)

*"New fetch" modal — by count mode (`fetch_mode=count`): API key, Riot ID, count, queue, output filename, and save-to-`params.txt` option.*

![Fetch modal date range](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/fetch_modal_date_range.png)

*"New fetch" modal — by date range mode (`fetch_mode=date_range`): start/end dates, queue, output, and all matches in the period saved to `params.txt`.*

## Appearance

![Palette modal](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/palette_modal.png)

*Palette picker: Violet, Blue, Emerald, Amber, Rose, and Custom accent color.*

## Process diagrams

- [Data Collection Diagrams](Data-Collection-Diagrams)
- [CPI Pipeline Diagrams](CPI-Pipeline-Diagrams)
- [Dashboard Flow Diagrams](Dashboard-Flow-Diagrams)
