# ml.conductor

The conductor package. [The conductor](Engine-Overview#the-conductor) explains the whole, and [Soak](Engine-Overview#soak) covers the CLI that drives it.

```python
import ml.conductor
```

## AgentEntry

```python
class AgentEntry:
```

One agent in the registry, as a read-only value. It holds the agent id, type, branch, character name, checkpoint path, lineage and parent, created and last-active times, episode count, total reward, goal, and alive flag. Callers change an entry only through `RegistryBackend` transitions such as `mark_dead` and `set_agent_type`, never by writing its fields. The registry keeps these slots compact.

[The registry](Engine-Overview#the-registry)

## AgentTask

```python
class AgentTask:
```

Wraps one agent's episode loop with fault isolation, so a crashing or hung policy costs its own agent and not the process.

[The conductor](Engine-Overview#the-conductor)

## ChurnManager

```python
class ChurnManager:
```

Manages agent lifecycle: arrivals, deaths, and wave startup. It draws arrivals from a Poisson process and lifetimes from a geometric distribution.

[The conductor](Engine-Overview#the-conductor)

## Conductor

```python
class Conductor:
```

Top-level orchestrator for large-scale agent management. It ties the registry, supervisor, churn, mixer, metrics, and PBT together against one server. `Conductor(pbt={})` enables PBT for custom experiments. The single `runner` argument is a legacy alias for one `runners` slot; it is removed in 2.0.0 ([#2365](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/2365), [ledger](Upgrade-to-1.0#the-10-deprecation-ledger)).

[The conductor](Engine-Overview#the-conductor)

## MetricsLogger

```python
class MetricsLogger:
```

Append-only JSONL metrics writer with size-based rotation.

[The conductor](Engine-Overview#the-conductor)

## Mixer

```python
class Mixer:
```

Adaptive floor reallocation for dungeon-based agent distribution.

[The conductor](Engine-Overview#the-conductor)

## PBTManager

```python
class PBTManager:
```

Exploit/explore loop over registry-backed population members. It copies the best weights over the worst and perturbs hyperparameters after each round.

[PBT](Engine-Overview#pbt)

## Registry

```python
class Registry(RegistryBackend):
```

Central registry for all conductor-managed agents. It keeps stable and experimental branches per agent type, persists under the run directory, and resumes by default. The `--reset` ladder (`none`, `lineage`, `cell`, `all`) chooses how much to forget first.

[The registry](Engine-Overview#the-registry)

## Supervisor

```python
class Supervisor:
```

Manages isolated agent tasks with fault recovery. It owns policy timeouts and retires a slot after repeated faults from one plugin policy.

[The conductor](Engine-Overview#the-conductor)

## geometric_lifetime

```python
def geometric_lifetime(mean_episodes, rng=None):
```

Draws an agent lifetime in episodes from a geometric distribution with the given mean.

[The conductor](Engine-Overview#the-conductor)

## poisson_interval

```python
def poisson_interval(rate_per_minute, rng=None):
```

Draws the next inter-arrival time in seconds for a Poisson process at the given rate.

[The conductor](Engine-Overview#the-conductor)

## wave_startup

```python
def wave_startup(count, wave_size, wave_delay_seconds, rng=None):
```

Generates per-agent waits for a wave-based startup, so a large population comes up in bounded batches.

[The conductor](Engine-Overview#the-conductor)
