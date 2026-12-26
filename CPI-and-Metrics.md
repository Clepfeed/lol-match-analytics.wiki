# CPI & Metrics

## Composite Performance Index (CPI)

CPI is a role-aware, five-pillar match performance score on a 0–100 scale, implemented in `dashboard/cpi.py`:

```text
CPI = L×wL + E×wE + C×wC + D×wD + O×wO
      − weak-link penalty (if the lowest pillar is below 30)
      + team context (smooth adjustment for ally strength at 15m)
```

The shared normalizer used throughout the score is:

```text
norm(val, target, scale) = 56 + 44 × tanh((val − target) / scale)
```

So a value equal to its role reference target scores `56`, which is the Emerald–Diamond+ reference level; higher is better. Pillars and `base_cpi` are clipped to `0..100`, and the final score is `max(10, clip(base_cpi − weak_link_pen + team_ctx))`, rounded to one decimal. The minimum valid score is `10`.

### Role weights

| Role | L | E | C | D | O |
| --- | --- | --- | --- | --- | --- |
| Bot | 0.22 | 0.24 | 0.24 | 0.18 | 0.12 |
| Mid | 0.22 | 0.20 | 0.28 | 0.16 | 0.14 |
| Top | 0.24 | 0.18 | 0.22 | 0.16 | 0.20 |
| Jungle | 0.18 | 0.15 | 0.29 | 0.16 | 0.22 |
| Support | 0.18 | 0.05 | 0.30 | 0.17 | 0.30 |

### `ROLE_CONFIG` reference values

| Role | CS/min (scale) | GPM (scale) | DPM base (scale) | KP (scale) | CC/min (scale) | `d30_norm` | Turret DPM (scale) | Vision/min (scale) | Pink cap | DGR target | Solo-death pen | Isolated free |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Bot | 7.2 (1.6) | 445 (100) | 660 (300) | 45 (18) | 0.75 (0.9) | 4.4 | 240 (220) | 0.95 (0.45) | 4 | 1.00 | 6.0 | 1 |
| Mid | 7.1 (1.6) | 420 (95) | 690 (320) | 49 (18) | 1.05 (1.0) | 4.6 | 190 (170) | 1.05 (0.45) | 4 | 1.02 | 3.5 | 2 |
| Top | 6.8 (1.6) | 405 (95) | 620 (290) | 38 (18) | 0.90 (0.9) | 4.8 | 240 (210) | 0.90 (0.45) | 4 | 0.95 | 3.5 | 3 |
| Jungle | 5.6 (1.4) | 390 (90) | 490 (250) | 55 (17) | 1.15 (0.95) | 4.8 | 110 (130) | 1.25 (0.50) | 6 | 0.90 | 4.0 | 3 |
| Support | 1.1 (0.6) | 280 (65) | 290 (200) | 58 (16) | 1.75 (1.1) | 5.5 | 65 (80) | 2.20 (0.85) | 10 | 0.70 | 5.5 | 1 |

## Pillars

### L — Laning

Inputs: `gold_diff_at_15`, `cs_diff_at_15`, `level_diff_at_15`, role gold diffs, `deaths_at_15`, `deaths_by_enemy_jungler_at_15`, `first_death_seconds`, `first_blood_victim`, `opp_kills_on_teammates_at_15`, `turret_plates_taken`, `opp_turret_plates_taken`, `item_1_time_diff_vs_opp_sec`.

1. **Two-sided ally-context correction** for `gold_diff_at_15`:
   - **Bot**: `gd15 − 0.35·min(0, supp_gd15) − 0.15·min(0, jg_gd15) − 0.12·max(0, supp_gd15 − 400) − 0.08·max(0, jg_gd15 − 600)`;
   - **Support**: `gd15 − 0.25·min(0, bot_gd15) − 0.10·max(0, bot_gd15 − 500)`;
   - **Top / Mid / Jungle**: `gd15 − 0.15·min(0, jg_gd15) − 0.08·max(0, jg_gd15 − 600)`.
   `allies_gd15 = team_gold_diff_at_15 − gold_diff_at_15` is also used later for team context and objective comeback bonus.
