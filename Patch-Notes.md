# Patch Notes

This page records changes to the analytics and scoring logic. For the current scoring rules, see [CPI & Metrics](CPI-and-Metrics).

Back to [Home](Home) · [Architecture](Architecture)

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

- Removed the artificial `56` floor for Bot/Mid CC score.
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
- Added offline test suite (23 tests) and GitHub Actions workflow for Python 3.11 and 3.12.

## Patch — Dashboard and documentation

- Added responsive W/L form pills, `cpi_bounty_adj` in match details and breakdown, and fixed filter panel field bindings (`field` instead of `key`).
- Updated CPI modal and export explanation text to match the current formula.
- Added Wiki documentation, screenshot gallery, and Mermaid process diagrams.
