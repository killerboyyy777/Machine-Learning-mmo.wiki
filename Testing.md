# Testing

> Lint state: code claims verified at `repo@0fee93a` (v0.48.0, 2026-12-05); counts and CI jobs re-checked 2026-12-08 at `repo@4f94045` (v0.49.1). Later changes name their commit.

Suites live in `tests/`: 128 `test_*.py` scripts plus
`dash_browser_smoke.py`, `distributed_smoke.py`, `npc_tick_fixture.py`,
`dash2_smoke.cjs` and `dashboard_regressions.cjs`. They are stdlib +
`websockets`; only the persistence, RND, runner and eval suites import torch.
Run from the repo root.

Source of truth for what CI actually runs:
`.github/workflows/tests.yml` and the other workflow files in
`.github/workflows/`. A test file existing in `tests/` does not mean a CI job
invokes it; the distinction is called out explicitly below.

Two units are counted here. A unique test file is one `tests/test_*.py` path in
the tree, of which there are 128. A CI invocation is one workflow line that runs
`python tests/test_*.py`, counted once per job definition and not once per matrix
Python version, of which there are 129. `test_distributed.py` is invoked in both
`offline` and `persistence`, so the 129 invocations name 128 unique files.

## Offline (no server)

These suites need no running server. CI's `offline` job invokes 119 named
scripts (`python tests/test_<name>.py`, Python 3.12 and 3.14, no torch install,
no live server):

| Area | Suites |
|------|--------|
| Server + snapshot | `test_server_unit` (XP, dungeon gen/seal, market tax, GM, companion sheets), `test_snapshot_contract`, `test_snapshot_additions`, `test_territory_substrate` (region and density labels) |
| Quests + env | `test_quest_grind` (variety + grind decay), `test_env_parsing` (commission lines, pack-mask fidelity), `test_env_reset`, `test_env_attack_mask`, `test_dungeon_descent`, `test_dungeon_generator`, `test_ground_bounds` |
| Conductor | `test_conductor`, `test_conductor_run`, `test_pbt`, `test_curriculum`, `test_mode_seam`, `test_modes`, `test_mode_selector`, `test_generalist`, `test_league`, `test_torch_batch_loop`, `test_soak_args`, `test_distributed`, `test_agent_compare` |
| Rewards + policies | `test_reward_modes`, `test_scripted_bots`, `test_scripted_danger`, `test_training_loops`, `test_training_health`, `test_gm_unit`, `test_diversity`, `test_open_mode`, `test_policy_exit`, `test_policy_budget` |
| Plugins + economy | `test_plugins`, `test_freight`, `test_guilds`, `test_guild_membership`, `test_guild_ranks`, `test_guild_vault`, `test_guild_audit`, `test_guild_transfers`, `test_guild_bot_role`, `test_guild_probe`, `test_companion_assist_cap`, `test_market_equilibrium`, `test_plugin_inventory`, `test_craft_economy`, `test_tannery_fighter_material`, `test_bank_purse`, `test_bank_live`, `test_market_credit_restore`, `test_market_commission_loader_defects`, `test_companion_loader_defects`, `test_freight_loader_defects`, `test_guild_loader_defects`, `test_freight_identity` |
| Intel + NPC AI | `test_intel_store`, `test_intel_log`, `test_intel_query`, `test_npc_archetypes`, `test_npc_tick_parity`, `test_npc_ai_state`, `test_npc_ai_telemetry`, `test_npc_ambient` (flavor-only barks), `test_npc_leash` |
| Companion breeding | `test_trait_caps` (trait and cap helpers), `test_pet_breeding` (breeding math and gating) |
| Claims | `test_claim_trust` (claim store and trust model, no server), `test_claim_regret` (receiver-regret oracle harness) |
| Arena | `test_arena_match`, `test_arena_probe`, `test_arena_ratings`, `test_arena_spectator`, `test_arena_spectator_edges`, `test_arena_tournament` |
| Dashboard + TUI | `test_dashboard`, `test_tui`, `test_dashboard_exposure` |
| Harness + security | `test_harness` (fake game server + real stdio subprocess), `test_mcp_client`, `test_security`, `test_exploit_regressions`, `test_flee`, `test_repro`, `test_transcript`, `test_replay` |
| Persistence + ops | `test_scores_backup`, `test_farm_resume`, `test_botfarm_checkpoint_defects` (checkpoint save and load), `test_balance_harness`, `test_escrow_persistence`, `test_balance_profile_scope`, `test_scores_version`, `test_score_loader_defects` |
| Ops + config | `test_checkpoint_reload`, `test_ci_config`, `test_compose_packaging`, `test_json_encoding`, `test_metrics_route`, `test_source_policy`, `test_structured_log`, `test_telemetry`, `test_torch_plugin_slots`, `test_wheel_assets`, `test_audit_fixes`, `test_registry_corrupt`, `test_registry_backend`, `test_ml_config_load`, `test_smoke_bundle`, `test_ml_cli_guards`, `test_versioning`, `test_data_dir`, `test_src_layout`, `test_config_bounds`, `test_config_standard`, `test_loader_robustness`, `test_loader_new_state_defects`, `test_writer_failure` |