2. Normalized components:
   - `l_gd = norm(adj_gd15, 0, 1200)`;
   - `l_csd = norm(cs_diff_at_15, 0, 22)` for non-Support; Support uses `norm(level_diff_at_15, 0, 1.2)`;
   - `l_lvl = norm(level_diff_at_15, 0, 1.2)`;
   - `l_item = norm(−item_1_time_diff_vs_opp_sec, 0, 140)` when the item diff is present.
   `L_raw` uses `0.40·l_gd + 0.22·l_csd + 0.15·l_lvl + 0.23·l_item`; without item diff it uses `0.48·l_gd + 0.30·l_csd + 0.22·l_lvl`.
3. **Plate modifier**: `+3·tanh((turret_plates_taken − opp_turret_plates_taken) / 2.5)` when both plate fields are present (non-null numeric).
4. **Early penalties** subtract from `L_raw`:
   - deaths before 15m: `max(0, deaths_at_15 − 1.5) · 4.5`;
   - very early first death (`first_death_seconds < 210`): `+3.0` if the player also died to the enemy jungler at least twice (`deaths_by_enemy_jungler_at_15 ≥ 2` and `jungle_gold_diff_at_15 < −800`), otherwise `+5.5`;
   - first-blood victim: `+2.5`;
   - unanswered opponent roams: if `opp_kills_on_teammates_at_15 ≥ 2`, `gold_diff_at_15 < 400`, `cs_diff_at_15 < 10`, and `turret_plates_taken` is present and equals `0`: `+2.5`.
5. `L_score = clip(L_raw − early_pen)`.

### E — Economy

- `DGR = team_damage_pct / max(1, team_gold_pct)` (if `team_gold_pct` is missing, the input defaults to `20` before the `max(1, …)` guard).
- `e_cs = norm(cspm, cfg.cspm, cfg.cspm_scale)`, `e_gpm = norm(gpm, cfg.gpm, cfg.gpm_scale)`, `e_dgr = norm(DGR, cfg.dgr_target, 0.36)`.
- **Death-weighted reset penalty** (`e_reset`):
  - with `deaths == 0`: `e_reset = 92.0`;
  - with `deaths > 0`: `raw_reset = norm(−gold_unspent_at_death_avg, −720, 340)`, `death_weight = min(1, deaths / 3)`, `e_reset = 70·(1 − death_weight) + raw_reset·death_weight`. One death applies a mild penalty; 3+ deaths apply the full unspent-gold weight.
- Pillar weights: **Support** uses `0.45 GPM + 0.30 DGR + 0.25 reset`; all other roles use `0.30 CS + 0.22 GPM + 0.33 DGR + 0.15 reset`.
- **AFK-passenger cap**: for Bot/Mid only, when `DGR < 0.70`, `team_damage_pct < 14.5`, and duration ≥ `18` minutes: `cap = 55 − max(0, (0.70 − DGR)·45)`, `E_raw = min(E_raw, max(20, cap))`.
- `E_score = clip(E_raw)`.

### C — Combat

- `DPM = damage_to_champions / duration_minutes`.
- Duration-adjusted DPM target: `adj_dpm_target = cfg.dpm_base · (0.72 + 0.38·min(duration_min, 40)/40)`. If `deaths / (duration_min/10) > 2.8`, `c_dpm` is reduced by `min(14, (deaths_per_10m − 2.8)·6)`.
- `c_kp = norm(kill_participation_pct, cfg.kp, cfg.kp_scale)`;
- `c_cc = norm(time_ccing_others / duration_min, cfg.cc_per_m, cfg.cc_scale)` — there is no artificial `56` floor for Bot/Mid;
- `eff_kda = (kills + 0.7·assists) / max(0.7, deaths)`, `c_kda = norm(eff_kda, 2.8, 2.5)`;
- `front_metric = damage_taken_pct + (damage_self_mitigated / max(1, duration_min·10))·0.20`, `c_front = norm(front_metric, 20, 9)`.
- Role-specific internal weights:

| Role | DPM | KP | KDA | CC | Front |
| --- | --- | --- | --- | --- | --- |
| Bot / Mid | 0.42 | 0.28 | 0.24 | 0.06 | — |
| Top | 0.30 | 0.20 | 0.18 | 0.14 | 0.18 |
| Jungle | 0.24 | 0.28 | 0.20 | 0.14 | 0.14 |
| Support | 0.12 | 0.32 | 0.20 | 0.24 | 0.12 |

- **Bounty / clutch impact** (`cpi_bounty_adj`) is added to Combat:
  - personal shutdowns: `+3·tanh(bounties_collected / 600)` (up to `+3`; missing/non-numeric bounty input counts as `0`);
  - presence in team kill-bounty fights: `+3·tanh((team_bounties_presence_pct − 60) / 30)` (up to `±3`) **only when** `team_kill_bounties_total > 0` and `team_bounties_presence_pct` is numeric; otherwise `0`.
  - `bounty_adj = personal + presence`; `C_score = clip(C_raw + bounty_adj)`.

### D — Discipline

- `deaths_per_30 = deaths / max(0.35, duration_min / 30)`; `d_base = norm(−deaths_per_30, −cfg.d30_norm, 3.4)`.
- `throw_pen = deaths_before_objective_60s·5.0 + solo_deaths·(cfg.solo_death_pen·0.75) + max(0, isolated_deaths − cfg.iso_free)·2.5 + min(9.0, bounties_given / 150.0)`.
- `zero_death_bonus = 6.0` when `deaths == 0` and duration ≥ `15` minutes, else `0`.
- `raw_d = d_base + zero_death_bonus − throw_pen`; if `raw_d < 20`, `D_score = max(8.0, 20 − (20 − raw_d)·0.45)`, otherwise `D_score = clip(raw_d)`.

### O — Objectives

- `plates_diff_per_30 = (plates_taken − plates_opp) / max(0.4, duration_min / 30)`.
- `o_turret_dmg = norm(damage_to_turrets / duration_min, cfg.turret_dpm, cfg.turret_scale)`, `o_plates = norm(plates_diff_per_30, 0, 9)`.
- First tower bonus: `7.0` for `first_tower_kill`, otherwise `3.5` for `first_tower_assist`, otherwise `0`.
- Vision: `0.60·norm(vision_score / duration_min, cfg.vis_per_m, cfg.vis_scale) + 0.25·norm(wards_cleared / duration_min, 0.22, 0.22) + 0.15·norm(min(control_wards_bought, cfg.pink_cap), cfg.pink_cap·0.55, cfg.pink_cap·0.45)`.
- Pillar weights:
  - **Support**: `0.15·o_turret_dmg + 0.15·o_plates + 0.70·o_vis + 0.5·first_tower_bonus`;
  - **other roles**: `0.45·o_turret_dmg + 0.25·o_plates + 0.30·o_vis + first_tower_bonus`.
- When `reached_31m` is true, macro adjustment uses dragons, barons, towers, voidgrubs (`0.20`), and inhibitors (`1.2`):
  `4.5·tanh((dragons_diff + 1.5·barons_diff + 0.35·towers_diff + 0.20·voidgrubs_diff + 1.2·inhibs_diff) / 4.5)`.
- Comeback bonus for objective bounties when `team_objective_bounties_total > 0` and `allies_gd15 < −500`:
  `+2.5·tanh(team_objective_bounties_total / 1000)`.
- `O_score = clip(O_raw)`.

### Team context

