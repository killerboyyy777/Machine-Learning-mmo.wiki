# Text MMO engine wiki

This wiki is the documentation home. The [README](https://github.com/killerboyyy777/Machine-Learning-mmo#readme) in the repository is a short landing page, and the deep documentation lives here.

## Start here

- [Documentation index](Docs-Index) maps every page by kind: Learn, quick starts, guides and reference.
- [Glossary](Glossary) fixes the sense of each term.
- [Quickstart-Server](Quickstart-Server) runs the game server. [Quickstart-Training](Quickstart-Training), [Quickstart-Conductor](Quickstart-Conductor), [Quickstart-Dashboard](Quickstart-Dashboard) and [Quickstart-Plugins](Quickstart-Plugins) cover the other modes.
- [Reference-Index](Reference-Index) has one entry per public export, written from the source.
- [[Protocol]] is the exhaustive wire reference: every client command, every server message and the versioning rule.
- [[Client-Recipes]] has working client snippets in Python and the browser, plus an LLM agent loop.
- [[First-Session]] walks the first ten minutes in the world.

## Inhabit the world

- [[World-Map]] lists all 43 rooms with exits, NPCs, shops, loot and gather nodes.
- [[Game-Systems]] covers equipment, carry cap, ammo, world-building, parties and instanced dungeons, leveling, companions and breeding, craft jobs, market and treasury, guilds, intel, claims, freight, quests, scoring, multiplayer rules, capacity limits and accounts.
- [[Companion-Scripts]] describes the DroneLang v1 grammar for wolf, mule and sheep companions, with predicates, actions, limits and worked examples.
- [[Arena]] covers queueing and pairing, rounds, the Elo ladder, watching a match, and why the second game mode moves no gold, items or deaths.
- [Engine-Overview](Engine-Overview) is the long form of the README: rooms, the tick, the protocol, actions and observations, agents, the dashboard, save files, checkpoints, the registry, the conductor, soak, PBT, the economy topics, modes and tournaments, balance measurement, and the generalist pilot.
- Modes and tournaments are taught in [Engine-Overview: Modes and tournaments](Engine-Overview#modes-and-tournaments), with the mode seam in [Reference-Modes](Reference-Modes) and the task guide in [Guide-Add-A-Mode](Guide-Add-A-Mode).

## Train agents

- [[ML-Guide]] points at the ML concept sections, the training and conductor quick starts, and the reference entries.
- [Reference-Env](Reference-Env), [Reference-Conductor](Reference-Conductor), [Reference-ML](Reference-ML) and [Reference-Torch](Reference-Torch) cover the public ML exports.
- [Guide-Train-With-A-Reward-Formula](Guide-Train-With-A-Reward-Formula), [Guide-Replay-A-Run](Guide-Replay-A-Run) and [Guide-Equal-Cost-Replay](Guide-Equal-Cost-Replay) are the task guides.

## Operate it

- [[Operations]] covers observability, configuration, Docker, the standalone bundle and release history.
- [[Upgrade-to-1.0]] covers the move from 0.x: backup, config migration, saves, checkpoints and the 1.x compatibility promise.
- [[Configuration]] points at the environment table, the config guide and the save-file notes.
- [[Dashboard]] points at the dashboard section, the quick start and the TUI reference.
- [[Testing]] points at the contributor workflow, the CI workflows and the observability notes.
- [[Balance]] points at the balance measurement section and the `balance.py` reference.
- [[Troubleshooting]] covers 0 players online, wedged runs, ghosts, stale checkpoints, ports and world resets.
- [Guide-Configure-The-Server](Guide-Configure-The-Server) and [Guide-Customize-The-World](Guide-Customize-The-World) walk the common changes.

## Releases and planning

- [[Roadmap-to-1.0]] lists the feature plan for v1.0.0.
- [[v0.50.0-plan]] records the v0.50.0 feature release (tagged 2026-12-10): the architecture wave, arena brackets, equal-cost replay, wheel packaging and the documentation move.
- [[index]] is the full page index with a one-line summary per page.

## Contribute

- [CONTRIBUTING](https://github.com/killerboyyy777/Machine-Learning-mmo/blob/master/CONTRIBUTING.md) covers the workflow, lanes and conventions.
- [Code of Conduct](https://github.com/killerboyyy777/Machine-Learning-mmo/blob/master/CODE_OF_CONDUCT.md)
- [Security](https://github.com/killerboyyy777/Machine-Learning-mmo/blob/master/SECURITY.md)
