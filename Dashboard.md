# Dashboard

> Lint state: code claims verified at `repo@0fee93a` (v0.48.0, 2026-12-05); re-checked 2026-12-08 at `repo@4f94045` (v0.49.1). Later changes name their commit.

`http://localhost:8766/` (stdlib HTTP, no dependencies) refreshes every
2 seconds, or every 10 seconds while the tab is hidden. Machine-readable snapshot: `/api/state`. Liveness probe:
`/health` -> `{status, uptime, players_online, memory_mb}`.

Source of truth: `src/dashboard.html` (tabs, views and fetch calls),
`src/server.py` (route table and `arena_snapshot()`), `src/tui/tabs.py` (TUI tab
registry), `/api/state` for snapshot shape.

One page serves the port. `/` serves `src/dashboard.html`, and `/v2` is a swap
alias that returns the same file. Everything reads the same snapshot;
the GM tab only works on the server machine (loopback-only GM stream).

## Tabs

The browser and the TUI share the same 14 tab ids in the same order
(`src/dashboard.html` tab bar, `src/tui/tabs.py`): `overview`, `world`, `players`,
`market`, `dungeon`, `arena`, `agents`, `plugins`, `quests`, `crafting`,
`guilds`, `config`, `runs`, `gm`. Arena is the sixth tab, not the twelfth;
older README text that calls it the twelfth tab is stale. Only the active
tab renders each tick, so hidden tabs cost no DOM churn.

- Overview is the default landing. It shows health cards derived client-side
  from the snapshot (players, connections, treasury, orders, lifetime trades,
  dungeons, uptime) plus a Healthy/Idle status pill, players/top-score/
  market-orders trend charts, and the last 10 activity entries.
- World shows a connected surface map (rooms + labeled exits), per-room
  players (HP bars), NPCs (alive/dead/hp) and ground loot. Dungeon instances
  are not merged into the map, since they are private per party.
- Players shows one row per online client (score, kills, deaths, gold, HP,
  room), the all-time leaderboard and the live command feed.
- Market shows treasury, lifetime tax, open orders and buy/sell history.
- Dungeon shows world buffs, live bosses and per-instance floor progress.
- Arena shows live matches, the rating ladder, recent results and a
  per-match follow view, described in the Arena section below.
- Agents has a Start training panel that launches
  `src/torch_agents/torch_farm.py` without a terminal (agent count, step budget,
  seed, checkpoints, presets). It shows pid, elapsed time and exit code, and
  Stop signals exactly the started process. The tab also shows the live roster
  with the companion column described below.