The separate `redis-client` job runs `test_registry_redis_client` (no server,
needs `requirements-redis.txt`), so it is not part of the 119 offline
invocations.

Updated 2026-12-08: v0.49.0 added `test_mode_selector.py` and
`test_arena_tournament.py` (`repo@3fd2f15`), `test_config_standard.py`
(`repo@3c117f0`) and `test_registry_redis_client.py` with its own
`redis-client` job (`repo@9b50883`). Totals are 128 unique files and 129
invocations: 119 offline, 2 live, 7 persistence and 1 redis-client.
`test_distributed.py` still runs in two jobs.

Updated 2026-12-05: v0.48.0 added `test_pet_breeding.py` (`repo@2467acd`,
[#1282](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/1282)) and `test_trait_caps.py` (`repo@61ff3f8`, [#1279](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/1279)), so the totals are 124
unique files and 125 CI invocations (116 offline). The 2026-12-04 counts were
122 and 123.

Updated 2026-12-04: the `tests.yml` at that date had 114 offline invocations, 2
live and 7 persistence invocations, 123 in CI overall. The 123 invocations
name 122 unique files because `test_distributed.py` runs in two jobs. Earlier
totals (53, 63, 73 and 109 offline) were low.

### No suite is manual

`test_policy_budget.py` runs in the `offline` job. All 128 `test_*.py`
files are invoked: 119 by `offline`, 2 by `live` (`test_live`, `test_env`),
7 by `persistence` (listed below) and 1 by `redis-client`. The counts add to
129 because `test_distributed.py` runs in both `offline` and `persistence`.

`npc_tick_fixture.py` is a helper used by other suites, not a standalone suite,
so it is not counted here.

## Dashboard (node + headless Firefox)

Both run against a live server on a fresh `scores.json` (seed 700), using
Playwright's bundled Firefox (`python -m playwright install firefox`),
never a system browser:

```bash
echo '{}' > scores.json
TEXTMMO_GM_SEED=700 python src/server.py   # terminal 1
node tests/dash2_smoke.cjs             # terminal 2: inline JS against DOM stubs
python tests/dash_browser_smoke.py     # terminal 2: headless-Firefox render + screenshots
```

`dash2_smoke.cjs` keeps its old filename for history; it tests the canonical
`src/dashboard.html`. The `node-harness` job in `tests.yml` runs all three
(Node 22) and uploads dashboard screenshots. Corrected 2026-12-05: `repo@6d66783`
([#1028](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/1028)) added `dashboard_regressions.cjs`; earlier text said two.

## Live (needs a server)

```bash
echo '{}' > scores.json
TEXTMMO_GM_SEED=700 python src/server.py   # terminal 1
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

The `persistence` job installs the CPU torch build and runs `test_persistence`,
`test_rnd`, `test_runners`, `test_eval_stats`, `test_eval_rewards`,
`test_her_fixes` and `test_distributed`. It also runs `distributed_smoke.py`
through `python -m torch.distributed.run --nproc_per_node=2`. These are the
auth-independent, env-side and learning-math checks; the rest of the suite
deliberately stays torch-free.

## Balance gate (release)

`src/ml/balance.py` is separate from the soak: it drives a mixed-agent profile
against a live server and scores economy, combat, craft, acquisition,
guilds, arena, market, NPC AI v2 and liveness against the thresholds in
`DEFAULT_THRESHOLDS`. Fresh world, seed 700, same port rules as the live
tests:

```bash
python src/ml/balance.py matrix                 # offline: scenarios, profiles, skips
python src/ml/balance.py run --profile smoke    # 10 min, 10 agents
python src/ml/balance.py run --profile gate     # 4h, 20 agents, seeds 700/701/702
```

Exit 0 is PASS, 1 is FAIL, 2 is a harness or usage error. The default report
path is `balance/balance_report.json` (pass `--out` to write elsewhere; gate
runs are usually given `--out balance/gate_report_final.json
--save-measurements`). `tests/test_balance_harness.py` proves the evaluation
half offline. See [Balance](Balance) for profiles, coverage, thresholds and
how to read a report.

## CI (`.github/workflows/`)

There are ten workflow files:

- `tests.yml` (on push to master/`review/**`/`agent/**`/`fix/**`/`test/**` and
  PRs to master): `offline` (119 named suites, no server, no torch install),
  `live` (fresh server seed 700, `test_live`, `test_env`, short soak smoke),
  `persistence` (CPU torch, seven torch suites and a torchrun smoke), `audit`
  (`pip-audit` on `requirements.txt`), `lint` (`ruff check .` and
  `black --check .`, pinned `black==24.8.0` / `ruff==0.6.9`), `node-harness`
  (Node 22, Playwright Firefox, dashboard smoke), and `redis-client` (Python
  3.12, `requirements-redis.txt`, `test_registry_redis_client`).
- Since `repo@8c28704` (PR [#1306](https://github.com/killerboyyy777/Machine-Learning-mmo/pull/1306),
  v0.49.0), every workflow action is pinned to a commit SHA rather than a
  mutable tag.
- Lint gate ("no-new-violations black + ruff", vs the merge-base with
  master): black must not go clean-to-dirty, ruff must not gain violations,
  new files must be clean; mypy stays advisory. Legacy files are exempt. Only
  touched lines count.
- `soak.yml`: nightly 50-agent/1-hour conductor soak on the short-TTL
  overlay with `--slot` agent specs. At `repo@0fee93a` the default set is
  `linear` twice, then `gather`, `dungeon`, `market` and `commissioner`
  (`repo@0c03bf0`, 2026-09-17, added the mixed set; `repo@444614a`,
  2026-09-26, dropped the retired `maker` slot). Earlier text said one
  `linear` slot. Seed 700, `min-agents 40`, 90-minute job timeout; uploads
  metrics, status, `soak_report.json`, and the server log. The verdict stays
  liveness-based.
- `security.yml`: CodeQL (Python), dependency review and trufflehog on
  push/PR.
- `security-weekly.yml`: schedule-only weekly `pip-audit`.
- `release.yml`: on a `v*` tag, calls `tests.yml` for the full suite, publishes
  the GitHub release with generated notes, and conditionally dispatches the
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
- `docs.yml`: an offline lychee link and anchor check over Markdown, codespell
  on tracked Markdown files, and a README render check. Push runs on the same
  branches as `tests.yml`; pull requests run when Markdown, `docs/`, the
  workflow or `tests/test_ci_config.py` changes.

Updated 2026-12-01: [#748](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/748) added `test/**` push triggers and the `area:ci`
label, and [#727](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/727) registered eleven standalone suites in CI.
`test_policy_budget.py` runs in `offline`, so no suite stays manual.

Pre-commit (`.pre-commit-config.yaml`): `pre-commit-hooks` v4.6.0
(trailing-whitespace, end-of-file-fixer, check-yaml,
check-added-large-files --maxkb=2000), black 24.8.0, ruff-pre-commit v0.6.9
(`ruff --fix` and `ruff-format`), mirrors-mypy v1.11.2
(`--ignore-missing-imports`), plus local fast tests (`test_server_unit`,
`test_quest_grind`, `test_dashboard`).

The release drafter was retired in [#582](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/582): releases are tag-driven, so no
rolling draft notes exist to retitle.