- Bonus when allies are behind (`allies_gd15 < −1000`) and Discipline ≥ `45`:
  `+5.0·tanh((−allies_gd15 − 1000) / 4000)`.
- Penalty for strong allies (`allies_gd15 > 1500`) applies **only when `base_cpi < 58`**:
  `−3.5·tanh((allies_gd15 − 1500) / 4500)`.
- Otherwise `team_ctx = 0`.

### Weak-link penalty

If the lowest pillar is below `30`, `weak_link_pen = (30 − min_pillar) × 0.14`; otherwise `0`.

### Validity

CPI returns `score = None` with a reason for:

- remakes or short games under 10 minutes (`duration_seconds < 600`) → `reason = "remake_or_too_short"`;
- non-Summoner's Rift queues (`queue_id` present and not in `{400, 420, 430, 440, 490}`) → `reason = "not_summoners_rift"`.

If `queue_id` is missing/zero (for example in an old CSV), the queue check is skipped so legacy data still scores. Unknown/missing `position` falls back to `BOTTOM`. Old CSV files without newer bounty/macro columns still work because missing numeric inputs default to neutral values via `_num` / `_has_num`.

### CPI UI

![CPI explanation modal](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/cpi_info_modal.png)

*The "How CPI is calculated" modal available from the `?` button next to Avg CPI.*

![CPI export explanation](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/cpi_export_explanation.png)

*Generated CPI export explanation with formula, weights, and per-match breakdown.*

Full algorithm flowcharts: **[CPI Pipeline Diagrams](CPI-Pipeline-Diagrams)**.  
Change history: **[Patch Notes](Patch-Notes)**.

## Metric set

The unified export schema has **195 columns total**: **193 per-match fields** plus **2 session/tilt columns** (`minutes_since_last_game`, `game_number_in_session`). The count and date-range exporters share the same row builder and session metric function, and `match_core/schema.py` validates/orders the output, guaranteeing column parity between both exporters. The CSV contains **clean telemetry only** — no `cpi`, `score`, or `L/E/C/D/O` columns are written by the exporters.

Columns cover:

- **Identity & meta**: match ID, UTC/local dates, start timestamp, patch, queue name/id, game mode, side, duration (formatted and seconds), champion, role, primary rune, summoner spells.
- **KDA & participation**: kills, deaths, assists, KDA, kill participation.
- **Deaths & mistakes**: first death timestamp/seconds, deaths before objectives within 60s, isolated deaths, solo deaths, solo kills, first blood flags, deaths by enemy jungler at 15.
- **Shutdowns & bounties**: `gold_unspent_at_death_avg`, `bounties_collected`, `bounties_given`, team kill bounty totals, teammate bounties with/without the player, presence percentage, bounty counts, objective bounties, `team_bounties_total`.
- **Objectives & plates**: plates taken/opponent plates, first tower flags, turret damage, dragons/barons/heralds/voidgrubs/towers/inhibs at 31m.
- **Combat & vision**: champion damage, team damage %, damage taken %, mitigated damage, CC dealt, time CCing others, vision score, wards placed/cleared/control wards.
- **Economy**: gold earned, team gold %, GPM, CS, CS/min.
- **Timeline snapshots at 15m and 31m**: kills/deaths/assists, opponent stats, player-vs-opponent gold/CS/level diffs, team gold diffs, all five role gold diffs, macro objective counts, `reached_31m`, `cs_at_31`, `gold_at_31`, `level_at_31`.
- **Spikes**: level 6 timing, first two completed item timings, item timing diff vs opponent.
- **Inventory & teams**: `item0`–`item7`, ally and enemy team compositions.
- **Lane pressure 0–15m (SR 5v5)**: `ally_jg_top_presence_15_pct`, `ally_jg_mid_presence_15_pct`, `ally_jg_bot_presence_15_pct`, `enemy_jg_top_presence_15_pct`, `enemy_jg_mid_presence_15_pct`, `enemy_jg_bot_presence_15_pct`, `ally_sup_top_presence_15_pct`, `ally_sup_mid_presence_15_pct`, `ally_sup_bot_presence_15_pct`, `enemy_sup_top_presence_15_pct`, `enemy_sup_mid_presence_15_pct`, `enemy_sup_bot_presence_15_pct`; event-based lane KP for laners: `ally_jg_my_lane_presence_15_pct`, `enemy_jg_my_lane_presence_15_pct`, `ally_sup_my_lane_presence_15_pct`, `enemy_sup_my_lane_presence_15_pct`, `my_lane_support_balance_15_pct`, `ally_jg_my_lane_kp_15`, `enemy_jg_my_lane_kp_15`, `ally_sup_my_lane_kp_15`, `enemy_sup_my_lane_kp_15`; self roam/pressure: `sup_roam_presence_15_pct`, `sup_mid_top_presence_15_pct`, `jg_lane_pressure_15_pct`.
- **Early tempo & mechanics (Challenges)**: `had_afk_teammate`, `lane_minions_first_10m`, `jungle_cs_first_10m`, `enemy_jg_monsters_stolen`, `scuttle_crab_kills`, `max_cs_adv_lane_opp`, `max_lvl_lead_lane_opp`, `early_laning_adv`, `laning_adv`, `effective_heal_and_shielding`, `save_ally_from_death`, `immobilize_and_kill_with_ally`, `control_ward_river_enemy_half_pct` (normalized from `0..1` fraction to `0..100%`), `vision_score_adv_lane_opp`, `dodge_skillshots_small_window`, `land_skillshots_early`, `outnumbered_kills`, `kills_on_laners_early_jg`, `kills_on_other_lanes_early`, `epic_monster_steals`.
- **Death cost, resets & macro**: `dead_time_seconds`, `dead_time_pct`, `opp_cs_during_my_deaths`, `opp_gold_during_my_deaths`, `hoarding_1400g_minutes_pct`, `recalls_estimated_count`, `first_dragon_presence`, `first_voidgrubs_presence`, `enemy_half_presence_after_15_pct`, `avg_dist_to_nearest_ally_after_15`.
- **Session/tilt**: `minutes_since_last_game` and `game_number_in_session`; a gap over 150 minutes starts a new session, otherwise `minutes_since_last_game` is the non-negative gap from the previous game's end and `game_number_in_session` increments from `1`.

## New telemetry metric definitions

### Lane pressure 0–15m (Summoner's Rift 5v5 only)

