# Data Collection Diagrams

This page visualizes how the thin CLI wrappers `main.py` and `main_date_range.py` drive the shared `match_core/` pipeline to collect, cache, parse, and export match data.

Back to [Home](Home) · [Architecture](Architecture) · [CPI & Metrics](CPI-and-Metrics) · [Screenshot Gallery](Screenshot-Gallery)

## 1. CLI startup, configuration and shared core

```mermaid
flowchart TD
    A["Start: main.py / main_date_range.py"] --> B["Parse CLI args<br/>(--config/--params, --region, --allow-unfiltered-fallback, ...)"]
    B --> C{"--config / --params given?"}
    C -- "Yes" --> D["Load specified file via match_core.config.load_params_file()"]
    C -- "No" --> E["discover_params_file(): params.txt, riot_params.txt"]
    E --> F{"File exists?"}
    F -- "Yes" --> D
    F -- "No" --> G["No file parameters"]
    D --> H["Apply aliases (from_date/since, until_date/to_date, region, ...)<br/>warn on unknown keys"]
    G --> H
    H --> I["Resolve credentials in order:<br/>CLI > params.txt > env/.env > interactive prompt"]
    I --> J{"api_key / riot_id missing?"}
    J -- "Yes, non-interactive" --> X["Exit with error"]
    J -- "Yes, interactive" --> K["Prompt in console"]
    J -- "No" --> L["Resolve queue mode (and date range for main_date_range)"]
    K --> L
    L --> M["Resolve output filename in exports/"]
    M --> N["Create match_core.riot_api<br/>RiotRateLimiter + RiotApiClient"]
    N --> O["Init Data Dragon cache<br/>(.cache/ddragon, 24h versions TTL, stale fallback)"]
    O --> P["Proceed to account resolution"]
```

Both wrappers import the same core functions from `match_core`:

- `match_core/config.py` — parameter parsing, aliases, `.env` / `RIOT_API_KEY` / `DEFAULT_RIOT_ID`, date parsing and API-key normalization;
- `match_core/riot_api.py` — `RiotRateLimiter`, `RiotApiClient`, caches, account resolution and match-ID iterators;
- `match_core/timeline.py` — shared constants and `parse_timeline_extended`;
- `match_core/exporter.py` — `process_matches`, `build_match_row`, `calculate_tilt_metrics`, `save_match_export`;
- `match_core/schema.py` — the 141-column `EXPORT_COLUMNS` single source of truth.

**Priority order:** CLI arguments → config file (`params.txt` / `riot_params.txt`) → environment variables/`.env` (`RIOT_API_KEY`, `DEFAULT_RIOT_ID`) → interactive prompt.

Queue priority for `main_date_range.py` is: `--queue` → `params.txt` `queue` → `ranked`. `main.py` defaults to `solo` in non-interactive mode. Region override can come from `--region` or `region=` in the parameter file.

## 2. Account resolution & region cache

```mermaid
sequenceDiagram
    participant CLI as Exporter (match_core.riot_api)
    participant Cache as .cache/accounts.json
    participant API as Riot account-v1
    participant Detect as Region detector

    CLI->>Cache: load_account_cache()
    CLI->>CLI: resolve_account_identity(name#tag, region_override)
    alt valid entry and age < 24h
        Cache-->>CLI: puuid + cached region
        opt region_override differs
            CLI->>Cache: update region + updated_at atomically
        end
    else cache miss or expired (>24h)
        CLI->>API: GET /riot/account/v1/accounts/by-riot-id/{name}/{tag}
        Note over CLI,API: account clusters tried in priority order<br/>europe -> americas -> asia (sea maps to asia)
        API-->>CLI: puuid
        alt region_override set
            CLI->>CLI: region = region_override
        else no override
            CLI->>Detect: detect_match_region(puuid, tag)
            Detect->>API: match-v5 ids?count=1 per candidate cluster
            API-->>Detect: first non-empty region
            Detect-->>CLI: region
        end
        CLI->>Cache: save {puuid, region, updated_at} via write_json_atomic()
    end
```

## 3. Match ID fetching & opt-in queue fallback

```mermaid
flowchart TD
    A["resolve_account_identity()"] --> B["Build match-v5 filters"]
    B --> C["type=ranked for solo/ranked, type=normal for normal<br/>(both/all use no server type filter)"]
    B --> D["startTime / endTime from local date range<br/>(main_date_range.py only)"]
    C --> E["iter_match_ids_with_fallback()"]
    D --> E
    E --> F["iter_match_ids(): pages of up to 100 IDs"]
    F --> G{"Any IDs returned?"}
    G -- "Yes" --> H["Yield match IDs to process_matches()"]
    G -- "No filter result, flag enabled" --> I["Retry without type filter<br/>(--allow-unfiltered-fallback)"]
    G -- "No filter result + flag off" --> J["Log info and yield nothing"]
    I --> H
    G -- "No server filter (both/all)" --> H
```

