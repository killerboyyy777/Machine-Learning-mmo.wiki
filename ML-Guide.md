# ML guide

> Lint state: code claims verified at `repo@0fee93a` (v0.48.0, 2026-12-05); re-checked 2026-12-08. v0.49 changes name their commit.

All ML components live in `src/ml/` (env, linear agents, bot farm, scripted
baselines, conductor) and `src/torch_agents/` (DQN agent, eval harness).
Run everything from the repo root.

## Environment (`src/ml/ml_env.py`)

`TextMMOEnv` is a thin Gym-style wrapper around the WebSocket protocol. An
ML client is just another connection speaking the same JSON as any bot. It
turns the protocol into fixed-size numeric observations and a small
 discrete action space (228 observation dims and 69 actions at
 `repo@0fee93a`, v0.48.0; unchanged at `repo@4f94045`, v0.49.1). The
 earlier 220/67 figures are superseded; see the note under the dimension
 check.
 The last observation dim is `adaptive_score`, a descent-readiness hint
 (own level/gear/heals + dungeon floor vs personal death history), observation
  only. Nothing gates on it.

```python
import asyncio
from ml_env import TextMMOEnv

async def main():
    env = TextMMOEnv("MLBot1", reward_mode="score")  # or "xp" / "econ"
    obs = await env.reset()
    for _ in range(200):
        action = my_policy(obs)          # int in range(N_ACTIONS)
        obs, reward, done, info = await env.step(action)
        if done:
            obs = await env.reset()
    await env.close()
```

The dimensions drift as features are added, so print them from the code
instead of trusting a wiki number (this needs no server):

```python
from ml.ml_env import TextMMOEnv, flatten_obs, N_ACTIONS, OBS_SIZE

env = TextMMOEnv("DimCheck")
obs = env._build_obs()
print("OBS_SIZE         :", OBS_SIZE)
print("len(flatten_obs) :", len(flatten_obs(obs)))
print("N_ACTIONS        :", N_ACTIONS)
```