- Since `repo@e13a29c` ([#317](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/317),
  v0.49.0) the Agents tab renders companion breeding lineage from
  `/api/state.companion_lineage`: offspring recorded, deepest breed chain,
  parents seen, a breed-depth distribution and up to ten prolific parents.
  The counts are lifetime journal aggregates, not per-pet stats.
- Plugins shows the drop-in inventory from `GET /api/plugins`: each admitted
  plugin, its source (built-in or drop-in), its `config_schema` rendered as a
  form, and every refused file with its reason. Start/stop a plugin agent run
  through `POST /api/agents/start` and `POST /api/agents/stop`, with status
  from `GET /api/agents/status`. Writes are loopback-only like training
  launches; reads stay LAN-visible with an `editable` flag.
- The Quests, Crafting and Guilds tabs are scenario activity views fed by the
  same snapshot and activity stream.
- Config edits `src/server_config.json` and `src/ml/ml_config.json` in the browser. It
  shows every tunable with type, range and help, override-vs-default flags,
  and three presets (Balanced, Fast Training, Economy Focus) staged for review
  before Save. Writes need a loopback browser with a local `Origin`; from
  anywhere else the tab is read-only. Saves write to disk but apply on restart.
- Runs lists every recorded training run. Tick up to 24 to overlay them on one
  chart and diff them in a wide table. The comparison chart plots wall-clock
  time (or steps) on the x axis, never the sample index; slots a run never
  recorded stay gaps. `GET /api/runs` serves the same data (runs directory by
  name only, never an absolute path).
- GM is a console on the loopback GM stream. It offers reward gold/item, timed
  2x buffs, elite boss spawns, announcements, heals, teleports, slays and
  kicks, with autocomplete, presets and per-action tax previews. The GM stream
  binds `127.0.0.1`, so this tab works on the server machine only.

Updated 2026-11-21: reconciled the tab inventory with `src/dashboard.html` and
`src/tui/tabs.py`; added Arena and Plugins, and corrected the Arena position.

## Arena

The `arena` block of `/api/state` comes from `arena_snapshot()`: version,
queues, live matches, the top-20 ladder, ladder/ranked/provisional sizes,
`min_matches`, recent results and rating clamps. Ratings are zero-sum Elo
with a floor of 100.

The Arena view shows:

- Live matches are active bouts with a watch control.
- Ladder shows rank, character, rating, peak, W/L/D and matches, with the
  zero-sum/floor legend.
- Recent results are the last completed bouts.
- Follow a match lets you enter a match id and poll `GET /api/arena/<match_id>`
  every two seconds. The leading `a_` is stripped from copied ids, and a 404
  ends the follow with a "match has ended" message.

`GET /api/arena/<match_id>` returns a spectator view:
`{type: 'arena_view', match_id, team_size, state, round, rounds_to_win,
scores, teams: {team1, team2} of {name, hp, rating}, events}`. It is an
allowlist: no room id, exits, items, gold or inventories. Bad ids are 400,
unknown matches 404, and a race is 503.

The TUI renders the same Arena view in the same sixth-tab position.

At `repo@4f94045` (v0.49.1) the tab does not render the tournament and
season records in `src/ml/modes/tournament.py` (`repo@3fd2f15`, v0.49.0).
The ladder remains the only visible standing.

## World map v2

Canvas 2D replacing the old SVG: same BFS-layered layout, drag to pan,
wheel to zoom, click a room for a slide-in detail drawer (players, NPCs,
items, gold, exits; live-refreshed while open). No quadtree, dirty
rects or rAF loop is needed. 43 nodes redrawn every 2 seconds is trivial;
revisit if the map ever grows 10x. Rooms grid stays unvirtualized for the same
reason.

## Companion sheet

`/api/state` carries a read-only `companion` object per player (or
`null` when none is adopted):

```json
{
  "name": "Wolf",
  "species": "wolf",
  "level": 3,
  "hp": 20,
  "max_hp": 38,
  "attack": 6,
  "defense": 3,
  "passive": "pack_fervor",
  "script_state": "active"
}
```

`script_state` is `none` (no DroneLang script), `active` (script
attached), or `error` (the last script tick failed). The dashboard Agents
tab shows it in the companion column of the live roster
(`name (species lvN)`, HP, attack/defense, passive, script state); the
TUI Agents panel renders the same cell. It is display-only: there are
no controls and no new commands or actions. See
[Companion Scripts](Companion-Scripts) for the script language.

## Endpoints

GET: `/`, `/dashboard.html`, `/v2`, `/uplot.min.js`, `/health`,
`/api/state`, `/api/arena/<match_id>`, `/api/config`, `/api/runs`,
`/api/trainers`, `/api/train/status`, `/api/agents/status`, `/api/plugins`,
`/api/activity/stream`.

POST (all loopback-only, checked peer plus local `Origin`):
`/api/config`, `/api/train/start`, `/api/train/stop`, `/api/agents/start`,
`/api/agents/stop`.

## Notes

Telemetry knobs live in the "Telemetry + live dashboard" block of
`src/server.py` (`HTTP_PORT`, `ACTIVITY_LOG_SIZE`, `TRACK_LOG_SIZE`,
`SCORE_HISTORY_SIZE`). `TEXTMMO_VERBOSE=1` (as `python src/start.py` does) also
prints every command, HTTP request, and connect/disconnect to console.
