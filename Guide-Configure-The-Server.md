# Configure the server

Task: change a server setting through an environment variable or a config file, and confirm it took effect.

## What it assumes

- A checkout with the server dependencies installed.
- [Configuration](Operations#configuration) for the full variable table. That table is the home of each variable, so this guide only shows the mechanics.

## Steps

1. Set an environment variable for one run. On a POSIX shell:

   ```bash
   TEXTMMO_GM_SEED=700 TEXTMMO_DATA_DIR=./run-a python src/server.py
   ```

   On PowerShell:

   ```powershell
   $env:TEXTMMO_GM_SEED = "700"; $env:TEXTMMO_DATA_DIR = "./run-a"; python src/server.py
   ```

2. Or edit a knob in `src/server_config.json`. The file is versioned (`"version": 1`), and keys must be declared in `src/config_schema.py`, nested under their own section, and inside that knob's min/max bounds:

   ```json
   {
     "version": 1,
     "economy": {"TAX_RATE": 0.05}
   }
   ```

3. Check the file parses:

   ```bash
   python -c "import json; json.load(open('src/server_config.json'))"
   ```

4. Restart the server. If the file has an unknown key, a misplaced key, a wrong type or an out-of-range value, the server refuses to start and names the file, section, key and value.

5. After an upgrade, write the versioned files once:

   ```bash
   python src/server.py --migrate-config
   ```

   It keeps a `.v0` backup and a second run changes nothing. A file without a version still loads, so this is optional, but it is what makes the file byte-stable for the editor.

## What to know

- Environment variables are read at startup, so a change needs a restart.
- A boolean variable is on for `1`, `true`, `yes`, or `on` (case-insensitive). Anything else leaves it off.
- `TEXTMMO_DATA_DIR` moves the state files. [Save files and backups](Engine-Overview#save-files-and-backups) lists them.
- `src/ml/ml_config.json` holds the agent reward-shaping knobs, separate from the server knobs, under the same versioned and strict rules.
- The migration moves `config_hash` once, because it hashes the raw bytes. Existing checkpoints then report "config differs" in their provenance notes until they are retrained or re-saved. That is expected, not corruption. [Upgrade to 1.0](Upgrade-to-1.0) covers the rest of the migration.

## The complete result

```bash
TEXTMMO_GM_SEED=700 python src/server.py
python -c "import json; json.load(open('src/server_config.json'))"
```
