# Upgrade to 1.0

This page covers the move from the 0.x line to 1.x: what to back up, what changes in config and checkpoints, what stays compatible, and where the 1.x promise ends.

## Versions at a glance

| Contract | 0.x | 1.x |
| --- | --- | --- |
| Wire protocol | 2 | 2, frozen |
| `server_config.json`, `ml_config.json` | no version field (v0) | 1 |
| `--mode-config` | bare `{mode: {...}}` (v0) | `{"version": 1, "modes": {...}}` |
| Checkpoint `format_version` | absent or 1 | 1 |
| Observation and action space | 228 / 69 (varies across 0.x) | 228 / 69, frozen |

## Before you upgrade

Stop the server, the trainers and any conductor first.

Back up:

- The data directory. It is `TEXTMMO_DATA_DIR` when set, the directory you start the server from otherwise, and the `data` folder beside the executable for a bundle. Copy the whole folder, including the `.1` generations.
- `server_config.json`, `ml/ml_config.json`, and every file you pass to `--mode-config`.
- The checkpoints and run directories you want to keep.

An upgrade replaces the packaged config files, so keep the backup: it is the only copy of your overrides.

## Config

The 1.0 config files carry a version envelope. `server_config.json` and `ml_config.json` read as `{"version": 1, "economy": {"TAX_RATE": 0.05}}`, and `--mode-config` reads as `{"version": 1, "modes": {"arena": {"knob": 1}}}`.

A file without a version still loads: the server reads it as v0 and migrates it in memory. Write the versioned file once so the bytes stop moving:

```bash
python src/server.py --migrate-config
```

- Add `--mode-config <file>` to migrate a mode config in the same run.
- From a pip install, `python -m server --migrate-config` runs the same command. The config files live beside the installed package, so the process needs write access to them.
- The dashboard Config editor round-trips the envelope: once the file has a version, edits keep it and change only the keys you save.

The command keeps the original bytes as `<file>.v0` and exits. The backup is written once and never replaced, and a second run is a no-op.

The 1.0 reader is strict. An unknown section or key, a key under the wrong section, a wrong type, or a value outside the schema's bounds stops the server at startup. The message names the file, section, key and value. Nothing falls back to the default. Fix the file, or remove the override to use the code default.

Two changes affect old files:

- `AUTH_TOKEN_REQUIRED` is retired. `TEXTMMO_REQUIRE_TOKEN` is the only token switch, and a file that still carries the old key fails the strict reader. Remove it.
- A mode config without a version is read as v0 with a warning for this cycle. Migrate it now rather than when the v0 shape goes away.

## The one-time config_hash move

Every checkpoint records a `config_hash` over the raw bytes of `server_config.json` and `ml_config.json`. The migration rewrites those bytes, so the hash moves once.

Existing checkpoints then report "config differs" in their provenance notes. That is expected, not corruption: the checkpoint still has the right format and dimensions, and it still loads. Retrain or re-save it to clear the note.

A world hash mismatch is a different note. It means `world.json` changed, not the config.

## Saves and checkpoints

### Save files

