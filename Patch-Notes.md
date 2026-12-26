# Patch Notes

This page records changes to the analytics, scoring logic, export schema, and architecture. For the current scoring rules, see [CPI & Metrics](CPI-and-Metrics).

Back to [Home](Home) · [Architecture](Architecture) · [Testing & CI](Testing-and-CI)

## Champion CSV export variants

- In **All champions** (including **Все статистики** / all-statistics mode) the download bar now has a **CSV** selector applied to **Скачать выбранные / отфильтрованные / все CSV**: **Всё вместе** (full table including CPI and all extra stats), **Без CPI** (all columns except CPI and CPI pillar columns), or **Только CPI + чемпион** (`Champion,CPI`).
- Reduced exports add `_no_cpi` / `_cpi_only` to the downloaded filename. Added `tests/test_champion_csv_export.py` for the three variants; `app.js` cache-buster bumped to `v=43`.

## My-lane presence alignment (EUW1_8087172583)

- For laners (`TOP`, `MID`, `BOTTOM`), `ally_jg_my_lane_presence_15_pct`, `enemy_jg_my_lane_presence_15_pct`, `ally_sup_my_lane_presence_15_pct`, and `enemy_sup_my_lane_presence_15_pct` now mirror the corresponding frame-based `*_top/mid/bot_presence_15_pct` exactly (same logic and denominator) instead of using event-based kill shares.
- `my_lane_support_balance_15_pct` is recomputed from those aligned values. On Xayah `EUW1_8087172583` (`BOTTOM`): ally JG `15.38`, enemy JG `38.46`, ally SUP `92.31`, enemy SUP `84.62`, balance `(15.38 + 92.31) − (38.46 + 84.62) = -15.39` (was `-53.85`).
- `*_my_lane_kp_15` remains the event-based kill/assist count on the player's lane up to 15:00.
- Confirmed in `.cache/matches/EUW1_8088001971.json`: Nautilus (`visionWardsBoughtInGame = 17`, `controlWardsPlaced = 7`) has no `controlWardTimeCoverageInRiverOrEnemyHalf` key in `challenges` (Riot omits zero values), so the `0.0` default is correct.
- Added a subtest asserting strict equality of `*_my_lane_presence_15_pct` with `*_{top,mid,bot}_presence_15_pct` for `TOP`/`MID`/`BOTTOM`; suite: **69 passed, 40 subtests passed**. Refreshed affected screenshots and regenerated CSV from cache.

## Telemetry audit fixes (EUW1_8088001971)

- Fixed `sup_roam_presence_15_pct` / `sup_mid_top_presence_15_pct`: both now use the same available-frames 2–14m denominator as `ally_sup_*` presence; `sup_mid_top` uses the same corridor-or-proximity logic as `ally_sup_mid + ally_sup_top`, and `sup_roam` no longer counts river-bush frames near the ADC as roams (EUW1_8088001971: roam `33.33% → 15.38%`, mid+top `0% → 7.69%`).
- Fixed `opp_cs_during_my_deaths` / `opp_gold_during_my_deaths`: respawn timers are estimated by champion level and scaled to `totalTimeSpentDead`; opponent growth is weighted by exact death-interval overlap with each minute frame (merged overlaps, max 100% per minute). EUW1_8088001971: `opp_gold_during_my_deaths` `5048 → 2253.3`, `opp_cs_during_my_deaths` `5 → 2.0`.
- Challenges: when the `challenges` dict exists but Riot omits zero-valued keys, missing fields default to `False`/`0`/`0.0` (`had_afk_teammate = False`, `control_ward_river_enemy_half_pct = 0.0`, `kills_on_laners_early_jg = 0`). `controlWardTimeCoverageInRiverOrEnemyHalf` is confirmed as a `0..1` fraction and converted with `round(val × 100, 2)`.
- Rounded float challenge metrics: `effective_heal_and_shielding` to 1 decimal (`1712.019… → 1712.0`), `vision_score_adv_lane_opp` to 3 decimals (`0.113962… → 0.114`).
- UI: role-specific empty fields now show inline hints (`только для SUPPORT` / `только для JUNGLE` / `только для лайнеров`); refreshed screenshots and regenerated CSV from cache. Tests: **68 passed, 37 subtests passed**.

