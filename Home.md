# Text MMO engine wiki

> Lint state: index links checked 2026-12-09 against `repo@ee5f78f` (master, version 0.49.2; newest tag v0.49.1).

The wiki keeps the deep dives that do not fit the repository docs. The [README](../blob/master/README.md) is Learn, [docs/](../blob/master/docs/README.md) holds the quick starts, guides and reference, and [GLOSSARY.md](../blob/master/GLOSSARY.md) fixes the sense of each term.

## Start here

- [API reference](../blob/master/docs/reference/README.md) has one entry per public export, written from the source.
- [Documentation index](../blob/master/docs/README.md) maps every page in the repository docs.
- [[Protocol]] is the exhaustive wire reference: every client command, every server message and the versioning rule.
- [[Client-Recipes]] has working client snippets in Python and the browser, plus an LLM agent loop.
- [[Getting-Started]] points at install, run and first connection.
- [[First-Session]] walks the first ten minutes in the world.

## Inhabit the world

- [[World-Map]] lists all 43 rooms with exits, NPCs, shops, loot and gather nodes.
- [[Game-Systems]] covers equipment, carry cap, ammo, world-building, parties and instanced dungeons, leveling, companions and breeding, craft jobs, market and treasury, guilds, intel, claims, freight, quests, scoring, multiplayer rules, capacity limits and accounts.
- [[Companion-Scripts]] describes the DroneLang v1 grammar for wolf, mule and sheep companions, with predicates, actions, limits and worked examples.
- [[Arena]] covers queueing and pairing, rounds, the Elo ladder, watching a match, and why the second game mode moves no gold, items or deaths.
- Modes and tournaments are taught in [README: Modes and tournaments](../blob/master/README.md#modes-and-tournaments), with the mode seam in [docs/reference/modes.md](../blob/master/docs/reference/modes.md) and the task guide in [docs/guides/add-a-mode.md](../blob/master/docs/guides/add-a-mode.md).

## Train agents

- [[ML-Guide]] points at the README concept sections, the training and conductor quick starts, and the ML reference entries.

## Operate it

- [[Configuration]] points at the environment table, the config guide and the save-file notes.
- [[Dashboard]] points at the dashboard section, the quick start and the TUI reference.
- [[Testing]] points at the contributor workflow, the CI workflows and the observability notes.
- [[Balance]] points at the balance measurement section and the `balance.py` reference.
- [[Troubleshooting]] covers 0 players online, wedged runs, ghosts, stale checkpoints, ports and world resets.

## Releases and planning

- [[Roadmap-to-1.0]] lists the feature plan from v0.50.0 to v1.0.0.
- [[v0.49.1-plan]] records the v0.49.1 patch (tagged 2026-12-08): tournament loader keys, arena room observation and the version bump.
- [[index]] is the full page index with a one-line summary per page.

## Contribute

- [CONTRIBUTING](../blob/master/CONTRIBUTING.md) covers the workflow, lanes and conventions.
- [Code of Conduct](../blob/master/CODE_OF_CONDUCT.md)
- [Security](../blob/master/SECURITY.md)
