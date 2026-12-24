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
- A mode config without a version is read as v0 with a warning. The v0 shape is removed in 2.0.0 ([#2360](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/2360)); the [deprecation ledger](#the-10-deprecation-ledger) has the row.

## The one-time config_hash move

Every checkpoint records a `config_hash` over the raw bytes of `server_config.json` and `ml_config.json`. The migration rewrites those bytes, so the hash moves once.

Existing checkpoints then report "config differs" in their provenance notes. That is expected, not corruption: the checkpoint still has the right format and dimensions, and it still loads. Retrain or re-save it to clear the note.

A world hash mismatch is a different note. It means `world.json` changed, not the config.

## Saves and checkpoints

### Save files

Current versions: `scores.json` 1, `arena.json` 1, `arena_tournaments.json` 2 (reads 1-2), `guilds.json` 1, `market.json` 1, `commissions.json` 1, `companions.json` 2 (reads 1-2), `breeding_journal.json` 1, `intel.json` 1, `claims.json` 1, `trust.json` 1, `freight.json` 1, `bank.json` 1. [Engine-Overview: Save files and backups](Engine-Overview#save-files-and-backups) has the full table with generations and what each file loses if deleted.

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

## The 1.0 deprecation ledger

1.0 allows a legacy adapter for one deprecation cycle. This table is the record: one row per adapter, with a keep or remove decision and, for a removal, the earliest release that may drop it. A removal is a breaking change, so no 1.x release removes a row. The ledger covers the durable contracts on this page: config, checkpoint, save, protocol and extension. Internal test seams and CLI aliases are not contracts and are not rows. Each id is pinned to a code marker by `tests/test_deprecation_ledger.py` in the repository.

| Id | Adapter | Where | Current behavior | 1.0 shape | Decision | Removal condition |
| --- | --- | --- | --- | --- | --- | --- |
| `mode-config-v0` | Bare mode config | `src/ml/modes/__init__.py` (`_split_mode_config`, `load_config`) | A bare `{mode: {knob: value}}` file loads as v0 and prints one warning. | `{"version": 1, "modes": {...}}`, or run `--migrate-config --mode-config <file>`. | Remove in 2.0.0 | [#2360](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/2360) |
| `config-v0` | Unversioned operator config | `src/config_schema.py` (`check_version`, `entries`) | `server_config.json` and `ml_config.json` without `version` load as v0 and migrate in memory. | `{"version": 1, ...}`, or run `--migrate-config`. | Remove in 2.0.0 | [#2361](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/2361) |
| `mode-version-inherited` | Inherited mode version | `src/ml/modes/__init__.py::check_version` | A mode that does not declare `version` in its own class body is admitted as v1 with a warning. | The mode declares `version = 1`. | Remove in 2.0.0 | [#2362](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/2362) |
| `plugin-version-inherited` | Inherited plugin version | `src/ml/plugins/__init__.py::check_api_version` | A plugin that does not declare `api_version` is admitted as v1 with a warning. | The plugin declares `api_version = 1`. | Remove in 2.0.0 | [#2363](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/2363) |
| `checkpoint-legacy-names` | Legacy checkpoint names | `src/torch_agents/checkpoint.py` (`LEGACY_WEIGHTS_NAME`, `LEGACY_BEST_NAME`, `resolve_read_path`) | When `ml_torch_weights.pt` or `ml_torch_best.pt` is absent, the loader reads `ml_weights.json` or `ml_best.json` and their sidecars. Saves always use the new names. | `ml_torch_weights.pt` and `ml_torch_best.pt`, with `format_version` 1. | Remove in 2.0.0 | [#2364](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/2364) |
| `checkpoint-format-version-absent` | Absent checkpoint `format_version` | `src/torch_agents/checkpoint.py`, `src/ml/ml_client.py` | A payload without `format_version` reads as 1. | The payload carries `"format_version": 1`. | Keep | No removal planned. A newer payload carries its version and is refused, so the default cannot hide one. |
| `runner-raw-slot` | Legacy raw runner slot | `src/ml/conductor/conductor.py` (`Conductor.__init__`) | A raw `runner` is appended as one more slot beside `runners`. | Pass every slot in `runners=[...]`. | Remove in 2.0.0 | [#2365](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/2365) |
| `save-arena-tournaments-v1` | `arena_tournaments.json` version 1 | `src/ml/modes/tournament.py` (`STATE_VERSION`, `_migrate`) | A version 1 record, with league fields at the top level, is filled forward to version 2 on read. | Version 2, with the league record under `league`. | Remove in 2.0.0 | [#2366](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/2366) |
| `save-companions-v1` | `companions.json` version 1 | `src/server.py` (`COMPANION_LOADABLE_VERSIONS`) | Version 1 loads beside version 2. | Version 2. | Remove in 2.0.0 | [#2367](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/2367) |
| `save-scores-unversioned` | Unversioned `scores.json` | `src/server.py` (`unversioned_version`, `_score_backup_ready`, `_decode_scores`) | A file without `version` reads as version 1. | `{"version": 1, "scores": {...}}`. | Remove in 2.0.0 | [#2368](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/2368) |
| `protocol-version-less-client` | Version-less client | `src/server.py` login | A login without `protocol_version` is accepted and the welcome omits `version_mismatch`. | The client sends `protocol_version`; a mismatch warns and the session continues. | Keep | No removal planned. The field is optional in protocol v2, and absence is the same as a v2 client. Revisit only with protocol v3, which is not planned. |
| `protocol-legacy-token-claim` | Legacy token claim | `src/server.py` (`ALLOW_LEGACY_TOKEN_CLAIM`) | An account that predates token binding can log in only when the operator sets the environment variable. The default fails closed. | The account stores its token binding, and the offered token is checked against it. | Keep | No removal planned. Remove only after a 1.x tool rebinds a pre-binding account. |

None of the removals is scheduled. A 2.0 milestone does not exist yet, so every removal issue is unmilestoned and the release plan will pick them up when 2.0 is planned.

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
