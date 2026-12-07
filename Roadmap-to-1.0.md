# Roadmap to v1.0.0

> Lint state: checked 2026-12-07 at `repo@d38b8fe` (master, after the 0.49.0 version bump; no v0.49.0 tag).

This is the living feature roadmap from v0.49.0 to the first major release. It lists features only. Bug fixes, hardening and regressions come before features and never appear here. Add new features at any time, split or reorder them, and change any entry as evidence accumulates. A breaking change goes straight to the next major version.

## Versioning policy

- A release that adds one or more features bumps the minor: `x.y.z` becomes `x.(y+1).0`.
- A release containing only fixes bumps the patch: `x.y.z` becomes `x.y.(z+1)`.
- A breaking change, and the first major release itself, becomes `x+1.0.0`. For this repository that means v1.0.0.
- A fix to a defect in a tagged version ships in its own patch release. A fix to an unshipped feature completes that feature and ships in the feature release.

## Balance validation policy

Treat world and gameplay balance as a release gate, not a follow-up task. Every release that changes gameplay, the economy or agent behaviour must pass the following before its tag.

- Run the gate on at least three seeds. Each run must be long enough to cover several full world cycles and respawn windows. A single twenty-five-minute probe shows direction only. It cannot decide deaths per kill, price equilibrium or long-run progression.
- Keep one `measurements-gate-<seed>.json` per seed and compare against the established bands. The civ seed is the noisy floor and the wild seed is the stable reference. Do not tune against the noisy floor alone.
- For economy changes, measure gold velocity as faucet minus sink, market clearing prices and bank balances. Ship a new faucet with a matching sink in the same release, never in a promised later one.
- For agent and training changes, compare reward, survival, diversity and policy health against the previous release at equal wall clock and equal step budget. A feature that improves one band by breaking another does not ship.
- Before v1.0.0, run a final multi-seed, multi-hour world and gameplay campaign and record the resulting numbers as the v1.0 baseline. Once that campaign starts, no feature lands. Any tuning restarts it.

The detailed mechanics live in [[Balance]] and [[Game-Systems]]. [[Testing]]
explains how to run and read a gate.

## Release sequence

### v0.49.0, mode engine and tooling (minor)