## Telemetry expansion: lane pressure, Challenges, death cost & macro

- Expanded the unified export schema from 141 to **195 columns** (193 per-match + 2 session/tilt) with **54 new telemetry columns**; exporters still write clean telemetry only — no `cpi`, `score`, or `L/E/C/D/O` columns in `stats_*.csv`.
- Added Summoner's Rift zone classification (`classify_sr_zone`) and **lane pressure 0–15m** metrics: ally/enemy jungler and support presence by TOP/MID/BOT over frames 2–14m (lane corridor or ≤2500 units from the team's laner), event-based lane KP from `CHAMPION_KILL` positions up to 15:00, `my_lane_support_balance_15_pct`, support roam and jungle lane pressure. Non-SR queues set positional/lane metrics to `None`.
- Added **Challenges** metrics extracted safely from `participant["challenges"]` (10m lane/jungle CS, max CS/level lead, laning advantages, effective heal/shield, saves, control-ward river/enemy-half coverage normalized from `0..1` to `0..100%`, skillshots, outnumbered kills, early lane kills, epic steals, `had_afk_teammate`).
- Added **death cost, resets & macro** metrics: `dead_time_seconds`/`dead_time_pct`, `opp_cs_during_my_deaths`/`opp_gold_during_my_deaths` (deduplicated minute intervals), `hoarding_1400g_minutes_pct`, `recalls_estimated_count`, `first_dragon_presence`/`first_voidgrubs_presence`, `enemy_half_presence_after_15_pct`, `avg_dist_to_nearest_ally_after_15`.
- Dashboard: added telemetry overview cards, a **Telemetry** chart tab with 9 sub-metrics, new match-row columns (Lane 0-15 / Dead % / Ward %), the **Скрыть 4v5 с АФК** filter and `[4v5 AFK]` badge, three new match-detail blocks (lane pressure, early tempo/mechanics, death cost/resets/macro), and a **Как читать телеметрию** reference modal. CPI formula was intentionally left unchanged; old CSVs without new columns still load with `—`.
- Added `tests/test_telemetry.py` (SR zones, lane presence, event KP, Challenges, timeline process metrics, no-CPI CSV output, dashboard new/old CSV compatibility) and refreshed UI screenshots (`dashboard_overview.png`, `match_details_cpi.png`, `match_details_telemetry.png`, `match_details_metrics.png`, `charts_telemetry.png`, `filters_panel.png`). Verified suite: **63 passed, 37 subtests passed**.

## Dashboard polish: session context, exports and chart labels (`dc4f74f`, `023cdc3`)

- Match cards now show the local match date before the time and a `game N in session` tag; session metrics are recomputed chronologically across merged `Main account (all CSVs)` exports.
- Data Dragon metadata refreshes automatically when the cached `versions.json` changes; regular dashboard CSV/XLSX downloads no longer include CPI helper columns.
- Added multi-select and CSV export (games/wins/losses + stats) to the **All champions** view.
- Sidebar winrate trend chart now has axes, a legend, and tooltips; missing values sort last in both directions.
- Match detail formatting fixes: item diff, local date offset, standard spell icons, hidden derived fields, and preserved `BOTTOM` role label.
- Expanded the test suite to **49 tests (+37 subtests)** and refreshed all 17 screenshots in `docs/images/`.

## License transition — GNU AGPL-3.0

- Switched the project license from MIT to **GNU AGPL-3.0** (`AGPL-3.0-only`) and added the Riot Games Legal Jibber Jabber notice.

## Architecture refactor — shared `match_core/` and modular `dashboard/` (21.12.2026, `fceff60` / `998401c`)

