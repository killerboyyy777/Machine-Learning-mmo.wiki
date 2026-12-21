# ml.plugins

The agent plugin API. [Agents](Engine-Overview#agents) explains where plugins fit, and [`plugins/README.md`](https://github.com/killerboyyy777/Machine-Learning-mmo/blob/master/plugins/README.md) is the task guide.

```python
import ml.plugins
```

## AgentPlugin

```python
class AgentPlugin:
```

One agent kind. Subclass it, decorate the subclass with [`register`](#register), and the conductor can select it with `--slot`.

A subclass may override these members:

- `name` is the slot name, unique and ASCII.
- `agent_type` is one of [`KNOWN_AGENT_TYPES`](#known_agent_types).
- `api_version` is the plugin API version, defaulting to [`PLUGIN_API_VERSION`](#plugin_api_version). Admission refuses a plugin that declares another major.
- `config_schema()` returns `{param: {"type": callable, "default": value, "help": str}}`. [`instantiate`](#instantiate) validates config against it.
- `act(obs, agent_id, mask=None)` is a learned-style policy and returns an action index.
- `select(env)` is a scripted-style policy and returns an action index from the live environment.
- `goal_dim` is the goal-vector width the policy consumes, or `None` when it ignores goals.
- `on_episode_end(info)`, `reward(signals)`, `learn(prev_obs, action, reward, next_obs, done, next_mask=None)`, `save(path)`, and `load(path)` are optional hooks. Each defaults to a no-op. The supervisor passes `next_mask` only when the hook accepts six positional arguments.

`make_policy()` builds the supervisor closure for whichever of `act` or `select` the subclass defines.

The v1 surface is the members above. Changing a signature or return contract is a v2 change.

[Agents](Engine-Overview#agents)

## PLUGIN_API_VERSION

```python
PLUGIN_API_VERSION = 1
```

The plugin API version this build implements. 1.0 pins it at 1: the v1 surface is `config_schema`, `act` or `select`, `goal_dim`, and the optional `on_episode_end`, `reward`, `learn`, `save` and `load` hooks. A plugin that declares no version of its own is admitted as v1 with a warning; that grace is removed in 2.0.0 ([#2363](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/2363), [ledger](Upgrade-to-1.0#the-10-deprecation-ledger)). A newer major is refused at admission.

[Agents](Engine-Overview#agents)

## KNOWN_AGENT_TYPES

```python
KNOWN_AGENT_TYPES = ("linear", "scripted", "torch", "custom")
```

The `agent_type` values admission accepts. Per-type status and [PBT](Engine-Overview#pbt) read the label, so a plugin that invents one lands in a bucket nothing else shares.

[Agents](Engine-Overview#agents)

## REGISTRY

```python
REGISTRY = {}
```

The process-wide map from plugin name to `AgentPlugin` subclass. [`register`](#register) fills it, and [`discover`](#discover) returns it.

[Agents](Engine-Overview#agents)

## discover

```python
def discover(plugin_dir=None):
```

Imports the built-in plugins and every `*.py` file in `plugin_dir`, then returns [`REGISTRY`](#registry). An import error in an external file propagates, because a broken plugin should fail loudly.

[Agents](Engine-Overview#agents)

## get

```python
def get(name):
```

Fetches a registered plugin class by name, discovering the built-ins first when the name is absent. An unknown name raises `KeyError` with the available names.

[Agents](Engine-Overview#agents)

## instantiate

```python
def instantiate(name, **config):
```

Builds a plugin instance from a name and config keyword arguments. Config keys and types are validated by the plugin's `config_schema()`.

[Agents](Engine-Overview#agents)

## load_plugins

```python
def load_plugins(plugin_dir=None):
```

Discovers `plugin_dir` and admits only plugins with a sound manifest. It returns `(admitted, rejected)`, where `rejected` holds `(name, reason)` pairs. Each file is first imported in a child process, so a file that crashes or hangs on import costs its own slot, not the run.

[Agents](Engine-Overview#agents)

## manifest_problems

```python
def manifest_problems(plugin_cls):
```

Returns the reasons a plugin cannot be admitted, and an empty list when it can. It checks the name, the `agent_type`, the [`api_version`](#plugin_api_version), the shape of `config_schema()`, and that the plugin can be built from its own defaults.

[Agents](Engine-Overview#agents)

## parse_slot

```python
def parse_slot(spec):
```

Parses a `--slot` spec into `{"plugin", "config", "env", "weight"}`. `NAME` alone sets defaults, `NAME:key=value` fills config, `env_*` keys route to the environment, and `weight=N` repeats the slot. A backslash escapes `\`, `,`, and `=`. Bad syntax raises `ValueError`.

[Agents](Engine-Overview#agents)

## register

```python
def register(plugin_cls):
```

Class decorator that enrolls a plugin under its `name`. It raises `ValueError` for an empty or reserved name, and for a duplicate.

[Agents](Engine-Overview#agents)
