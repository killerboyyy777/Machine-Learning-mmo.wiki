# Configuration

> Lint state: code claims verified at `repo@0fee93a` (v0.48.0, 2026-12-05); re-checked 2026-12-07. Later changes name their commit.

Delete a key (or the whole file) to fall back to the built-in default.
Both files are optional; per-key type coercion warns and keeps the
default on failure.

## `src/server_config.json` (game server)

Sections and keys (see file for current values):

- Scoring/economy/leveling/dungeon/quest constants (XP curve, level
  bonuses, tax rate + minimum, market slots, dungeon scaling, quest
  rewards/inputs).
- Capacity: `MAX_TOTAL_CONNECTIONS`, `MAX_PLAYERS_PER_ROOM`,
  `SCORES_SAVE_SECONDS`, `SCORE_ENTRY_MAX`, `SCORE_ENTRY_TTL_SECONDS`.
- Commissions/market/party: `COMMISSION_MAX_XP`, `COMMISSION_MAX_KILLS`,
  `COMMISSION_MAX_OPEN_PER_POSTER` (5), `COMMISSION_COLLAB_CAP`,
  `COMMISSION_TTL_SECONDS`, `MARKET_ORDER_TTL_SECONDS`,
  `PARTY_INVITE_TTL_SECONDS`. Boolean values accept `"true"/"1"/"yes"/
  "on"` (anything else is false). A string `"false"` never enables a
  gate.

### `--config` overlays

`python src/server.py --config <path>` re-applies configuration from another
file, leaving the prod `src/server_config.json` untouched. The soak overlay
(`src/ml/conductor/soak_server_config.json`, never auto-loaded) compresses
only time, with market/invite/terminal-commission TTLs in minutes and
caps at prod values, so expiry and prune paths fire inside a run. Never
point a prod or training server at the overlay.

## `src/ml/ml_config.json` (agent reward shaping)

- `reward_shaping`: `SOCIAL_PER_ALLY`, `FORMATION_BONUS`,
  `FORMATION_COOLDOWN_STEPS`, `XP_LEVEL_BONUS`, `ECON_INV_LAMBDA`.
- `curriculum`: `CURRICULUM_THRESHOLDS` (score cutoffs for stages 1-3).

## Scores backups

Every save rotates `scores.json` -> `scores.json.1` -> `scores.json.2` ->
`scores.json.3` (`SCORES_BACKUP_GENERATIONS = 3` at `repo@0fee93a`). Load
prefers the primary file and falls back with a warning when it is missing or
corrupt. One torn write can never lose the world. Corrected 2026-12-05:
`repo@0fee93a` ([#1294](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/1294)) documented three generations; the constant has been 3
since `repo@4beefae` (2026-11-28). Earlier text stopped at `.2`.

## Environment variables

| Variable | Effect |
|---|---|
| `TEXTMMO_GM_SEED` | Seed GM treasury gold at startup (tests use 700) |
| `TEXTMMO_REQUIRE_TOKEN` | `1` requires a token on every login |
| `TEXTMMO_MAX_CONNECTIONS` | Override connection cap (default 1000) |
| `TEXTMMO_MAX_ROOM_PLAYERS` | Override per-room cap (default 12) |
| `TEXTMMO_OUTBOUND_QUEUE` | Per-player outbound queue (default 64) |
| `TEXTMMO_VERBOSE` | `1` logs every command/HTTP/connect event |
| `TEXTMMO_LOG_FILE` | Append server stdout/stderr to a file |
| `TEXTMMO_GM_HOST` | GM bind (default `127.0.0.1`; compose sets `0.0.0.0` for intra-network reachability) |
| `TEXTMMO_DATA_DIR` | State directory (default: the process working directory) |
| `TEXTMMO_HTTP_HOST` | Dashboard bind (default `127.0.0.1`; `0.0.0.0` exposes it on the LAN) |
| `TEXTMMO_CLAIMS` | `1` enables the unverified claim channel (truthy spellings as above) |
| `TEXTMMO_METRICS` | `1` serves `/metrics`; pair a wildcard dashboard bind with a trusted network only |
| `TEXTMMO_ALLOW_LEGACY_TOKEN_CLAIM` | `1` restores the old tokenless claim path for accounts that predate token binding ([#647](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/647)) |

Soak-only flags: `TEXTMMO_TELEMETRY`, `TEXTMMO_STRUCTURED_LOG` and
`TEXTMMO_RELOAD` turn on the optional soak outputs described in [[ML-Guide]].

## Ports

- `8765` game WebSocket - `8766` dashboard HTTP - `8767` GM stream
  (loopback-only). Override via flags:
  `python src/server.py --host 127.0.0.1 --port 8775 --http-port 8776
  --gm-port 8777` (`--host` covers game + dashboard; GM stays
  loopback-only by default). See [[Troubleshooting]] on conflicts.

## Docker Compose (`compose.yaml`)

- `server` is the engine. It publishes host ports 8765 + 8766. The GM
  port 8767 stays **inside** the compose network (`ws://127.0.0.1:8767`
  for the soak service, which shares the server network namespace); publish it on the host only on trusted
  machines (the stanza is commented in the file).
- `botfarm` runs 4 mixed-policy training bots (`BOTFARM_BOTS: -4`)
  against the composed server.
- The `soak` profile (`docker compose --profile soak up soak`) runs 6
  agents / 120s / min 4, writing to `/tmp/soak_run`.
- The `torch-farm` profile is a 2-agent PyTorch farm (builds with the
  `INSTALL_TORCH` arg).
- `scores.json` is ephemeral in compose (the volume line is
  commented out); healthcheck hits `/health`. `TEXTMMO_GM_HOST`
  is `0.0.0.0` inside the network so containers can reach each
  other.
