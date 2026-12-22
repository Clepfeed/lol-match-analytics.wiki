# Dashboard Flow Diagrams

This page visualizes runtime flows inside the modular Flask + Chart.js dashboard (`dashboard/app.py`, `store.py`, `cpi.py`, `jobs.py` + `dashboard/static/`).

Back to [Home](Home) · [Dashboard Guide](Dashboard-Guide) · [Screenshot Gallery](Screenshot-Gallery)

## 1. Component overview

```mermaid
flowchart LR
    subgraph Browser["Browser — Vanilla JS + Chart.js 4.4"]
        UI["index.html + app.js<br/>state, filters, charts, modals, DETAIL_GROUPS"]
    end
    subgraph Server["Flask — dashboard/app.py (create_app)"]
        API["REST endpoints<br/>/api/datasets, /api/data, /api/export,<br/>/api/cpi-export, /api/settings, /api/export/run, ..."]
        STORE["dashboard/store.py<br/>Store, read_csv_file, combine_frames,<br/>account_from_filename, export helpers"]
        CPI["dashboard/cpi.py<br/>calculate_match_cpi, attach_cpi_columns,<br/>build_cpi_explanation"]
        JOBS["dashboard/jobs.py<br/>EXPORT_JOBS, run_export_job,<br/>subprocess progress parsing"]
        META["Data Dragon metadata"]
        TRAY["Optional pystray tray icon"]
    end
    subgraph Disk["Local files"]
        CSV["exports/*.csv / *.xlsx"]
        CACHE[".cache/<br/>accounts.json, matches, timelines, ddragon, dashboard_jobs"]
        PARAMS["params.txt"]
        LOGS["logs/dashboard.log"]
        BACKUPS["backups/"]
    end
    UI <-->|"HTTP JSON / file downloads"| API
    API --> STORE
    API --> CPI
    API --> JOBS
    API --> META
    STORE --> CSV
    STORE --> PARAMS
    CPI --> STORE
    JOBS --> CSV
    JOBS --> CACHE
    JOBS --> BACKUPS
    Server --> LOGS
```

## 2. Dataset selection: files, `__all__`, and `Main account (all CSVs)` (`__main__`)

```mermaid
flowchart TD
    A["GET /api/datasets"] --> B["list_csv_files(exports_dir)<br/>skip temp_backup.csv, __merge_tmp, tiny files"]
    B --> C["Store.file(name) for each CSV<br/>read_csv_file(): renames, legacy drop, numeric/bool"]
    C --> D["Store.all() -> combine_frames()<br/>dedupe by match_id, newest-ish wins<br/>id = __all__ ('All CSV (deduped)')"]
    C --> E["Store.main_account()<br/>id = __main__ ('Main account (all CSVs)')"]
    E --> F["read_params(params_file).riot_id"]
    F --> G["account_from_filename(name) for each file<br/>supports solo/ranked/normal/both/all,<br/>count, legacy date-range and custom names"]
    G --> H["Keep files whose parsed account matches<br/>params riot_id case-insensitively<br/>(tag included)"]
    H --> I["combine_frames(matching frames)<br/>dedupe by match_id + sort by timestamp desc<br/>recompute session metrics chronologically"]
    D --> J["Build metadata (dataset_meta)<br/>rows, wins, dates, region, mtime"]
    I --> J
    J --> K["Return datasets + default selection<br/>(datasets dropdown feeds /api/data?dataset=...)"]
```

Selecting `__main__` in the UI sends `GET /api/data?dataset=__main__`; `dataset_meta` labels it **Main account (all CSVs)** for the account in `params.txt`.

## 3. Page load & data rendering

```mermaid
sequenceDiagram
    participant B as Browser
    participant F as Flask app.py
    participant S as dashboard/store.py
    participant C as dashboard/cpi.py
    participant D as exports/*.csv

    B->>F: GET /
    F-->>B: index.html + app.js + styles + chart.umd.min.js
    B->>F: GET /api/datasets
    F->>S: scan CSV files + Store.all()/main_account() + metadata
    S-->>F: datasets + default
    F-->>B: datasets + default
    B->>F: GET /api/data?dataset=id
    F->>S: Store.get(id): read/combine CSV
    S->>C: dataframe_to_records() -> attach_cpi_columns()
    C-->>S: rows with CPI columns
    S-->>F: JSON records + columns
    F-->>B: columns, matches, meta, dataset_meta, params_account
    B->>B: state.matches = rows
    B->>B: renderAll()
    Note over B: renderTopbar, renderSummary, renderSidebar,<br/>renderCharts, renderStatsTable, renderToolbarState,<br/>renderMatchList
```

