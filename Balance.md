# Balance gate

> Lint state: code claims verified at `repo@0fee93a` (v0.48.0, 2026-12-05); scale evidence re-checked 2026-12-08 at `repo@4f94045` (v0.49.1). Later changes name their commit.

The release gate (`src/ml/balance.py`, originally [#537](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/537), first exercised in
the v0.17 release) runs a mixed-agent profile against a live server and scores
economy, combat, craft, acquisition, guilds, arena, market, NPC AI v2 and
liveness against the thresholds in `DEFAULT_THRESHOLDS`. It exits with code 0
on PASS, 1 on FAIL, and 2 on harness or usage error. The report defaults to
`balance/balance_report.json`; gate runs use
`--out balance/gate_report_final.json --save-measurements`.

Source of truth: `src/ml/balance.py` (profiles, scenarios, thresholds, evaluator),
`src/ml/guild_probe.py`, `src/ml/arena_probe.py`. No threshold moved across the
v0.15-v0.17 gates; the defaults at `repo@0fee93a` still match the table below,
which is the release contract.

Updated 2026-12-05: the v0.48.0 four-hour, three-seed gate returned PASS at
`repo@0fee93a`, with 134 pass, 0 fail, 27 skip and `blocking_fail=0`. The worst
seed held civilian deaths at 1.240/h and wild deaths at 6.776/h, both above the
0.25/h worst-seed floor. The v0.17 figures below remain the first recorded
contract.

Added 2026-12-08: `balance.py scale-evidence` (`repo@87b350c`,
[#1238](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/1238),
v0.49.0) compares same-seed single-rank and multi-rank measurements and
writes a `ml_distributed_scale_evidence/v1` report. Fingerprints must match
exactly; episodes, score and survival allow 5 percent; throughput is review
evidence only. `repo@32c236b` requires both observed per-agent step counts.
The command never changes a gate verdict, and no default threshold moved
through v0.49.1.

No four-hour multi-seed report or measurements file was committed for
v0.49.0. At `repo@d38b8fe`, `balance/` held only `baseline-08f7453.json`;
the v0.48.0 PASS above remains the latest recorded gate verdict.

## Profiles

| Profile | Duration | Agents | min_agents | Seeds | Required coverage |
|---------|----------|--------|------------|-------|-------------------|
| `smoke` | 10 min | 10 | 8 | 700 | combat, craft, market, liveness |
| `gate` | 4 h | 20 | 16 | 700, 701, 702 | economy, combat, craft, acquisition, guilds, arena, market, liveness, npc_ai_v2 |
| `stability` | 24 h | 20 | 16 | 700, 701, 702 | economy, combat, craft, market, liveness, progression |
| `baseline` | 1 h | 20 | 16 | 700 | economy, combat, craft, market, liveness |

`min_agents` in a profile doubles as the `liveness.min_agents` override
(default 10). `smoke` excludes economy because 10 minutes is shorter than
treasury convergence and overrides `craft.min_completions` to 0.
`stability` overrides the drift slopes to 1e-4 and
`min_population_ratio` to 0.8. `gate` includes the `progression` and `party`
scenarios but excludes them from required coverage because they are
observational only (see below).

Updated 2026-11-21: coverage columns taken from `PROFILES` in
`src/ml/balance.py`; the earlier page omitted acquisition, guilds, arena and NPC
AI v2 and did not list `min_agents`.

Run the smoke profile (a subcommand is required):

```bash
python src/ml/balance.py run --profile smoke
```

Run the gate profile. Each of the three seeds lasts four hours, so the full
run takes twelve hours; the median seed decides.

```bash
python src/ml/balance.py run --profile gate
```

A multi-seed profile scores each thresholded metric once against the median
of its per-seed values (`statistics.median`; `is` checks use a strict-majority
rule, 2*true > len). Per-seed rows stay in the report as non-blocking
evidence: `evaluate_profile` rewrites them to `blocking: false` and appends
aggregate rows such as `<check>.median`. The two combat death-rate floors
also keep a blocking worst-seed guard at 0.25/h
(`combat.wild_deaths_per_hour.worst_seed` and
`combat.civ_deaths_per_hour.worst_seed`), taking the minimum of the seed
values, so one quiet seed cannot be averaged away. The verdict is FAIL iff
`blocking_fail > 0`.

Updated 2026-11-21: named `WORST_SEED_DEATHS_PER_HOUR_MIN` and the evaluator
rules (`_median_across`, `_median_row`, `_worst_seed_row`).

## Thresholds

Defaults live in `src/ml/balance.py` (`DEFAULT_THRESHOLDS`). Override with:

```bash
python src/ml/balance.py run --profile gate --thresholds my_thresholds.json
```

All default thresholds, by check id (op, limit, blocking):

| Check id | Op | Limit | Blocking |
|----------|----|-------|----------|
| `conservation.items_drift` | <= | 0.0 | yes |
| `conservation.gold_drift` | <= | 0.0 | yes |
| `treasury.band` | <= | 10.0 | yes |
| `treasury.sink_grew` | is | True | yes |
| `treasury.not_monotonic` | is | False | yes |
| `combat.civ_deaths_per_hour` | >= | 0.5 | yes |
| `combat.civ_death_share` | <= | 95.0 | yes |
| `combat.wild_deaths_per_hour` | >= | 0.5 | yes |
| `combat.deaths_per_kill` | <= | 1.5 | yes |
| `combat.deaths_per_hour` | >= | 0.5 | no |
| `combat.companion_damage_share` | in | [20, 40] | yes |
| `craft.input_loss` | <= | 0.0 | yes |
| `craft.refund_excess` | <= | 0.0 | yes |
| `craft.negative_inventory` | <= | 0 | yes |
| `craft.completions` | >= | 1 (0 in `smoke`) | yes |
| `market.median_spread` | <= | 25.0 | yes |
| `market.trade_volume` | >= | 1 | yes |
| `market.wash_trades` | <= | 0 | yes |
| `acquisition.drop_rate` | >= | 0.0 | yes |
| `guilds.count` | >= | 1 | yes |
| `guilds.members` | >= | 2 | yes |
| `guilds.vault_gold_in` | >= | 1 | yes |
| `guilds.vault_gold_out` | >= | 1 | yes |
| `guilds.vault_items` | >= | 1 | yes |
| `guilds.audit_entries` | >= | 6 | yes |
| `guilds.conservation` | <= | 0.0 abs drift | yes |
| `guilds.gold_conserved` | is | True | yes |
| `arena.pairs_matched` | is | True | yes |
| `arena.matches_completed` | >= | 2 | yes |
| `arena.rating_conserved` | is | True | yes |
| `arena.gold_delta` | <= | 0.0 abs | yes |
| `arena.items_delta` | <= | 0 abs | yes |
| `arena.civ_deaths` | <= | 0 | yes |
| `arena.wild_deaths` | <= | 0 | yes |
| `arena.determinism` | is | True | yes |
| `liveness.min_agents` | >= | 10 (profile override) | yes |
| `npc_ai_v2.telemetry_present` | is | True | yes |
| `npc_ai_v2.aggro_acquired` | >= | 1 | yes |
| `npc_ai_v2.flee_consistency` | <= | 0.0 | yes |

Two further defaults are configuration, not direct checks:
`treasury.steady_after_s = 1800.0` (warmup) and `determinism.enabled = True`.
The guild, arena and acquisition floors are probe floors: they prove those
subsystems ran, they are not balance targets.

Updated 2026-11-21: the old page listed only the combat, craft, market,
treasury and liveness subset.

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

`balance/SUMMARY.md` was deleted along with the committed reports ([#581](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/581)).
The surviving committed artifact is `balance/baseline-08f7453.json`, the
reference capture pinned by `DEFAULT_BASELINE` and read by
`tests/test_balance_harness.py`.

## Scenarios

`src/ml/balance.py` defines 12 scenarios: 10 thresholded and 2 observed-only
(`observed_only: True`). The thresholded set is economy ([#537](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/537)), combat ([#537](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/537)),
craft ([#501](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/501)), market ([#537](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/537)), liveness ([#537](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/537)), determinism ([#537](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/537)), acquisition
([#532](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/532)), guilds ([#588](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/588)), arena ([#656](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/656)) and npc_ai_v2 ([#536](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/536)). At `repo@0fee93a`,
no scenario was hard-skipped as unlanded; a probe that cannot run fails its
required coverage instead of passing on absence of evidence.

Updated 2026-12-07: `determinism` is in the `gate` scenario list but not in
its required coverage. At `repo@d38b8fe` the gate leaves `--repeats` at its
default of 1 and skips
`determinism.same_seed` on all three seeds because two runs of one seed diverge
(roadmap [#1238](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/1238)).

NPC AI v2 ([#536](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/536)) and acquisition/drop-rate telemetry ([#532](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/532)) are both present
in `SCENARIOS` and both in the gate profile's required coverage. NPC AI v2
checks that telemetry is present (`npc_ai.since > 0`), that aggro was acquired
at least once, and that flee consistency has no drift. Acquisition measures
`drop_rate = earned / attempts` from the boss source. A missing telemetry
block reports a skip for that specific check, not a silent pass.

Updated 2026-11-21: removed the stale claim that [#536](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/536) and [#532](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/532) are skipped.

The `progression` and `party` scenarios are observational only. Progression
records quest completions and the level curve, but the server exposes score,
not xp/hour, so there is no threshold to fail. Party records solo versus
group dungeon clears, but aggro attribution and revive spend are not exposed,
so its missing metrics cannot be scored. Both report `status: observed` when
data is present, and neither appears in the gate profile's required coverage;
their absence is therefore not a release-gate failure. `determinism` is also
outside required coverage (see the 2026-12-07 note above). `stability` includes
`progression` in coverage as observed evidence.

### Guild probe ([#588](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/588))

`src/ml/guild_probe.py` is a deterministic probe, not bot play: it walks to the
smithy, gathers an item, founds a guild, invites and joins a member, deposits
6 gold and withdraws 2, deposits and withdraws an item, reads 20 audit
entries, withdraws the rest, disbands, and rechecks drift and the empty
world. Measurement uses the peak snapshot while the vault holds both gold
and an item. All eight checks are blocking: charter (`guilds.count >= 1`),
membership (`>= 2`), vault deposits and withdrawals (`vault_gold_in >= 1`,
`vault_gold_out >= 1`, `vault_items >= 1`), audit entries (`>= 6`), drift
(`guilds.conservation <= 0`, identity
`in_total - out_total - vault_total`) and `guilds.gold_conserved is True`.
`guilds` is required coverage in the gate profile; a skip is a blocking
`coverage.guilds` failure. The probe module's own docstring still says
([#589](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/589)); the scenario and gate wiring use [#588](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/588).

### Arena probe ([#656](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/656))

`src/ml/arena_probe.py` drives two scripted 2v2 matches per seed with fresh
fighters (team 1 attacks, team 2 idle) and asserts pairing, completion (a
draw does not count), a zero-sum rating change, no gold or item movement, no
civilian or wild death-counter movement, and the same result fingerprint for
both identical matches. Its eight checks are the `arena.*` rows in the table
above, all blocking. `arena` is required coverage in the gate profile; a
skip is a blocking `coverage.arena` failure.

## Combat floors

Two numbers decide whether the world is dangerous enough, and both are
minimums with no ceiling:

- civilian deaths >= 0.5/h and wild deaths >= 0.5/h, with a worst-seed
  guard of 0.25/h
- deaths per kill <= 1.5

The v0.12.0 gate passed at medians of 0.839 civilian and 2.317 wild
deaths per agent-hour, 0.273 deaths per kill, and a companion damage
share of 33.7%. Gear was absorbing the entire damage roll of starter mobs
(2-3 attack against 3-4 defense), so an equipped level-1 agent took exactly
zero damage and the floors were unreachable without an agent bug. A landed
hostile hit has cost at least 1 HP since the v0.12.0 gate. If a future gate
shows low deaths, check
that rule before touching respawn rates. Respawn only moves deaths between the
two zones; it does not create them.

The companion cap is structural rather than a per-mob ceiling: the pet
rides the owner's own attack swing and never attacks on its own clock.
The share is `S*k/(1+S*k)` where `k` is the pet owners' slice of all
player damage, because the metric divides by server-wide damage while
only some agents own a pet. On a seed where five of twenty agents have a
pet, `k` is around 0.15 and a fraction near 2.4 lands the share in the
high twenties to mid thirties.

Single seeds vary by three to four times on byte-identical code, which is
why the gate is three seeds and a median rather than one run.
