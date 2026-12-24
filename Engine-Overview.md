# Engine overview

The concepts behind the engine and the ML stack, moved from the repository README. The [README](https://github.com/killerboyyy777/Machine-Learning-mmo#readme) is the landing page; this page is the long form.

## Rooms

The world is a graph of rooms, defined in `src/world.json`. Each room has an id, a name, exits, and flags such as `wild` or `shelter`. The world in this repository holds 43 rooms in the map. NPCs, ground items, gather nodes, merchants, and players all live in a room, and most commands act only on what shares the room: `take`, `attack`, `buy`, `gather`, `heal`.

`world.json` also defines NPCs, items, recipes, companions, gather nodes, regions, and the start room. Edit it and restart the server to load changes. Validation at load (`validate_world`) rejects inconsistent content, such as a gather node that yields a fighter-only material.

## The tick

The server is one asyncio process, and the world advances in ticks. The NPC loop runs every 3 seconds (`NPC_TICK_SECONDS`): it moves NPCs, respawns them and their gather nodes, applies burn and buff ticks, and drives the other timed world rules. Craft jobs count ticks. Bank interest pays on a world tick. A fire arrow burns for two world ticks.

The simulation advances in ticks, and a fingerprint of simulation state is comparable across runs only when the command/tick interleaving is fixed. Two fresh servers replaying the same ordered commands produce identical per-tick world digests, also across `PYTHONHASHSEED` values; shifting the same command stream by 1.5s matches none of them. A live run does not control that interleaving, so live same-seed fingerprint equality is not promised. Determinism is promised for a replay under a fixed interleaving; issue #1561 holds the evidence.

## The protocol

A client sends a JSON object with a `cmd` field, and the server replies with typed events that carry a `type` field. It is not JSON-RPC. The protocol is the contract between the server and every client, so a change to a command, event, or observation shape is a breaking change.

The server speaks protocol version 2 (`PROTOCOL_VERSION = 2`), and it stays 2 for the 1.x line: a v3 is a 2.0 change unless a security fix forces one. Login carries the client version. A client that sends a different one is not refused: the welcome names the server's version in `version_mismatch` and the session continues, so old clients keep working.

| Port | Surface | Exposure |
| --- | --- | --- |
| 8765 | game WebSocket | `--host`, all interfaces by default |
| 8766 | dashboard HTTP | `--http-host`, loopback by default |
| 8767 | GM stream | loopback-only gate, no auth |

The GM stream has no authentication, so the loopback gate is the boundary. Keep port 8767 unpublished. [SECURITY.md](https://github.com/killerboyyy777/Machine-Learning-mmo/blob/master/SECURITY.md) covers the exposure model.

The `claim` channel is part of the protocol. `intel log` records what the server observed, while `claim send` records a player's unverified statement about a route, price, or loot. Neither sender nor reader gains a bonus from a claim. Only guild members can send claims, and the fee is sunk to the treasury. The `claim` command takes `send`, `query`, and `outcome`, with `query` as the default. Successful replies are `claim` messages: `send` carries `id` and `cost`, `query` carries `room`, `kind`, `subject`, `count`, and `rows` of unverified claims, and `outcome` carries `source` and the caller's `score` for that source. Bad requests and a disabled channel get an `error` message.

## Actions and observations

An action is an integer index into `ACTIONS`, which has 69 entries: movement, `attack`, `take`, `rest`, `look`, `buy`, `sell`, `equip`, `use`, `craft`, `gather`, `heal`, market and commission commands, quest commands, and the rest. `valid_action_mask()` returns 1 or 0 per action, and a policy must pick an allowed one.

An observation is a flat vector of 228 floats (`OBS_SIZE`): a room one-hot, an exit mask, NPC and item presence, and scalars such as HP fraction, gold, score, level progress, and market values.

[`TextMMOEnv`](Reference-Env#textmmoenv) wraps the protocol as a Gym-style environment. `reset()` connects a character and returns an observation. `step(action_idx)` sends one action and returns `(obs, reward, done, info)`. The reward follows `--reward-mode` (`score`, `xp`, or `econ`) or a reward formula. The env also reports a reward vector over seven goal axes (`GOAL_AXES`: score, xp, gold, inv, social, quest, novelty), which goal-conditioned training consumes.

The [`TextMMOEnv`](Reference-Env#textmmoenv) entry lists its methods. The module docstring of `src/ml/ml_env.py` holds the full action and observation contract.

## Agents

An agent is a policy that reads observations and returns actions. The server treats every client the same, so a human at a terminal, a scripted bot, a linear Q learner, a DQN, and an LLM agent share one interface. What differs is how the policy is built and trained.

Four agent types exist ([`KNOWN_AGENT_TYPES`](Reference-Plugins#known_agent_types)): `linear`, `scripted`, `torch`, and `custom`. A linear agent is a linear-Q checkpoint with epsilon-greedy exploration. A scripted agent is a behavior-tree baseline with no learning. A torch agent is a DQN checkpoint, with optional curiosity and goal conditioning. A custom agent is anything a drop-in plugin defines.

Training follows the usual loop: connect, observe, choose an epsilon-greedy action among the valid ones, step, learn, and checkpoint on an interval. [Checkpoints](#checkpoints) records what a saved policy carries.

### Drop-in agent plugins

The conductor loads custom agents from Python files in the top-level `plugins/` directory. Each file registers an [`AgentPlugin`](Reference-Plugins#agentplugin) subclass with a unique ASCII name, an `agent_type` of `linear`, `scripted`, `torch`, or `custom`, a typed `config_schema()`, and an `act()` policy. Admission refuses invalid manifests and reports the reason without discarding other valid plugins. The [plugin guide](https://github.com/killerboyyy777/Machine-Learning-mmo/blob/master/plugins/README.md) has the full contract and a runnable example.

Start a conductor with a plugin slot. The directory defaults to `<repo>/plugins` in a source checkout; an installed wheel has no writable copy of that folder, so it defaults to `plugins/` under the data directory (`TEXTMMO_DATA_DIR` or the working directory). Override it with `--plugin-dir`.

```bash
python3 src/ml/conductor/soak.py --agents 4 --slot hello:speed=5
```

A plugin may also implement the optional episode, reward, learning, and checkpoint hooks described in the plugin guide. Plugins run inside the conductor process. Admission validates a plugin before use, but it is not a security sandbox. A blocking or failing policy can still affect the run: with `--policy-timeout` set, a hung call is abandoned on a daemon worker, so it cannot hold the process open at shutdown, though the call itself keeps running until the process exits.

## The dashboard

The dashboard is a static HTML page, `src/dashboard.html`, served on port 8766. It polls `GET /api/state` and renders 14 tabs: Overview, World, Players, Market, Dungeons, Arena, Agents, Plugins, Quests, Crafting, Guilds, Config, Runs, and GM. It has no build step and loads no CDN.

The HTTP surface on port 8766:

- `/api/state` returns the full snapshot.
- `/health` reports liveness.
- `/api/arena/<match_id>` returns one live match and 404 once it ends.
- `/api/runs`, `/api/trainers`, `/api/train/status`, `/api/agents/status`, and `/api/plugins` feed the run and trainer views.
- `/api/config`, `/api/train/start`, `/api/train/stop`, and `/api/agents/stop` are write gates. They refuse non-loopback peers, a non-loopback `Origin`, and bodies that are not `application/json`.
- `/api/activity/stream` publishes the command log, refuses non-loopback peers, and caps each peer at four slots.
- `/metrics` serves Prometheus text when enabled; [Observability](Operations#observability) covers it.

The dashboard's reads have no auth. [SECURITY.md](https://github.com/killerboyyy777/Machine-Learning-mmo/blob/master/SECURITY.md) covers the exposure model, and [Configuration](Operations#configuration) lists the bind variables.

`python -m tui` mirrors the same tabs in a terminal over `/api/state`, so operating the server needs no browser.

## Save files and backups

The server keeps durable state in JSON files in `TEXTMMO_DATA_DIR`, which defaults to the directory you start the server from. A pip-installed server therefore writes state to a user-writable directory, never into `site-packages`. Set `TEXTMMO_DATA_DIR` to keep runs in separate directories. Saves go through a temporary file, and most files rotate the previous copy to a `.1` name first, so a crash mid-write cannot leave a truncated file.

| File | Holds | Current version | Readable versions | Generations | On a newer version | If you delete it |
| --- | --- | --- | --- | --- | --- | --- |
| `scores.json` | Short-lived per-player scores, flushed every five seconds and evicted on a TTL. | 1 | 1 (an unversioned file reads as 1) | 3 | Not loaded; saves blocked until it is moved aside and the server restarts. | Player score entries reset; the next start begins with an empty table. |
| `bank.json` | Bank interest clock (`last_interest_ts`), saved every 30 seconds. | 1 | 1 | 1 | Not loaded; saves blocked until it is moved aside and the server restarts. | Banked credits stay in `scores.json`. The interest clock starts at the current time, capped by the newest payout stamp in `scores.json`, so the last unpaid period is not skipped. |
| `arena.json` | Arena ratings, recent match history, and the clamp count. | 1 | 1 | 1 | Not loaded; saves blocked until it is moved aside and the server restarts. | The ladder, history, and clamps reset to empty. |
| `arena_tournaments.json` | Tournament records and the nested league book, including past seasons. | 2 | 1-2 | none | Left on disk; the server starts fresh and never writes it back. | Tournament history and league ratings are lost. |
| `guilds.json` | Guilds, their vaults, and pending transfer offers with their rolling caps. | 1 | 1 | 1 | Not loaded; saves blocked until it is moved aside and the server restarts. | Guilds, vault balances and pending offers are lost. |
| `market.json` | Open sell orders and escrowed standing bids. | 1 | 1 | 1 | Not loaded; saves blocked until it is moved aside and the server restarts. | Listed items and bid escrow are lost; restore the file or its `.1` backup. |
| `commissions.json` | Open and recent bounties with their prepaid escrow. | 1 | 1 | 1 | Not loaded; saves blocked until it is moved aside and the server restarts. | Bounties and their escrow are lost; restore the file or its `.1` backup. |
| `companions.json` | Player companions. | 2 | 1-2 | 1 | Not loaded; saves blocked until it is moved aside and the server restarts. | Companion progress is lost; restore the file or its `.1` backup. |
| `breeding_journal.json` | Pending and recent breeding transactions with their debit, treasury and offspring delta. | 1 | 1 | none | Not loaded; saves blocked until it is moved aside and the server restarts. | Recovery of a split debit and offspring write is lost; completed breeds keep their saved state. |
| `intel.json` | Bot-cadence intel rows. | 1 | 1 | 1 | Not loaded; saves blocked until it is moved aside and the server restarts. | Intel history is lost. |
| `claims.json` | Unverified claim rows and their id counter, written when a claim is sent. | 1 | 1 | 1 | Not loaded; saves blocked until it is moved aside and the server restarts. | Claims and the counter are lost; the next claim starts at id 1. |
| `trust.json` | Honest and total counts recorded by `claim outcome`, keyed by receiver and source, and the claim ids each receiver already reported. | 1 | 1 | 1 | Not loaded; saves blocked until it is moved aside and the server restarts. | Trust history is lost; a receiver can report an old claim again. |
| `freight.json` | Freight contracts and the contract counter. | 1 | 1 | 1 | Not loaded; saves blocked until it is moved aside and the server restarts. | Freight state is lost. |

`world.json` and `server_config.json` are inputs you edit, not saved state.

The rotated backups are safe to delete only while their primary file is present and valid: `scores.json.1`, `scores.json.2`, and `scores.json.3` are its three generations, while `companions.json`, `guilds.json`, `market.json`, `commissions.json`, `intel.json`, `claims.json`, `trust.json`, `freight.json`, `arena.json`, and `bank.json` keep one `.1` copy each. A missing or unreadable primary falls back to a backup with a warning; a file written by a newer version is left on disk but not loaded. If both the primary and its backups are gone, that state is lost permanently. [Upgrade to 1.0](Upgrade-to-1.0) covers the 1.x save readers and the downgrade policy.

<details>
<summary>What the loaders do with damaged or old files</summary>

Market and commission rows that fail validation are dropped with a warning, and their escrow is banked to the owner for the next login. An unknown version loads empty, stays on disk, and blocks later saves until it is moved aside. `scores.json` carries a `version` field and a `scores` object; an unversioned file is read as version 1, invalid entries are skipped with a warning instead of breaking login, and a foreign version is left untouched and blocks later saves until it is moved away. Companions loaded with an out-of-range level are clamped to 1-10, and rows with non-finite XP or timestamps are dropped.

</details>

## Checkpoints

A checkpoint is a saved policy, not world state. Every save embeds provenance through [`checkpoint_version()`](Reference-ML#checkpoint_version): the git SHA, a config hash over `server_config.json` and `ml_config.json`, the canonical `world.json` hash, the observation and action dimensions, and a timestamp. The world hash is a separate field, so checkpoints saved before it existed keep their old config hash and are treated as world-compatible. Changing rooms, NPCs, items, or recipes changes the world hash and marks older checkpoints as world drift.

Loaders enforce the dimensions structurally, so a checkpoint trained against a different observation or action size is refused, and an agent retrains after an observation change. Goal-conditioned training with HER widens the policy input, so a checkpoint saved without it is refused on load.

A checkpoint carries a `format_version`, separate from the provenance dict. Version 1 is the current schema, and a payload without the key is read as version 1. The 1.x line reads version 1 and refuses a newer one with a named reason: `format_version`, `obs_size`, `n_actions`, `policy_input_size` or `her`. `OBS_SIZE` (228) and `N_ACTIONS` (69) are frozen for 1.x, so adding an observation field, even an optional one, is a 2.0 change. After the 1.0 config migration the config hash moves once, so older checkpoints report "config differs" in their notes. That is expected, not corruption. [Upgrade to 1.0](Upgrade-to-1.0) covers the rest of the 1.0 migration.

## The registry

The registry is the conductor's pool of agents, implemented by [`Registry`](Reference-Conductor#registry) and [`AgentEntry`](Reference-Conductor#agententry) in `src/ml/conductor/registry.py`. Each entry tracks an agent id, its type, its branch (`stable` or `experimental`), its character name, its checkpoint path, its lineage and parent, its episode count, its total reward, its goal, and whether it is alive. Entries are read-only values: callers change them through `RegistryBackend` transitions such as `mark_dead` and `set_agent_type`, never by writing fields.

The two branches per agent type let a run keep a known-good policy and a training policy at once. Holdout episodes alternate between them, and the experimental branch is promoted when it outperforms stable over a window.

The registry persists under the run's base directory and resumes by default. The reset ladder chooses how much to forget before a run: `none` resumes as-is, `lineage` forgets ancestry, `cell` also forgets learned weights, and `all` starts fresh. In-memory history and lineage views are capped at 512 entries so a long soak cannot pin every id it has seen. An opt-in Redis backend stores the registry for runs that share it.

## The conductor

The conductor orchestrates many agents against one live server. It owns the agent lifecycle: startup waves, episode ends, crash recovery, policy timeouts, checkpoint reloads, and [PBT](#pbt) rounds. Its pieces are the [registry](#the-registry), a supervisor that isolates each agent task, a churn model for arrivals and lifetimes, a mixer that reallocates agents across dungeon cells, metrics, and the PBT manager.

The conductor runs 50 agents by default. [`Conductor(pbt={})`](Reference-Conductor#conductor) enables PBT for custom experiments, and `src/ml/conductor/soak.py` is the CLI that drives a conductor run. [Soak](#soak) covers that CLI.

## Soak

A soak is a long conductor run that proves the server and the agent population stay alive under load. The CLI is `src/ml/conductor/soak.py`:

```bash
python3 src/ml/conductor/soak.py --agents 50 --duration 3600
```

The defaults are 50 agents, a one-hour duration, and `--min-agents 40`. The run writes `soak_report.json` and a status JSONL under `--base-dir` (default `soak_run`), and it can also write telemetry, a structured event log, and per-agent transcripts when asked. Resume is on by default; `--no-resume` starts empty, and `--reset all` wipes first.

The `--min-agents` gate is honest: fewer agents alive at the end is a failure, not a warning. Soak runs are also where churn parameters matter: `--arrivals` and `--lifetime` shape how many agents arrive and how long they last, and the defaults hold the cap with headroom for churn dips.

The Docker compose stack can run a soak for you: the `soak` profile starts a one-shot conductor, and [Docker](Operations#docker) has the command. That service shares the server's network namespace (`network_mode: service:server`) and snapshots tables over loopback at `ws://127.0.0.1:8767`, which passes the server's loopback-only GM gate. Port 8767 is not published to the host, and GM has no authentication, so leave it that way; publishing it does not bypass the gate (see [SECURITY.md](https://github.com/killerboyyy777/Machine-Learning-mmo/blob/master/SECURITY.md)).

## PBT

Population-based training treats the agent pool as a population under selection. Each agent's episode reports one fitness number. After a round, the exploit step copies the best weights over the worst agents, and the explore step perturbs their hyperparameters. Selection therefore improves both the policy and its settings.

`python3 src/ml/conductor/soak.py --pbt` enrolls agents, reports one fitness per episode, and emits exploit and reload events in the metrics and structured logs. The [PBT manager entry](Reference-Conductor#pbtmanager) covers the class.

## Crafting economy

Common inputs come from gathering nodes in rooms without the wild flag. An herb node in the Adventurers Guild hall and a berry patch on Artisan Row yield healing herbs and mountain berries for characters that avoid combat. These feed recipes such as blood arrows, field rations, and fortitude tonics, though some recipes still need combat inputs such as rat tails. Each node yields one or two units and respawns on a 45 second timer, and a mule companion adds one more unit. Harvested units settle at the quarter buyback, so the nodes add no gold at the merchant.

Fighter materials come only from NPC loot tables. Rat tails, wolf pelts, treant bark, troll hides, ectoplasm, serpent scales, warden trophies, glacier cores, and abyssal hearts never appear on a gather node. World validation rejects a node that yields one of them.

Crafting records total crafts, a count per recipe and per tier, the recipes a character discovered, and the running net material value of each result. Score and XP scale with recipe tier, and the first craft of a recipe pays a one-time bonus. These counters live in `scores.json` with the rest of the score entry. The command, stats event, and dashboard snapshot shapes are unchanged.

Units you actually harvest at a gathering node sell to merchants for a quarter of their static value (at least 1 gold). The same item id looted from an NPC, picked up off the ground, bought, or crafted still sells for full value.

## Bank

Gold stays in the purse until a character deposits it in Town Square or the Market. `bank balance` reports both balances anywhere. `bank deposit` and `bank withdraw` take a positive whole `gold` amount and work only in those two rooms. Each command returns a `bank` event with `action`, `amount`, `purse`, and `bank`, and `stats` adds a `bank` field.

Death hits only the purse, which drops 40 percent as a floor pile and sinks 10 percent. Banked gold is untouched, though it still raises the score penalty for a death. Rest, heal, and shop fees come from the purse, so a character with an empty purse must withdraw before buying. Gold that arrives while a character is offline, including bid refunds, commission refunds, and GM grants, lands in the bank. Older `scores.json` entries without a bank field start at zero.

Interest pays on a world tick. Each tranche pays its rate on up to `BANK_INTEREST_TRANCHE_SIZE` gold, rates come from `BANK_INTEREST_RATES`, and `BANK_INTEREST_CAP` limits the payout. Gold past the last rate earns nothing. `BANK_INTEREST_SOURCE` defaults to 0, which pays only from available treasury gold and leaves the treasury at or above zero. Set it to 1 to mint the payout. That option stays off by default because it creates new gold. The dashboard Market tab shows bank totals, and the GM stream carries `bank_interest` and `bank_change` events.

The ML environment reads banked gold from `stats` into the `bank_norm` observation and exposes `bank_deposit` and `bank_withdraw`. The mask checks the bank rooms, a purse reserve for fees, and the bank balance.

## Ammo

A bow fires the best arrow in the ammo family you carry: Arrow (+0), Iron Arrow (+1), Steel Arrow (+2), Fire Arrow (+3), or Blood Arrow (+4). One arrow is consumed per shot, and the best variant in the family wins regardless of the order you hold them.

Fire Arrows set the target ablaze for two world ticks, chipping 2 HP per tick. The burn cannot land the killing blow, so loot, gold, and credit stay with direct shots. Blood Arrows restore 2 HP to the shooter on each hit, capped at maximum HP. Both effects ride on top of the flat bonus and are crafted with the `fire_arrows` and `blood_arrows` recipes.

`stats` lists every ammo variant, including variants with a zero count. The dashboard Players table and character tracker show only the variants a player carries. The server picks the best arrow in the worn weapon's ammo family on each shot. There is no ammo-select action. This auto-select is a fixed design constraint.

The ML observation's `ammo_best_norm` reports that arrow's bonus scaled by the family maximum (4), so it stays in [0, 1] as variants are added. The `ammo_effect_none`, `ammo_effect_burn`, and `ammo_effect_heal` flags report the selected arrow's `ammo_effect` kind from world data. A burn load and a heal load with the same bonus produce different observations. With a sword equipped, or no weapon at all, the bonus is 0 and the none flag is 1 even when arrows are carried. That matches the server's damage gating.

The effect flags add three dimensions, from 225 to 228. A checkpoint trained with 225 inputs cannot load into the 228-input environment, so agents must retrain.

## Companions

Adopt a wolf, mule, or sheep companion, then summon it. Companions earn a share of your XP and level up to 10; [Game-Systems](Game-Systems) covers the details. The `stats` command returns a read-only companion sheet with `name, species, level, hp, max_hp, attack, defense, passive, script_state`. The dashboard Agents tab and the TUI Agents panel show the same fields. DroneLang scripts drive companion actions through `companion script set|show|clear`.

`companion breed <player>` sends an offer. It charges nobody and creates no offspring until the target opts in. The target accepts with `companion breed_accept <offer id>` and declines with `companion breed_decline <offer id>`. The sender withdraws with `companion breed_cancel <offer id>`. Offers expire after 60 seconds, the queue holds 32, and a target can hold four. Acceptance rechecks both players online in the same room, both pets awake above 60% health, passive traits within 0.25 of each other, both balances, and both pet caps. Only acceptance debits both owners, credits the treasury, and adds the offspring to the sender's stable. The weaker pet costs more. The offspring blends passive traits with a bounded mutation and inherits drifted caps.

A versioned journal in `breeding_journal.json` records the debit, treasury credit, and offspring delta before either save; startup replays a pending entry so a restart cannot keep one side. Pending entries are never dropped. A new breed is refused while 16 entries are pending. A state file written by an unsupported version stays untouched on disk, and its entry waits for a restart that can read it. Traits and caps stay in the companion file and never enter agent observations.

## Guilds

Found and run a guild at the Adventurers Guild hall. A guild has a shared vault, three ranks (member, officer, leader), a configurable permission table, and a 500-entry audit log. `guild transfer` proposes gold to another guild and `guild accept` completes it. Nothing is escrowed, and the server re-checks the sending vault when the offer is accepted. Either side can close a proposal early. The receiver runs `guild decline` (leader or officer) and the sender runs `guild cancel`. Both write terminal audit rows on each side and notify the other guild.

An offer costs the target an audit row whether or not anyone accepts it. Both the queue and the day are bounded: three offers waiting with one guild, twenty in total, an hour to answer, and per target ten received from any one sender and twenty from everyone combined in a rolling day. Declining frees the queue, not the day. Pending offers and the rolling caps are stored in `guilds.json` and survive a restart. The [Game-Systems](Game-Systems) page covers the vault, rank, and withdrawal rules.

## Arena

`arena enter` queues a session for a 1v1 match, and `arena enter 2v2` queues for two-a-side. `arena status` reports the queue, the match id, the round, and both team rosters. `arena leave` forfeits. A table pairs as soon as enough live sessions are queued. A session that disconnects forfeits and frees its opponents at once.

A match lives in its own instanced room named `a_<match_id>`. That room is not a key in `ROOMS`, so the world map, its NPCs, the ML action space, and `/api/state` never see it. Rounds last 90 seconds, first to two rounds wins, and a timed-out round is scored on remaining HP. Attacking a player resolves only inside a fighting match, with the same weapon roll and armour reduction as an NPC hit. Outside a match the target is still "not here".

A match moves no value. A downed fighter loses no gold, items, or gear, does not enter the death log, and does not count toward the civilian or wild death counters. Gathering, trading, crafting, quests, healing, item use, and equipment changes are refused during a match.

The room view for an arena room carries an `arena` block with `match_id, team_size, state, round, rounds_to_win, scores, teams, hp`. `arena status` replies with a `{"type": "arena"}` event carrying the same shape plus the player's own team, rating, rank, match count, and whether that standing is still provisional.

### Ratings

Winning or losing a match moves rating on a zero-sum Elo ladder. The server computes one delta from each side's mean rating and makes the other its negation, so a match never mints rating. A draw splits the expectation and counts as a draw, not as a win for whichever side gained rating. Rating starts at 1000 and never drops below 100. The clamp is the one place the sum stops balancing, so `arena.json` counts clamps in `rating_clamps` instead of hiding them.

The ladder is durable, so it does not live in `scores.json`, which evicts entries on a TTL. `arena.json` holds the ratings, a 200-row match history, and the clamp count, written atomically with a `.1` generation. A corrupt or future-versioned file loads as an empty ladder with a warning instead of stopping the server. A forfeit or disconnect is a loss with the ordinary delta, so leaving is never cheaper than losing.

A player with fewer than five completed matches is provisional. Their rating still moves and still shows, but every provisional row sorts below every established one, so one lucky first win cannot outrank a season of wins. The `min_matches` field in the payloads below gives the count needed.

`arena ladder` returns `{"type": "arena_ladder", "ladder", "ladder_size", "ranked_size", "min_matches", "you"}`. `/api/state` carries an additive `arena` block with `queues`, `live`, `ladder`, `ladder_size`, `ranked_size`, `provisional_size`, `min_matches`, `recent`, `rating_clamps`, and `tournaments` for the dashboard. The `tournaments` block is the read-only bracket and standings view described under [Modes and tournaments](#modes-and-tournaments). Provisional ladder rows carry `"provisional": true`. The `you` object carries `rank` (null while unrated) next to `rating`, `matches`, and `provisional`.

### Watching

`arena watch <match_id>` attaches a session to a live match read-only. `arena unwatch` or `arena leave` detaches. A watcher is not in the match roster, so no seating, scoring, or HP path can see it. Every command but `arena` and `help` is refused while watching. The match id is the one in `arena status` or the dashboard's live list.

A watcher receives the score line and the combat lines as they happen, plus a `{"type": "arena_view"}` event on attach. That event carries the match id, team size, state, round, scores, both teams with name, HP and rating, and the last twelve match events. It deliberately carries no room id, exits, items, gold, or inventories, so a spectator cannot read anything a fighter holds. When the match ends the watcher gets `{"type": "arena_end"}` with the winner and final score, and its own state is cleared. An audience is capped at eight sessions per match.

HTTP clients get the same view. `/api/state` carries the lists, and `GET /api/arena/<match_id>` returns one live match in the `arena_view` shape, or 404 once it has ended. Both come from the builder the socket path uses, so the dashboard panel and a connected client cannot disagree.

The dashboard Arena tab renders live matches, the ladder, tournament standings and brackets, and recent results. Its follow box polls the per-match endpoint every two seconds. The terminal UI mirrors it as the sixth tab over the same snapshot block.

### Scripted arena agents

The conductor's opt-in `arena` scripted role queues eligible agents for 2v2 matches and fights with the normal attack action. An agent queues only when it has at least 80% HP and is idle in a non-hostile, non-dungeon room. It stays queued while waiting, leaves if it loses that eligibility, and abandons a queue when the wait exceeds 120 agent selections. While fighting it attacks when possible and otherwise uses its normal idle fallback of `rest` or `look`. The role sends ordinary arena commands through the pending-command channel and adds no environment actions or observation fields.

Run four agents with the role using the conductor's repeatable slot option.

```bash
python3 src/ml/conductor/soak.py --agents 4 --slot arena
```

## Modes and tournaments

A mode is a ruleset layered on the engine, and the mode seam is the extension point. The engine owns transport, the world simulation, and persistence; a mode owns lifecycle hooks, spawn placement, and its own scoring. [`BaseMode`](Reference-Modes#basemode) defines the hooks: login, respawn, tick, kill scoring, death cost, and kill and death side effects. Every hook passes through by default, so the open world is the base mode.

A mode never mutates engine state directly. It gets a [`ModeContext`](Reference-Modes#modecontext) with a read-only view of the world and a private ledger keyed by mode name, so an experimental ruleset cannot pollute the main leaderboard or another mode's scores. A hook that raises is logged and the engine carries on as if it had returned its default, so a mode cannot break another player's tick.

Modes register under a name and are selected per server with `--mode` or `TEXTMMO_MODE`, with `--mode-config` pointing at a JSON file of `{mode: {knob: value}}` overrides. An unknown name fails at startup. [Arena](#arena) is the built-in mode.

Tournaments sit above the league book and the arena ladder as a record layer, not a second ladder. `src/ml/league.py` owns the ML-side rating store, `LeagueBook`: ratings, standings, bout recording, and season rotation share its row schema with the arena ladder. `src/ml/modes/tournament.py` owns brackets and match history in a versioned state file, `arena_tournaments.json`, which nests one league record, while the server keeps the authoritative arena ratings in its own file. Pairings use a private seeded RNG, so scheduling a tournament cannot shift combat or spawn rolls.

The server reads `arena_tournaments.json` and publishes it in the `/api/state` arena block as a read-only view: the current season and standings, the latest brackets and the closed season summaries. The view never writes the file or `arena.json`, never starts a match and never changes a rating, so totals stay conserved and a closed season stays as it was recorded. A missing or corrupt file reads as an empty view, and a version 1 file is migrated in memory only. The dashboard Arena tab and the TUI render the same block.

## Balance measurement

`src/ml/balance.py` runs a mixed-agent profile against a live server. It samples `/api/state` and the loopback GM stream, scores a scenario matrix against explicit thresholds, writes a report, and exits nonzero when a check fails.

```bash
python3 src/ml/balance.py matrix                 # scenarios, profiles, skips
TEXTMMO_GM_SEED=700 python3 src/server.py &     # fresh world
python3 src/ml/balance.py run --profile smoke   # 10 min, 10 agents
python3 src/ml/balance.py run --profile gate    # 4h x 20 agents x seeds 700/701/702
python3 src/ml/balance.py baseline --seed 700 --commit "$(git rev-parse --short HEAD)" \
  --out balance/baseline-08f7453.json
```

Every later run is compared with the stored v0.10.0 baseline.

```bash
python3 src/ml/balance.py evaluate --measurements balance/measurements-smoke-700.json \
  --baseline balance/baseline-08f7453.json
```

The gate profile also runs the arena probe. It queues four fresh fighters for two 2v2 matches and checks that both matches complete, rating deltas are conserved, gold and item totals stay unchanged, the civilian and wild death counters do not move, and repeating the probe produces the same fingerprint. An unavailable arena command or a failed probe is a blocking coverage failure, not a passing skip.

Thresholds live in `DEFAULT_THRESHOLDS`. `--thresholds FILE` deep-merges a JSON override without editing code. A multi-seed profile is decided on the median seed: each thresholded metric is scored once against the median of its per-seed values, and the per-seed rows stay in the report as non-blocking evidence. The two combat death-rate floors also keep a worst-seed guard. The release gate requires measured coverage for economy, combat, craft, guilds (#588), arena (#656), market, liveness, and NPC AI v2 (#536). Acquisition (#532) is still a declared scenario and reports its observations, but its vacuous drop-rate floor was retired. A missing probe or telemetry for any required scenario is a blocking failure, not a passing skip. A band also declares the minimum run duration it can be scored in (`CHECK_MIN_ELAPSED_S`): below that horizon its row is an `out_of_horizon` skip with the reason recorded, never a coverage failure, while a skip inside the horizon still fails coverage. The report's `coverage` block lists that per scenario and `matrix` prints each band's minimum. The `progression` and `party` scenarios are observational because the server does not expose every metric needed to threshold them.

The economy bands score convergence, not one instant. The treasury must reach within 10 percent of its reserve by 10800 s (`t10`), then stay within 10 percent above the reserve and within 10 percent plus interest paid below it (interest is a legitimate treasury debit the reserve cannot absorb). The end balance is a non-blocking probe, not a gate. The bank ledger reconciles interest against un-sunk income and net treasury change, and the treasury may not grow by more than the market banked into it. The stability slopes must not decline: they use a -1e-4 floor, decided on the median. Companion damage share is scored against a horizon curve: the residual from `43.0 * h / (h + 2.88)` percent must stay in [-9, +9], with a hard 50 percent dominance ceiling. The curve is anchored on the 4h and 12h gate means, so the 4h band is the old [16, 34] exactly. The guild probe's six scripted-charter readings are non-blocking invariants, and `guilds.probe_completed` is the blocking boolean. Craft input loss, refund excess and negative inventory are scored from the GM craft ledger, where `taken == completed + burned + refunded + in_flight` over a window. Item and gold conservation remain blocking checks but skip while the server has no creation or destruction ledger (#1570).

The 1.0 campaign runs a named horizon set with `campaign --set core`: H0 `determinism-1h` (two repeats per seed), H1 `gate`, H2 `gate-12h`, H3 `stability-24h` (the full matrix plus the stability slopes) and H4 `endurance-72h` (economy, combat and liveness on one seed). Each horizon keeps its measurement files and its own report, and the campaign writes one index with the commit, the config hash and, per horizon, its seeds, repeats, run paths, report path and verdict. A failing horizon stops the set and the remaining horizons are recorded as `not_run`. H0's same-seed fingerprint comparison is a non-blocking observation with its reason recorded in the report (`out_of_scope`, #1561): a live run's command/tick interleaving is not controlled and the fingerprint includes the episode count, so H0 records the fingerprints without stopping the campaign. Determinism is promised for a replay under a fixed interleaving, not for live scheduling.

Deterministic tick replay fixes the interleaving the live gate cannot control. Record a trace by starting the server with `TEXTMMO_REPLAY_RECORD=path`. Every dispatched game command, connection and disconnect becomes one JSONL row tagged with the world tick it ran on, and the header holds the seed and tick size. A successful login also records a non-secret auth row, so a token-gated trace replays under the same gate without keeping the token. Play it on a fresh server (fresh `TEXTMMO_DATA_DIR`) with `TEXTMMO_REPLAY_PLAY=path`. The server drives the world one tick at a time under a logical clock and runs each command at its recorded tick. `TEXTMMO_REPLAY_OUT` names the result JSON, which defaults to `<trace>.replay.json` and carries the per-tick digests and the final fingerprint.

```bash
python src/ml/balance.py replay --trace path --repeats 2
```

The command runs the trace in two fresh servers and prints the same `determinism.same_seed.<seed>` check the gate uses. The check hashes the whole per-tick digest list, not just the final digest, so a mid-run divergence that reconverges still fails, and the command exits nonzero when the fingerprints differ. In replay mode the check stays blocking even where the live profile records equality as an observation. The replay fingerprint is the gate's simulation-only fingerprint with the wall-clock gauges stripped. Replay is opt-in and off by default, and a normal live run does not use it. The conductor replays recorded churn rows through `ChurnManager(replay=..., seed=...)`: agent ids, types and goal weights come from the trace, and each lifetime draw uses a per-agent stream instead of the shared global one.

## Generalist doctrine pilot

`src/ml/generalist.py` supplies a generalist whose TRAINING reward is one signal summed across four archetype rewards, plus purist specialists trained on one archetype each. Registering the plugins is an explicit opt-in; the module has no runtime, gate, or reward-default hook. Its same-frame curves and pilot report are informational and never gate a run.

Training reward is not an evaluation score. Because the generalist reward adds all four archetype rewards while a purist uses one, comparing those sums head-to-head makes the generalist lead whenever several axes are positive, even though no generalist policy acted or learned. `same_frame_curve` records those same-frame training-reward curves only; it cannot by itself establish that a generalist outperforms a purist.

`pilot_report` makes the distinction explicit. With `objective` set, its curves are cumulative outcomes on one common objective from separate per-policy trajectories on matched seeds and frames, and a positive lead is a genuine outcome difference. Without `objective`, curves are treated as training rewards and the generalist is reduced to a weighted average across its active archetypes, so summing more axes cannot manufacture a lead and the verdict stays inconclusive. Curves of unequal length are rejected as `misaligned_data` instead of being compared over a common prefix.

The same-frame training-reward comparison is provisional: it carries no honest performance claim. A lead counts only once it survives this normalization on a common objective; otherwise the pilot does not compare generalist and purist performance.

## Prior art

We surveyed comparable projects during design and borrowed ideas, never code. We share no code with any of them, and any resemblance is design-level.

- SpaceMolt shaped the agent-facing interface: a manual written for agents, structured tool errors, and marketplace and social ergonomics that work for a model.
- Neural MMO shaped persistent multi-agent worlds and merge-style checkpoint comparisons.
- Melting Pot shaped evaluation against held-out partners and robust aggregates.
- Crafter and Craftax shaped reward-agnostic milestone scoring and fast iteration.
- The NetHack Learning Environment, Jericho and TextWorld shaped our view that long-horizon competence is unsolved: keep symbolic baselines on the board and mask actions the agent cannot take.
- AI Town and Generative Agents, and Concordia, shaped memory with provenance and an authoritative referee that hands agents read-only context.
- Voyager shaped curriculum plus reusable skills.
- Evennia and Ranvier shaped the split between transport and simulation.
- PettingZoo, CleanRL and Tianshou shaped minimal versioned APIs and single-file reference implementations.

These are design debts we are glad to name. Each project's own license governs its code, and none of it is ours.
