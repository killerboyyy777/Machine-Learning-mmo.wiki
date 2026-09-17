# Testing

Suites live in `tests/` (stdlib + `websockets`; torch only for the
persistence/RND/runner suites). Run from the repo root.

## Offline (no server)

```bash
python tests/test_server_unit.py   # XP, dungeon gen/seal, market tax, GM
python tests/test_quest_grind.py   # quest loops decay (variety + curve)
python tests/test_conductor.py     # registry/churn/supervisor/mixer/PBT
python tests/test_reward_modes.py  # xp/econ/score reward math
python tests/test_scripted_bots.py # baseline policies pick sane actions
python tests/test_pbt.py           # exploit/explore mechanics
python tests/test_curriculum.py    # stage gating + auto-advance
python tests/test_rnd.py           # curiosity bonus/persistence (torch)
python tests/test_runners.py       # env_factory + policies (torch)
python tests/test_env_reset.py     # reset timeouts (no hangs)
python tests/test_dashboard.py     # dashboard markup/JS consistency
python tests/test_eval_stats.py    # paired stats + version handshake (torch import)
python tests/test_persistence.py   # save/load round-trips (torch)
python tests/test_scores_backup.py # scores rotation + recovery, server flags
```

## Live (needs a server)

```bash
echo '{}' > scores.json
TEXTMMO_GM_SEED=700 python server.py   # terminal 1
python tests/test_live.py              # terminal 2: full protocol E2E
python tests/test_env.py               # terminal 2: ML env E2E
```

Rules: fresh `scores.json` (`{}`), same shell session for server +
tests, seed 700, kill zombie `python.exe` on 8765/8766/8767 first.
Live tests use full direction names and retry stalled broadcasts via
`look`; the dungeon section is death-resilient by design (characters die
while idling — the test re-syncs and retries).

## CI (`.github/workflows/`)

- `tests.yml`: offline job, live job (fresh server, seed 700),
  persistence job (torch), pip-audit job.
- `soak.yml`: nightly 50-agent/1-hour conductor soak with metrics
  artifact; fails below the alive gate.
- `release.yml`: tag `vX.Y` → smoke test → GitHub release.
- `automerge.yml`: approves + auto-merges Dependabot patch/minor on
  green CI. Majors need a human. Blocked until the repo is public/Pro
  (allowlist + auto-merge don't apply on private free tier).
- `release-drafter.yml`: rolling draft notes grouped by `area:*` labels.
- Pre-commit (`.pre-commit-config.yaml`): black, ruff, mypy, fast tests.