Current versions: `scores.json` 1, `arena.json` 1, `arena_tournaments.json` 2 (reads 1-2), `guilds.json` 1, `market.json` 1, `commissions.json` 1, `companions.json` 2 (reads 1-2), `breeding_journal.json` 1, `intel.json` 1, `claims.json` 1, `trust.json` 1, `freight.json` 1. [Engine-Overview: Save files and backups](Engine-Overview#save-files-and-backups) has the full table with generations and what each file loses if deleted.

A 1.x server reads every version a 0.x release wrote for a file, up to the current version. An unversioned `scores.json` reads as version 1.

A file written by a newer version is never overwritten. The server leaves it on disk and reports it. For most state files, later saves are blocked until you move the file aside and restart; the store then starts empty or from a rotated backup. `arena_tournaments.json` is the exception: the server starts fresh and never writes it back.

Downgrading is not supported in place. To run an older release against a newer data directory, stop the server, move each newer-version file aside (keep it), restore the matching `.1` backup if you have one, and restart. The older server does not read the newer files, and state written after your backup is lost to it.

### Checkpoints

A checkpoint carries `format_version`, separate from its provenance dict. Version 1 is the current schema, and a payload without the key reads as version 1, so an older 0.x checkpoint loads if its widths match.

The 1.x line reads version 1 and refuses a newer one with a named reason: `format_version`, `obs_size`, `n_actions`, `policy_input_size` or `her`. A refusal leaves the live agent unchanged. There is no in-place upgrade for a refused checkpoint; retrain it against the current environment.

HER widens the policy input, so a checkpoint saved without it is refused in a HER run. The compatibility tables are in [Reference-Torch: Checkpoint compatibility](Reference-Torch#checkpoint-compatibility) and [Reference-ML: Checkpoint format versions](Reference-ML#checkpoint-format-versions).

`OBS_SIZE` is 228 and `ACTIONS` has 69 entries. Both are frozen for 1.x: adding an observation field, even an optional one, is a 2.0 change. A checkpoint from an older observation width, such as the 225-dimension era before the ammo effect flags, is refused with `obs_size` and must be retrained.

## Protocol

Wire protocol v2 is unchanged in 1.x. A v3 is a 2.0 change unless a security fix forces one.

A client should send `protocol_version` on login. A mismatch does not refuse the session: the welcome carries `version_mismatch`, the session continues, and a version-less client keeps working. The ML environment reports `version_match` in step info. An old bot or client needs no change to talk to a 1.x server.

[Protocol: Versioning](Protocol#versioning) has the wire details.

## Install paths

Upgrade through the same path you installed with.

- **PyPI.** Run `pip install --upgrade small-text-mmo-engine`, then `small-text-mmo`. Python 3.12 or newer is required.
- **Bundles.** Version tags attach one zip per platform to the [latest release](https://github.com/killerboyyy777/Machine-Learning-mmo/releases/latest). Extract the new zip over the same folder, or move the `data` folder beside the new executable. Verify the `.sha256` file first.
- **Docker.** Pull the tag you want from `ghcr.io/killerboyyy777/machine-learning-mmo`. `X.Y.Z` and `X.Y` come from version tags, `latest` follows stable releases, `edge` follows `master`, and `edge-<short-sha>` pins one build.
- **Compose.** Update the checkout and run `docker compose up --build`. The default stack keeps no state across `up`; mount a data directory or a state file if you need it.

## The 1.x compatibility promise

Guaranteed for every 1.x release:

- **Wire protocol v2.** Commands, events and the observation shape stay. A v3 is a 2.0 change unless a security fix forces one.
- **Config v1.** The version 1 envelope stays for the server, ML and mode config files. New knobs may be added with defaults; existing ones keep their names and meaning. A version this build does not know is refused, never half-read.
- **Mode and plugin API v1.** `MODE_API_VERSION` and `PLUGIN_API_VERSION` stay 1. The v1 hooks and members stay; a change to one is a v2 change.
- **Public API, additions only.** New exports and optional parameters may appear. Existing public names keep their signatures and return contracts. [Reference-Public-API](Reference-Public-API) lists the surface.
- **Save readers.** A 1.x server reads every version a 0.x release wrote for a file, up to the current version, and never overwrites a newer file.
- **Checkpoint format.** `format_version` 1 stays readable, and `OBS_SIZE` 228 and `ACTIONS` 69 stay frozen.

Not guaranteed:

- **Dashboard HTML.** The dashboard is static markup with no build step. Tabs, layout and markup can change in any release.
- **CLI text.** Command output, help text and log lines can change. Scripts should not parse them.
- **Internals.** Private modules, functions, file layout and internal state beyond the documented readers.
- **Live-run determinism.** A live run is not byte-identical across processes. The conductor is wall clock driven and the server's tick interleaving is not controlled, so same-seed live fingerprints differ. Determinism is promised for a replay under a fixed command/tick interleaving, not for live scheduling. `python src/ml/balance.py replay --trace path --repeats 2` checks that promise by replaying a recorded tick trace in fresh servers and comparing the per-tick digests. [#1561](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/1561) holds the evidence.

## Where to get help

Open an issue at https://github.com/killerboyyy777/Machine-Learning-mmo/issues. Search the open and closed issues first, and include:

- the release and how you installed it,
- the command you ran and the full error text,
- the smallest config or state file that reproduces it, with tokens and private data removed.

[Troubleshooting](Troubleshooting) covers the common cases. Report security problems privately as described in [SECURITY.md](https://github.com/killerboyyy777/Machine-Learning-mmo/blob/master/SECURITY.md), never in a public issue.
