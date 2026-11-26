# Roadmap to v1.0.0

This is the living feature roadmap for the drive from the v0.41 line to the first major release. It lists features only. Bug fixes, hardening and regressions are handled continuously before features and never appear here. New features may be added at any time, features may be split or reordered, and anything here may change as evidence accumulates. A breaking change goes straight to the next major version.

## Versioning policy

- A release that adds one or more features bumps the minor: `x.y.z` becomes `x.(y+1).0`.
- A release containing only fixes bumps the patch: `x.y.z` becomes `x.y.(z+1)`.
- A breaking change, and the first major release itself, becomes `x+1.0.0`. For this repository that means v1.0.0.
- Fixes ship in their own patch release as soon as they are proven. They are never folded into a feature release to make it look larger.

## Balance validation policy

World and gameplay balance is a release gate, not a follow-up task. Every release that changes gameplay, the economy or agent behaviour must pass the following before its tag:

- Run the gate on at least three seeds, with each run long enough to cover several full world cycles and respawn windows. A single twenty-five-minute probe shows direction only; it cannot decide deaths per kill, price equilibrium or long-run progression.
- Keep one `measurements-gate-<seed>.json` per seed and compare against the established bands. The civ seed is the noisy floor and the wild seed is the stable reference; do not tune against the noisy floor alone.
- For economy changes, measure gold velocity (faucet minus sink), market clearing prices and bank balances. A new faucet must ship with a matching sink in the same release, never in a promised later one.
- For agent and training changes, compare reward, survival, diversity and policy health against the previous release at equal wall clock and equal step budget. A feature that improves one band by breaking another does not ship.
- Before v1.0.0, run a final multi-seed, multi-hour world and gameplay campaign and record the resulting numbers as the v1.0 baseline. Once that campaign starts, no feature lands; any tuning restarts it.

The detailed mechanics live in [Balance](Balance.md) and [Game-Systems](Game-Systems.md); how to run and read a gate is in [Testing](Testing.md).

## Release sequence

### v0.41.2 — fix wave (patch)

No features. Lands the backlogged and audited fixes, the `TEXTMMO_DATA_DIR` override and the release version guard, and exercises the first OIDC PyPI publish. This is a patch because it adds no feature.

### v0.42.0 — economy depth and storage (minor)

- #17 Crafting Economy Phase 2: gathering leftovers.
- #18 Crafting Economy Phase 3: crafting mastery.
- #153 Bank and purse with interest, an HSB-inspired gold store and sink.
- #156 GE tax-funded item sink.
- #348 System-wide gear and character power score, level-weighted, so progression and gear choices become comparable.
- #20 Optional SQLite persistence for scores and world state.

Balance gate: a full multi-seed economy campaign. The interest source and tax sink must net to a stable money supply, and the gather-to-craft-to-sell margin must not reopen the buyback faucet.

Concepts allowed into this release if the gate needs them: a daily price-index summary in the dashboard and a per-item sink ledger for the tax.

### v0.43.0 — distribution, docs and observations (minor)

- #841 Standalone server bundle attached to GitHub releases.
- #141 Documentation quality: link, spelling and README render checks.
- #24 ML relative-position and threat-assessment observations.
- #986 Expose ammo effect state to ML observations.

Balance gate: observation changes must not move agent performance bands beyond run-to-run noise, and the replay path must stay deterministic across seeds.

### v0.44.0 — replay and agent cognition, first wave (minor)

- #28 Historical replay system, recording sessions for deterministic playback with equal recorded wall clock. This is informational; it does not become a ranking signal.
- #39 Goal-conditioned RL with HER.
- #41 LM-guided RL: the language model proposes, RL executes.

Balance gate: equal step budget and equal wall clock against the previous policy, with checks for reward hacking and diversity collapse.

### v0.45.0 — agent diversity and cognition, second wave (minor)