The unfiltered retry is **opt-in** in **both** `main.py` and `main_date_range.py` (`--allow-unfiltered-fallback`, default `False`), so an empty filtered date range or count query does not download unrelated queues. Client-side `allowed_queue_ids` filtering still applies in `process_matches`.

## 4. Per-match processing & timeline parsing (`match_core.exporter.process_matches`)

```mermaid
flowchart TD
    A["Match ID"] --> B["get_cached_json: Match-v5<br/>(.cache/matches/{id}.json)"]
    B --> C{"Valid match data?"}
    C -- "No" --> Z["Skip"]
    C -- "Yes" --> D{"Local date range set<br/>and outside?"}
    D -- "Outside" --> Z
    D -- "Inside / no range" --> E["Check allowed_queue_ids"]
    E -- "Rejected" --> Z
    E -- "Accepted" --> F{"Early surrender or duration < 300s?"}
    F -- "Yes" --> Z
    F -- "No" --> G["Get cached Timeline-v5 JSON<br/>(.cache/timelines/{id}.json)"]
    G --> H["parse_timeline_extended() in match_core/timeline.py"]
    H --> H1["FrameLookup: nearest 15m/31m frame (30s tolerance)<br/>at-or-before frame for death gold"]
    H --> H2["Events: kills, deaths, assists, first blood<br/>solo/isolated deaths, deaths before objectives"]
    H --> H3["Bounties: personal shutdowns, team kill bounties,<br/>fight presence, objective bounties"]
    H --> H4["31m macro: dragons, barons, heralds,<br/>voidgrubs, towers, inhibs"]
    H --> I["build_match_row(): flatten + validate/order<br/>139 base columns against BASE_EXPORT_COLUMNS"]
    I --> J["Append row + progress log"]
    J --> K{"len(rows) % 25 == 0?"}
    K -- "Yes" --> L["Atomic CSV backup to<br/>backups/temp_backup_filename_timestamp_pid.csv"]
    K -- "No" --> M["Next match"]
    L --> M
```

Both exporters call this same loop; `main.py` passes a required target count and `main_date_range.py` may pass a local-date range plus an optional safety limit.

## 5. Rate limiter & retries

```mermaid
flowchart LR
    A["client.request(url)"] --> B["RiotRateLimiter.wait_before_request()"]
    B --> C{"18 requests in 1s?"}
    C -- "Yes" --> C1["Sleep until 1s window clears"]
    C -- "No" --> D{"94 requests in 120s?"}
    C1 --> D
    D -- "Yes" --> D1["Print countdown and wait for window reset"]
    D -- "No" --> E["Session GET with 15s timeout"]
    D1 --> E
    E --> F{"Status code"}
    F -- "200" --> G["Return JSON"]
    F -- "429" --> H["Sleep Retry-After (default 10s),<br/>retry up to 5 attempts"]
    F -- "5xx / network error" --> I["Exponential backoff, retry up to 5 attempts"]
    F -- "404" --> J["Return None"]
    F -- "401 / 403" --> K["Exit: invalid or expired API key"]
    H --> E
    I --> E
```

Data Dragon files use the same `RiotApiClient` session and are cached under `.cache/ddragon/` with a 24h versions TTL and stale-cache fallback on network or HTTP failure.

## 6. Export, 141-column schema, backups & interruption handling

```mermaid
flowchart TD
    A["Collection loop ends"] --> B{"Interrupted by Ctrl+C?"}
    B -- "Yes" --> C["Keep collected rows, mark export base as name_partial"]
    B -- "No" --> D["Final filename base"]
    C --> E{"Any rows collected?"}
    D --> E
    E -- "No" --> F["Delete temp backup to backups/, print message"]
    E -- "Yes" --> G["calculate_tilt_metrics():<br/>add 2 session columns, order all 141 columns<br/>against match_core.schema.EXPORT_COLUMNS"]
    G --> H["save_match_export()"]
    H --> I["write_dataframe_csv_atomic() to exports/"]
    I --> J["Try XLSX write"]
    J -- "Success" --> K["Print CSV + Excel paths"]
    J -- "Failure" --> L["Keep CSV, print warning"]
    K --> M["Remove temp backup from backups/"]
    L --> M
```

The final CSV/XLSX schema is guaranteed by `match_core/schema.py`: 139 match fields from `build_match_row()` + 2 session/tilt columns from `calculate_tilt_metrics()` = **141 columns in canonical order**, identical for both exporters.

## Related pages

- [CPI Pipeline Diagrams](CPI-Pipeline-Diagrams)
- [Dashboard Flow Diagrams](Dashboard-Flow-Diagrams)
- [Architecture](Architecture)
- [Testing & CI](Testing-and-CI)
