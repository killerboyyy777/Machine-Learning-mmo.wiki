# Balance gate

The v0.11.0 release gate (#537) runs a mixed-agent profile against a
live server and scores economy, combat, craft, market and liveness against
explicit provisional thresholds. It exits with code 0 on PASS, 1 on FAIL,
and 2 on harness or usage error. The report is written to
`balance/balance_report.json`.

## Profiles

| Profile | Duration | Agents | Seeds |
|---------|----------|--------|-------|
| `smoke` | 10 min | 10 | 700 |
| `gate` | 4 h | 20 | 700, 701, 702 |
| `stability` | 24 h | 20 | 700, 701, 702 |
| `baseline` | 1 h | 20 | 700 |

Updated 2026-11-03: rows taken from `PROFILES` in `ml/balance.py`
(`baseline` is a 1h/20-agent reference capture; `stability` was missing).

Run the smoke profile (a subcommand is required):

```bash
python ml/balance.py run --profile smoke
```

Updated 2026-11-03: the bare `--profile smoke` form cannot run; the
parser requires `matrix`, `evaluate`, `run` or `baseline`.

Run the gate profile (three seeds; the median seed decides):

```bash
python ml/balance.py run --profile gate
```

A multi-seed profile scores each thresholded metric once against the
median of its per-seed values; the per-seed rows stay in the report as
non-blocking evidence. The two combat death-rate floors also keep a
blocking worst-seed guard at 0.25/h (`combat.wild_deaths_per_hour` and
`combat.civ_deaths_per_hour`), so one quiet seed cannot be averaged away.

Updated 2026-11-03: replaced the old "FAIL if any seed fails" rule with
the median rule (#578: `evaluate_profile`, `WORST_SEED_GUARD_IDS`).

## Thresholds

Default thresholds live in `ml/balance.py` (`DEFAULT_THRESHOLDS`). Override
with:

```bash
python ml/balance.py run --profile gate --thresholds my_thresholds.json
```

Thresholds are provisional until the owner confirms them (issue #537).
Current defaults, per thresholded metric:

- civilian deaths >= 0.5/h, wild deaths >= 0.5/h
- civilian death share <= 95%
- deaths per kill <= 1.5
- companion damage share 20-40%
- craft completions >= 1
- market trade volume >= 1
- treasury within 10% of the 500 reserve, after a 1800s warmup
- liveness `min_agents >= 16` for `gate`/`stability`/`baseline`,
  `>= 8` for `smoke`

Updated 2026-11-03: numbers listed from `DEFAULT_THRESHOLDS` and the
per-profile `min_agents` overrides.

## Report reading

The report `balance/balance_report.json` contains:

- `checks`: one row per check (`id`, `scenario`, `metric`, `op`, `value`,
  `limit`, `blocking`, `status` of `pass` / `fail` / `skip`, `detail`)
- `summary`: pass/fail/skip counts, `blocking_fail`, `failing`,
  `skipped`, and the `verdict`
- `scenarios`: per-scenario `status` of `ran` / `observed` / `skipped`
  with the reason
- `runs`: per-seed rows, each with its own summary and verdict

The process exit code is the verdict: 0 = PASS, 1 = FAIL, 2 = error.

Updated 2026-11-03: bullets corrected against `evaluate_profile`; the
report has no top-level `metrics` or `exit_code` key.

`balance/SUMMARY.md` was deleted along with the committed reports (#581).
The surviving committed artifact is `balance/baseline-08f7453.json`, the
reference capture pinned by `DEFAULT_BASELINE` and read by
`tests/test_balance_harness.py`.

Updated 2026-11-03: replaced the deleted `balance/SUMMARY.md` pointer.

## Scenarios

The gate exercises several scenarios that each independently verify a
gameplay subsystem. Scenarios that depend on unlanded work (NPC AI v2
#536) or missing telemetry (acquisition/drop rates #532) are reported as
`SKIP` with the reason, never silently passed. Item and gold
conservation, companion damage share and the treasury band are scored
checks, not skips.

Updated 2026-11-03: only #532 and #536 are skipped; conservation and
companion share are blocking checks.