Superseded 2026-11-27: this page previously said 220 observation dims and
67 actions. `repo@6036169` ([#986](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/986)) added the three ammo effect flags
(225 to 228), and `repo@0d2015c` ([#153](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/153)) added the two bank actions
(67 to 69). The 228/69 figures replace those. The README at
`repo@0fee93a` states 228 observation dimensions and 69 actions. The
observation includes three ammo effect flags, one each for none, burn and
heal. A checkpoint trained with 225 inputs cannot load into the 228-input
environment, so agents must retrain. `flatten_obs()` lives in
`src/ml/ml_env.py`.

Key properties:

- **Valid-action masking**: `valid_action_mask()` marks actions whose
  prerequisites are visibly met; trainers mask to it so no step is wasted
  on guaranteed-error commands. Anything the client can't verify still
  goes through and errors as a learning signal.
- **Market-tax awareness**: `market_tax()` / `market_net()` reproduce the
  server formula exactly; the observation carries live tax terms plus your
  listings' net worth; `step()` info carries `gold_delta`, fills, and your
  standing orders with nets.
- **Disposition is decided, not hardcoded**: every holding carries
  merchant value vs best-market-ask margin; `sell` takes the lowest
  margin, `market_post` the highest positive one. Keep rules protect worn
  gear, the quest charm, a last healing herb, and bow arrows while low.
- **Connection resilience**: `step()` catches disconnects and ends the
  episode instead of crashing; `reset()` uses bounded close/connect
  timeouts with retries so a dead socket can never wedge an agent task.
- **Companion telemetry**: every `stats` event carries a read-only
  `companion` object (`name`, `species`, `level`, `hp`, `max_hp`,
  `attack`, `defense`, `passive`, `script_state`) or `null`. It mirrors
  the dashboard Agents column and the TUI Agents panel; companions are
  server-side entities, so the env's observation dims and action count are
  unchanged by them. Bestiary: [Companion Scripts](Companion-Scripts).

## Reward modes

Constructor flag `reward_mode` (same obs/actions, reward only):

- `"score"` (default): change in server score + group-play shaping
  (per-ally bonus while grouped, one-time formation bonus on joining a
  party, both diminish-scaled).
- `"xp"`: raw XP gained + `XP_LEVEL_BONUS` per level-up. Pure
  combat/quest signal, ignores gold. (Server-side XP already reflects
  variety/diminish grind decay, so the purity is over post-curve gains.)
- `"econ"`: `gold_delta` + `ECON_INV_LAMBDA` x merchant-value delta of
  carried items. Pure market/craft/loot signal, ignores XP.

Tuned via `ml_config.json`. See `info["reward_mode"]`,
`info["xp_gained"]`, `info["inv_delta"]` per step.

Custom formulas (`--reward-formula`, all trainers): a small DSL over
the same per-step signals (`score`, `gold_delta`, `kills`, `deaths`,
`formation`, ...) with arithmetic, `min`/`max`/`floor`/`ceil`, and
comparisons, for example `--reward-formula "score + 2*kills - 5*deaths"`.
Formulas compile at construction (bad syntax fails fast, never
mid-run); unknown names get did-you-mean hints; division by zero and
`inf`/`nan` fall back to the mode reward instead of poisoning the
update. Plugin authors can also supply a `reward` hook per agent.

## Curriculum

Flags `curriculum_stage` (0-3) and `curriculum_auto` unlock actions
progressively: rats (0), +dungeons (1), +crafting (2), full economy (3).
Locked actions map to `None` like any invalid action, so
masks shrink/expand with the stage. Auto-advance promotes on score
thresholds (`CURRICULUM_THRESHOLDS`). Default at `repo@0fee93a` is
stage 3 / manual: existing behavior, byte-identical.

## Linear agents (`ml_client.py`, `ml_botfarm.py`)

`LinearQAgent`: online Q-learning, no external ML dependencies.
`ml_botfarm.py` runs N bots sharing one policy (`--bots 4`, staggered
starts, best-policy promotion to `ml_best.json`).

**Scripted baselines** (`--scripted
gather|dungeon|hunter|market|maker|commissioner|guild|quester|crafter|party_leader|arena|mixed`):
fixed behavior-tree policies over the valid-action mask. No learning is
involved; they are a comparison point for RL runs. Roles: gather (gather/sell loop), dungeon (delver turn-ins are
ready-gated, so active-but-unready falls through to descending), hunter
(hostile hunting), market (margin-arbitrage flipper), maker (two-sided
liquidity flow), commissioner (deterministic bounty post/kill/fill/cancel
cycle, the regression driver for commission paths), guild (guild
charter/member/vault flow), quester (guard/remedy/tonic accept-work-turn-in
loop), crafter (gather-or-buy mats, craft by recipe, sell-or-use),
party_leader (form party, invite, lead descents as a group), arena (drives
2v2 bouts through the arena seam).

Explicit per-role counts via `--roles` (overrides `--scripted`):

```bash
python src/ml/ml_botfarm.py --bots 24 --roles gather:8,dungeon:4,market:3,maker:4,commissioner:2,flex:gather
```

`role:count` entries assign bots in order; `flex:role` fills any
remainder (leftover bots round-robin without it). Unknown roles,
duplicates, bad counts, or counts exceeding `--bots` fail cleanly via
argparse. Without `--roles`, assignment is the legacy `--scripted`
round-robin.

Deadlock hardening: every scripted policy carries a stuck
circuit-breaker. 15 consecutive same-action/same-state picks ban the
action for 60 steps and escalate (heal -> move away -> look); `look`/`rest`
are exempt safe idles. Broke makers (gold below the cheapest merchant
price with nothing to sell/post/cancel) hold in place instead of
random-move death loops, but still fight hostiles.

## Agent plugins (`src/ml/plugins/`)

Every agent ships as an `AgentPlugin`: subclass, set `name`/`agent_type`,
declare `config_schema()`, implement `act(obs, agent_id, mask)` (learned)
 or `select(env)` (scripted). Built-ins (`linear`, `torch`, `gather`,
 `dungeon`, `hunter`, `market`, `maker`, `commissioner`, `guild`,
 `quester`, `crafter`, `party_leader`, `arena`) are examples. Drop any
`*.py` with a `@register`ed subclass into the top-level `plugins/` folder
(default) or a `--plugin-dir` for custom kinds. Admission runs in a
child process before import (a broken or hanging plugin is refused by
name); the dashboard's Plugins tab lists admitted plugins with their
`config_schema` and refusal reasons and starts/stops a slot on loopback.
The conductor runs weighted multi-kind slots:

```bash
python src/ml/conductor/soak.py --agents 50 --slot gather --slot dungeon \
  --slot torch:checkpoint=X.pt,epsilon=0.1  # repeat a slot to weight it
```

`name:param=val` fills policy config; `env_*` keys
(`env_reward_mode=...`) route to the env factory. Status and soak
summaries break down alive/episodes/reward per agent type.

## PyTorch DQN (`src/torch_agents/dqn_agent.py`)

Torch is an opt-in dependency: `requirements.txt` ships only
`websockets` + `numpy`, while `requirements-train.txt` adds the CPU
torch build (`torch==2.15.0+cpu` at `repo@0fee93a`; `repo@bc506ac`,
2026-11-03, superseded the earlier `2.14.1+cpu`). The offline CI job runs without
torch; torch-only suites skip cleanly.

3-layer MLP (128->128) with 5 heads: Q-values + gold/loot/market/quest
auxiliary predictors. Experience replay (10k), Huber TD loss,
epsilon-greedy with linear decay.

- **Quest shaping**: quest head regresses toward the fixed turn-in score;
  small intrinsic bonus on accept/progress transitions (state-machine
  gated, unfarmable).
- **Curiosity (RND)**: frozen random target vs trained predictor;
  normalized prediction error rides the TD target with weight
  `rnd_lambda` (`--rnd-lambda 0` disables it fully). Tune `--rnd-lr`.
  The bonus follows a decay schedule (mirroring epsilon) so early
  exploration gives way to exploitation; the schedule state persists
  across checkpoint resume.
- **Residual normalization**: per-batch advantage centering + scaling
  (clipped) keeps TD targets scale-invariant across fast and slow
  reward phases; degenerate batches keep the raw residual instead of
  dividing by nothing. Disable with `--no-td-norm`.
- **Training damage dampening**: `TRAINING_DAMAGE_FRACTION` scales
  NPC damage to trainees so farms survive long enough to learn;
  prod servers leave it at 1.0.
- **Checkpoints** (`torch.save` format, separate from the linear JSON
  weights): embed git SHA, config hash, obs/action dims, timestamp via
  the shared `src/ml/versioning.py` (linear checkpoints carry the same
  metadata); old checkpoints warn instead of crashing.

```bash
python3 src/server.py                                  # terminal 1
python3 src/torch_agents/dqn_agent.py --demo           # smoke test
python3 src/torch_agents/dqn_agent.py --name TorchBot --steps 5000
```

## Evaluation (`src/torch_agents/eval.py`)

Deterministic harness: fixed seeds, no exploration, mean/std reports;
optional `--baseline` runs the same seeds for a delta line:

```bash
python src/torch_agents/eval.py --checkpoint torch_agents/ml_best.json --seeds 10
python src/torch_agents/eval.py --checkpoint A.pt --baseline B.pt --seeds 50
python src/torch_agents/eval.py --checkpoint goal.pt --her --seeds 10
```

Pass `--her` for goal-conditioned checkpoints, which carry a 235-wide
policy input. The harness builds the matching agent and stops if the
weights refuse to load. It never reports scores for a randomly
initialized policy.

Seeds control agent-side RNG only; the world is the shared persistent
server, so treat scores as comparative. With `--baseline` and `--test
ttest` (default), identical seeds give a paired comparison: mean diff,
paired-t p-value, Cohen's d, 95% CI, and a SIGNIFICANT/INCONCLUSIVE
verdict (needs >=5 seeds; exact Student-t math, no scipy needed).
`--out run.json` writes the full record (checkpoints, seeds, per-seed
scores, comparison) for the experiment UI.

Reward fidelity ([#702](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/702)): `--reward-mode` changed the training signal but
the reported number used to stay `score_raw`. Evaluation reports the
environment reward separately from the legacy score: the record carries
`challenger_rewards` / `baseline_rewards` alongside the score series, and
`--reward-formula` forwards a custom DSL formula to both challenger and
baseline (context-free formulas, no hand-written reward code). Compare
reward and score before trusting a mode change.

League sampling (`src/ml/league.py`, [#625](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/625)): a per-agent PFSP opponent book
weights opponents toward the ones an entrant loses to (with a prior floor
so unseen opponents still get sampled) and a `paired_seed_summary()`
reports champion-vs-baseline win rate and mean score diff on paired fixed
seeds. The server owns the authoritative Elo ladder and bout core; this
is the ML-side sampling/measurement layer, not a second ladder.

## Population-based training (conductor)

`src/ml/conductor/pbt.py`: members carry hyperparameters + fitness; periodic
rounds copy the winner's checkpoint onto losers, adopt its hyperparameters
with perturbation, and reset the loser to re-prove. Gated on minimum
episodes and minimum fitness delta so noise doesn't churn the population.

At `repo@2c5fbce` ([#1226](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/1226),
v0.49.0) the shipped soak CLI takes `--pbt`, off by default. It enrolls
spawned and resumed agents, reports one fitness per episode, and emits
exploit and reload events; it needs per-agent checkpoints and an episode
reward vector.

## Conductor orchestrator (`src/ml/conductor/`)

Large-scale agent management: `Registry` (linear/torch pool with
stable/experimental branches), `Supervisor` (per-task isolation, crash
recovery, step watchdog, mixer + death-metric integration),
`ChurnManager` (Poisson arrivals, lifetimes counted in completed
episodes via the supervisor hook, differential wave startup),
`Mixer` (adaptive floor reallocation), `MetricsLogger` (JSONL with
size rotation caps),
`PBTManager`, and `runners.py` (`make_env_factory`,
`make_linear_policy` and `make_torch_policy`, the seams that let the
conductor run agents).

```python
from ml.conductor.conductor import Conductor
from ml.conductor.runners import make_env_factory, make_linear_policy

cond = Conductor("run_dir", max_agents=50, runner={
    "env_factory": make_env_factory("ws://localhost:8765"),
    "policy_fn": make_linear_policy("ml/ml_best.json", epsilon=0.05),
})
await cond.run(duration_seconds=3600)
```

## Soak tests (`src/ml/conductor/soak.py`)

```bash
python src/ml/conductor/soak.py --agents 50 --duration 3600 --min-agents 40
```

Exits nonzero when fewer than `--min-agents` are alive at the end.
Writes `soak.log` (all output + crash tracebacks), `soak_status.jsonl`
(periodic snapshots), `metrics.jsonl`, and the final registry. Nightly
CI runs the 50-agent/1-hour config (`.github/workflows/soak.yml`).

### Balance gate

The soak answers "are agents alive?", not "is the game balanced?". The
release gate (`src/ml/balance.py`, [#537](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/537)) runs a mixed-agent profile against a
live server and scores economy, combat, craft, acquisition, guilds, arena,
market, NPC AI v2 and liveness against `DEFAULT_THRESHOLDS`. Those
thresholds are the release contract, not provisional values (none moved
through v0.17). The gate decides on the median seed with a blocking
worst-seed guard on the two death floors, and exits nonzero on FAIL. It
shares the soak's slot and conductor plumbing but writes
`balance/diag_<label>.json` plus `balance/measurements-gate-<seed>.json`.
`progression` and `party` are observed-only: they record quest/level and
solo/group-dungeon data but have no threshold, so a missing metric there
is not a gate failure. See [Balance](Balance) for profiles, thresholds and
how to read a report.

`python src/ml/balance.py scale-evidence` (`repo@87b350c`,
[#1238](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/1238),
v0.49.0) compares same-seed single-rank and multi-rank measurements and
writes a `ml_distributed_scale_evidence/v1` report. Fingerprints must match
exactly; episodes, score and survival allow 5 percent; throughput is review
evidence, never a gate check. Both observed per-agent step counts are
required (`repo@32c236b`).

Action-level transcripts (`src/ml/transcript.py`, opt-in via
`--transcript-dir <dir>`) append one JSON line per env step (observation,
action, reward, done, info, elapsed time, incarnation). They are off by
default so a gate or normal soak writes no extra files. A per-agent file
carries an incarnation stamp and a continuous episode clock so a PBT
restart keeps one timeline instead of restarting at episode 1. The
`redteam` drop-in plugin (`plugins/redteam.py`, [#624](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/624)) consumes those
transcripts to emit a minimal repro for a finding; with an `out_dir` slot
config it persists each repro under a unique, non-overwriting filename.

### Deterministic replay (`src/ml/replay.py`, [#28](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/28))

`replay.py` reads action-level transcripts and plays them back in
`(incarnation, episode, step, elapsed_s)` order at equal recorded wall clock.
A run keeps the original pacing instead of compressing a slow episode into a
fast one. Replay is informational analysis. It never ranks agents or feeds a
training signal, and this release ships no dashboard view for it. Run the
offline check with `python tests/test_replay.py`.

### Goal-conditioned Q learning (`src/torch_agents/gcrl.py`, [#39](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/39))

Both `dqn_agent.py` and `torch_farm.py` accept `--her`. The goal stays on the
trainer side: an episode goal is sampled from reward vector axes, appended to
the flattened observation for the policy input, and never sent to the server.
`OBS_SIZE` stays at 228; the policy input widens from 228 to 235. Checkpoints
record `policy_input_size` and a plain checkpoint is refused under `--her`
because its first layer has the old width.

The sparse reward pays 1.0 when every targeted axis has reached its threshold
times the goal weight and 0.0 otherwise. The sampler uses six axes. Novelty is
excluded because the env reports zero novelty flow by contract, so a novelty
target could never be met. Hindsight relabeling draws only from later,
non-terminal transitions of the same episode. The plugin samples one goal per
episode, and each farm runner owns its goal even though the runners share one
agent.

### Agent comparison gate (`src/ml/agent_compare.py`)

The comparison gate runs a champion and a baseline at equal step budget and
equal wall clock. It uses ten paired seeds, 500 steps per seed, and a 600
second cap per seed. It reports reward regression, survival completion,
diversity collapse, clock skew, and policy health from checkpoint provenance
and finite weights. Loss finiteness needs a champion `--run-id` whose run
record carries `td_loss` or `rnd_loss` samples. Train comparison checkpoints
with `--no-td-norm` so they match the evaluation agent. Pass `--her` when the
checkpoints were trained with goal-conditioned input, so the 235-wide policy
loads into a matching agent. A refused load stops the gate. It never scores a
randomly initialized policy as a champion.

```bash
python src/ml/agent_compare.py run --checkpoint champion.json \
  --baseline baseline.json --run-id <champion-run-id> --out agent_compare/report.json
python src/ml/agent_compare.py score --measurements captures.json --out report.json
```

`run` needs a live server. `score` re-scores a stored capture offline. All
bands stay provisional until a multi-seed campaign settles them.

### Full operator flags (from `soak.py --help`)

```
usage: soak.py [-h] [--agents AGENTS] [--duration DURATION] [--url URL]
               [--gm-url GM_URL] [--server-log SERVER_LOG]
               [--base-dir BASE_DIR] [--min-agents MIN_AGENTS]
               [--reward-mode {score,xp,econ}] [--max-steps MAX_STEPS]
               [--step-timeout STEP_TIMEOUT] [--policy-timeout POLICY_TIMEOUT]
               [--arrivals ARRIVALS] [--lifetime LIFETIME]
               [--wave-size WAVE_SIZE] [--wave-delay WAVE_DELAY]
               [--checkpoint CHECKPOINT] [--slot SPEC] [--plugin-dir PLUGIN_DIR]
               [--status-every STATUS_EVERY] [--status-file STATUS_FILE]
               [--reset {none,lineage,cell,all}] [--resume | --no-resume]
               [--seed SEED] [--runs-dir RUNS_DIR]
               [--transcript-dir TRANSCRIPT_DIR]
               [--telemetry-dir TELEMETRY_DIR] [--reload-dir RELOAD_DIR]
               [--structured-log-dir STRUCTURED_LOG_DIR] [--no-run-record]
               [--pbt]
```

Corrected 2026-12-08: this block omitted `--telemetry-dir`, `--reload-dir`
and `--structured-log-dir` (present at `repo@0fee93a`) and `--pbt`
(`repo@2c5fbce`).

- `--agents` (50) sets the population size.
- `--duration` (3600.0) sets the run length in seconds.
- `--url` sets the game server WebSocket.
- `--gm-url` sets the loopback GM stream for the end-of-run tables snapshot.
- `--server-log` sets the server stdout path; the report counts handler-error
  lines and tracebacks in it when given.
- `--base-dir` (`soak_run`) sets the registry, metrics and status output dir.
- `--min-agents` (40) fails the run when fewer agents are alive at the end.
- `--reward-mode` (score|xp|econ) selects env reward shaping.
- `--max-steps` (500) sets env steps per episode (episodes drive
  mixer/PBT/status).
- `--step-timeout` (30.0) ends the episode when `env.step` hangs instead
  of wedging.
- `--arrivals` (5) sets arrivals per minute (episode-driven deaths run
  ~2.2/min at 50 agents, so 2/min bleeds, while 5 holds the cap with
  headroom for churn dips; see [#214](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/214)).
- `--lifetime` (15) sets the mean lifetime in completed episodes (~15
  episodes sustains turnover in an hour).
- `--wave-size` (10) and `--wave-delay` (2.0) set agents per startup wave
  and seconds between waves.
- `--checkpoint` sets linear weights (default: `src/ml/ml_best.json` when
  present).
- `--slot` (repeatable) defines an agent slot `NAME[:key=val,...]` with `env_*`
  keys routed to the env; repeat a slot to raise its weight. Example:
  `--slot gather --slot torch:checkpoint=X,epsilon=0.1`.
- `--plugin-dir` adds a directory of `AgentPlugin` *.py files.
- `--status-every` (300.0) sets seconds between status snapshots
  (0 disables); `--status-file` sets the JSONL status log (default
  `<base-dir>/soak_status.jsonl`).
- `--reset` (none|lineage|cell|all) selects the pre-run wipe ladder over the
  registry tree ([#290](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/290)): none resumes as-is (default); lineage forgets
  ancestry; cell additionally forgets learned weights; all starts
  fresh.
- `--resume` / `--no-resume` controls resuming the previous run's population
  (default on; `--no-resume` starts empty; `--reset all` implies
  fresh).
- `--policy-timeout` (5.0) sets a wall-clock ceiling on a synchronous policy
  call; a wedged plugin is isolated and named instead of stalling every
  agent on the loop thread.
- `--seed` sets the RNG seed for reproducible runs, independent of run
  recording.
- `--runs-dir` sets the directory for run records (`runs/` by default).
- `--transcript-dir` sets an opt-in directory for per-agent action-level
  transcripts (off by default; see above).
- `--telemetry-dir` sets the telemetry output directory (off by default;
  `TEXTMMO_TELEMETRY` enables it; [#73](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/73)).
- `--reload-dir` watches a directory for checkpoint changes (off by default;
  `TEXTMMO_RELOAD` enables it; [#75](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/75)).
- `--structured-log-dir` writes `structured.jsonl` (off by default;
  `TEXTMMO_STRUCTURED_LOG` enables it; [#316](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/316)).
- `--pbt` enrolls agents in population-based training (off by default;
  `repo@2c5fbce`, [#1226](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/1226)).
- `--no-run-record` disables writing the `runs/<id>/` record.

## Training runs

Every trainer writes a run record under `runs/<run_id>/`
(gitignored): `run.json` for identity, seed, hyper-parameters and git
provenance, plus an append-only `metrics.jsonl` series, so two runs
are comparable after the fact instead of by scrolling stdout.
`--seed`, `--runs-dir` and `--no-run-record` work on all five
trainers; `--seed` is independent of recording. The dashboard Runs tab
lists every run (tick up to 24 to overlay), and `GET /api/runs`
serves the same data. One-click launch from the dashboard Agents tab
records runs the same way, so CLI and browser fleets resume each
other.
