# Data Collection Diagrams

This page visualizes how `main.py` and `main_date_range.py` collect, cache, parse, and export match data.

Back to [Home](Home) · [Architecture](Architecture) · [Screenshot Gallery](Screenshot-Gallery)

## 1. CLI startup & configuration resolution

```mermaid
flowchart TD
    A["Start: main.py / main_date_range.py"] --> B["Parse CLI args"]
    B --> C{"--config given?"}
    C -- "Yes" --> D["Load specified file"]
    C -- "No" --> E["discover_params_file(): params.txt, riot_params.txt"]
    E --> F{"File exists?"}
    F -- "Yes" --> D
    F -- "No" --> G["No file parameters"]
    D --> H["Validate api_key & riot_id"]
    G --> H
    H --> I{"api_key / riot_id missing?"}
    I -- "Yes, non-interactive" --> X["Exit with error"]
    I -- "Yes, interactive" --> J["Prompt in console"]
    I -- "No" --> K["Resolve queue mode"]
    J --> K
    K --> L["Resolve date range (date-range exporter)"]
    L --> M["Resolve output filename"]
    M --> N["Create RiotRateLimiter & RiotApiClient"]
    N --> O["Init Data Dragon cache (24h versions TTL)"]
    O --> P["Proceed to account resolution"]
```

**Priority order:** CLI arguments → config file (`params.txt`) → environment variables (`RIOT_API_KEY`, `DEFAULT_RIOT_ID`) → interactive prompt.

For `main_date_range.py` queue priority is: `--queue` → `params.txt` `queue` → `ranked`.

## 2. Account resolution & region cache

```mermaid
sequenceDiagram
    participant CLI as Exporter
    participant Cache as .cache/accounts.json
    participant API as Riot account-v1
    participant Detect as Region detector

    CLI->>Cache: load_account_cache()
    CLI->>CLI: resolve_account_identity(name#tag, region_override)
    alt valid entry and age < 24h
        Cache-->>CLI: puuid + cached region
        opt region_override differs
            CLI->>Cache: update region + timestamp
        end
    else cache miss or expired
        CLI->>API: GET /riot/account/v1/accounts/by-riot-id/{name}/{tag}
        Note over CLI,API: clusters tried in priority order<br/>europe → americas → asia (sea maps to asia)
        API-->>CLI: puuid
        alt region_override set
            CLI->>CLI: region = region_override
        else no override
            CLI->>Detect: detect_match_region(puuid, tag)
            Detect->>API: match-v5 ids?count=1 per candidate cluster
            API-->>Detect: first non-empty region
            Detect-->>CLI: region
        end
        CLI->>Cache: save {puuid, region, updated_at} atomically
    end
```

## 3. Match ID fetching & queue fallback

```mermaid
flowchart TD
    A["resolve_account_identity()"] --> B["Build match-v5 filters"]
    B --> C["type=ranked for solo/ranked, normal for normal"]
    B --> D["startTime / endTime from local date range"]
    C --> E["iter_match_ids_with_fallback()"]
    D --> E
    E --> F["iter_match_ids(): pages of up to 100 IDs"]
    F --> G{"Any IDs returned?"}
    G -- "Yes" --> H["Yield match IDs"]
    G -- "No filter result, flag enabled" --> I["Retry without type filter (--allow-unfiltered-fallback)"]
    G -- "No filter result + flag off" --> J["Log info and yield nothing"]
    I --> H
    H --> K["Per-match processing loop"]
```

The unfiltered retry is **opt-in** only (`--allow-unfiltered-fallback`), so an empty date range in the selected queue does not download unrelated queues.

## 4. Per-match processing & timeline parsing

```mermaid
flowchart TD
    A["Match ID"] --> B["get_cached_json: Match-v5"]
    B --> C{"Valid match data?"}
    C -- "No" --> Z["Skip"]
    C -- "Yes" --> D["Check local date range"]
    D -- "Outside" --> Z
    D --> E["Check allowed queue IDs"]
    E -- "Rejected" --> Z
    E --> F{"Early surrender or duration < 300s?"}
    F -- "Yes" --> Z
    F -- "No" --> G["Get cached Timeline-v5 JSON"]
    G --> H["parse_timeline_extended()"]
    H --> H1["FrameLookup: nearest 15m/31m frame (30s tolerance)<br/>at-or-before frame for death gold"]
    H --> H2["Events: kills, deaths, assists, first blood<br/>solo/isolated deaths, deaths before objectives"]
    H --> H3["Bounties: personal shutdowns, team kill bounties,<br/>fight presence, objective bounties"]
    H --> H4["31m macro: dragons, barons, heralds,<br/>voidgrubs, towers, inhibs"]
    H --> I["build_match_row(): flatten ~140 columns"]
    I --> J["Append row + progress log"]
    J --> K{"rows % 25 == 0?"}
    K -- "Yes" --> L["Atomic CSV backup to backups/"]
    K -- "No" --> M["Next match"]
    L --> M
```

## 5. Rate limiter & retries

```mermaid
flowchart LR
    A["client.request(url)"] --> B["wait_before_request()"]
    B --> C{"18 req in 1s?"}
    C -- "Yes" --> C1["Sleep until 1s window clears"]
    C -- "No" --> D{"94 req in 120s?"}
    C1 --> D
    D -- "Yes" --> D1["Print countdown and wait for window reset"]
    D -- "No" --> E["Session GET with timeout"]
    D1 --> E
    E --> F{"Status code"}
    F -- "200" --> G["Return JSON"]
    F -- "429" --> H["Sleep Retry-After, retry up to 5 attempts"]
    F -- "5xx / network error" --> I["Exponential backoff, retry"]
    F -- "404" --> J["Return None"]
    F -- "401 / 403" --> K["Exit: invalid or expired API key"]
    H --> E
    I --> E
```

## 6. Export, backups & interruption handling

```mermaid
flowchart TD
    A["Collection loop ends"] --> B{"Interrupted by Ctrl+C?"}
    B -- "Yes" --> C["Keep collected rows, save as <name>_partial"]
    B -- "No" --> D["Final filename"]
    C --> E{"Any rows collected?"}
    D --> E
    E -- "No" --> F["Delete temp backup, print message"]
    E -- "Yes" --> G["calculate_tilt_metrics(): sessions & gaps"]
    G --> H["save_match_export()"]
    H --> I["Atomic CSV write to exports/"]
    I --> J["Try XLSX write"]
    J -- "Success" --> K["Print CSV + Excel paths"]
    J -- "Failure" --> L["Keep CSV, print warning"]
    K --> M["Remove temp backup"]
    L --> M
```

## Related pages

- [CPI Pipeline Diagrams](CPI-Pipeline-Diagrams)
- [Dashboard Flow Diagrams](Dashboard-Flow-Diagrams)
- [Architecture](Architecture)
