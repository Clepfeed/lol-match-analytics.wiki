# Screenshot Gallery

All screenshots are captured from the running dashboard using real exported match data and the **CPI v2.0** build.

Return to [Home](Home) · [Getting Started](Getting-Started) · [Dashboard Guide](Dashboard-Guide)

## Dashboard overview & charts

![Dashboard overview](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/dashboard_overview.png)

*Dashboard overview: profile summary, performance charts, aggregated champion/role stats, and match toolbar.*

![CPI trend chart](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/charts_cpi.png)

*Performance charts switched to CPI: Score, Laning, Economy, Combat, Discipline, and Objectives trend tabs.*

![Roles chart](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/charts_roles.png)

*Categorical chart: games and winrate by role.*

## Match drill-down & CPI details

![Match details](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/match_details_cpi.png)

*Expanded match: CPI v2.0 pillar bars, bounty/clutch modifier, teams, inventory, and core metric cards.*

![Match details lower metrics](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/match_details_metrics.png)

*Expanded match (continued): tempo & spikes, lane & team context, session fields, and the full "Other stats" table with all raw metrics.*

![CPI explanation modal](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/cpi_info_modal.png)

*"How CPI is calculated" reference modal: five pillars, role weights, and v2.0 rules.*

## Filtering & sorting

![Filters panel](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/filters_panel.png)

*Query panel with multiple conditions: Champion = Xayah, Result = Win, CPI score ≥ 60.*

![Filtered results](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/filtered_results.png)

*Applied filters: 3 conditions active, 22 winning Xayah games with CPI ≥ 60, updated summary cards.*

![Sort panel](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/sort_panel.png)

*Multi-field sorting: damage to champions ↓, KDA ↓, date ↓.*

![Sorted results](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/sorted_results.png)

*Match history sorted in database-like priority order.*

## Champion analytics

![Champion stats list](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/champion_stats_list.png)

*Full Champion stats page: summary cards, period tabs, sortable champion list, and all-statistics toggle.*

![Champion stats detail](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/champion_stats_detail.png)

*Champion detail page: stats cards, winrate/KDA/CS trend chart, matchup table, and recent matches.*

## CPI export

![CPI export modal](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/cpi_export_modal.png)

*CPI export dialog: scope (selected / dates / all matches), format (extended CSV / CSV / TXT), and optional date range.*

![CPI export explanation](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/cpi_export_explanation.png)

*After export: generated CPI v2.0 explanation with formula, pillar weights, and per-match breakdown, ready to copy.*

## Fetch from the dashboard

![Fetch modal count](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/fetch_modal_count.png)

*"New fetch" modal — by count mode (`main.py` logic): API key, Riot ID, count, queue, output filename.*

![Fetch modal date range](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/fetch_modal_date_range.png)

*"New fetch" modal — by date range mode (`main_date_range.py` logic): start/end dates, all matches in period, saved to `params.txt`.*

## Appearance

![Palette modal](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/palette_modal.png)

*Palette picker: Violet, Blue, Emerald, Amber, Rose, and Custom accent color.*

## Process diagrams

- [Data Collection Diagrams](Data-Collection-Diagrams)
- [CPI Pipeline Diagrams](CPI-Pipeline-Diagrams)
- [Dashboard Flow Diagrams](Dashboard-Flow-Diagrams)
