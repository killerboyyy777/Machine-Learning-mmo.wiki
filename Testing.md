# Testing

Suites live in `tests/`: 71 `test_*.py` scripts plus
`dash_browser_smoke.py`, `dash2_smoke.cjs` and the `npc_tick_fixture.py`
helper. They are stdlib + `websockets`; only the persistence, RND, runner and
eval suites import torch. Run from the repo root.

Source of truth for what CI actually runs:
`.github/workflows/tests.yml` and the other workflow files in
`.github/workflows/`. A test file existing in `tests/` does not mean a CI job
invokes it; the distinction is called out explicitly below.

## Offline (no server)

These suites need no running server. CI's `offline` job invokes 53 named
scripts (`python tests/test_<name>.py`, Python 3.12, no torch, no live
server):

| Area | Suites |
|------|--------|
| Server + snapshot | `test_server_unit` (XP, dungeon gen/seal, market tax, GM, companion sheets), `test_snapshot_contract`, `test_snapshot_additions` |
| Quests + env | `test_quest_grind` (variety + grind decay), `test_env_parsing` (commission lines, pack-mask fidelity), `test_env_reset`, `test_env_attack_mask`, `test_dungeon_descent` |
| Conductor | `test_conductor`, `test_conductor_run`, `test_pbt`, `test_curriculum`, `test_mode_seam`, `test_modes` |
| Rewards + policies | `test_reward_modes`, `test_scripted_bots`, `test_scripted_danger`, `test_training_loops`, `test_training_health`, `test_gm_unit` |
| Plugins + economy | `test_plugins`, `test_freight`, `test_guilds`, `test_guild_membership`, `test_guild_ranks`, `test_guild_vault`, `test_guild_audit`, `test_guild_transfers`, `test_guild_bot_role`, `test_guild_probe`, `test_companion_assist_cap` |
| Intel + NPC AI | `test_intel_store`, `test_intel_log`, `test_intel_query`, `test_npc_archetypes`, `test_npc_tick_parity`, `test_npc_ai_state`, `test_npc_ai_telemetry`, `test_npc_leash` |
| Arena | `test_arena_match`, `test_arena_ratings`, `test_arena_spectator`, `test_arena_spectator_edges` |
| Dashboard + TUI | `test_dashboard`, `test_tui` |
| Harness + security | `test_harness` (fake game server + real stdio subprocess), `test_mcp_client`, `test_security`, `test_exploit_regressions`, `test_flee` |
| Persistence + ops | `test_scores_backup`, `test_farm_resume`, `test_balance_harness` |

Updated 2026-11-21: the list was reconciled with the 53 scripts named in
`tests.yml`; the old page omitted most of the arena, guild, intel and NPC
suites.

Updated 2026-11-24: recounted the `test_*.py` scripts (71) and the standalone
suites not invoked by CI (12); the earlier totals of 67 and 8 were low.

### Existing but NOT invoked by CI

These twelve scripts exist and pass locally but are not called by any workflow
(including `release.yml`, which reruns only the first 27 offline tests and
adds no unique coverage):

- `test_arena_probe.py`
- `test_diversity.py`
- `test_dungeon_generator.py`
- `test_eval_rewards.py`
- `test_generalist.py`
- `test_league.py`
- `test_market_equilibrium.py`
- `test_open_mode.py`
- `test_plugin_inventory.py`
- `test_policy_budget.py`
- `test_repro.py`
- `test_transcript.py`

`npc_tick_fixture.py` is a helper used by other suites, not a standalone suite,
so it is not counted here. Run these twelve by hand when changing the code they
cover; the green CI badge does not cover them. This is a recorded limitation,
not a claim that CI checks them. The other 59 of 71 test scripts are invoked by
some workflow (the torch-only ones in the persistence job, the live ones in the
live job).

## Dashboard (node + headless Firefox)

Both run against a live server on a fresh `scores.json` (seed 700), using
Playwright's bundled Firefox (`python -m playwright install firefox`),
never a system browser:

```bash
echo '{}' > scores.json
TEXTMMO_GM_SEED=700 python server.py   # terminal 1
node tests/dash2_smoke.cjs             # terminal 2: inline JS against DOM stubs
python tests/dash_browser_smoke.py     # terminal 2: headless-Firefox render + screenshots
```

`dash2_smoke.cjs` keeps its old filename for history; it tests the canonical
`dashboard.html`. The `node-harness` job in `tests.yml` runs both (Node 22)
and uploads dashboard screenshots.

## Live (needs a server)

```bash
echo '{}' > scores.json
TEXTMMO_GM_SEED=700 python server.py   # terminal 1
python tests/test_live.py              # terminal 2: full protocol E2E
python tests/test_env.py               # terminal 2: ML env E2E
```

