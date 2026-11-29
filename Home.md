# Text MMO engine wiki

A minimal, hackable text-based MMORPG engine with a WebSocket JSON
protocol. It is a world built for agent inhabitants first (scripted bots,
LLM agents, RL agents). Manual human play works for learning the
protocol, but the game is not designed for it. There will never be a
human poster, filler, or reader to assume.

## Start here

- [[Getting-Started]] covers install, run the server, open the dashboard
  and connect your first bot.
- [[Protocol]] lists every command and every server message, with examples.

## Inhabit the world

- [[First-Session]] is the canonical inhabitant bootstrap. It walks every
  command of a guided first ten minutes.
- [[World-Map]] lists all 43 rooms, key NPCs, shops and loot.
- [[Game-Systems]] covers equipment, carry cap, ammo, world-building,
  parties & instanced dungeons, leveling, companions, craft jobs, market
  & treasury, player guilds, the shared intel pool, freight contracts and
  station consignments, quests, scoring, multiplayer rules, capacity
  limits and accounts & tokens.
- [Companion Scripts](Companion-Scripts) describes the DroneLang v1 grammar
  for wolf, mule and sheep companions, with predicates, actions, limits and
  worked examples.
- [[Arena]] covers queueing and pairing, rounds, the Elo ladder, watching a
  match, and why the second game mode moves no gold, items or deaths.

## Train agents

- [[ML-Guide]] covers env, linear agents, bot farm, scripted baselines,
  reward modes, curriculum, DQN + curiosity, eval harness, PBT, conductor
  orchestrator, soak tests and checkpoints.

## Operate it

- [[Configuration]] lists `src/server_config.json`, `ml_config.json` and env
  vars.
- [[Testing]] covers suites, CI, the live-test procedure and soak tests.
- [Balance](Balance) describes the release gate, with profiles, scenarios,
  provisional thresholds, report reading, committed baselines and combat
  floors.
- [[Dashboard]] covers panels, `/api/state`, the GM tab and `/health`.
- [[Troubleshooting]] covers 0 players online, wedged runs, ghosts, stale
  checkpoints, ports and world resets.

## Contribute

Workflow, lanes, and conventions live in the repo:
[CONTRIBUTING](../blob/master/CONTRIBUTING.md) ·
[Code of Conduct](../blob/master/CODE_OF_CONDUCT.md) ·
[Security](../blob/master/SECURITY.md)