- **Map zones** (`classify_sr_zone`): `BLUE_BASE` (`x ≤ 3800 and y ≤ 3800`), `RED_BASE` (`x ≥ 11000 and y ≥ 11000`), `TOP` (`(x ≤ 3300 and y ≥ 4500) or (y ≥ 11500 and x ≤ 10500)`), `BOT` (`(y ≤ 3300 and x ≥ 4500) or (x ≥ 11500 and y ≤ 10500)`), `MID` (`|x − y| ≤ 1850 and 3800 ≤ (x+y)/2 ≤ 11000`), `RIVER` (`|x + y − 14870| ≤ 1900`, outside TOP/MID/BOT), `JUNGLE` (rest outside bases). Bases take priority.
- **Presence 2–14m**: for each minute frame with timestamp in `[2:00, 15:00)` and each actor (`ally_jg`, `enemy_jg`, `ally_sup`, `enemy_sup`), a lane `L ∈ {TOP, MID, BOT}` counts as present when the actor is not in a base and is either in zone `L` or within `2500` units of that team's laner for lane `L` (no cross-lane MID mixing). Percent = present / available frames × 100.
- **My-lane presence & event KP**: for laners (`TOP`, `MID`, `BOTTOM`), `ally_jg_my_lane_presence_15_pct`, `enemy_jg_my_lane_presence_15_pct`, `ally_sup_my_lane_presence_15_pct`, `enemy_sup_my_lane_presence_15_pct` are copied exactly from the corresponding frame-based `*_top_presence_15_pct` / `*_mid_presence_15_pct` / `*_bot_presence_15_pct` (same logic and denominator, no divergence). `my_lane_support_balance_15_pct = (ally_jg + ally_sup) − (enemy_jg + enemy_sup)` is computed from those aligned values. Separately, `CHAMPION_KILL` events with `timestamp ≤ 900000` are classified by exact event position into the player's lane, and `*_my_lane_kp_15` is the raw count of those lane kills where the actor got the kill or an assist. For `JUNGLE`/`SUPPORT` all `my_lane_*` fields are `None`.
- **Roam/pressure**: all three self metrics use the same denominator — **all available frames 2–14m where the player has a position** (matching `ally_sup_*` / `ally_jg_*` presence). `sup_roam_presence_15_pct` counts a frame only when the support is not in a base **and not on BOT** (neither in the `BOT` corridor nor within `2500` of the team's BOT laner/ADC), so standing in the river bush near the ADC is not a roam. `sup_mid_top_presence_15_pct` uses the same corridor-or-proximity logic as `ally_sup_mid_presence_15_pct + ally_sup_top_presence_15_pct` (union of MID/TOP presence). `jg_lane_pressure_15_pct` = share of available frames on `TOP+MID+BOT` for `JUNGLE`. Otherwise `None`.
- Non-SR queues set all positional/lane metrics to `None`.

### Challenges (`participant["challenges"]`)

Extracted safely with `.get(...)`. When the `challenges` dict is absent/empty, missing fields are `None`. When the dict exists but Riot omitted a zero-valued key, missing keys default to `False`/`0`/`0.0` (`had_afk_teammate = False`, `control_ward_river_enemy_half_pct = 0.0`, `kills_on_laners_early_jg = 0`, etc.). Fields: `had_afk_teammate` (`hadAfkTeammate`), `lane_minions_first_10m`, `jungle_cs_first_10m`, `enemy_jg_monsters_stolen`, `scuttle_crab_kills`, `max_cs_adv_lane_opp`, `max_lvl_lead_lane_opp`, `early_laning_adv`, `laning_adv`, `effective_heal_and_shielding` (rounded to 1 decimal), `save_ally_from_death`, `immobilize_and_kill_with_ally`, `control_ward_river_enemy_half_pct` (fraction `0..1` → `round(val × 100, 2)`), `vision_score_adv_lane_opp` (rounded to 3 decimals), `dodge_skillshots_small_window`, `land_skillshots_early`, `outnumbered_kills`, `kills_on_laners_early_jg`, `kills_on_other_lanes_early`, `epic_monster_steals`.

### Death cost, resets & macro

- `dead_time_seconds = int(totalTimeSpentDead)`; `dead_time_pct = dead_time_seconds / max(1, duration_seconds) × 100`.
- `opp_cs_during_my_deaths` / `opp_gold_during_my_deaths`: for each death, respawn time is estimated from the champion level at death (`6 + 2.5 × level` seconds) and proportionally scaled so the total estimated dead time matches `totalTimeSpentDead`; overlapping death intervals are merged. On each minute frame interval `[frame_t, frame_{t+1}]` the opponent's CS/gold delta is weighted by `overlap_ms / interval_ms` (never more than 100% per minute), then summed and rounded to 1 decimal. `0` when there are no deaths; `None` without an opponent.
- `hoarding_1400g_minutes_pct`: share of frames between `5:00` and `25:00` (while the match is running) with `currentGold ≥ 1400`.
- `recalls_estimated_count`: estimated recalls/resets after `90_000` ms from base-frame episodes and `ITEM_PURCHASED` clusters separated by `≥ 45s`, excluding death windows; overlapping/nearby signals are merged.
- `first_dragon_presence` / `first_voidgrubs_presence`: `True`/`False`/`None` — participation (kill/assist or distance `≤ 3500` on the nearest frame) in the first Dragon / first Horde (voidgrubs) kill; `None` if the objective was never taken.
- `enemy_half_presence_after_15_pct`: share of non-base frames after `15:00` on the enemy half (`x + y > 14870` for Blue, `x + y < 14870` for Red).
- `avg_dist_to_nearest_ally_after_15`: average distance to the nearest ally outside base on non-base frames after `15:00`.

## Timeline precision

- Frames are indexed by real timestamps (`FrameLookup`, binary search).
- 15m and 31m snapshots use the nearest frame within `30` seconds (`FRAME_MATCH_TOLERANCE_MS = 30000`); if no 15m frame is within tolerance, parsing falls back to the last frame at or before 15m or the first frame.
- `reached_31m` requires duration ≥ 31 minutes (`1860` seconds) and an actual 31m frame near the target.
- Unspent gold at death uses the last frame at or before the death timestamp.
- Isolated death positions use the nearest available frame and count as isolated when the closest living teammate is more than `2500` units away.
- Deaths before objectives count when an enemy team takes a dragon/Baron/Rift Herald/Horde/Atakhan within `60` seconds after the death.
- Item completed spikes ignore refunded purchases via `ITEM_UNDO`.
- Objective death timing includes `HORDE` (voidgrubs) and `ATAKHAN` in addition to dragons, barons, and heralds.
- New telemetry uses the same timestamp-indexed frames: lane presence uses frames in `[2:00, 15:00)`, death-cost intervals use the frame at-or-before and the next frame after each death, and first-objective presence uses the nearest frame within 30s (fallback to nearest frame).

## Developer Checklist: Adding or Updating a Metric

1. **Schema first**: add/rename the column in `match_core/schema.py` (`EXPORT_COLUMNS`, and `NUMERIC_COLUMNS` or `BOOL_COLUMNS` if applicable; use `COLUMN_RENAMES` for backward-compatible renames and `LEGACY_HIDDEN_COLUMNS` for obsolete columns).
2. **Exporter**: populate the field in `match_core/exporter.py` (`build_match_row` or `calculate_tilt_metrics`) or `match_core/timeline.py` (`parse_timeline_extended`). `build_match_row` validates the 193 base columns against `BASE_EXPORT_COLUMNS`; `calculate_tilt_metrics` orders all 195 against `EXPORT_COLUMNS`.
3. **Dashboard ingestion**: only if needed — `dashboard/store.py` uses `NUMERIC_COLUMNS` / `BOOL_COLUMNS` / `COLUMN_RENAMES` from `match_core.schema` automatically.
4. **UI**: add the field to a labeled `DETAIL_GROUPS` section in `dashboard/static/app.js`, or add it to **both** `UI_DETAIL_HIDDEN_COLUMNS` (`match_core/schema.py`) and `DETAIL_HIDDEN_COLUMNS` (`app.js`) if it is intentionally hidden from "Other stats". Bump `app.js?v=...` in `dashboard/static/index.html`.
5. **CPI**: if the metric feeds CPI or another dashboard calculation, update `dashboard/cpi.py` (and the explanation text if scoring changed) plus `tests/test_cpi.py`.
6. **Contract tests**: update/add tests in `tests/test_export_schema.py`, `tests/test_ui_schema_sync.py`, `tests/test_timeline.py`, `tests/test_cpi.py`, or `tests/test_dashboard_api.py` as appropriate. `tests/test_export_schema.py` reads `EXPORT_COLUMNS` directly, so there is no duplicate list to maintain there.
7. **Verify**: run `python -m pytest -q` (currently **69 tests + 40 subtests**) and `node --check dashboard/static/app.js`; update README/Wiki notes if user-facing behavior changed.