- Extracted a shared core package `match_core/` with `schema.py`, `config.py`, `riot_api.py`, `timeline.py`, and `exporter.py`; `main.py` and `main_date_range.py` are now thin CLI wrappers that re-export the core functions for compatibility. No user-facing metrics, export columns, or CPI formulas were changed by this refactor.
- `match_core/schema.py` is the single source of truth for the **141-column** export schema (139 match fields + 2 session/tilt columns), numeric/boolean column lists, legacy renames/hidden columns, UI hidden fields, and row-order validation. Both exporters use the same `build_match_row`, `calculate_tilt_metrics`, and unified `process_matches(...)` pipeline.
- Unified exporter behavior: `main.py` now supports `--allow-unfiltered-fallback` as opt-in (default `False`, matching `main_date_range.py`) and uses atomic backups in `backups/` every 25 matches; the old non-atomic `exports/temp_backup.csv` mechanism every 5 matches was removed.
- Split the dashboard into `dashboard/cpi.py`, `dashboard/store.py`, `dashboard/jobs.py`, and `dashboard/app.py` with `create_app(exports_dir=None, params_file=None)`; added safe repository-root `sys.path` insertion so `python dashboard/app.py`, `python -m dashboard.app`, and Windows launchers all work.
- Fixed `renderDetails()` in `dashboard/static/app.js`: raw `item0..item7`, `my_team`/`enemy_team`, and duplicate/service fields (`champion`, `win`, `duration_formatted`, `game_start_timestamp`, `queue_id`, `summoner_spell_1`, `summoner_spell_2`) no longer leak into "Other stats". Remaining useful columns (`cs_at_31`, `gold_at_31`, `level_at_31`, `gold_diff_at_15/31`, `cs_diff_at_15/31`, `level_diff_at_15/31`, `reached_31m`, `primary_rune`, `summoner_spells`) were placed into labeled groups including a new **Runes & spells** group; `?v=30` cache-buster in `index.html`.
- Added tests: `tests/test_dashboard_api.py` (Flask test client: datasets/data/export CSV+XLSX/CPI export/settings/export run+status with mocked `subprocess.Popen`/legacy CSV/multiple accounts), `tests/test_cli.py` (CLI precedence, `--region`, opt-in fallback, output names), `tests/test_ui_schema_sync.py` (100% UI coverage of all 141 export columns, no dead keys, hidden list matches schema). Updated `tests/test_export_schema.py` to use `match_core.schema.EXPORT_COLUMNS` directly.
- Added `pyproject.toml` pytest configuration; GitHub Actions CI now installs Node.js 20 and runs `node --check dashboard/static/app.js` before `python -m pytest -q`.
- Updated README and Wiki architecture, metrics, testing, and diagrams. Verified test suite at this point: **45 passed, 37 subtests passed**.

## Schema unification, Main account dataset and regression tests (`ba3881f`)

- Unified the **141-column** export schema between the count exporter (`main.py`) and date-range exporter (`main_date_range.py`) via a shared row builder, timeline parser, and session metrics, so both exporters always write the same columns in the same order.
- Added the **Main account (all CSVs)** dataset (`__main__`): automatically merges and deduplicates all CSV exports belonging to the `riot_id` configured in `params.txt` (case-insensitive tag match), across all queue modes (`solo`, `ranked`, `normal`, `both`, `all`), legacy/date-range filename formats, and count-mode exports.
- Improved account-from-filename parsing for current date-range names (`stats_<Name>_<Tag>_<queue>_from_<YYYYMMDD>[_timestamp]`), legacy date-range names, and count-mode names (`stats_<Name>_<Tag>_<YYYYMMDD_HHMMSS>`).
- Added schema and dataset regression tests (`tests/test_export_schema.py`, `tests/test_dashboard_datasets.py`), bringing the suite to 31 tests at that revision; normalized legacy `enemy_cc_subtracted_time` → `total_cc_dealt_sec` and hid legacy `pick_order_turn` / `is_blind_pick` fields in dashboard ingestion.
- Updated dashboard UI labels and the `app.js` cache-buster; added `Main account (all CSVs)` compatibility.

## Initial version

