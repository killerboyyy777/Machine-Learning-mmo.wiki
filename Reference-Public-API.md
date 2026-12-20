# Public API

The declared public surface, moved here with the reference docs. `public-api.json` sits beside this page in the wiki repository. The `versions` object pins the extension API version for each export group: `ml.modes` and `ml.plugins` are at v1 for 1.0, enforced by `MODE_API_VERSION` and `PLUGIN_API_VERSION`.

The checked snapshot of this surface lives in `tests/test_public_api.py`, with its golden in `tests/public_api_expected.json`. Regenerate the golden with `python tests/test_public_api.py --update`, only in a major release: a 1.x fix that must change a signature is a bug in the 1.0 plan, not a snapshot edit.

```json
{
  "rule": "Public means what the package exposes to its users. Every name in a package __all__ is public. The remaining entries are the supported extension and programmatic interfaces, declared by hand and verified against the source. Each entry needs exactly one Reference heading named after it, on the listed page.",
  "versions": {
    "ml.modes": 1,
    "ml.plugins": 1
  },
  "exports": [
    {
      "module": "ml.plugins",
      "name": "AgentPlugin",
      "page": "Reference-Plugins"
    },
    {
      "module": "ml.plugins",
      "name": "KNOWN_AGENT_TYPES",
      "page": "Reference-Plugins"
    },
    {
      "module": "ml.plugins",
      "name": "PLUGIN_API_VERSION",
      "page": "Reference-Plugins"
    },
    {
      "module": "ml.plugins",
      "name": "REGISTRY",
      "page": "Reference-Plugins"
    },
    {
      "module": "ml.plugins",
      "name": "discover",
      "page": "Reference-Plugins"
    },
    {
      "module": "ml.plugins",
      "name": "get",
      "page": "Reference-Plugins"
    },
    {
      "module": "ml.plugins",
      "name": "instantiate",
      "page": "Reference-Plugins"
    },
    {
      "module": "ml.plugins",
      "name": "load_plugins",
      "page": "Reference-Plugins"
    },
    {
      "module": "ml.plugins",
      "name": "manifest_problems",
      "page": "Reference-Plugins"
    },
    {
      "module": "ml.plugins",
      "name": "parse_slot",
      "page": "Reference-Plugins"
    },
    {
      "module": "ml.plugins",
      "name": "register",
      "page": "Reference-Plugins"
    },
    {
      "module": "ml.modes",
      "name": "BaseMode",
      "page": "Reference-Modes"
    },
    {
      "module": "ml.modes",
      "name": "MODE_API_VERSION",
      "page": "Reference-Modes"
    },
    {
      "module": "ml.modes",
      "name": "ModeContext",
      "page": "Reference-Modes"
    },
    {
      "module": "ml.modes",
      "name": "available",
      "page": "Reference-Modes"
    },
    {
      "module": "ml.modes",
      "name": "config_for",
      "page": "Reference-Modes"
    },
    {
      "module": "ml.modes",
      "name": "get",
      "page": "Reference-Modes"
    },
    {
      "module": "ml.modes",
      "name": "instantiate",
      "page": "Reference-Modes"
    },
    {
      "module": "ml.modes",
      "name": "isolate",
      "page": "Reference-Modes"
    },
    {
      "module": "ml.modes",
      "name": "load_config",
      "page": "Reference-Modes"
    },
    {
      "module": "ml.modes",
      "name": "register",
      "page": "Reference-Modes"
    },
    {
      "module": "ml.modes",
      "name": "select",
      "page": "Reference-Modes"
    },
    {
      "module": "ml.conductor",
      "name": "AgentEntry",
      "page": "Reference-Conductor"
    },
    {
      "module": "ml.conductor",
      "name": "AgentTask",
      "page": "Reference-Conductor"
    },
    {
      "module": "ml.conductor",
      "name": "ChurnManager",
      "page": "Reference-Conductor"
    },
    {
      "module": "ml.conductor",
      "name": "Conductor",
      "page": "Reference-Conductor"
    },
    {
      "module": "ml.conductor",
      "name": "MetricsLogger",
      "page": "Reference-Conductor"
    },
    {
      "module": "ml.conductor",
      "name": "Mixer",
      "page": "Reference-Conductor"
    },
    {
      "module": "ml.conductor",
      "name": "PBTManager",
      "page": "Reference-Conductor"
    },
    {
      "module": "ml.conductor",
      "name": "Registry",
      "page": "Reference-Conductor"
    },
    {
      "module": "ml.conductor",
      "name": "Supervisor",
      "page": "Reference-Conductor"
    },
    {
      "module": "ml.conductor",
      "name": "geometric_lifetime",
      "page": "Reference-Conductor"
    },
    {
      "module": "ml.conductor",
      "name": "poisson_interval",
      "page": "Reference-Conductor"
    },
    {
      "module": "ml.conductor",
      "name": "wave_startup",
      "page": "Reference-Conductor"
    },
    {
      "module": "tui",
      "name": "DEFAULT_TAB",
      "page": "Reference-TUI"
    },
    {
      "module": "tui",
      "name": "TABS",
      "page": "Reference-TUI"
    },
    {
      "module": "tui",
      "name": "TAB_IDS",
      "page": "Reference-TUI"
    },
    {
      "module": "tui",
      "name": "TAB_LABELS",
      "page": "Reference-TUI"
    },
    {
      "module": "tui",
      "name": "SnapshotClient",
      "page": "Reference-TUI"
    },
    {
      "module": "tui",
      "name": "SnapshotError",
      "page": "Reference-TUI"
    },
    {
      "module": "tui",
      "name": "SnapshotPoller",
      "page": "Reference-TUI"
    },
    {
      "module": "tui",
      "name": "label_for",
      "page": "Reference-TUI"
    },
    {
      "module": "tui",
      "name": "next_tab",
      "page": "Reference-TUI"
    },
    {
      "module": "tui",
      "name": "prev_tab",
      "page": "Reference-TUI"
    },
    {
      "module": "harness.bridge",
      "name": "BacklogError",
      "page": "Reference-Harness"
    },
    {
      "module": "harness.bridge",
      "name": "BridgeError",
      "page": "Reference-Harness"
    },
    {
      "module": "harness.bridge",
      "name": "ConnectionLost",
      "page": "Reference-Harness"
    },
    {
      "module": "harness.bridge",
      "name": "GameBridge",
      "page": "Reference-Harness"
    },
    {
      "module": "harness.bridge",
      "name": "LoginError",
      "page": "Reference-Harness"
    },
    {
      "module": "harness.mcp_stdio",
      "name": "McpServer",
      "page": "Reference-Harness"
    },
    {
      "module": "harness.mcp_stdio",
      "name": "RpcError",
      "page": "Reference-Harness"
    },
    {
      "module": "ml.ml_env",
      "name": "TextMMOEnv",
      "page": "Reference-Env"
    },
    {
      "module": "ml.ml_env",
      "name": "flatten_obs",
      "page": "Reference-Env"
    },
    {
      "module": "ml.ml_env",
      "name": "goal_reward",
      "page": "Reference-Env"
    },
    {
      "module": "ml.ml_env",
      "name": "mutate_goal",
      "page": "Reference-Env"
    },
    {
      "module": "ml.ml_env",
      "name": "reward_vector",
      "page": "Reference-Env"
    },
    {
      "module": "ml.ml_env",
      "name": "sample_goal",
      "page": "Reference-Env"
    },
    {
      "module": "ml.ml_client",
      "name": "LinearQAgent",
      "page": "Reference-ML"
    },
    {
      "module": "ml.reward_dsl",
      "name": "RewardFormula",
      "page": "Reference-ML"
    },
    {
      "module": "ml.reward_dsl",
      "name": "RewardFormulaError",
      "page": "Reference-ML"
    },
    {
      "module": "ml.reward_dsl",
      "name": "compile_formula",
      "page": "Reference-ML"
    },
    {
      "module": "ml.reward_dsl",
      "name": "evaluate",
      "page": "Reference-ML"
    },
    {
      "module": "ml.reward_dsl",
      "name": "reference",
      "page": "Reference-ML"
    },
    {
      "module": "ml.versioning",
      "name": "checkpoint_version",
      "page": "Reference-ML"
    },
    {
      "module": "ml.transcript",
      "name": "TranscriptWriter",
      "page": "Reference-ML"
    },
    {
      "module": "ml.replay",
      "name": "load_transcript",
      "page": "Reference-ML"
    },
    {
      "module": "ml.replay",
      "name": "play",
      "page": "Reference-ML"
    },
    {
      "module": "ml.replay",
      "name": "replay_artifact",
      "page": "Reference-ML"
    },
    {
      "module": "ml.telemetry",
      "name": "Telemetry",
      "page": "Reference-ML"
    },
    {
      "module": "ml.structured_log",
      "name": "StructuredLog",
      "page": "Reference-ML"
    },
    {
      "module": "ml.runlog",
      "name": "Run",
      "page": "Reference-ML"
    },
    {
      "module": "ml.runlog",
      "name": "list_runs",
      "page": "Reference-ML"
    },
    {
      "module": "ml.runlog",
      "name": "read_run",
      "page": "Reference-ML"
    },
    {
      "module": "ml.runlog",
      "name": "start_run",
      "page": "Reference-ML"
    },
    {
      "module": "torch_agents.dqn_agent",
      "name": "DQN",
      "page": "Reference-Torch"
    },
    {
      "module": "torch_agents.dqn_agent",
      "name": "TorchDQNAgent",
      "page": "Reference-Torch"
    },
    {
      "module": "torch_agents.distributed",
      "name": "DistributedConfig",
      "page": "Reference-Torch"
    },
    {
      "module": "torch_agents.distributed",
      "name": "DistributedContext",
      "page": "Reference-Torch"
    },
    {
      "module": "torch_agents.distributed",
      "name": "build_context",
      "page": "Reference-Torch"
    },
    {
      "module": "torch_agents.eval",
      "name": "evaluate",
      "page": "Reference-Torch"
    }
  ],
  "programs": [
    {
      "name": "server.py",
      "page": "Reference-Programs",
      "source": "src/server.py"
    },
    {
      "name": "small-text-mmo",
      "page": "Reference-Programs",
      "source": "src/start.py"
    },
    {
      "name": "soak.py",
      "page": "Reference-Programs",
      "source": "src/ml/conductor/soak.py"
    },
    {
      "name": "balance.py",
      "page": "Reference-Programs",
      "source": "src/ml/balance.py"
    },
    {
      "name": "ml_botfarm.py",
      "page": "Reference-Programs",
      "source": "src/ml/ml_botfarm.py"
    },
    {
      "name": "ml_client.py",
      "page": "Reference-Programs",
      "source": "src/ml/ml_client.py"
    },
    {
      "name": "torch_farm.py",
      "page": "Reference-Programs",
      "source": "src/torch_agents/torch_farm.py"
    },
    {
      "name": "eval.py",
      "page": "Reference-Programs",
      "source": "src/torch_agents/eval.py"
    },
    {
      "name": "replay.py",
      "page": "Reference-Programs",
      "source": "src/ml/replay.py"
    },
    {
      "name": "equal_cost.py",
      "page": "Reference-Programs",
      "source": "src/ml/equal_cost.py"
    },
    {
      "name": "tui",
      "page": "Reference-Programs",
      "source": "src/tui/app.py"
    },
    {
      "name": "harness",
      "page": "Reference-Programs",
      "source": "src/harness/__main__.py"
    }
  ],
  "excluded_alls": {
    "ml.ml_botfarm": "A trainer module, not a library entry point. Its __all__ re-exports names that are documented from their own modules (TextMMOEnv, LinearQAgent, flatten_obs) plus trainer internals, including ScriptedPolicy, which is not a supported library export."
  }
}
```
