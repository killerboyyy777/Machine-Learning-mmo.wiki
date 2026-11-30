# Roadmap to v1.0.0

This is the living feature roadmap from the v0.41 line to the first major release. It lists features only. Bug fixes, hardening and regressions come before features and never appear here. Add new features at any time, split or reorder them, and change any entry as evidence accumulates. A breaking change goes straight to the next major version.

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

The detailed mechanics live in [Balance](Balance.md) and [Game-Systems](Game-Systems.md). [Testing](Testing.md) explains how to run and read a gate.

## Release sequence

### v0.41.2, fix wave (patch)

No features. This release lands the backlogged and audited fixes, the `TEXTMMO_DATA_DIR` override and the release version guard, then exercises the first OIDC PyPI publish. It is a patch because it adds no feature.

### v0.42.0, economy depth and storage (minor)

- #17 Crafting Economy Phase 2, gathering leftovers.
- #18 Crafting Economy Phase 3, crafting mastery.
- #153 Bank and purse with interest, an HSB-inspired gold store and sink.

Balance gate: run a full multi-seed economy campaign. Interest pays out of available treasury gold, clamps at zero and cannot mint gold by default. The gather-to-craft-to-sell margin must not reopen the buyback faucet.

### v0.43.0, distribution, docs and observations (minor)

- #841 Standalone server bundle attached to GitHub releases.
- #141 Documentation quality checks for links, spelling and README rendering.
- #986 Expose ammo effect state to ML observations.

Balance gate: observation changes must not move agent performance bands beyond run-to-run noise, and the replay path must stay deterministic across seeds.

### v0.44.0, replay and agent cognition, first wave (minor)

- #28 Historical replay system, which records sessions for deterministic playback with equal recorded wall clock. This stays informational and never becomes a ranking signal.
- #39 Goal-conditioned RL with HER. The goal vector stays trainer-side, so the observation contract does not change.
- A new agent comparison step runs at equal step budget and equal wall clock on ten paired seeds. It checks reward, survival, diversity and policy health and reports reward hacking or diversity collapse directly.

Balance gate: compare against the previous policy at equal step budget and equal wall clock. World bands stay as they are while the comparison bands remain provisional.

### v0.45.0, agent diversity and population churn (minor)

- Add a churn-diversity check to the agent comparison gate. It reads action history by PBT incarnation and blocks when late generations collapse into fewer actions than early ones. The bound stays provisional until a multi-seed campaign settles it.
- Add an archetype-dominance check. It maps ladder entries to the trainer's opt-in generalist archetype and blocks when one archetype holds more than a fixed share of the ladder. Archetypes stay trainer-side and informational outside the gate.
- Keep the existing reward, survival, diversity, timing and policy-health checks unchanged. Gameplay, observations, actions and the protocol do not change.

The five cognition features originally listed here are parked under Concepts not yet planned. A read-only review before the release found that none has a ready seam or a gate that could validate it in one cycle. Balance decides the order, not the calendar.

Balance gate: run a multi-seed training-health comparison on the existing ten paired seeds. Population and churn settings must not collapse diversity, and no single archetype may dominate the ladder. The world gate still runs on three seeds.

### v0.46.0, scale (minor)

- #74 Horizontal conductor scaling.
- #70 Distributed training support with Ray and torchrun.

Balance gate: scaling must preserve determinism at a fixed seed and leave the per-agent step budget unchanged. Measure throughput against the single-node baseline.

### v0.47.0, world and society (minor)

- #25 Factions and territory, shared resources across organizations, building on the delivered guild system.
- #27 Seasonal world events, invasions and resource rushes.
- #309 Proximity party synergy through exchange and contagion.
- #310 NPC personality archetypes plus a relationship matrix.
- #311 World-clock environmental rhythm.
- #320 Ambient state-derived NPC expression.
- #627 Deception and claim trust. Add an unverified claim channel beside the verified intel store, which stays as it is. Receivers choose who to believe. The experiment compares always-trust, always-ignore and learned policies on the same seeds. The owner decision of 2026-11-30 puts this in v0.47.0.

Balance gate: pair event-driven resource spikes with matching sinks. Faction bonuses must not compound into runaway power, and world-clock effects must stay stable across a full cycle on several seeds. For #627, tie each claim to a decision that already has value and put a cost on sending, so noise does not become the equilibrium. Measure receiver regret against an oracle for the three policies on the same seeds.

