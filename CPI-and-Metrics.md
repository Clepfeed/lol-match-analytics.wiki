# CPI & Metrics

## Composite Performance Index v2.0

CPI is a role-aware, five-pillar score on a 0–100 scale:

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

- **L — Laning**: gold / CS / level diff at 15, ally context, plates, item spike, early deaths.
- **E — Economy**: CS/min, GPM, DGR, death-weighted unspent gold at death.
- **C — Combat**: DPM, KP, effective KDA, CC, front-line contribution, clutch bounties.
- **D — Discipline**: deaths per 30 minutes, objective deaths, solo/isolated deaths.
- **O — Objectives**: turret damage, plates, vision, dragons/barons/towers/voidgrubs/inhibitors, objective bounties.

### What changed in v2.0

#### Laning

- Two-sided ally-context correction for `gold_diff_at_15`:
  - Bot: discounts a struggling support/jungler and also discounts a heavily winning support/jungler;
  - Support: adjusts for behind/strong bot laner;
  - other roles: adjusts for behind/strong jungler.
- Plate modifier: `3·tanh((plates_taken − plates_opp) / 2.5)`.
- `+2.5` penalty for unanswered opponent roams: at least 2 opponent kills on teammates before 15m, low gold/CS diff, and 0 plates taken.

#### Economy

- `e_reset` is death-weighted: `70` for low death counts blended toward the full unspent-gold penalty as deaths approach 3+.

#### Combat

- Bot/Mid weights: DPM `0.42`, KP `0.28`, KDA `0.24`, CC `0.06`.
- Removed the artificial minimum of `56` for Bot/Mid CC score.
- **Bounty / clutch impact** (`cpi_bounty_adj`):
  - personal shutdowns: `+3·tanh(bounties_collected / 600)` (up to `+3`);
  - presence in team bounty kills: `+3·tanh((team_bounties_presence_pct − 60) / 30)` (up to `±3`).

#### Objectives

- Macro adjustment at 31m includes dragons, barons, towers, voidgrubs (`+0.20`), and inhibitors (`+1.2`) with `4.5·tanh(diff / 4.5)`.
- Comeback bonus when allies are behind at 15m: `+2.5·tanh(team_objective_bounties_total / 1000)` if `allies_gd15 < −500`.

#### Team context

- Bonus when allies are behind (`allies_gd15 < −1000` and Discipline ≥ 45).
- Penalty for strong allies (`allies_gd15 > 1500`) applies only when **base CPI < 58**.

### Validity

CPI is not calculated for:

- remakes or short games under 10 minutes (`600` seconds);
- non-Summoner's Rift queues.

Old CSV files without the new columns still work: missing inputs default to neutral values.

### CPI UI

![CPI explanation modal](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/cpi_info_modal.png)

*The "How CPI is calculated" modal available from the `?` button next to Avg CPI.*

![CPI export explanation](https://raw.githubusercontent.com/Clepfeed/lol-match-analytics/main/docs/images/cpi_export_explanation.png)

*Generated CPI export explanation with formula, weights, and per-match setup.*

Full algorithm flowcharts: **[CPI Pipeline Diagrams](CPI-Pipeline-Diagrams)**.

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
