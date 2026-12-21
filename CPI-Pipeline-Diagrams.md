# CPI Pipeline Diagrams

This page shows how the dashboard loads exported CSVs through `dashboard/store.py`, enriches rows with **CPI** scores and modifiers in `dashboard/cpi.py`, and serves them through Flask routes in `dashboard/app.py`.

Back to [Home](Home) · [CPI & Metrics](CPI-and-Metrics) · [Screenshot Gallery](Screenshot-Gallery)

## 1. From CSV dataset to scored matches

```mermaid
flowchart TD
    A["Browser: loadDatasets()"] --> B["GET /api/datasets"]
    B --> C["dashboard/store.py:<br/>list_csv_files(), Store<br/>(__all__, __main__, individual CSV)"]
    C --> D["GET /api/data?dataset=..."]
    D --> E["read_csv_file() with pandas<br/>COLUMN_RENAMES, LEGACY_HIDDEN_COLUMNS,<br/>NUMERIC_COLUMNS, BOOL_COLUMNS"]
    E --> F["combine_frames() / Store:<br/>dedupe by match_id, derive display fields<br/>(queue_short, result, date_key, ...)"]
    F --> G["dataframe_to_records() -> attach_cpi_columns()<br/>dashboard/cpi.py"]
    G --> G1["For each row: calculate_match_cpi(row)"]
    G1 --> G2["Add columns:<br/>score, cpi_reason, cpi_laning, cpi_economy,<br/>cpi_combat, cpi_discipline, cpi_objectives,<br/>cpi_weak_link_pen, cpi_team_context,<br/>cpi_bounty_adj, cpi_dgr"]
    G2 --> H["dashboard/app.py returns JSON:<br/>columns, matches, dataset_meta, meta"]
    H --> I["Frontend state.matches"]
    I --> J["Filters / quick tabs / search / sort"]
    J --> K["renderAll(): summary, charts, stats, match list"]
    K --> L["Match expanded: renderCpiBreakdown(m)"]
```

## 2. Per-match CPI algorithm

```mermaid
flowchart TD
    A["calculate_match_cpi(row) in dashboard/cpi.py"] --> B{"duration_seconds < 600?"}
    B -- "Yes" --> Z["Return score=None,<br/>reason=remake_or_too_short"]
    B -- "No" --> B2{"queue_id present and<br/>not in SR_QUEUES?"}
    B2 -- "Yes" --> Z2["Return score=None,<br/>reason=not_summoners_rift"]
    B2 -- "No / queue_id 0" --> C["Resolve role config (unknown -> BOTTOM)<br/>duration_min, allies_gd15"]
    C --> D["Laning pillar L"]
    C --> E["Economy pillar E"]
    C --> F["Combat pillar C"]
    C --> G["Discipline pillar D"]
    C --> H["Objectives pillar O"]

    D --> I["Weighted base:<br/>L*wL + E*wE + C*wC + D*wD + O*wO"]
    E --> I
    F --> I
    G --> I
    H --> I

    I --> J["Weak-link penalty:<br/>(30 - min pillar) * 0.14 if min < 30"]
    J --> K["Team context:<br/>bonus = 5*tanh((-allies_gd15-1000)/4000)<br/>if allies_gd15 < -1000 and D >= 45;<br/>penalty = -3.5*tanh((allies_gd15-1500)/4500)<br/>if allies_gd15 > 1500 and base_cpi < 58"]
    K --> L["final_score = max(10, clip(base - weak_link + team_ctx))<br/>rounded to 1 decimal"]
    L --> M["Return score, pillars, modifiers<br/>(dgr, weak_link_pen, team_context_adj, bounty_adj)"]
```

`SR_QUEUES = {400, 420, 430, 440, 490}`. A missing/zero `queue_id` is allowed for legacy CSVs. All normalized components use `norm(v, target, scale) = 56 + 44*tanh((v - target) / scale)`, and pillars use `_clip(x, 0, 100)`.

## 3. Laning pillar (L)

```mermaid
flowchart LR
    A["gold_diff_at_15, cs_diff_at_15,<br/>level_diff_at_15, item_1_diff"] --> B{"Role?"}
    B -- "BOTTOM" --> C["Bidirectional ally context:<br/>-0.35*min(0, supp_gd) -0.15*min(0, jg_gd)<br/>-0.12*max(0, supp_gd-400)<br/>-0.08*max(0, jg_gd-600)"]
    B -- "SUPPORT" --> D["Bot context:<br/>-0.25*min(0, bot_gd)<br/>-0.10*max(0, bot_gd-500)"]
    B -- "TOP / MID / JUNGLE" --> E["Jungler context:<br/>-0.15*min(0, jg_gd)<br/>-0.08*max(0, jg_gd-600)"]
    C --> F["l_gd = norm(adj_gd15, 0, 1200)<br/>l_csd = norm(csd15, 0, 22) or level for Support<br/>l_lvl = norm(lvld15, 0, 1.2)<br/>l_item = norm(-item1_diff, 0, 140)"]
    D --> F
    E --> F
    F --> G["L_raw = 0.40*l_gd + 0.22*l_csd + 0.15*l_lvl + 0.23*l_item<br/>(without item diff: 0.48/0.30/0.22)<br/>+ 3*tanh((plates_taken - plates_opp)/2.5)<br/>if both plate fields present"]
    G --> H["Early penalties:<br/>max(0, deaths15-1.5)*4.5<br/>+ 3.0 or 5.5 for first death before 210s<br/>+ 2.5 first blood victim<br/>+ 2.5 unanswered opponent roams"]
    H --> I["L_score = clip(L_raw - early_pen)"]
```

