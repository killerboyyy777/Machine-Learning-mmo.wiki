# torch_agents

The PyTorch agent and distributed training. [Agents](Engine-Overview#agents) explains where the DQN fits, and [Checkpoints](Engine-Overview#checkpoints) explains what it saves.

```python
import torch_agents
```

These entries need the training requirements (`pip install -r requirements-train.txt`).

## Checkpoint compatibility

`torch_agents.checkpoint` owns the payload. `format_version` is `1`, separate from the provenance dict, and a payload without it is read as version 1. The pre-split names `ml_weights.json` and `ml_best.json` are still read when the current checkpoint file is absent; that fallback is removed in 2.0.0 ([#2364](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/2364), [ledger](Upgrade-to-1.0#the-10-deprecation-ledger)). The absent-`format_version` default is kept, because a newer payload declares its version and is refused. Every refusal below leaves the agent unchanged.

| Payload | Outcome |
| --- | --- |
| `format_version` 1, or absent | Loads |
| `format_version` newer than 1, zero, or not an integer | Refused with `format_version` |
| `obs_size` other than 228 | Refused with `obs_size` |
| `n_actions` other than 69 | Refused with `n_actions` |
| HER checkpoint in a HER run | Loads |
| HER checkpoint in a non-HER run | Refused with `policy_input_size` |
| Non-HER checkpoint in a HER run | Refused with `her` |
| RND keys present | Restored as one group |
| RND keys absent | Loads, RND starts fresh |
| `td_norm`, `td_clip` or `noop_penalty` differ | Loads, with a warning |
| Farm sidecar stale | Ignored; the model's lifetime count wins |
| Primary missing, best file present | Falls back to the best file |
| Rank above 0 | Writes no checkpoint |

`OBS_SIZE` (228) and `N_ACTIONS` (69) are frozen for 1.x. Adding an observation field, even an optional one, is a 2.0 change.

## DQN

```python
class DQN(nn.Module):
```

An MLP with a shared trunk and five output heads: the Q head and the auxiliary gold, loot, market, and quest prediction heads. `forward(x)` returns the head outputs, and `get_q(x)` returns the Q values alone.

[Agents](Engine-Overview#agents)

## DistributedConfig

```python
class DistributedConfig:
```

The rank configuration read from torchrun's environment. `is_distributed()` is true for an enabled multi-rank run, and `is_primary()` is true on rank 0.

[Checkpoints](Engine-Overview#checkpoints)

## DistributedContext

```python
class DistributedContext:
```

Binds rank configuration to the collective backend. It scopes character names per rank, splits the step budget, averages gradients, averages RND statistics at the final checkpoint, and keeps checkpoint writes on rank 0. `barrier()` and `close()` manage the process group.

[Checkpoints](Engine-Overview#checkpoints)

## TorchDQNAgent

```python
class TorchDQNAgent:
```

A DQN agent with auxiliary gold, loot, market, and quest prediction heads.

- `act(features, epsilon=None, mask=None)` picks an action.
- `store(transition)` adds one transition to replay.
- `learn()` samples a minibatch and performs one update.
- `train(total_steps, save_every=500)` runs the loop.
- `save_weights(path=None)` and `load_weights(path=None)` persist it.
- `set_goal(goal=None)` adopts a goal from env info.
- `rnd_bonus(features)` and `update_rnd(states)` drive the curiosity module.
- `reset_env(env)` reconnects with logged backoff.

[Agents](Engine-Overview#agents)

## build_context

```python
def build_context(config=None, process_group=None):
```

Creates a [`DistributedContext`](#distributedcontext). Only an enabled multi-rank config opens torch distributed, so a plain launch stays single-process.

[Checkpoints](Engine-Overview#checkpoints)

## evaluate

```python
def evaluate(checkpoint, policy, url, seeds, steps, reward_mode, tag="", reward_formula=None, run_id=None, her=False):
```

Evaluates a checkpoint on fixed seeds and returns the per-seed scores and the comparison block. `policy` is `torch` or `linear`, and `her` marks a goal-conditioned checkpoint.

[Checkpoints](Engine-Overview#checkpoints)