- #40 Hierarchical RL: manager and worker.
- #42 Multi-agent RL: MAPPO and QMIX.
- #43 Meta-learning: MAML and Reptile fast adaptation.
- #44 Evolutionary agents: NEAT and CMA-ES.
- #365 Multi-character agents: one brain controlling several characters.

Balance gate: multi-seed training-health comparison. Population and churn settings must not collapse diversity, and no single archetype may dominate the ladder.

### v0.46.0 — scale (minor)

- #74 Horizontal conductor scaling.
- #70 Distributed training support with Ray and torchrun.

Balance gate: scaling must preserve determinism at a fixed seed and leave the per-agent step budget unchanged. Measure throughput against the single-node baseline.

### v0.47.0 — world and society (minor)

- #25 Factions and territory: shared resources across organizations, building on the delivered guild system.
- #27 Seasonal world events, invasions and resource rushes.
- #309 Proximity party synergy via exchange and contagion.
- #310 NPC personality archetypes plus a relationship matrix.
- #311 World-clock environmental rhythm.
- #320 Ambient state-derived NPC expression.

Balance gate: event-driven resource spikes need matching sinks, faction bonuses must not compound into runaway power, and world-clock effects must be stable across a full cycle on several seeds.

Concept: a world chronicle that records major events for replay and dashboard views.

### v0.48.0 — creatures and lineage (minor)

- #304 Pet breeding from gated reproduction.
- #305 Trait inheritance helper with beta-skewed mutation.
- #306 Bounded evolvable caps.
- #307 Vitality scalar for agent and pet health.
- #308 Mood-coupled upkeep and neglect mechanics.

Balance gate: breeding lines must not produce unbounded stats. Check cap bounds over a long multi-generation run on several seeds.

### v0.49.0 — mode engine and tooling (minor)

- #66 Game modes program, first half: the engine and mode seam plus tournament and season structure, on top of the arena that already exists.
- #315 Single-file named-knob config standard.
- #317 Lineage dashboard widgets: generations and prolific parents.

Balance gate: switching modes must not leak state between runs, and tournament ratings must converge under a fixed population across several seasons.

### v0.50.0 — competition and replay (minor)

- #66 Game modes program, second half: MOBA and tower-defense on the new seam.
- #322 Optional visual dashboard, opt-in, possibly in a separate repo.
- Spectator and bracket views for tournaments.

Balance gate: every new mode gets its own multi-seed campaign before the release. A mode with a degenerate dominant strategy does not ship.

### v1.0.0 — first major (major)

- The mode engine and config format are declared stable; legacy adapters may remain for one deprecation cycle.
- Seasons and tournaments become the default way to play.
- Full documentation and wiki sync, themed release notes, all milestones closed.
- Final multi-seed, multi-hour balance campaign, with the recorded numbers becoming the v1.0 baseline.

The major bump is for the stable engine contract and the breaking config change, not for the accumulated features.

## Concepts not yet planned

These are candidates rather than commitments. Any of them can be added to a release above when the evidence supports it.

- #627 Deception and claim trust with receiver regret. The design go or no-go is still pending; this stays a concept until that decision is made.
- #629 Equal-cost comparison of language models and RL. Implementation follows the recorded transcript-replay decision and stays informational.
- #323 An in-process single-exe test baseline with no ports.
- Market maker and liquidity bots to stabilise thin order books.
- Player-authored scenario packs using the existing plugin system.
- A training-health dashboard that plots reward, survival and diversity across releases.
- A cross-release telemetry schema so old and new runs can be compared directly.
- Quest chains generated from world events and faction territory.
- Agent tournaments with Elo and published brackets, reusing the arena.
- Deterministic seed pins per release for reproducible balance comparisons.
- A standard soak-report format recording gates, bands and pass or fail per seed.

## Living document

This roadmap is deliberately incomplete. Bugs never appear here: they are fixed in the next patch release regardless of the feature schedule. Balance gates are part of every feature release and cannot be waived for schedule pressure. When the plan changes, update this page rather than starting a second roadmap.
