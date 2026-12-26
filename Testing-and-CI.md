# Testing & CI

## Run tests locally

```bash
python -m pytest -q
```

The suite is offline and does not require a Riot API key or network access. Current verified result on `main`:

```text
69 passed, 40 subtests passed
```

**69 tests (+40 subtests)** are collected from 10 test modules. Pytest configuration lives in `pyproject.toml` (`testpaths = ["tests"]`, `python_files = ["test_*.py"]`, `addopts = "-ra"`).

## Test modules and coverage

| File | Tests | Coverage |
| --- | --- | --- |
| `tests/test_cli.py` | 3 | Configuration precedence (`CLI > params file > env`), `--region`, default opt-in `--allow-unfiltered-fallback` (false by default, true with flag), custom `--output` names |
| `tests/test_config.py` | 7 | `params.txt` parsing with comments/quotes/aliases, date aliases (`from_date`, `since`, `until_date`, `to_date`) and region aliases, invalid line rejection, auto-discovery of `params.txt`, output filename timestamp/collision behavior, duplicate `RGAPI-` prefix normalization |
| `tests/test_timeline.py` | 3 | Offline timeline parser: blue-side and red-side building/monster direction, item `ITEM_UNDO` refunds, shutdown bounties vs base kill bounty, deaths before objective only counted for enemy takeovers (including Horde/Atakhan conditions in `test_date_range.py`) |
| `tests/test_cpi.py` | 5 | CPI old-CSV compatibility (missing newer columns defaults), personal bounties + team-bounty presence effect on Combat, team-context penalty skipped when base CPI ≥ 58, death-weighted E-reset behavior, explanation text matches current features (no `v2.0` label) |
| `tests/test_date_range.py` | 9 | Frame drift/nearest frame selection, `reached_31m` requires an actual 31m frame, clustered kill/team/objective bounties and separation, presence percentage `None` without team bounties, red-side objective bounty ownership, death timing with nearest/at-or-before frames, Horde/Atakhan objective death timing, opt-in unfiltered fallback, account cache reuse + 24h refresh |
| `tests/test_export_schema.py` | 5 | **195-column schema contract**: `build_match_row` canonical column order from `match_core.schema.EXPORT_COLUMNS`, shared row-builder identity across both wrappers, actual count-exporter CSV columns, dashboard knowledge of new numeric columns, reading/merging full + legacy CSV schemas |
| `tests/test_telemetry.py` | 20 | SR zone classification, support/jungler lane presence 2–14m + event-based lane KP, strict equality of `*_my_lane_presence_15_pct` with `*_{top,mid,bot}_presence_15_pct` for TOP/MID/BOTTOM, support roam/mid-top consistency (bot bush is not roam), non-SR `None` positional metrics, proportional death-overlap `opp_cs/gold_during_my_deaths` (short 12s death + overlapping deaths), `hoarding_1400g_minutes_pct`, `enemy_half_presence_after_15_pct`, `first_dragon_presence` states, Challenges extraction + `0..1`→percent normalization + missing-key defaults + float rounding, absence of CPI/score columns in `main_date_range.py` CSV, dashboard new/old CSV compatibility and tri-state parsing |
| `tests/test_dashboard_datasets.py` | 4 | Account parsing from date-range filenames for all queues (`solo/ranked/normal/both/all`), count/legacy date-range filename parsing, `Main account (all CSVs)` merging date-range + count exports, chronological session metric recomputation across merged exports |
| `tests/test_ui_schema_sync.py` | 3 | Parses `DETAIL_GROUPS` and `DETAIL_HIDDEN_COLUMNS` in `dashboard/static/app.js`: all 195 export columns are covered (groups or hidden), no group/hidden overlap, hidden list matches `match_core.schema.UI_DETAIL_HIDDEN_COLUMNS`, no dead keys |
| `tests/test_dashboard_api.py` | 10 | Flask test client with temp `exports/` + `params.txt`: `/api/datasets`, `/api/data`, `/api/export` CSV/XLSX + ids/date filters, `/api/cpi-export`, `/api/settings` read/write, `/api/export/run` + `/api/export/status/<job_id>` with mocked `subprocess.Popen`, old incomplete CSV read, multiple accounts listing, standard spell icon fallback, local match-date timezone offset, Data Dragon version refresh when `versions.json` changes |

Subtest counts (40 total) come from repeated `unittest.subTest` cases such as queue-name parsing, CSV column checks, and TOP/MID/BOTTOM my-lane presence equality.

## Contract tests: 195-column schema and UI sync

- **`tests/test_export_schema.py`** imports `EXPORT_COLUMNS` from `match_core.schema` and uses it as the expected list; there is no manual duplicate list in the test. It asserts:
  1. `build_match_row()` + `calculate_tilt_metrics()` produce exactly the 195 columns **in order**;
  2. `main.build_match_row is main_date_range.build_match_row` (and the same for tilt metrics, timeline parser, export saver, account resolver);
  3. running `main.main()` with mocked API collaborators writes a real CSV with all 195 canonical columns;
  4. newly added columns are in `dashboard.app.NUMERIC_COLUMNS` (re-exported from `match_core.schema`);
  5. dashboard ingestion reads both current and legacy (missing newer columns) CSVs and merges them without blanking columns.
- **`tests/test_ui_schema_sync.py`** parses the JavaScript source directly:
  - extracts all `["key", "Label"]` pairs from `DETAIL_GROUPS`;
  - extracts `DETAIL_HIDDEN_COLUMNS` from the `new Set([...])` block;
  - asserts `set(EXPORT_COLUMNS) − (group keys ∪ hidden keys) == ∅`;
  - asserts group keys and hidden keys are disjoint and no duplicate group keys;
  - asserts hidden keys equal `match_core.schema.UI_DETAIL_HIDDEN_COLUMNS` and are a subset of export columns;
  - asserts every group key is either an export column or an allowed derived dashboard column (`score`, `cpi_*`).
  This prevents raw `item0..item7`, team lineups, and service/duplicate fields from leaking back into "Other stats", and prevents dead keys when columns are renamed.

## Flask API tests

`tests/test_dashboard_api.py` builds isolated apps through `dashboard.app.create_app(exports_dir=tmp_exports, params_file=tmp_params)`:

- temporary CSVs with sample matches (plus an old incomplete schema CSV using legacy `enemy_cc_subtracted_time`, `pick_order_turn`, `is_blind_pick`);
- temporary `params.txt` for settings read/write and job config;
- Data Dragon loader patched so `/api/data` never touches the network;
- `subprocess.Popen` patched with a fake process that emits parseable progress and CSV completion lines, exercising the background job thread, status polling, progress regex, and output capture.

## GitHub Actions CI

Workflow: `.github/workflows/tests.yml`

Triggers:

- `push` to `main`
- `pull_request` targeting `main`
- manual `workflow_dispatch`

Job `pytest`:

- runs on `ubuntu-latest`;
- matrix: Python `3.11` and `3.12` (`fail-fast: false`);
- sets up Python with pip caching keyed on `requirements.txt`;
- installs dependencies from `requirements.txt`;
- sets up Node.js `20` (`actions/setup-node@v4`);
- runs **`node --check dashboard/static/app.js`** to catch JavaScript syntax errors;
- runs `python -m pytest -q`.

Workflow status badge is shown at the top of the repository README. The same checks can be run locally:

```bash
python -m pytest -q
node --check dashboard/static/app.js
```

Related pages: [Architecture](Architecture) · [CPI & Metrics](CPI-and-Metrics) · [Patch Notes](Patch-Notes)
