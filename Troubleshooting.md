# Troubleshooting

> Lint state: code claims verified at `repo@0fee93a` (v0.48.0, 2026-12-05); re-checked 2026-12-08 at `repo@4f94045` (v0.49.1). Later changes name their commit.

## Dashboard shows 0 players online

First check whether anything is actually connected:

```bash
curl http://localhost:8766/health
curl http://localhost:8766/api/state  # server.players_online, .connections
```

`0` with no agent processes running is **correct**. The count is live,
not historical. If a conductor run reports agents alive but the server
shows 0 connections, the agent tasks are wedged or dead: check
`soak_status.jsonl` (`supervisor_running` vs `alive`, frozen `episodes`)
and `soak.log` for tracebacks.

## Stale checkpoints

Checkpoints are local-only (all `*weights.json`/`ml_best.json` are
gitignored, none are shipped). Every save embeds git SHA, config hash,
and obs/action dims via the shared `src/ml/versioning.py` (linear and torch
alike). Shape mismatches warn and start fresh instead of crashing; git
or config drift prints version notes. If you see the warning on a file
you just trained, the env changed under it. Retrain the checkpoint.

## Ports already in use

Kill zombies first: stop every `python.exe` holding 8765/8766/8767,
then start the server. Two servers on one port = the second one crashes
with `OSError` at startup.

## World reset

Live tests and fresh training runs want a clean world: stop the server,
`echo '{}' > scores.json`, restart with `TEXTMMO_GM_SEED=700` in the
same shell session as the tests.

Updated 2026-12-08: `scores.json` alone no longer resets the world. At
`repo@c04d1eb` the server also keeps guilds, companions, arena, freight,
market, commissions, intel, claims and trust in their own files under
`TEXTMMO_DATA_DIR` (the README state table lists them), so a score reset
leaves those in place. Remove them too for a fully fresh world. A missing
or corrupt file of that set loads its `.1` backup with a warning; see
[[Configuration]] Save-file backups.

## Live tests are flaky on CI

Known and handled: broadcasts can stall past one window (re-sync via
`look`), and characters die while idling in hostile rooms (dungeon
tests re-sync and retry). If a new flake appears, capture which assert
and what the room snapshot actually contained. That pattern has always
pointed at a real timing or death issue, never a broken server.