A world chronicle could record major events for replay and dashboard views.

### v0.48.0, creatures and lineage (minor)

- #304 Pet breeding from gated reproduction.
- #305 Trait inheritance helper with beta-skewed mutation.
- #306 Bounded evolvable caps.
- #307 Vitality scalar for agent and pet health.
- #308 Mood-coupled upkeep and neglect mechanics.

Balance gate: breeding lines must not produce unbounded stats. Check cap bounds over a long multi-generation run on several seeds.

### v0.49.0, mode engine and tooling (minor)

- #66 Game modes program, first half. Add the engine and mode seam plus tournament and season structure on top of the arena that already exists.
- #315 Single-file named-knob config standard.
- #317 Lineage dashboard widgets, generations and prolific parents.

Balance gate: switching modes must not leak state between runs, and tournament ratings must converge under a fixed population across several seasons.

### v0.50.0, competition and replay (minor)

- #66 Game modes program, second half. Add MOBA and tower defense on the new seam.
- #322 Optional visual dashboard, opt-in and possibly in a separate repo.
- Spectator and bracket views for tournaments.

Balance gate: give every new mode its own multi-seed campaign before the release. A mode with a degenerate dominant strategy does not ship.

### v1.0.0, first major (major)

- The mode engine and config format become stable. Legacy adapters may remain for one deprecation cycle.
- Seasons and tournaments become the default way to play.
- Full documentation and wiki sync, themed release notes, all milestones closed.
- Final multi-seed, multi-hour balance campaign, with the recorded numbers becoming the v1.0 baseline.

The major bump comes from the stable engine contract and the breaking config change, not from the accumulated features.

## Concepts not yet planned

These are candidates rather than commitments. Add any of them to a release above when the evidence supports it.

- #40 Hierarchical RL, manager and worker. GCRL now provides the goal substrate, but the subgoal vocabulary and termination critic are undefined. It stays parked until both are specified.
- #42 Multi-agent RL, MAPPO and QMIX. Communication channels would change observations and the protocol, and the centralized critic has no data seam.
- #43 Meta-learning, MAML and Reptile. There is no task distribution, meta-batch or meta-optimizer. The dungeon generator produces floor plans, not training tasks.
- #44 Evolutionary agents, NEAT and CMA-ES. The issue makes this conditional on gradient methods failing, which the v0.44.0 gate did not show. It needs a new dependency and a speciation design.
- #365 Multi-character agents, one brain controlling several characters. It needs a session model for several characters per connection and a decision on per-character versus per-brain attribution. It also overlaps #42.
- #629 Equal-cost comparison of language models and RL. The delivered replay path in #28 records the canonical trace with equal wall clock. Any comparison stays informational.
- #41 LM-guided RL, where the language model proposes actions and RL executes them. No provider, model, price or bounded fixture exists yet, and CI must not call an API, so this stays a concept.
- #323 An in-process single-exe test baseline with no ports.
- Market maker and liquidity bots to stabilise thin order books.
- Player-authored scenario packs using the existing plugin system.
- A training-health dashboard that plots reward, survival and diversity across releases.
- A cross-release telemetry schema so old and new runs can be compared directly.
- Quest chains generated from world events and faction territory.
- Agent tournaments with Elo and published brackets, reusing the arena.
- Deterministic seed pins per release for reproducible balance comparisons.
- A standard soak-report format recording gates, bands and pass or fail per seed.
- #24 ML relative-position and threat-assessment observations. It needs a server threat and position data seam before its observation shape can change, so it leaves v0.43.0.
- #348 System-wide gear and character power score, level-weighted. The owner decision of 2026-11-25 keeps it durably parked in milestone 13 with no consumer. If it is ever built, it stays in the display layer and never enters agent observations.
- #156 GE tax-funded item sink. It spends the same reserve sink that funds bank interest, so the two compete.
- #20 Optional SQLite persistence for scores and world state. It stays parked until a bottleneck arrives.

## Living document

This roadmap is deliberately incomplete. Bugs never appear here. A fix ships in the next patch release regardless of the feature schedule. Balance gates are part of every feature release and cannot be waived for schedule pressure. When the plan changes, update this page rather than starting a second roadmap.
