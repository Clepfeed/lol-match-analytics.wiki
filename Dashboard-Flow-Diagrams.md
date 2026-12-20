# Dashboard Flow Diagrams

This page visualizes runtime flows inside the Flask + Chart.js dashboard.

Back to [Home](Home) · [Dashboard Guide](Dashboard-Guide) · [Screenshot Gallery](Screenshot-Gallery)

## 1. Component overview

```mermaid
flowchart LR
    subgraph Browser["Browser — Vanilla JS + Chart.js"]
        UI["index.html + app.js<br/>state, filters, charts, modals"]
    end
    subgraph Server["Flask — dashboard/app.py"]
        API["REST endpoints"]
        ENGINE["Data engine:<br/>CSV loader, CPI, exports"]
        JOBS["Background export job runner"]
        TRAY["Optional pystray tray icon"]
    end
    subgraph Disk["Local files"]
        CSV["exports/*.csv / *.xlsx"]
        CACHE[".cache/<br/>matches, timelines, ddragon, accounts"]
        PARAMS["params.txt"]
        LOGS["logs/dashboard.log"]
        BACKUPS["backups/"]
    end
    UI <-->|"HTTP JSON / file downloads"| API
    API --> ENGINE
    API --> JOBS
    ENGINE --> CSV
    ENGINE --> CACHE
    API --> PARAMS
    JOBS --> CSV
    JOBS --> CACHE
    JOBS --> BACKUPS
    Server --> LOGS
```

## 2. Page load & data rendering

```mermaid
sequenceDiagram
    participant B as Browser
    participant F as Flask API
    participant D as exports/*.csv
    participant C as CPI engine

    B->>F: GET /
    F-->>B: index.html + app.js + styles + chart.umd.min.js
    B->>F: GET /api/datasets
    F->>D: scan CSV files + metadata
    F-->>B: datasets + default
    B->>F: GET /api/data?dataset=<id>
    F->>D: read CSV (pandas)
    F->>C: attach_cpi_columns()
    C-->>F: rows with CPI columns
    F-->>B: columns, matches, meta
    B->>B: state.matches = rows
    B->>B: renderAll()
    Note over B: renderTopbar, renderSummary, renderSidebar,<br/>renderCharts, renderStatsTable, renderToolbarState,<br/>renderMatchList
```

## 3. Filtering, search & sorting

```mermaid
flowchart TD
    A["User input"] --> B{"Action"}
    B -- "Quick tab: queue / champion / role / opponent" --> Q["state.quick"]
    B -- "Search box" --> S["state.search (debounced 180ms)"]
    B -- "Last N dropdown" --> N["state.lastN"]
    B -- "Filters panel: + Add filter / Apply" --> FP["syncFiltersFromDom()<br/>state.filters, state.filterMode"]
    B -- "Sort panel: + Add sort / Apply" --> SP["syncSortsFromDom()<br/>state.sorts (up to 4 levels)"]
    B -- "Reset" --> RS["Reset all quick/filter/search/sort state"]

    Q --> G["getFiltered()"]
    S --> G
    N --> G
    FP --> G
    SP --> G
    RS --> G

    G --> G1["matchQuick + matchSearch + matchQuery"]
    G1 --> G2["compareRows(): multi-level sort,<br/>tie-break by newest timestamp"]
    G2 --> G3["state.filtered"]
    G3 --> R["renderAll()"]
    G3 --> EX["Export selected / filtered / range / CPI"]
```

## 4. Match drill-down & CPI breakdown

```mermaid
sequenceDiagram
    participant U as User
    participant UI as app.js
    participant S as state
    U->>UI: click .match-row
    UI->>S: toggle state.expanded match_id
    UI->>UI: renderMatchList(state.filtered)
    UI->>UI: renderMatchDetails(m)
    Note over UI: header + CPI ring<br/>pillar bars<br/>Weak link · Team context · Bounty · DGR<br/>teams + items<br/>detail-group cards + OTHER STATS<br/>session context
    U->>UI: checkbox on row
    UI->>S: toggleSelection(id, checked)
    UI->>UI: update selection count + download buttons
```

## 5. CPI export flow

```mermaid
sequenceDiagram
    participant U as User
    participant UI as app.js
    participant F as Flask /api/cpi-export

    U->>UI: click "CPI export"
    UI->>UI: openCpiExportModal() — scope, format, dates
    U->>UI: choose scope/format and click "Выгрузить"
    UI->>F: POST /api/cpi-export {dataset, format, ids | start/end | all}
    F->>F: select rows, build CSV/TXT content
    F->>F: build_cpi_explanation(rows) — CPI formula & breakdown text
    F-->>UI: {content, filename, explanation, count}
    UI->>UI: download Blob via temporary link
    UI->>UI: showCpiExplanation() modal
    U->>UI: Copy explanation (clipboard)
```

## 6. Dashboard-initiated fetch flow

```mermaid
sequenceDiagram
    participant U as User
    participant UI as app.js
    participant F as Flask dashboard
    participant CLI as main.py / main_date_range.py

    U->>UI: click "Новая подкачка"
    UI->>F: GET /api/settings
    F-->>UI: params.txt settings (api_key, riot_id, count, queue, fetch_mode, ...)
    UI->>UI: open modal, setExportMode(count | date_range)
    U->>UI: edit fields, optional Save
    opt Save settings
        UI->>F: POST /api/settings
        F->>F: update params.txt atomically
    end
    U->>UI: click "Запустить"
    UI->>F: POST /api/export/run {settings, save}
    F->>CLI: spawn subprocess (count mode → main.py, date range → main_date_range.py)
    F-->>UI: {job_id}
    loop every 1s while running
        UI->>F: GET /api/export/status/{job_id}
        F-->>UI: status, progress, last log lines
        UI->>UI: renderExportProgress() progress bar + log
    end
    F-->>UI: status = done + output file
    UI->>F: GET /api/datasets
    UI->>UI: reload datasets and toast completion
```

## 7. Shutdown flow

```mermaid
flowchart LR
    A["Stop button / tray icon / stop_dashboard.bat"] --> B["POST /api/shutdown or PID file"]
    B --> C["Flask process stops"]
    C --> D["Browser shows 'Server stopped' screen"]
```

## Related pages

- [Data Collection Diagrams](Data-Collection-Diagrams)
- [CPI Pipeline Diagrams](CPI-Pipeline-Diagrams)
- [Architecture](Architecture)
