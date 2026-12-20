# CPI Pipeline Diagrams

This page shows how the dashboard enriches exported CSV rows with **CPI v2.0** scores and modifiers.

Back to [Home](Home) · [CPI & Metrics](CPI-and-Metrics) · [Screenshot Gallery](Screenshot-Gallery)

## 1. From CSV dataset to scored matches

```mermaid
flowchart TD
    A["Browser: loadDatasets()"] --> B["GET /api/datasets"]
    B --> C["Select dataset CSV from exports/"]
    C --> D["GET /api/data?dataset=..."]
    D --> E["Read CSV with pandas"]
    E --> F["Normalize columns + derive display fields<br/>(queue_short, result, date_key, etc.)"]
    F --> G["attach_cpi_columns(df)"]
    G --> G1["For each row: calculate_match_cpi(row)"]
    G1 --> G2["Add columns:<br/>cpi_laning, cpi_economy, cpi_combat,<br/>cpi_discipline, cpi_objectives, score,<br/>cpi_weak_link_pen, cpi_team_context,<br/>cpi_bounty_adj, cpi_dgr, cpi_reason"]
    G2 --> H["Return JSON: columns, matches, meta"]
    H --> I["Frontend state.matches"]
    I --> J["Filters / quick tabs / search / sort"]
    J --> K["renderAll(): summary, charts, stats, match list"]
    K --> L["Match expanded: renderCpiBreakdown(m)"]
```

## 2. Per-match CPI algorithm

```mermaid
flowchart TD
    A["calculate_match_cpi(row)"] --> B{"duration < 600s or<br/>queue not in SR_QUEUES?"}
    B -- "Yes" --> Z["Return score=None, reason=remake_or_too_short / unsupported_queue"]
    B -- "No" --> C["Load role config & thresholds"]
    C --> D["Laning pillar L"]
    C --> E["Economy pillar E"]
    C --> F["Combat pillar C"]
    C --> G["Discipline pillar D"]
    C --> H["Objectives pillar O"]

    D --> I["Weighted base:<br/>L×wL + E×wE + C×wC + D×wD + O×wO"]
    E --> I
    F --> I
    G --> I
    H --> I

    I --> J["Weak-link penalty:<br/>(30 − min pillar) × 0.14 if min < 30"]
    J --> K["Team context:<br/>bonus if allies_gd15 < −1000 and D ≥ 45;<br/>penalty if allies_gd15 > 1500 and base < 58"]
    K --> L["final_score = clamp(base − weak_link + team_ctx, 10..100)"]
    L --> M["Return pillars + modifiers + DGR"]
```

## 3. Laning pillar (v2.0)

```mermaid
flowchart LR
    A["gold_diff_at_15, cs_diff_at_15,<br/>level_diff_at_15, item1_diff"] --> B{"Role?"}
    B -- "BOTTOM" --> C["Bidirectional ally context:<br/>−0.35×min(0, supp_gd) −0.15×min(0, jg_gd)<br/>−0.12×max(0, supp_gd−400)<br/>−0.08×max(0, jg_gd−600)"]
    B -- "SUPPORT" --> D["Bot context:<br/>−0.25×min(0, bot_gd)<br/>−0.10×max(0, bot_gd−500)"]
    B -- "TOP / MIDDLE / JUNGLE" --> E["Jungler context:<br/>−0.15×min(0, jg_gd)<br/>−0.08×max(0, jg_gd−600)"]
    C --> F["Weighted L_raw components"]
    D --> F
    E --> F
    F --> G["+ 3·tanh((plates_taken − plates_opp)/2.5)<br/>if both plate fields present"]
    G --> H["Early penalties:<br/>deaths15 > 1.5, early first death,<br/>first blood victim, unanswered opponent roams"]
    H --> I["L_score = clamp(L_raw − early_pen)"]
```

## 4. Economy & Combat pillars

```mermaid
flowchart TD
    A["Economy"] --> A1["e_cs / e_gpm / e_dgr"]
    A1 --> A2["e_reset (death-weighted):<br/>raw = norm(−gold_unspent, −720..340)<br/>weight = min(1, deaths/3)<br/>e_reset = 70×(1−w) + raw×w"]
    A2 --> A3["Role weights:<br/>Support 0.45 GPM / 0.30 DGR / 0.25 reset<br/>others 0.30 CS / 0.22 GPM / 0.33 DGR / 0.15 reset"]

    B["Combat"] --> B1["c_dpm, c_kp, c_kda, c_cc, c_front"]
    B1 --> B2{"Role Bot/Mid?"}
    B2 -- "Yes" --> B3["C_raw = 0.42 DPM + 0.28 KP<br/>+ 0.24 KDA + 0.06 CC"]
    B2 -- "No" --> B4["Role-specific weights<br/>(Top/Jungle/Support include front-line)"]
    B3 --> C["Bounty / clutch impact"]
    B4 --> C
    C --> C1["personal = 3·tanh(bounties_collected/600)"]
    C --> C2["presence = 3·tanh((presence_pct−60)/30)<br/>if team kill bounties > 0"]
    C1 --> C3["bounty_adj = personal + presence"]
    C2 --> C3
    C3 --> C4["C_score = clamp(C_raw + bounty_adj)"]
```

## 5. Discipline & Objectives pillars

```mermaid
flowchart TD
    A["Discipline"] --> A1["deaths per 30m, deaths before objective,<br/>solo deaths, isolated deaths, bounties given"]
    A1 --> A2["raw_d → penalties → D_score"]

    B["Objectives"] --> B1["o_turret_dmg, plates diff, vision,<br/>first tower, objective counts"]
    B1 --> B2{"reached_31m?"}
    B2 -- "Yes" --> B3["diff = dragons + 1.5×barons + 0.35×towers<br/>+ 0.20×voidgrubs + 1.2×inhibs<br/>macro_adj = 4.5·tanh(diff / 4.5)"]
    B2 -- "No" --> B4["No macro adjustment"]
    B3 --> B5["Comeback bonus:<br/>if objective bounties > 0 and allies_gd15 < −500<br/>+ 2.5·tanh(bounties / 1000)"]
    B4 --> B5
    B5 --> B6["O_score = clamp(O_raw)"]
```

## 6. Dashboard display & explanation

```mermaid
sequenceDiagram
    participant UI as app.js
    participant API as Flask /api/data
    participant CPI as dashboard/app.py
    UI->>API: GET /api/data?dataset=...
    API->>CPI: attach_cpi_columns(df)
    CPI-->>API: rows with score, cpi_*, cpi_bounty_adj
    API-->>UI: JSON matches
    UI->>UI: renderCpiBreakdown(m)
    Note over UI: bars L/E/C/D/O +<br/>Weak link · Team context · Bounty · DGR
    UI->>API: POST /api/cpi-export (scope, format)
    API->>CPI: build_cpi_explanation(rows)
    CPI-->>API: text explanation
    API-->>UI: content + explanation + count
    UI->>UI: showCpiExplanation() modal
```

## Related pages

- [Data Collection Diagrams](Data-Collection-Diagrams)
- [Dashboard Flow Diagrams](Dashboard-Flow-Diagrams)
- [CPI & Metrics](CPI-and-Metrics)
