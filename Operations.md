# Operations

Running, configuring and shipping the server, moved from the repository README.

## Observability

Three measurement surfaces exist, all off by default. A normal server or soak run writes none of them.

- **`/metrics`.** The dashboard port serves Prometheus text with aggregate gauges only, such as players online, live connections, rooms, living NPCs, and market trades. No per-player data is exposed. Set `TEXTMMO_METRICS=1` or pass `--metrics` to `src/server.py` to enable the route. A Prometheus instance on another machine also needs the dashboard exposed with `TEXTMMO_HTTP_HOST=0.0.0.0` or `--http-host 0.0.0.0`. Both settings are needed for LAN scraping.
- **Conductor telemetry.** `src/ml/conductor/soak.py` writes `telemetry.jsonl` and a summary `telemetry.json` in the run directory. Enable it with `TEXTMMO_TELEMETRY=1` or `--telemetry-dir DIR`. This is a conductor feature, not a server feature.
- **Structured event log.** The conductor can append `structured.jsonl` records for episodes and run events. Enable it with `TEXTMMO_STRUCTURED_LOG=1` or `--structured-log-dir DIR`.

Recorded agent steps can be replayed offline. `src/ml/replay.py` reads the JSONL written by the transcript writer, emits the steps in timeline order at their recorded wall clock, and writes an artifact with a fingerprint of the full trace. Use `--fast` to skip the waits. Playback is informational and never feeds a ranking signal. `src/ml/equal_cost.py` scores two or more agents on one recorded trajectory at equal recorded wall clock, with a fixed cost manifest and a bounded fixture; see [Compare agents at equal cost](Guide-Equal-Cost-Replay).

```bash
PYTHONPATH=src python3 -m ml.replay transcript.jsonl --fast --out replay-artifact.json
```

CI covers the other surfaces with `tests/test_metrics_route.py`, `tests/test_telemetry.py`, and `tests/test_structured_log.py`. Playback has its own suite in `tests/test_replay.py`.

## Configuration

Environment variables are read at startup. A boolean option is enabled by `1`, `true`, `yes`, or `on` (case-insensitive); unset or any other value leaves it off.