The first version of **CPI (Composite Performance Index)** established the five-pillar structure used by the dashboard:

- pillars **L** (Laning), **E** (Economy), **C** (Combat), **D** (Discipline), and **O** (Objectives);
- role-specific pillar weights for Bot, Mid, Top, Jungle, and Support;
- reference level `56` (Emerald–Diamond+) and minimum valid score `10`;
- weak-link penalty when a pillar falls below `30`;
- team-context adjustment based on ally gold difference at 15 minutes;
- timeline snapshots at 15 and 31 minutes, item/level spikes, gold/CS/level diffs, death analysis, vision, and objective metrics;
- CSV/XLSX export and the interactive Flask + Chart.js dashboard with CPI breakdown and CPI export explanation.

The first exporter also included the initial timeline parser, caching, rate limiter, and Windows launchers.

## Patch — Laning context, plates and roam penalty

- Made `gold_diff_at_15` ally-context correction two-sided: it now accounts for both struggling and heavily winning allies (different coefficients for Bot, Support, and other roles).
- Added plate modifier `3·tanh((plates_taken − plates_opp) / 2.5)` when both plate values are present.
- Added `+2.5` early penalty for unanswered opponent roams: at least 2 opponent kills on teammates before 15m, low gold/CS diff, and 0 plates taken.

## Patch — Death-weighted economy penalty

- `e_reset` is now weighted by death count instead of applying the same unspent-gold penalty regardless of deaths: 1 death applies a mild penalty, 3+ deaths apply the full weight.

## Patch — Combat weights and clutch bounties

- Removed the artificial floor for Bot/Mid CC score (the normalizer's `56` reference is no longer used as a floor).
- Updated Bot/Mid internal combat weights to DPM `0.42`, KP `0.28`, KDA `0.24`, CC `0.06`.
- Added **Bounty / clutch impact** (`cpi_bounty_adj`):
  - personal shutdowns `+3·tanh(bounties_collected / 600)`;
  - team kill-bounty fight presence `+3·tanh((team_bounties_presence_pct − 60) / 30)`.
- New exporter metrics for team kill bounties, teammate bounties with/without the player, presence percentage, and bounty counts.

## Patch — Objectives macro and comeback bonus

- Macro adjustment at 31m now includes voidgrubs (`+0.20`) and inhibitors (`+1.2`) alongside dragons, barons, and towers, using denominator `4.5`.
- Added comeback bonus for objective bounties when allies are behind at 15m: `+2.5·tanh(team_objective_bounties_total / 1000)` for `allies_gd15 < −500`.
- New exporter metrics for objective bounties and role gold diffs at 31m.

## Patch — Team context threshold

- Penalty for strong allies (`allies_gd15 > 1500`) now applies only when base CPI is below `58`, so high-performing players are not penalized for strong teammates.

## Patch — Timeline accuracy and exporter reliability

- Added timestamp-based `FrameLookup`: nearest frame within 30 seconds for 15m/31m snapshots, at-or-before frame for unspent gold on death.
- `reached_31m` now requires an actual frame near 31 minutes, not only duration.
- Objective death timing now includes `HORDE` (voidgrubs) and `ATAKHAN`; fixed monster killer-team resolution and red-side objective bounty ownership.
- Added account resolution cache (`.cache/accounts.json`, 24h TTL), `--region` / `region=` override, opt-in `--allow-unfiltered-fallback`.
- Added atomic JSON/CSV writes, 24h Data Dragon version TTL with stale fallback, backups every 25 matches in `backups/`, and `_partial` export on `Ctrl+C`.
- Added offline test suite (23 tests at that revision) and GitHub Actions workflow for Python 3.11 and 3.12.

## Patch — Dashboard and documentation

- Added responsive W/L form pills, `cpi_bounty_adj` in match details and breakdown, and fixed filter panel field bindings (`field` instead of `key`).
- Updated CPI modal and export explanation text to match the current formula.
- Added Wiki documentation, screenshot gallery, and Mermaid process diagrams.
