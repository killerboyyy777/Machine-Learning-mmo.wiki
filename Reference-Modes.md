# ml.modes

The engine/mode seam. [Modes and tournaments](Engine-Overview#modes-and-tournaments) explains the design, and [Add a mode](Guide-Add-A-Mode) is the task guide.

```python
import ml.modes
```

## ModeContext

```python
class ModeContext:
```

What a mode may see and touch during a hook call. It has three fields:

- `world` is a read-only view of static world topology, frozen once at load.
- `mode_state` is this mode's private ledger, keyed by mode name. The engine never interprets it, and the reserved `_engine` key holds the engine's own `points`, `xp`, and `penalty` totals. It is session-only by contract: the engine does not persist it across a reconnect, so a mode treats it as turn state, never as a save file. Arena, MOBA and tower-defense match state lives here and is rebuilt for each session.
- `config` is the mode's validated config.

The dataclass is frozen, and `world` is frozen recursively, so a mode cannot write engine state through it.

[Modes and tournaments](Engine-Overview#modes-and-tournaments)

## BaseMode

```python
class BaseMode:
```

One ruleset. Subclass it and decorate with [`register`](#register).

Every hook passes through by default: `initial_state()`, `spawn_room(ctx)`, `on_login(ctx, character)`, `on_respawn(ctx, character)`, `on_tick(ctx, character)`, `score_kill(ctx, killer, victim, base_points, base_xp)`, `score_death(ctx, character, base_penalty)`, `on_kill(ctx, killer, victim)`, and `on_death(ctx, character)`. `config_schema()` declares validated config knobs.

`version` is the mode API version, not a mode release number. It defaults to [`MODE_API_VERSION`](#mode_api_version), and [`select`](#select) refuses a mode that declares another major. The v1 hooks are exactly the methods above; a change to one is a v2 change.

`score_kill` returns `(points, xp)` for the engine ledger, and `score_death` returns a penalty. A hook that raises is logged, and the engine carries on as if it returned its default.

[Modes and tournaments](Engine-Overview#modes-and-tournaments)

## MODE_API_VERSION

```python
MODE_API_VERSION = 1
```

The mode API version this build implements. 1.0 pins it at 1: the v1 hooks are `initial_state`, `spawn_room`, `on_login`, `on_respawn`, `on_tick`, `score_kill`, `score_death`, `on_kill`, `on_death` and `config_schema`, and `ModeContext.mode_state` is session-only. A mode that declares no version of its own is admitted as v1 with a warning; that grace is removed in 2.0.0 ([#2362](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/2362), [ledger](Upgrade-to-1.0#the-10-deprecation-ledger)). A newer major is refused by [`select`](#select) and [`instantiate`](#instantiate).

[Modes and tournaments](Engine-Overview#modes-and-tournaments)

## available

```python
def available():
```

Returns the sorted names of registered modes, importing the built-ins first.

[Modes and tournaments](Engine-Overview#modes-and-tournaments)

## config_for

```python
def config_for(name):
```

Returns the config schema for a mode name, or `{}` for the omitted or base mode.

[Modes and tournaments](Engine-Overview#modes-and-tournaments)

## get

```python
def get(name):
```

Fetches a registered mode class by name. An unknown name raises `KeyError` with the available names.

[Modes and tournaments](Engine-Overview#modes-and-tournaments)

## instantiate

```python
def instantiate(name, **config):
```

Builds a mode instance from a name and config keyword arguments.

[Modes and tournaments](Engine-Overview#modes-and-tournaments)

## isolate

```python
def isolate(store, name):
```

Returns the isolated ledger for `name` in `store`, creating it when absent. A ledger that is not a dict raises `ValueError` instead of being wiped.

[Modes and tournaments](Engine-Overview#modes-and-tournaments)

## load_config

```python
def load_config(path):
```

Reads the mode config from a JSON file. The 1.0 shape is `{"version": 1, "modes": {mode: {knob: value}}}`. A bare `{mode: {knob: value}}` object is the v0 shape and is read with a warning; it is removed in 2.0.0 ([#2360](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/2360), [ledger](Upgrade-to-1.0#the-10-deprecation-ledger)). It returns `{}` for an empty path or an unusable file, and raises `ValueError` for a version this build does not know instead of half-reading it.

[Modes and tournaments](Engine-Overview#modes-and-tournaments)

## register

```python
def register(mode_cls):
```

Class decorator that enrolls a mode under its `name`. It raises `ValueError` for an empty or reserved name, and for a duplicate.

[Modes and tournaments](Engine-Overview#modes-and-tournaments)

## select

```python
def select(name=None, config=None):
```

Builds the named mode, or `BaseMode` when no name is given. An unknown name, an unknown config key or a mode that declares an API version other than [`MODE_API_VERSION`](#mode_api_version) raises `ValueError` instead of falling back silently.

[Modes and tournaments](Engine-Overview#modes-and-tournaments)
