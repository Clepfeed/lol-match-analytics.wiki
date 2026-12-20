# CPI & Metrics

## Composite Performance Index (CPI)

CPI is a role-aware, five-pillar match performance score on a 0–100 scale:

```text
CPI = L×wL + E×wE + C×wC + D×wD + O×wO
      − weak-link penalty (if a pillar is below 30)
      + team context (smooth adjustment for ally strength at 15m)
```

`56` is the Emerald–Diamond+ reference level; higher is better. The minimum valid score is `10`.

### Role weights

| Role | L | E | C | D | O |
| --- | --- | --- | --- | --- | --- |
| Bot | 0.22 | 0.24 | 0.24 | 0.18 | 0.12 |
| Mid | 0.22 | 0.20 | 0.28 | 0.16 | 0.14 |
| Top | 0.24 | 0.18 | 0.22 | 0.16 | 0.20 |
| Jungle | 0.18 | 0.15 | 0.29 | 0.16 | 0.22 |
| Support | 0.18 | 0.05 | 0.30 | 0.17 | 0.30 |

### Pillars

#### L — Laning

- Gold, CS, and level differences at 15 minutes, plus completed-item timing.
- Two-sided ally-context correction for `gold_diff_at_15`:
  - Bot: discounts a struggling support or jungler, and also discounts a heavily winning support or jungler;
  - Support: adjusts for a behind or strong bot laner;
  - other roles: adjusts for a behind or strong jungler.
- Plate modifier: `3·tanh((plates_taken − plates_opp) / 2.5)` when both plate values are present.
- Early penalties: deaths before 15m, very early first death, first-blood victim, and `+2.5` for unanswered opponent roams (at least 2 opponent kills on teammates before 15m, low gold/CS diff, and 0 plates taken).

#### E — Economy

- CS/min, GPM, DGR, and unspent gold at death.
- The reset penalty (`e_reset`) is death-weighted: with 0 deaths it stays at the `70`/`92` baseline, one death applies a partial penalty, and 3+ deaths apply the full unspent-gold penalty.
- Role weights inside the pillar: Support uses `0.45` GPM / `0.30` DGR / `0.25` reset; other roles use `0.30` CS / `0.22` GPM / `0.33` DGR / `0.15` reset.

#### C — Combat

- DPM, kill participation, effective KDA, CC, and front-line contribution (Top/Jungle/Support).
- CC score is normalized directly with no artificial floor for Bot/Mid.
- Bot/Mid internal weights: DPM `0.42`, KP `0.28`, KDA `0.24`, CC `0.06`.
- **Bounty / clutch impact** (`cpi_bounty_adj`) is added to Combat:
  - personal shutdowns: `+3·tanh(bounties_collected / 600)` (up to `+3`);
  - presence in team kill-bounty fights: `+3·tanh((team_bounties_presence_pct − 60) / 30)` (up to `±3`).

#### D — Discipline

- Deaths per 30 minutes, deaths before objectives (within 60 seconds), solo deaths, isolated deaths, and bounties given.

#### O — Objectives

- Turret damage, plate difference, vision, first tower, and objective counts.
- When the match reached 31 minutes, macro adjustment includes dragons, barons, towers, voidgrubs (`+0.20`), and inhibitors (`+1.2`):
  `4.5·tanh((dragons_diff + 1.5·barons_diff + 0.35·towers_diff + 0.20·voidgrubs_diff + 1.2·inhibs_diff) / 4.5)`.
- Comeback bonus for objective bounties when allies are behind at 15 minutes (`allies_gd15 < −500`):
  `+2.5·tanh(team_objective_bounties_total / 1000)`.

### Team context

- Bonus when allies are behind (`allies_gd15 < −1000`) and Discipline ≥ 45.
- Penalty for strong allies (`allies_gd15 > 1500`) applies only when **base CPI < 58**.

### Weak-link penalty

- If the lowest pillar is below `30`, `weak_link_pen = (30 − min_pillar) × 0.14`.

### Validity

CPI is not calculated for:

- remakes or short games under 10 minutes (`600` seconds);
- non-Summoner's Rift queues.

Old CSV files without extra bounty/macro columns still work: missing inputs default to neutral values.

### CPI UI

![CPI explanation modal](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/cpi_info_modal.png)

*The "How CPI is calculated" modal available from the `?` button next to Avg CPI.*

![CPI export explanation](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/cpi_export_explanation.png)

*Generated CPI export explanation with formula, weights, and per-match breakdown.*

Full algorithm flowcharts: **[CPI Pipeline Diagrams](CPI-Pipeline-Diagrams)**.  
Change history: **[Patch Notes](Patch-Notes)**.

## Metric set

The date-range exporter returns 139 match fields (plus tilt/session columns), covering:

- **Identity & meta**: match ID, UTC/local dates, timestamp, patch, queue, game mode, side, duration, champion, role, runes, summoner spells.
- **KDA & participation**: kills, deaths, assists, KDA, kill participation.
- **Deaths & mistakes**: first death, deaths before objectives within 60s, isolated deaths, solo deaths, deaths by enemy jungler at 15, solo kills, first blood flags.
- **Shutdowns & bounties**: `gold_unspent_at_death_avg`, `bounties_collected`, `bounties_given`, team kill bounty totals, teammate bounties with/without the player, presence percentage, bounty counts, objective bounties, `team_bounties_total`.
- **Objectives & plates**: plates taken/opponent plates, first tower, turret damage, dragons/barons/heralds/voidgrubs/towers/inhibs at 31m.
- **Combat & vision**: champion damage, team damage %, damage taken %, mitigated damage, CC dealt, vision score, wards.
- **Economy**: gold, team gold %, GPM, CS, CS/min.
- **Timeline snapshots at 15m and 31m**: kills/deaths/assists, opponent stats, player-vs-opponent gold/CS/level diffs, team gold diffs, all five role gold diffs, macro objective counts.
- **Spikes**: level 6 timing, first two completed item timings, item timing diff vs opponent.
- **Inventory & teams**: `item0`–`item7`, ally and enemy team compositions.

## Timeline precision

- Frames are indexed by real timestamps (`FrameLookup`).
- 15m and 31m snapshots use the nearest frame within 30 seconds.
- `reached_31m` requires duration ≥ 31 minutes and an actual frame near 31m.
- Unspent gold at death uses the last frame at or before the death timestamp.
- Isolated death positions use the nearest available frame.
- Objective death timing includes `HORDE` (voidgrubs) and `ATAKHAN` in addition to dragons, barons, and heralds.
