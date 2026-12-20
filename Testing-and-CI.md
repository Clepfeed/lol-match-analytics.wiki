# Testing & CI

## Run tests locally

```bash
python -m pytest -q
```

The suite is offline and does not require a Riot API key.

Current suite: **23 tests**.

| File | Coverage |
| --- | --- |
| `tests/test_config.py` | `params.txt` parsing, comments/quotes/aliases, auto-discovery, output filename resolution |
| `tests/test_timeline.py` | Offline timeline parser behavior |
| `tests/test_cpi.py` | CPI v2.0: old CSV compatibility, bounty/presence effect on Combat, team-context threshold, death-weighted E-reset, v2.0 explanation |
| `tests/test_date_range.py` | Frame selection drift, `reached_31m`, team kill/objective bounty clustering, presence percentage, red-side objective bounties, death timing including Horde/Atakhan, opt-in fallback, account cache TTL |

## GitHub Actions

Workflow: `.github/workflows/tests.yml`

Triggers:

- `push` to `main`
- `pull_request` to `main`
- manual `workflow_dispatch`

Jobs:

- runs on `ubuntu-latest`;
- matrix: Python `3.11` and `3.12`;
- installs dependencies from `requirements.txt` with pip caching;
- runs `python -m pytest -q`.

Workflow status badge is shown at the top of the repository README.
