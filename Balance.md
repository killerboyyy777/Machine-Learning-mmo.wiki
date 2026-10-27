# Balance gate

The v0.11.0 release gate (#537) runs a mixed-agent profile against a
live server and scores economy, combat, craft, market and liveness against
explicit provisional thresholds. It exits with code 0 on PASS, 1 on FAIL,
and 2 on harness or usage error. The report is written to
`balance/balance_report.json`.

## Profiles

| Profile | Duration | Agents | Seeds |
|---------|----------|--------|-------|
| `smoke` | 10 min | 10 | any |
| `gate` | 4 h | 20 | 700, 701, 702 |
| `baseline` | 1 h | 1 | 700 |

Run the smoke profile:

```bash
python ml/balance.py --profile smoke
```

Run the gate profile (three seeds, FAIL if any seed fails):

```bash
python ml/balance.py run --profile gate
```

## Thresholds

Default thresholds live in `ml/balance.py` (`DEFAULT_THRESHOLDS`). Override
with:

```bash
python ml/balance.py run --profile gate --thresholds my_thresholds.json
```

Thresholds are provisional until the owner confirms them (issue #537).

## Report reading

The report `balance/balance_report.json` contains per-scenario results:

- `status`: PASS / FAIL / SKIP
- `verdict`: overall result
- `metrics`: economy, combat, craft, market, liveness stats
- `exit_code`: 0 = PASS, 1 = FAIL, 2 = error

The companion page `balance/SUMMARY.md` provides a human-readable
summary of committed baselines.

## Scenarios

The gate exercises several scenarios that each independently verify a
gameplay subsystem. Scenarios that depend on unlanded work (NPC AI v2
#536) or missing telemetry (acquisition/drop rates #532, item and gold
conservation, companion damage share) are reported as `SKIP` with the
reason, never silently passed.