| Variable | Default | Effect |
| --- | --- | --- |
| `TEXTMMO_GM_SEED` | `0` | World RNG seed and starting GM treasury. Set it for reproducible runs and the live tests. |
| `TEXTMMO_DATA_DIR` | current directory | Directory for mutable state files and their backups (`scores.json`, `bank.json`, `arena.json`, `arena_tournaments.json`, `guilds.json`, `freight.json`, `companions.json`, `breeding_journal.json`, `intel.json`, `claims.json`, `trust.json`, `market.json`, `commissions.json`). Bundled inputs (`world.json`, `server_config.json`, `ml/ml_config.json`) stay with the installed package. |
| `TEXTMMO_PLUGIN_DIR` | unset | Directory for drop-in plugins. When set, it replaces the default, which is `plugins/` beside a source checkout or `<TEXTMMO_DATA_DIR>/plugins` in an installed or frozen tree. |
| `TEXTMMO_MODE` | unset | Ruleset for every session. Unset runs `base`, the passthrough mode; `--mode` takes precedence. An unknown name stops startup. |
| `TEXTMMO_CLAIMS` | off | Enable the unverified claim channel. Guild members can then send claims for a sunk fee of 5 percent of the stated worth, at least 1 gold. The [protocol](Engine-Overview#the-protocol) section explains the channel. Verified `intel` is unaffected. |
| `TEXTMMO_GM_HOST` | `127.0.0.1` | Bind address for the GM stream on port 8767. That stream has no auth, so `0.0.0.0` opts into Docker-network reachability only; keep the port unpublished (see [SECURITY.md](https://github.com/killerboyyy777/Machine-Learning-mmo/blob/master/SECURITY.md)). |
| `TEXTMMO_HTTP_HOST` | `127.0.0.1` | Bind address for the dashboard on port 8766. The dashboard has no auth, so `0.0.0.0` opts into LAN exposure. Passing `--http-host` to `src/server.py` does the same (see [SECURITY.md](https://github.com/killerboyyy777/Machine-Learning-mmo/blob/master/SECURITY.md)). |
| `TEXTMMO_REQUIRE_TOKEN` | off | Security-sensitive: require a login token for every account. Unset leaves the server-wide gate off, but a name with existing progress still needs a token. |
| `TEXTMMO_ML_AUTH_SECRET` | per-user file `~/.textmmo/ml_auth_secret` | Secret that keys the login tokens of ML harness characters. Set the same value on every host of a distributed run. A token is an HMAC of the character name under this secret, never a hash of the public name, so a character keeps its account across restarts. An unreadable or empty secret stops the run. |
| `TEXTMMO_ALLOW_LEGACY_TOKEN_CLAIM` | off | Security-sensitive: let an account with no stored token hash claim a token at login. Off by default; only a server that never issued tokens should enable it. It is kept, because it is the only recovery path for a pre-binding account; see the [deprecation ledger](Upgrade-to-1.0#the-10-deprecation-ledger). |
| `TEXTMMO_MAX_CONNECTIONS` | `1000` | Cap on total connections. |
| `TEXTMMO_MAX_PEER_CONNECTIONS` | `256` | Cap on connections from one peer address on the game port. The server refuses a new socket once this cap or `TEXTMMO_MAX_CONNECTIONS` is reached. |
| `TEXTMMO_MAX_ROOM_PLAYERS` | `12` | Cap on players per room. |
| `TEXTMMO_OUTBOUND_QUEUE` | `64` | Cap on the outbound queue. |
| `TEXTMMO_OUTBOUND_BYTES` | `1 << 20` (1048576) | Byte cap on a connection's outbound queue, with a minimum of 4096 bytes. The server drops the oldest queued messages first when a new one would exceed the cap. |
| `TEXTMMO_LOGIN_TIMEOUT` | `120` | Seconds an unauthenticated connection has before the game port closes it. The first well-formed command grants one more window, and logged-in sessions are exempt. |
| `TEXTMMO_VERBOSE` | off | Print extra server logs and full tracebacks for handler errors. |
| `TEXTMMO_LOG_FILE` | unset | Append server stdout and stderr to this file instead of the console. |
| `TEXTMMO_METRICS` | off | Serve `/metrics` on the dashboard port. Passing `--metrics` to `src/server.py` does the same; see [Observability](#observability). |
| `TEXTMMO_TELEMETRY` | off | Conductor/soak only: write `telemetry.jsonl` for a run. |
| `TEXTMMO_STRUCTURED_LOG` | off | Conductor/soak only: write the `structured.jsonl` event log. |
| `TEXTMMO_REGISTRY_BACKEND` | `memory` | Conductor only. Choose the agent registry backend. Unset, `memory`, `inprocess`, or `in-process` keeps the registry in one process; `redis` shares it across conductors. Any other name stops startup. |
| `TEXTMMO_REDIS_URL` | unset | Conductor only, used with `TEXTMMO_REGISTRY_BACKEND=redis`. Redis client URL for the shared registry. Unset uses `redis://localhost:6379/0`. |
| `TEXTMMO_DISTRIBUTED` | off | Torch training only. Set to `1` to accept torchrun's `RANK`, `WORLD_SIZE`, and `LOCAL_RANK` variables. Off leaves the trainer at rank 0 of a single-rank run even when those variables are set; `--distributed` enables multi-rank training too. |
| `TEXTMMO_RELOAD` | off | Conductor/soak only: watch the reload directory for changed checkpoints. |
| `TEXTMMO_REPLAY_RECORD` | unset | Record every dispatched game command, connection and disconnect as a JSONL trace row, tagged with the world tick it ran on. A successful login also records a non-secret auth row, so a token-gated trace replays under the same gate without keeping the token. Off by default. |
| `TEXTMMO_REPLAY_PLAY` | unset | Replay a recorded trace on a fresh server under a logical clock, one tick at a time, running each command at its recorded tick. Use a fresh `TEXTMMO_DATA_DIR`. |
| `TEXTMMO_REPLAY_OUT` | unset | Result JSON for a replay, defaulting to `<trace>.replay.json`. It carries the per-tick digests and the final fingerprint. |

Existing harness accounts do not survive the switch to keyed tokens. A character created under the old name-derived token keeps that token in `scores.json`, and the new client cannot present it, so its login is refused. Give the bot a new character name or remove its score entry before the next run. Keep the per-user secret file private (mode 0600) or inject `TEXTMMO_ML_AUTH_SECRET` from your secret store; anyone who reads it can log in as every harness character.

`src/server_config.json` holds the game's tuning knobs, and `src/ml/ml_config.json` holds agent reward shaping. Both files are versioned: `"version": 1` is the current envelope, and a file without a version is read as the pre-1.0 (v0) shape; that shape is removed in 2.0.0 ([#2361](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/2361), [ledger](Upgrade-to-1.0#the-10-deprecation-ledger)). Overrides are limited to keys declared in `src/config_schema.py`, nested under their own section, and inside that knob's min/max bounds. An unknown section or key, a misplaced key, a wrong type or an out-of-range value stops the server at startup with the file, section, key and value in the message; nothing falls back to the default. The old `AUTH_TOKEN_REQUIRED` file override is retired: `TEXTMMO_REQUIRE_TOKEN` is the only token switch. `--mode-config` takes the same kind of envelope, `{"version": 1, "modes": {mode: {knob: value}}}`; a bare `{mode: {knob: value}}` object is read as v0 with a warning, and is removed in 2.0.0 ([#2360](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/2360)).

A v0 file keeps working in memory, so migration is not urgent. To write the versioned files, run `python src/server.py --migrate-config` (add `--mode-config <file>` to migrate a mode config too). The dashboard editor round-trips the envelope once it is there. It keeps a `.v0` backup and a second run is a no-op. `config_hash` hashes the raw config bytes, so the migration moves it once and every existing checkpoint then reports "config differs" in its provenance notes. That is expected, not corruption; retrain or re-save the checkpoint to clear it. The [upgrade guide](Upgrade-to-1.0) covers the full migration. `GROUND_ITEM_CAP` (default 200) and `GROUND_ITEM_TTL_SECONDS` (default 21600) bound the ground piles in persistent rooms: excess or expired drops become gold on that room's floor, so their value is not destroyed. `GROUND_GOLD_CAP` (default 100000) caps each floor pile; overflow is banked in the GM treasury. Freight poster and hauler names are stored and compared case-insensitively, and a future-version freight backup beside a healthy primary no longer blocks saves. A socket whose outbound writer fails is closed immediately, releasing its room and connection slots.

## Docker

The full stack needs no local Python install.

```bash
docker compose up                  # server + dashboard + 4 scripted bots
# open http://localhost:8766/ (game on ws://localhost:8765)
docker compose --profile soak up soak        # one-shot conductor soak
docker compose --profile torch up --build    # torch farm (builds CPU torch)
```

`compose.yaml` builds one small image from `python:3.14-slim` and `requirements.txt`. Torch is only in the `torch` profile. The published dashboard needs `TEXTMMO_HTTP_HOST=0.0.0.0` inside the container; a standalone server binds 127.0.0.1 until you pass `--http-host` or set that variable.

### Prebuilt images

Images are published to GitHub Container Registry, so a server needs only Docker.

```bash
docker run --detach --publish 8765:8765 --publish 8766:8766 \
  --env TEXTMMO_GM_SEED=700 \
  --env TEXTMMO_HTTP_HOST=0.0.0.0 \
  ghcr.io/killerboyyy777/machine-learning-mmo:edge
# open http://localhost:8766/ (game on ws://localhost:8765)
```

The extra `TEXTMMO_HTTP_HOST` env var is what binds the dashboard to the container's wildcard address, so the published port answers. Leave it out when the dashboard does not need to leave the machine it runs on.

The publishing workflow builds images for `linux/amd64` and `linux/arm64` and pushes these tags to GHCR:

- `edge` follows pushes to `master`. It is a moving tag for the newest development build.
- `edge-<short-sha>` names the specific master commit used for a build. Use it to pin an edge image instead of following the moving tag.
- `X.Y.Z` and `X.Y` come from version tags such as `vX.Y.Z`.
- `latest` moves only for stable `v*` release tags. Prerelease tags do not move it.

Use `edge` for the current development image. Replace the tag with a version or commit tag to pin a build. Port 8767 stays unpublished, as above.

## Standalone bundle

Version tags attach one zip per platform to the [latest release](https://github.com/killerboyyy777/Machine-Learning-mmo/releases/latest). Each zip holds a single executable and needs no Python install. Download the zip, extract it anywhere, then run the executable:

```bash
./small-text-mmo          # Linux and macOS
small-text-mmo.exe        # Windows
```

Open http://localhost:8766/ for the dashboard. Game clients connect to ws://localhost:8765. Stop the server with Ctrl+C.

| Asset suffix | Supported platform |
| --- | --- |
| `linux-x86_64.zip` | Linux on x86_64 |
| `windows-x86_64.zip` | Windows on x86_64 |
| `macos-arm64.zip` | macOS on Apple silicon, built on `macos-latest` |

Every zip has a `.sha256` file beside it in the release. On Linux and macOS, run `sha256sum -c small-text-mmo-<version>-<platform>.zip.sha256` from the download folder. On Windows, run `certutil -hashfile small-text-mmo-<version>-<platform>.zip SHA256` and compare the output with the hash in the `.sha256` file.

The bundle contains the server, the dashboard files, `world.json`, `uplot.min.js`, and the config files. It excludes the torch farm and the training agents. Mutable state goes into a `data` folder beside the executable, so extracting a newer bundle over the same folder keeps progress. Set `TEXTMMO_DATA_DIR` before starting to put that state elsewhere. The GM port 8767 stays bound to loopback by default; see [SECURITY.md](https://github.com/killerboyyy777/Machine-Learning-mmo/blob/master/SECURITY.md).

The one-download idea started in [#323](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/323), which is now a test-only in-process lab. This bundle is the distribution work tracked in [#841](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/841).

## Release history

Releases live in [GitHub Releases](https://github.com/killerboyyy777/Machine-Learning-mmo/releases). Each carries the notes for its version and the tag it was cut from.
