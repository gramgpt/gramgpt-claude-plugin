# check_account_ggr

Read an account's GGR: its state right now, not a forecast. `score` is 10 minus what has already happened to the account or its upload batch; `state.rows` lists every fact with its `minus`, `state.lot` the batch. `score: null` with `state.verdict: fresh` means a batch under 7 days old with nothing against it: too early to judge. Also `tier`, `use_cases`, `recommendation`. `available: false` with `unavailable_reason` means the check could not run. Over API/MCP needs an active subscription; no per-call charge.

## Input

| field | type | | notes |
|---|---|---|---|
| `account_id` | integer | **required** |  |