Status 2026-12-07: `repo@d38b8fe` on master carries the 0.49.0 version bump
(`repo@ed8ecd5`) and merges for [#66](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/66) (`repo@3fd2f15`), [#315](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/315) (`repo@3c117f0`),
[#317](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/317) (`repo@e13a29c`), the opt-in PBT soak CLI (roadmap [#1226](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/1226),
`repo@2c5fbce`) and determinism/throughput tooling (roadmap [#1238](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/1238),
`repo@87b350c`). No v0.49.0 tag existed at that commit, so the entries stay
open until the tag ships.

- [#66](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/66) Game modes program, first half. Add the engine and mode seam plus tournament and season structure on top of the arena that already exists.
- [#315](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/315) Single-file named-knob config standard.
- [#317](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/317) Lineage dashboard widgets, generations and prolific parents.
- [#1226](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/1226) Opt-in PBT soak CLI. Add a `--pbt` flag, off by default, that enrolls spawned and resumed agents, reports one fitness per episode, and emits exploit and reload events. It needs per-agent checkpoints for weight copying, an episode reward vector for goal-weighted fitness, and dead-member pruning.
- [#1238](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/1238) End-to-end determinism and throughput evidence for the distributed scale gate. Add an opt-in validation that runs one fixed-seed, bounded workload on one rank and several ranks at the same per-agent step budget. Record reward and score, survival, checkpoint fingerprints and actual per-agent steps, with documented tolerance where exact equality is not expected. Compare throughput against the single-node baseline and save machine-readable measurements with the release evidence. Keep the two-rank smoke test for collective correctness and do not turn noisy absolute timing into a unit-test assertion. Prerequisite: separate wall-clock fields from simulation state in the `src/ml/balance.py` fingerprint before determinism can become a gate check. At `repo@d38b8fe`, two runs of one seed diverge, so the gate sets `--repeats 1` and skips `determinism.same_seed` on all three seeds. Throughput evidence exists only as manual gate measurements, not a formal check.

Balance gate: switching modes must not leak state between runs, and tournament ratings must converge under a fixed population across several seasons.

### v0.50.0, competition and replay (minor)

- [#66](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/66) Game modes program, second half. Add MOBA and tower defense on the new seam.
- [#629](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/629) Transcript replay for equal-cost comparison. Compare a language model and RL on the same canonical trace at equal wall clock. The result stays informational and never fails CI.
- Spectator and bracket views for tournaments.

Balance gate: give every new mode its own multi-seed campaign before the release. A mode with a degenerate dominant strategy does not ship.

### v1.0.0, first major (major)

- The mode engine and config format become stable. Legacy adapters may remain for one deprecation cycle.
- Seasons and tournaments become the default way to play.
- Full documentation and wiki sync, themed release notes, all milestones closed.
- Final multi-seed, multi-hour balance campaign, with the recorded numbers becoming the v1.0 baseline.

The major bump comes from the stable engine contract and the breaking config change, not from the accumulated features.

## Concepts not yet planned

These are candidates rather than commitments. Add any of them to a release above when the evidence supports it. For [#25](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/25), [#27](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/27), [#309](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/309), [#310](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/310) and [#311](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/311), the lead decision in the project brief keeps them deferred until each has a paired source or sink, a stable band and a ready seam.

- [#25](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/25) Faction territory control. v0.47.0 delivered labels, not control. Control would move gold and spawn access, so it needs a liability rule and an upkeep sink. The gate must measure gold velocity and spawn access on several seeds. The conditional mid-ring room growth path may also need a re-baseline.
- [#27](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/27) Seasonal world events, invasions and resource rushes. A resource rush needs a matching sink before the gate will accept its faucet. Stability must hold through a full cycle on several seeds. A world chronicle could record major events for replay and dashboard views.
- [#309](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/309) Proximity party synergy through exchange and contagion. Party members standing near each other would share regen and buffs up to a cap. It compounds with the ally, teamwork and companion bonuses, so the gate must measure the combined effect against the survival and progression bands.
- [#310](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/310) NPC personality archetypes plus a relationship matrix. Per-pair affinity weights change which targets NPCs pick, so retargeting moves the death distribution. The gate must show that deaths per kill stays inside the band across seeds before the matrix lands.
- [#311](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/311) World-clock environmental rhythm. A global oscillator would drive spawn rates, loot and risk-zone intensity. It needs a full-cycle stability run on several seeds, with each affected rate inside its band throughout the cycle.
- [#307](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/307) Vitality scalar for agent and pet health. It was listed in v0.48.0 and did not ship. It needs a health signal shared by agents and companions, plus a survival band that covers both.
- [#308](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/308) Mood-coupled upkeep and neglect mechanics. It was listed in v0.48.0 and did not ship. It needs a stable mood signal and a gate for gold velocity and survival before it returns to the sequence.
- [#40](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/40) Hierarchical RL, manager and worker. GCRL provides the goal substrate, but the subgoal vocabulary and termination critic are undefined. It stays parked until both are specified.
- [#42](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/42) Multi-agent RL, MAPPO and QMIX. Communication channels would change observations and the protocol, and the centralized critic has no data seam.
- [#43](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/43) Meta-learning, MAML and Reptile. There is no task distribution, meta-batch or meta-optimizer. The dungeon generator produces floor plans, not training tasks.
- [#44](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/44) Evolutionary agents, NEAT and CMA-ES. The issue makes this conditional on gradient methods failing, which the v0.44.0 gate did not show. It needs a new dependency and a speciation design.
- [#365](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/365) Multi-character agents, one brain controlling several characters. It needs a session model for several characters per connection and a decision on per-character versus per-brain attribution. It also overlaps [#42](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/42).
- [#41](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/41) LM-guided RL, where the language model proposes actions and RL executes them. No provider, model, price or bounded fixture exists yet, and CI must not call an API, so this stays a concept.
- [#323](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/323) An in-process single-exe test baseline with no ports.
- [#322](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/322) Optional visual dashboard. It stays parked, opt-in, and may live in a separate repo.
- Market maker and liquidity bots to stabilise thin order books.
- Player-authored scenario packs using the existing plugin system.
- A training-health dashboard that plots reward, survival and diversity across releases.
- A cross-release telemetry schema so old and new runs can be compared directly.
- Quest chains generated from world events and faction territory.
- Agent tournaments with Elo and published brackets, reusing the arena.
- Deterministic seed pins per release for reproducible balance comparisons.
- A standard soak-report format recording gates, bands and pass or fail per seed.
- [#24](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/24) ML relative-position and threat-assessment observations. It needs a server threat and position data seam before its observation shape can change, so it leaves v0.43.0.
- [#348](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/348) System-wide gear and character power score, level-weighted. The owner decision of 2026-11-25 keeps it durably parked in milestone 13 with no consumer. If it is ever built, it stays in the display layer and never enters agent observations.
- [#156](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/156) GE tax-funded item sink. It spends the same reserve sink that funds bank interest, so the two compete.
- [#20](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/20) Optional SQLite persistence for scores and world state. It stays parked until a bottleneck arrives.
- Incremental module splitting, engineering debt rather than a feature. Extract stateless persistence and finite-value helpers from `src/server.py` first, then split other modules one slice at a time when work touches them. This is not a roadmap commitment. The gate for each slice is the offline suites green, with changes limited to imports and re-exports only.

## Living document

This roadmap is deliberately incomplete. Bugs never appear here. A fix ships in the next patch release regardless of the feature schedule. Balance gates are part of every feature release and cannot be waived for schedule pressure. When the plan changes, update this page rather than starting a second roadmap.