## 4. Economy & Combat pillars (E, C)

```mermaid
flowchart TD
    A["Economy"] --> A1["DGR = team_damage_pct / max(1, team_gold_pct)<br/>e_cs, e_gpm, e_dgr = norm(...)"]
    A1 --> A2["e_reset (death-weighted):<br/>deaths == 0 -> 92.0<br/>else raw = norm(-gold_unspent, -720, 340)<br/>w = min(1, deaths/3)<br/>e_reset = 70*(1-w) + raw*w"]
    A2 --> A3["Role weights:<br/>Support 0.45 GPM / 0.30 DGR / 0.25 reset<br/>others 0.30 CS / 0.22 GPM / 0.33 DGR / 0.15 reset"]
    A3 --> A4["AFK-passenger cap (Bot/Mid):<br/>if DGR < 0.70 and team_dmg_pct < 14.5<br/>and duration >= 18m -> E_raw = min(E_raw, max(20, cap))"]

    B["Combat"] --> B1["c_dpm (duration-adjusted target,<br/>death-rate penalty), c_kp, c_kda, c_cc, c_front"]
    B1 --> B2{"Role?"}
    B2 -- "Bot/Mid" --> B3["C_raw = 0.42 DPM + 0.28 KP<br/>+ 0.24 KDA + 0.06 CC"]
    B2 -- "Top" --> B4["0.30 DPM / 0.20 KP / 0.18 KDA<br/>/ 0.14 CC / 0.18 front"]
    B2 -- "Jungle" --> B5["0.24 DPM / 0.28 KP / 0.20 KDA<br/>/ 0.14 CC / 0.14 front"]
    B2 -- "Support" --> B6["0.12 DPM / 0.32 KP / 0.20 KDA<br/>/ 0.24 CC / 0.12 front"]
    B3 --> C["Bounty / clutch impact"]
    B4 --> C
    B5 --> C
    B6 --> C
    C --> C1["personal = 3*tanh(bounties_collected/600)"]
    C --> C2["presence = 3*tanh((presence_pct-60)/30)<br/>only if team_kill_bounties_total > 0<br/>and presence_pct is numeric"]
    C1 --> C3["bounty_adj = personal + presence"]
    C2 --> C3
    C3 --> C4["C_score = clip(C_raw + bounty_adj)"]
```

## 5. Discipline & Objectives pillars (D, O)

```mermaid
flowchart TD
    A["Discipline"] --> A1["d_base = norm(-deaths_per_30, -d30_norm, 3.4)<br/>+ 6.0 zero-death bonus if deaths==0 and duration>=15m"]
    A1 --> A2["throw_pen = deaths_obj*5.0<br/>+ solo_deaths*(solo_death_pen*0.75)<br/>+ max(0, isolated - iso_free)*2.5<br/>+ min(9, bounties_given/150)"]
    A2 --> A3["raw_d = d_base + bonus - throw_pen<br/>if raw_d < 20: D = max(8, 20 - (20-raw_d)*0.45)<br/>else D = clip(raw_d)"]

    B["Objectives"] --> B1["o_turret_dmg, o_plates, o_vis, first_tower_bonus<br/>(7 kill / 3.5 assist / 0)"]
    B1 --> B2{"Role Support?"}
    B2 -- "Yes" --> B3["0.15 turret + 0.15 plates<br/>+ 0.70 vision + 0.5*first_tower_bonus"]
    B2 -- "No" --> B4["0.45 turret + 0.25 plates<br/>+ 0.30 vision + first_tower_bonus"]
    B3 --> B5{"reached_31m?"}
    B4 --> B5
    B5 -- "Yes" --> B6["diff = dragons + 1.5*barons + 0.35*towers<br/>+ 0.20*voidgrubs + 1.2*inhibs<br/>macro_adj = 4.5*tanh(diff / 4.5)"]
    B5 -- "No" --> B7["No macro adjustment"]
    B6 --> B8["Comeback bonus:<br/>if objective bounties > 0 and allies_gd15 < -500<br/>+ 2.5*tanh(bounties / 1000)"]
    B7 --> B8
    B8 --> B9["O_score = clip(O_raw)"]
```

## 6. Dashboard display & explanation

```mermaid
sequenceDiagram
    participant UI as app.js
    participant API as Flask dashboard/app.py
    participant Store as dashboard/store.py
    participant CPI as dashboard/cpi.py
    UI->>API: GET /api/data?dataset=...
    API->>Store: Store.get(dataset) + dataframe_to_records(df)
    Store->>CPI: attach_cpi_columns(df)
    CPI-->>Store: rows with score, cpi_*, cpi_bounty_adj, cpi_reason
    Store-->>API: JSON-ready records
    API-->>UI: JSON matches + columns + meta
    UI->>UI: renderCpiBreakdown(m)
    Note over UI: bars L/E/C/D/O +<br/>Weak link · Team context · Bounty · DGR
    UI->>API: POST /api/cpi-export (scope, format)
    API->>CPI: attach_cpi_columns() + build_cpi_explanation(rows)
    CPI-->>API: content (store helper) + explanation text
    API-->>UI: content + filename + explanation + count
    UI->>UI: showCpiExplanation() modal
```

## Related pages

- [Data Collection Diagrams](Data-Collection-Diagrams)
- [Dashboard Flow Diagrams](Dashboard-Flow-Diagrams)
- [CPI & Metrics](CPI-and-Metrics)
- [Testing & CI](Testing-and-CI)