Rules: fresh `scores.json` (`{}`), same shell session for server + tests,
seed 700, kill zombie `python.exe` on 8765/8766/8767 first. Live tests use
full direction names and retry stalled broadcasts via `look`; the dungeon
section is death-resilient by design. The live job also runs a short soak
(`--agents 2 --duration 20 --min-agents 1`) and asserts the soak report's
`tables` block.

## Torch-only (persistence job)

The `persistence` job installs the CPU torch build and runs
`test_persistence`, `test_rnd`, `test_runners` and `test_eval_stats`. These
are the auth-independent, env-side and learning-math checks; the rest of the
suite deliberately stays torch-free.

## Balance gate (release)

`ml/balance.py` is separate from the soak: it drives a mixed-agent profile
against a live server and scores economy, combat, craft, acquisition,
guilds, arena, market, NPC AI v2 and liveness against the thresholds in
`DEFAULT_THRESHOLDS`. Fresh world, seed 700, same port rules as the live
tests:

```bash
python ml/balance.py matrix                 # offline: scenarios, profiles, skips
python ml/balance.py run --profile smoke    # 10 min, 10 agents
python ml/balance.py run --profile gate     # 4h, 20 agents, seeds 700/701/702
```

Exit 0 is PASS, 1 is FAIL, 2 is a harness or usage error. The default report
path is `balance/balance_report.json` (pass `--out` to write elsewhere; gate
runs are usually given `--out balance/gate_report_final.json
--save-measurements`). `tests/test_balance_harness.py` proves the evaluation
half offline. See [Balance](Balance) for profiles, coverage, thresholds and
how to read a report.

## CI (`.github/workflows/`)

There are nine workflow files:

- `tests.yml` (on push to master/`review/**`/`agent/**`/`fix/**` and PRs to
  master): `offline` (53 named suites, no server, no torch), `live` (fresh
  server seed 700, `test_live`, `test_env`, short soak smoke), `persistence`
  (CPU torch + four torch suites), `audit` (`pip-audit` on
  `requirements.txt`), `lint` (`ruff check .` and `black --check .`, pinned
  `black==24.8.0` / `ruff==0.6.9`), and `node-harness` (Node 22, Playwright
  Firefox, dashboard smoke).
- Lint gate ("no-new-violations black + ruff", vs the merge-base with
  master): black must not go clean-to-dirty, ruff must not gain violations,
  new files must be clean; mypy stays advisory. Legacy files are exempt. Only
  touched lines count.
- `soak.yml`: nightly 50-agent/1-hour conductor soak on the short-TTL
  overlay with `--slot` agent specs (default: one `linear` slot; repeat a
  slot to weight it; see ML-Guide), seed 700, `min-agents 40`, 90-minute
  job timeout; uploads metrics, status, `soak_report.json`, and the server
  log. The verdict stays liveness-based.
- `security.yml`: CodeQL (Python), dependency review and trufflehog on
  push/PR.
- `security-weekly.yml`: schedule-only weekly `pip-audit`.
- `release.yml`: on a `v*` tag, runs a 27-test offline subset, publishes the
  GitHub release with generated notes, and conditionally dispatches the
  metrics workflow when `PROFILE_DISPATCH_TOKEN` is set.
- `docker.yml`: builds the committed Dockerfile and proves the container
  comes up healthy (no game traffic).
- `docker-publish.yml`: pushes
  `ghcr.io/killerboyyy777/machine-learning-mmo` with `edge` and
  `edge-<shortsha>` on master pushes, `X.Y.Z` / `X.Y` / `latest` on `v*`
  tags.
- `automerge.yml`: auto-merges Dependabot patch/minor on green CI (its
  approve step is a no-op under current settings, so the merge does the
  work). Majors need a human.
- `label.yml`: `actions/labeler` driven by `.github/labeler.yml`.

Updated 2026-11-21: added `label.yml` (previously omitted), corrected the
job list, and recorded the eight standalone suites that CI does not invoke.

Pre-commit (`.pre-commit-config.yaml`): `pre-commit-hooks` v4.6.0
(trailing-whitespace, end-of-file-fixer, check-yaml,
check-added-large-files --maxkb=2000), black 24.8.0, ruff-pre-commit v0.6.9
(`ruff --fix` and `ruff-format`), mirrors-mypy v1.11.2
(`--ignore-missing-imports`), plus local fast tests (`test_server_unit`,
`test_quest_grind`, `test_dashboard`).

The release drafter was retired in #582: releases are tag-driven, so no
rolling draft notes exist to retitle.