## 4. Filtering, search & sorting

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

## 5. Match drill-down & CPI breakdown

```mermaid
sequenceDiagram
    participant U as User
    participant UI as app.js
    participant S as state
    U->>UI: click .match-row
    UI->>S: toggle state.expanded match_id
    UI->>UI: renderMatchList(state.filtered)
    UI->>UI: renderMatchDetails(m) -> renderDetails(m)
    Note over UI: header + CPI ring<br/>pillar bars + weak link/team/bounty/DGR<br/>team comps + inventory (items shown as icons)<br/>DETAIL_GROUPS cards:<br/>CPI, Combat, Economy, Vision, Objectives,<br/>Deaths & mistakes, Tempo & spikes,<br/>Lane & team, Runes & spells, Session<br/>Other stats excludes DETAIL_HIDDEN_COLUMNS<br/>(item0..item7, teams, duplicate/service fields)
    U->>UI: checkbox on row
    UI->>S: toggleSelection(id, checked)
    UI->>UI: update selection count + download buttons
```

## 6. CPI export flow

```mermaid
sequenceDiagram
    participant U as User
    participant UI as app.js
    participant F as Flask /api/cpi-export
    participant C as dashboard/cpi.py

    U->>UI: click "CPI export"
    UI->>UI: openCpiExportModal() — scope, format, dates
    U->>UI: choose scope/format and click "Выгрузить"
    UI->>F: POST /api/cpi-export {dataset, format, ids | start/end | all}
    F->>F: Store.get(dataset), filter ids/dates
    F->>C: attach_cpi_columns(df)
    F->>F: build_cpi_export_content() (dashboard/store.py)
    F->>C: build_cpi_explanation(rows) — formula & breakdown text
    C-->>F: explanation
    F-->>UI: {content, filename, explanation, count, format}
    UI->>UI: download Blob via temporary link
    UI->>UI: showCpiExplanation() modal
    U->>UI: Copy explanation (clipboard)
```

## 7. Dashboard-initiated fetch flow (`fetch_mode` branching)

```mermaid
sequenceDiagram
    participant U as User
    participant UI as app.js
    participant F as Flask dashboard/app.py
    participant J as dashboard/jobs.py
    participant CLI as main.py / main_date_range.py

    U->>UI: click "Новая подкачка"
    UI->>F: GET /api/settings
    F-->>UI: params.txt settings<br/>(api_key, riot_id, count, start_date, end_date,<br/>queue, output, mode from fetch_mode)
    UI->>UI: open modal, setExportMode(count | date_range)
    U->>UI: edit fields, optional save
    opt Save settings
        UI->>F: POST /api/settings
        F->>F: match_core.config.update_params_file()<br/>writes fetch_mode to params.txt
    end
    U->>UI: click "Запустить"
    UI->>F: POST /api/export/run {settings, save}
    F->>F: validate_settings() (match_core.config)
    alt fetch_mode == "date_range"
        F->>J: create job + config (params.txt or .cache/dashboard_jobs/job.txt)
        J->>CLI: spawn main_date_range.py --config ... --non-interactive<br/>--start-date ... [--end-date ...] [--queue ...]
    else fetch_mode == "count"
        F->>J: create job + config
        J->>CLI: spawn main.py --config ... --non-interactive
    end
    F-->>UI: {job_id, saved, config}
    loop every 1s while running
        UI->>F: GET /api/export/status/{job_id}
        F-->>UI: status, progress, last log lines, output
        UI->>UI: renderExportProgress() progress bar + log
    end
    CLI-->>J: exit code + CSV path line
    J-->>F: status=done/error, output, returncode
    F-->>UI: status = done + output file
    UI->>F: GET /api/datasets
    UI->>UI: reload datasets and toast completion
```

The dashboard invokes the CLI with `--config` and `--non-interactive`; it does not pass `--allow-unfiltered-fallback`, so the opt-in fallback stays disabled. When the Save checkbox is off, the job config is written to `.cache/dashboard_jobs/<job_id>.txt` via `SETTING_FILE_KEYS` (`mode` → `fetch_mode`).

## 8. Shutdown flow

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
- [Dashboard Guide](Dashboard-Guide)
