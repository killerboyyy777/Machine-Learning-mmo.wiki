# ML Guide

All ML components live in `ml/` (env, linear agents, bot farm, scripted
baselines, conductor) and `torch_agents/` (DQN agent, eval harness).
Run everything from the repo root.

## Environment (`ml/ml_env.py`)

`TextMMOEnv` is a thin Gym-style wrapper around the WebSocket protocol —
an ML client is just another connection speaking the same JSON as any bot.
It turns the protocol into fixed-size numeric observations and a small
discrete action space (currently 181 observation dims, 53 actions).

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

## Reward modes

Constructor flag `reward_mode` (same obs/actions, reward only):

- `"score"` (default): change in server score + group-play shaping
  (per-ally bonus while grouped, one-time formation bonus on joining a
  party, both diminish-scaled).
- `"xp"`: raw XP gained + `XP_LEVEL_BONUS` per level-up. Pure
  combat/quest signal, ignores gold. (Server-side XP already reflects
  variety/diminish grind decay, so the purity is over post-curve gains.)
- `"econ"`: `gold_delta` + `ECON_INV_LAMBDA` × merchant-value delta of
  carried items. Pure market/craft/loot signal, ignores XP.

Tuned via `ml_config.json`. See `info["reward_mode"]`,
`info["xp_gained"]`, `info["inv_delta"]` per step.

## Curriculum

Flags `curriculum_stage` (0–3) + `curriculum_auto`: progressive
action-space unlock — rats (0), +dungeons (1), +crafting (2), full
economy (3). Locked actions map to `None` like any invalid action, so
masks shrink/expand with the stage. Auto-advance promotes on score
thresholds (`CURRICULUM_THRESHOLDS`). Default is stage 3 / manual:
today's behavior, byte-identical.

## Linear agents (`ml_client.py`, `ml_botfarm.py`)

`LinearQAgent`: online Q-learning, no external ML dependencies.
`ml_botfarm.py` runs N bots sharing one policy (`--bots 4`, staggered
starts, best-policy promotion to `ml_best.json`).

**Scripted baselines** (`--scripted
gather|dungeon|market|maker|commissioner|mixed`): fixed behavior-tree
policies over the valid-action mask — no learning, just a comparison
point for RL runs. Roles: gather→sell loop, dungeon clearer, market
flipper (margin arbitrage), market maker (two-sided liquidity flow),
commissioner (deterministic bounty post → kill → fill → cancel cycle, the
regression driver for commission paths).

## Agent plugins (`ml/plugins/`)

Every agent ships as an `AgentPlugin`: subclass, set `name`/`agent_type`,
declare `config_schema()`, implement `act(obs, agent_id, mask)` (learned)
or `select(env)` (scripted). Built-ins (`linear`, `torch`, `gather`,
`dungeon`, `market`, `maker`, `commissioner`) are examples; drop any
`*.py` with a `@register`ed subclass into `--plugin-dir` for custom
kinds. The conductor runs weighted multi-kind slots:

```bash
python ml/conductor/soak.py --agents 50 --slot gather --slot dungeon \
  --slot torch:checkpoint=X.pt,epsilon=0.1  # repeat a slot to weight it
```

`name:param=val` fills policy config; `env_*` keys
(`env_reward_mode=...`) route to the env factory. Status and soak
summaries break down alive/episodes/reward per agent type.

## PyTorch DQN (`torch_agents/dqn_agent.py`)

3-layer MLP (128→128) with 5 heads: Q-values + gold/loot/market/quest
auxiliary predictors. Experience replay (10k), Huber TD loss,
epsilon-greedy with linear decay.

- **Quest shaping**: quest head regresses toward the fixed turn-in score;
  small intrinsic bonus on accept/progress transitions (state-machine
  gated, unfarmable).
- **Curiosity (RND)**: frozen random target vs trained predictor;
  normalized prediction error rides the TD target with weight
  `rnd_lambda` (`--rnd-lambda 0` disables it fully). Tune `--rnd-lr`.
- **Checkpoints** (`torch.save` format, separate from the linear JSON
  weights): embed git SHA, config hash, obs/action dims, timestamp via
  the shared `ml/versioning.py` (linear checkpoints carry the same
  metadata); old checkpoints warn instead of crashing.

```bash
python3 server.py                                  # terminal 1
python3 torch_agents/dqn_agent.py --demo           # smoke test
python3 torch_agents/dqn_agent.py --name TorchBot --steps 5000
```

## Evaluation (`torch_agents/eval.py`)

Deterministic harness: fixed seeds, no exploration, mean/std reports;
optional `--baseline` runs the same seeds for a delta line:

```bash
python -m torch_agents.eval --checkpoint torch_agents/ml_best.json --seeds 10
python -m torch_agents.eval --checkpoint A.pt --baseline B.pt --seeds 50
```

Seeds control agent-side RNG only; the world is the shared persistent
server, so treat scores as comparative. With `--baseline` and `--test
ttest` (default), identical seeds give a paired comparison: mean diff,
paired-t p-value, Cohen's d, 95% CI, and a SIGNIFICANT/INCONCLUSIVE
verdict (needs ≥5 seeds; exact Student-t math, no scipy needed).
`--out run.json` writes the full record (checkpoints, seeds, per-seed
scores, comparison) for the experiment UI.

## Population-based training (conductor)

`ml/conductor/pbt.py`: members carry hyperparameters + fitness; periodic
rounds copy the winner's checkpoint onto losers, adopt its hyperparameters
with perturbation, and reset the loser to re-prove. Gated on minimum
episodes and minimum fitness delta so noise doesn't churn the population.

## Conductor orchestrator (`ml/conductor/`)

Large-scale agent management: `Registry` (linear/torch pool with
stable/experimental branches), `Supervisor` (per-task isolation, crash
recovery, step watchdog, mixer + death-metric integration),
`ChurnManager` (Poisson arrivals, lifetimes counted in completed
episodes via the supervisor hook, differential wave startup),
`Mixer` (adaptive floor reallocation), `MetricsLogger` (JSONL with
size rotation caps),
`PBTManager`, and `runners.py` (`make_env_factory`,
`make_linear_policy`, `make_torch_policy` — the seams that let the
conductor actually run agents).

```python
from ml.conductor.conductor import Conductor
from ml.conductor.runners import make_env_factory, make_linear_policy

cond = Conductor("run_dir", max_agents=50, runner={
    "env_factory": make_env_factory("ws://localhost:8765"),
    "policy_fn": make_linear_policy("ml/ml_best.json", epsilon=0.05),
})
await cond.run(duration_seconds=3600)
```

## Soak tests (`ml/conductor/soak.py`)

```bash
python ml/conductor/soak.py --agents 50 --duration 3600 --min-agents 40
```

Exits nonzero when fewer than `--min-agents` are alive at the end.
Writes `soak.log` (all output + crash tracebacks), `soak_status.jsonl`
(periodic snapshots), `metrics.jsonl`, and the final registry. Nightly
CI runs the 50-agent/1-hour config (`.github/workflows/soak.yml`).
