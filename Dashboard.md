# Dashboard

`http://localhost:8766/` (stdlib HTTP, no dependencies), refreshes every
second. Machine-readable snapshot: `/api/state`. Liveness probe:
`/health` → `{status, uptime, players_online, memory_mb}`.

One page serves the port: `/` serves `dashboard.html`, and `/v2` is a
swap alias that returns the same file (see the `/v2` branch in
`server.py`). The **Panels** section below and the **Tabs** / **World
map v2** layout are both in that single page, so the view does not
depend on which path you open. Everything reads the same snapshot; the
GM tab only works on the server machine (loopback-only GM stream).

Updated 2026-11-03: `dashboard2.html` does not exist; `/v2` is an alias
of `dashboard.html`.

## Panels

- **World** — connected surface map (rooms + labeled exits); per-room
  players (HP bars), NPCs (alive/dead/hp), ground loot. Dungeon instances
  are NOT merged into the map (private per party).
- **Market** — treasury, lifetime tax, open orders, buy/sell history.
- **Dungeons** — world buffs, live bosses, per-instance floor progress.
- **GM** — console on the loopback GM stream: reward gold/item, timed 2×
  buffs, elite boss spawns, announcements, heals, teleports, slays, kicks;
  autocomplete, presets, per-action tax previews. **Loopback-only caveat:**
  the GM stream binds `127.0.0.1`, so this tab works on the server machine
  only — opening the dashboard from another LAN machine shows everything
  except GM actions.
- **Performance** — one row per online client (score, kills, deaths,
  gold, HP, room); all-time leaderboard; live command feed.
- **History** — player-count + top-score line charts (30s sampling,
  ~1hr buffer).
- **Track character** — follow one character's recent actions (survives
  busy servers, unlike the world feed).

## Tabs

**Overview** (default landing): health cards derived client-side from
the snapshot (players, connections, treasury, orders, lifetime trades,
dungeons, uptime) plus a Healthy/Idle status pill, players/top-score/
market-orders trend charts, and the last 10 activity entries.

**Runs** — lists every recorded training run; tick up to 24 to overlay
them on one chart and diff them in a wide table. The column set follows
the run kinds present, and each
metric is ranked in the direction that is actually better. The comparison
chart plots wall-clock time (or steps, when the runs log them) on the x
axis — never the sample index, so runs sampled at different cadences are
not miscompared; slots a run never recorded stay gaps, never invented
values. `GET /api/runs` serves the same data (runs directory by name
only, never an absolute path).

**Config** — edits `server_config.json` and `ml/ml_config.json` in the
browser: every tunable with type, range and help, override-vs-default
flags, three presets (Balanced, Fast Training, Economy Focus) staged
for review before Save. Writes need a loopback browser with a local
`Origin`; from anywhere else the tab is read-only. Saves write to disk
but apply on restart.

**Agents** — a Start training panel that launches
`torch_agents/torch_farm.py` without a terminal (agent count, step
budget, seed, checkpoints, presets), showing pid, elapsed time and exit
code; Stop signals exactly the started process. Same loopback rule as
config writes; the reads stay LAN-visible.

Only the active tab renders each
tick, so hidden tabs cost no DOM churn.

## World map v2

Canvas 2D replacing the old SVG: same BFS-layered layout, drag to pan,
wheel to zoom, click a room for a slide-in detail drawer (players, NPCs,
items, gold, exits; live-refreshed while open). No quadtree, dirty
 rects, or rAF loop — 43 nodes redrawn per 1s tick is trivial; revisit if
the map ever grows 10x. Rooms grid stays unvirtualized for the same
reason.

## Companion sheet

`/api/state` now carries a read-only `companion` object per player (or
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
attached), or `error` (the last script tick failed). The dashboard
Agents tab shows it in the **companion** column of the live roster
(`name (species lvN)`, HP, attack/defense, passive, script state); the
TUI Agents panel renders the same cell. It is display-only: there are
no controls and no new commands or actions. See
[Companion Scripts](Companion-Scripts) for the script language.

## Notes

Telemetry knobs live in the "Telemetry + live dashboard" block of
`server.py` (`HTTP_PORT`, `ACTIVITY_LOG_SIZE`, `TRACK_LOG_SIZE`,
`SCORE_HISTORY_SIZE`). `TEXTMMO_VERBOSE=1` (as `python start.py` does) also
prints every command, HTTP request, and connect/disconnect to console.
