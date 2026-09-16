# Troubleshooting

## Dashboard shows 0 players online

First check whether anything is actually connected:

```bash
curl http://localhost:8766/health
curl http://localhost:8766/api/state  # server.players_online, .connections
```

`0` with no agent processes running is **correct** — the count is live,
not historical. If a conductor run reports agents alive but the server
shows 0 connections, the agent tasks are wedged or dead: check
`soak_status.jsonl` (`supervisor_running` vs `alive`, frozen `episodes`)
and `soak.log` for tracebacks.

## A run freezes a few minutes in

Classic cause (fixed): `Mixer.rebalance()` used to loop forever on
uniform reward signal — every floor over target pops onto itself. If you
see 100%-CPU spin with a frozen status file on old code, update; the
current donor/receiver pass always terminates.

## Player count grows without bound

Classic cause (fixed): stopping a task never closed its env, so each
churn death left a ghost socket with a live reader — the server saw a
healthy logged-in player forever. Rule of thumb: server `connections`
should track conductor `alive`. If they diverge upward, check that task
shutdown closes envs (`AgentTask.aclose`).

## Agents can't (re)login: "already in use"

A disconnect cleanup was skipped, leaking the name lock. Current code
clears `logged_in` first and always pops the entry (`except
BaseException` — `CancelledError` is not an `Exception`). If you see it:
restart the server (locks are in-memory) and check `server.log` for
traceback noise in the connection handler.

## Stale checkpoints

Checkpoints embed git SHA, config hash, and obs/action dims
(`checkpoint_version()`). Shape mismatches warn and start fresh instead
of crashing. The repo's checked-in `ml_best.json` files predate the
quest/curriculum expansions — expect the warning; retrain.

## Ports already in use

Kill zombies first: stop every `python.exe` holding 8765/8766/8767,
then start the server. Two servers on one port = the second one crashes
with `OSError` at startup.

## World reset

Live tests and fresh training runs want a clean world: stop the server,
`echo '{}' > scores.json`, restart with `TEXTMMO_GM_SEED=700` in the
same shell session as the tests.

## Live tests are flaky on CI

Known and handled: broadcasts can stall past one window (re-sync via
`look`), and characters die while idling in hostile rooms (dungeon
tests re-sync and retry). If a new flake appears, capture which assert
and what the room snapshot actually contained — that pattern has always
pointed at a real timing or death issue, never a broken server.
