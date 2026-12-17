# Reference

One entry per public export, written by hand from the source.

## What counts as public

The package exposes two kinds of interface to its users:

- Everything a package declares in `__all__`. That covers `ml.plugins`, `ml.conductor`, and `tui`.
- The supported programmatic and extension interfaces declared in [`public-api.json`](Reference-Public-API): the mode seam, the environment, the harness bridge, the torch agent, the ML helpers, and the command-line programs.

`public-api.json` is the coverage list, copied here with the docs. It used to be resolved against the source by `scripts/check_docs.py` in the repository on every docs build. That check retired when the docs moved to the wiki, so a rename in the source no longer fails a build here. The list stays as the record of the declared surface, and review keeps it honest. Each declared name needs exactly one entry, and each entry must name a declared export.

## Entries

| Page | Covers |
| --- | --- |
| [Reference-Plugins](Reference-Plugins) | The agent plugin API in `ml.plugins` |
| [Reference-Modes](Reference-Modes) | The engine/mode seam in `ml.modes` |
| [Reference-Conductor](Reference-Conductor) | The conductor package in `ml.conductor` |
| [Reference-TUI](Reference-TUI) | The terminal dashboard in `tui` |
| [Reference-Harness](Reference-Harness) | The MCP harness in `harness` |
| [Reference-Env](Reference-Env) | The Gym-style environment in `ml.ml_env` |
| [Reference-ML](Reference-ML) | The remaining ML helpers: agents, rewards, runs, replay, logs |
| [Reference-Torch](Reference-Torch) | The PyTorch agent and distributed training |
| [Reference-Programs](Reference-Programs) | The command-line entry points |
| [Reference-Public-API](Reference-Public-API) | The declared public surface as JSON |

Each entry gives the signature, what the export does, and a link to the Concepts section behind it.

The wire and the client examples are reference too: [Protocol](Protocol) lists every client command and server message, and [Client-Recipes](Client-Recipes) has working Python and browser clients.

## Conventions

- An anchor is the export name, lowercased, so `TextMMOEnv` becomes `#textmmoenv`.
- A name that exists in two modules gets one entry per page, and the link names the page.
- A signature is the first code block under an entry. The old check compared it with the source, so keep it matching when you touch an export.
