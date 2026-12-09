# Glossary

The docs use these terms in one sense each. The linked section explains each one.

| Term | Sense |
| --- | --- |
| action | An integer index into `ACTIONS` that a policy sends to the server. See [Actions and observations](Engine-Overview#actions-and-observations). |
| agent | A policy that reads observations and returns actions, whether a human, a bot, or a model. See [Agents](Engine-Overview#agents). |
| backup | The rotated `.1` copy of a saved state file, kept so a crash mid-write cannot lose it. See [Save files and backups](Engine-Overview#save-files-and-backups). |
| checkpoint | A saved policy with provenance, distinct from the world's save files. See [Checkpoints](Engine-Overview#checkpoints). |
| conductor | The orchestrator that runs many agents against one server. See [The conductor](Engine-Overview#the-conductor). |
| dashboard | The web and terminal views over `/api/state`. See [The dashboard](Engine-Overview#the-dashboard). |
| mode | A ruleset layered on the engine through the mode seam. See [Modes and tournaments](Engine-Overview#modes-and-tournaments). |
| observation | The flat vector a policy receives each step, 228 floats today. See [Actions and observations](Engine-Overview#actions-and-observations). |
| PBT | Population-based training, the opt-in selection loop in a soak. See [PBT](Engine-Overview#pbt). |
| plugin | An `AgentPlugin` subclass that adds an agent kind. See [Agents](Engine-Overview#agents) and [`plugins/README.md`](https://github.com/killerboyyy777/Machine-Learning-mmo/blob/master/plugins/README.md). |
| protocol | The JSON command and event format on the game port. See [The protocol](Engine-Overview#the-protocol). |
| registry | The conductor's persistent pool of agents and their branches. See [The registry](Engine-Overview#the-registry). |
| room | A node of the world graph, holding its NPCs, items, and players. See [Rooms](Engine-Overview#rooms). |
| soak | A long conductor run that proves the server and population stay alive. See [Soak](Engine-Overview#soak). |
| tick | One step of the world simulation. See [The tick](Engine-Overview#the-tick). |
| tournament | The bracket and season record above the arena ladder. See [Modes and tournaments](Engine-Overview#modes-and-tournaments). |
