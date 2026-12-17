# Protocol reference

> Lint state: code claims verified at `repo@0fee93a` (v0.48.0, 2026-12-05); re-checked 2026-12-08 at `repo@4f94045` (v0.49.1). Later changes name their commit.

Every message is JSON. Client -> server messages have a `cmd` field;
server -> client messages have a `type` field. Directions use FULL names
(`north`, not `n`; `up`/`down`/`enter` for dungeons).

## Versioning

Wire-protocol version is **2** (`PROTOCOL_VERSION` in `src/protocol.py`; `src/server.py` and `src/ml/ml_env.py` import the same constant, so the copies cannot drift). Version 2 is frozen for the 1.x line: a v3 is a 2.0 change unless a security fix forces one. Clients SHOULD send their version on login (`{"cmd": "login", "name": ..., "protocol_version": 2}`); the server echoes its own version plus the client's in the `welcome` event. A mismatch warns, it never refuses: the welcome carries `version_mismatch`, the session continues, and the ML env reports `version_match` in step info. Old version-less clients keep working unchanged.

The v2 shape is pinned by a golden session (`tests/fixtures/protocol/v2_session.json`, replayed by `tests/test_protocol_golden.py`): the recorded client commands must still be known and the recorded server events must still parse into the same state, so a field rename fails offline instead of only in the live suite.

## Client commands

```json
{"cmd": "login", "name": "Alice"}
{"cmd": "login", "name": "Bob", "token": "my-secret"}
{"cmd": "look"}
{"cmd": "move", "dir": "north"}
{"cmd": "move", "dir": "enter"}          // enter the party dungeon from graveyard
{"cmd": "move", "dir": "up"}             // retreat from dungeon floor 1 / sealed floors
{"cmd": "move", "dir": "down"}           // descend (only once the floor is cleared)
{"cmd": "attack", "target": "goblin"}
{"cmd": "flee"}                             // escape a hostile room when below 25% HP or outnumbered; picks the least-hostile exit, avoids recent rooms, and is refused inside arena matches
{"cmd": "take", "item": "sword"}
{"cmd": "drop", "item": "sword"}              // shed load - only works with a full pack (24 units)
{"cmd": "equip", "item": "sword"}
{"cmd": "use", "item": "healing herb"}
{"cmd": "rest"}                            // +5 HP, rest areas only, 2 gold
{"cmd": "heal"}                            // full heal, Sister Maren's tile only, 5 gold
{"cmd": "buy", "item": "healing herb"}
{"cmd": "buy", "item": "arrow"}              // ammunition for bows (2 gold)
{"cmd": "sell", "item": "wolf pelt"}
{"cmd": "craft", "recipe": "reinforced leather"}
{"cmd": "craft", "action": "start", "recipe": "reinforced leather"}  // tick-based job
{"cmd": "craft", "action": "status"}       // running jobs + held output (craft_jobs)
{"cmd": "craft", "action": "collect"}      // deliver held output/refunds
{"cmd": "craft", "action": "cancel", "id": 3}  // pro-rata refund of unrun work
{"cmd": "inventory"}
{"cmd": "stats"}
{"cmd": "who"}
{"cmd": "leaderboard"}
{"cmd": "help"}
{"cmd": "party_invite", "target": "Bob"}    // party commands
{"cmd": "party_accept"}
{"cmd": "party_leave"}
{"cmd": "party_info"}
{"cmd": "market_post", "item": "wolf pelt", "price": 25}   // works from anywhere
{"cmd": "market_list"}
{"cmd": "market_cancel", "id": 42}
{"cmd": "market_buy"}                      // auto-buys the cheapest affordable
{"cmd": "market_buy", "id": 42}
{"cmd": "market_expand"}                   // buy +1 sell-order slot (fee -> treasury)
{"cmd": "market_buy_order", "item": "wolf pelt", "price": 25}  // market room only: place a standing bid, escrowing price + broker fee; price defaults to the suggested price, and a crossing ask fills it at the ask price
{"cmd": "market_buy_modify", "id": 42, "price": 30}  // market room only: reprice your own bid by id, refunding the old escrow and paying a relist fee while keeping its queue position
{"cmd": "gather"}                          // harvest a gathering node in this room
{"cmd": "gather", "node": "pine_timber"}
{"cmd": "commission_post", "target": "rat", "required_kills": 5, "reward_gold": 25, "reward_xp": 50}
{"cmd": "commission_list"}
{"cmd": "commission_fill", "commission_id": 42}   // pays only with verified kills of the target since posting (no self-fills, any letter case); repeated poster+filler pairs earn diminishing rewards (escrow remainder sunk to treasury). XP capped at 500/bounty, kills at 100, max 5 open bounties per poster (poster identity is case-insensitive throughout).
{"cmd": "commission_cancel", "commission_id": 42}
{"cmd": "quest", "action": "list"}         // what quests exist, where, and their state
{"cmd": "quest", "action": "accept"}       // Town Guard quest (default: guard_charm)
{"cmd": "quest", "action": "turn_in"}
{"cmd": "quest", "action": "accept", "quest": "delver"} // Depth Delver quest (clear floors)
{"cmd": "quest", "action": "turn_in", "quest": "delver"}
{"cmd": "quest", "action": "accept", "quest": "remedy"} // Sister Maren: bring 3x Healing Herb
{"cmd": "quest", "action": "turn_in", "quest": "remedy"}
{"cmd": "quest", "action": "accept", "quest": "tonic"}   // Sister Maren: brew 1x Fortitude Tonic
{"cmd": "quest", "action": "turn_in", "quest": "tonic"}
{"cmd": "companion", "action": "adopt", "species": "wolf"}   // wolf | mule | sheep (consumes a deed)
{"cmd": "companion", "action": "summon"}
{"cmd": "companion", "action": "dismiss"}                   // stable it
{"cmd": "companion", "action": "status"}
{"cmd": "companion", "action": "revive"}                    // pay to skip the 60s downed timer
{"cmd": "companion", "action": "breed", "target": "Bob"}     // offer; charges nothing yet
{"cmd": "companion", "action": "breed_accept", "offer": "12"}  // rechecks both sides and pays
{"cmd": "companion", "action": "breed_decline", "offer": "12"}
{"cmd": "companion", "action": "breed_cancel", "offer": "12"}
{"cmd": "companion", "action": "script", "sub": "set", "script": "if (has_target) { assist; };"}
{"cmd": "companion", "action": "script", "sub": "show"}
{"cmd": "companion", "action": "script", "sub": "clear"}
{"cmd": "arena", "action": "enter"}                       // queue for 1v1
{"cmd": "arena", "action": "enter", "mode": "2v2"}        // 1v1 | 2v2
{"cmd": "arena", "action": "status"}
{"cmd": "arena", "action": "ladder"}
{"cmd": "arena", "action": "watch", "match": 12}          // read-only; "a_12" also accepted
{"cmd": "arena", "action": "unwatch"}
{"cmd": "arena", "action": "leave"}                       // leave the queue, or forfeit a live match
```

`breed` takes `target` (or `with`). `breed_accept`, `breed_decline` and
`breed_cancel` take `offer` (or `id`), defaulting to the caller's newest pending
offer. An offer charges nothing; acceptance rechecks both players, pets, room,
health, traits and balances, then debits both owners. A versioned journal in
`breeding_journal.json` records each accepted breed before either state file is
written. See [[Game-Systems]] Companions for the gates, costs and inheritance.

GM commands are only accepted on the dedicated loopback GM stream
`ws://127.0.0.1:8767`, which the dashboard's GM tab uses. That stream needs no
login and no auth; the game port rejects all `gm_*` outright:

```json
{"cmd": "gm_reward", "gold": 50, "player": "Alice"}          // spend tax to credit gold
{"cmd": "gm_reward", "item": "healing_herb", "player": "Bob"}
{"cmd": "gm_reward", "item": "healing_herb", "room": "deep_forest"}
{"cmd": "gm_buff", "type": "xp", "minutes": 10}              // 2x XP/gold world event
{"cmd": "gm_buff", "type": "gold", "minutes": 10}
{"cmd": "gm_boss", "room": "deep_forest", "strength": 3}     // elite boss 1-5 stars
{"cmd": "gm_announce", "text": "Double XP weekend!"}         // server-wide broadcast (25 flat)
{"cmd": "gm_heal", "player": "Alice"}                        // full heal (2 tax/missing HP)
{"cmd": "gm_teleport", "player": "Bob", "room": "market"}    // relocate (50 flat, surface only)
{"cmd": "gm_slay", "target": "rat"}                          // kill an NPC anywhere (1 tax/HP, min 10)
{"cmd": "gm_kick", "player": "Griefer", "reason": "spam"}    // disconnect (free)
{"cmd": "gm_companion_grant", "player": "Bob", "species": "mule"}  // adopt a companion (no deed)
{"cmd": "gm_tables"}                                        // counts snapshot (no args)
```

`gm_tables` answers with a `tables` message: `commissions_open`,
`commissions_terminal`, `market_orders`, `pending_invites`,
`dungeon_gold_keys`, `treasury`, `treasury_lifetime`, `players_online`.
The soak harness reads it for end-of-run gates.

### Guild and intel

```json
{"cmd": "guild", "action": "create", "name": "Iron Pact"}
{"cmd": "guild", "action": "invite", "target": "Bob"}
{"cmd": "guild", "action": "join", "name": "Iron Pact"}
{"cmd": "guild", "action": "vault", "op": "deposit", "amount": 50}
{"cmd": "guild", "action": "permissions", "verb": "withdraw", "rank": "member"}
{"cmd": "guild", "action": "transfer", "guild": "Night Watch", "amount": 200}
{"cmd": "guild", "action": "accept", "id": 1}
{"cmd": "guild", "action": "decline", "id": 1}
{"cmd": "guild", "action": "cancel", "id": 1}
{"cmd": "guild", "action": "audit"}
{"cmd": "intel", "action": "log", "room": "deep_forest", "subject": "treant"}
{"cmd": "intel", "action": "query", "room": "deep_forest"}
```

`guild` takes `create`, `info`, `invite`, `join`, `leave`, `kick`,
`promote`, `demote`, `disband`, `vault`, `audit`, `permissions`, `transfer`,
`accept`, `decline` and `cancel`. `intel` takes `log` and `query`, and `query`
is the default.
Guild founding and vault access work only at the Adventurers Guild hall;
`permissions`, `transfer`, `accept`, `decline` and `cancel` are not hall-bound.
`transfer` and `cancel` are the sender's side, `accept` and `decline` the
receiver's; `decline` needs officer and moves no gold, so it is not tied to the
`transfer` permission. `intel log` records what the server observes in your
room and refuses a row the room does not support. See [[Game-Systems]] for the
rules.

### Claims

Claims are unverified statements a guild member sends about a route, a price
or loot. The channel is off by default. Set `TEXTMMO_CLAIMS` to `1`, `true`,
`yes` or `on` (case-insensitive) to enable it. Sending costs a sunk fee of 5
percent of the stated `worth`, at least 1 gold, and grants no bonus to the
sender or reader. `claim` takes `send`, `query` and `outcome`, with `query` as
the default.

```json
{"cmd": "claim", "action": "send", "kind": "route", "subject": "graveyard", "value": "north", "worth": 100}
{"cmd": "claim", "action": "send", "kind": "price", "subject": "wolf pelt", "value": "25 gold", "worth": 50}
{"cmd": "claim", "action": "query", "room": "graveyard", "kind": "route", "n": 10}
{"cmd": "claim", "action": "outcome", "source": "bob", "id": 42, "honest": true}
```

`send` reads `kind` (`route`, `price` or `loot`), `subject`, `value` and an
optional `worth` (default 0, capped at 1000000000000). A route claim needs a
known room as `subject` and one of that room's exits as `value`; a price claim
needs a known item as `subject`. `query` reads `room` (default your room),
`kind`, `subject` and `n` (default 10, max 50), and returns claims from the last
six hours. `outcome` reads `id` and `source` and records whether you saw that
source as `honest`. The server stores claims in `claims.json` and outcome
counts in `trust.json` under `TEXTMMO_DATA_DIR`. Unlike `intel`, which records
server observations, a claim records only a player's statement.

### Freight

```json
{"cmd": "freight", "action": "post", "destination": "salt_docks",
 "fee": 40, "items": ["iron ore"], "bonus": 0, "bonus_seconds": 0}
{"cmd": "freight", "action": "quote", "destination": "salt_docks"}
{"cmd": "freight", "action": "list"}
{"cmd": "freight", "action": "accept", "id": "12"}
{"cmd": "freight", "action": "deliver", "id": "12"}
{"cmd": "freight", "action": "claim", "id": "12"}
{"cmd": "freight", "action": "cancel", "id": "12"}
{"cmd": "freight", "action": "status", "id": "12"}
```

`freight` takes `post`, `quote`, `accept`, `deliver`, `claim`, `cancel`,
`list` and `status`, and `list` is the default. `post` reads `destination`,
`fee`, `items` (a list of names), and optional `bonus` and `bonus_seconds`;
every action that names a contract reads it from `id` (or `contract_id`).
Contract states are `open`, `carried`, `delivered`, `expired` and `lost`.
See [[Game-Systems]] for the deposit, the loss rules and station
consignments.

### Arena

`arena` takes `enter`, `leave`, `status`, `ladder`, `watch` and `unwatch`, and
`status` is the default. `enter` reads `mode` (`1v1` or `2v2`, default `1v1`);
`watch` reads `match` (the integer id from `status` or the dashboard, with an
`a_` prefix also accepted). Entering is refused while queued or fighting.
`leave` empties a queue slot, or forfeits a live match; a session that
disconnects forfeits at once.

A spectator is read-only: while `arena_spectating` is set, every command except
`arena` and `help` is refused, and within `arena` only `status`, `ladder`,
`watch`, `unwatch` and `leave` are allowed. See [[Arena]] for the match rules,
the rating ladder and what an audience may see.

At `repo@4d83e36` the tournament and season record is still not a wire
command. `arena` takes only the actions above; the server drives the record in
`src/ml/modes/tournament.py` from its rated matches and publishes it in the
`/api/state` arena block.

## Server messages

Server -> client messages have a `type` field:

- `room` is the full room snapshot (description, exits, NPCs, items, players).
  Pushed after login, look, move, and whenever the room changes. Includes
  `is_dungeon`, `dungeon_floor`, and `party_size`.
- `stats` carries hp/max_hp/attack/gold/equipped weapon + `score`, `variety`,
  `level`, `xp`, `xp_to_next`, `party_size`, `inv`, `market_orders`, and the
  quest flags (`quest_guard_active` / `guard_charm_crafted` for the charm
  quest, `quest_delver_active` / `quest_delver_ready` for the delver quest,
  `quest_remedy_active` / `quest_remedy_ready` and `quest_tonic_active` /
  `quest_tonic_ready` for Sister Maren's quests), plus a `death_preview`
   object (`risk_zone`, `gold_dropped`, `gold_lost`, `items_at_risk`,
   `xp_loss_pct`, `xp_loss`, `level_after`) that shows the worst-case death
   loss in the character's current room, plus a read-only
   `companion` object (`name`, `species`, `level`, `hp`, `max_hp`,
   `attack`, `defense`, `passive`, `script_state`) or `null` when no
   companion is adopted. `script_state` is `none`, `active`, or `error`.
- `freight` appears on `/api/state`: `open` and `carried` counts, plus
  lifetime `posted`, `delivered`, `lost`, `deposits_forfeited` and
  `station_posted`. A death rate says how often agents die; this says whether
  carrying other people's goods is how they die.
- `guilds` appears on `/api/state` and the `tables` reply: `count`,
  `members_total`, `online_members`, `largest`, `vault_gold_total`,
  `vault_items_total`, `invites_pending`, `audit_entries`,
  `vault_gold_in_total`, `vault_gold_out_total`, `audit_entries_written`, and
  the transfer counters `transfers_pending`, `transfers_completed`,
  `transfers_expired`, `gold_transferred`, plus `permissions_customised` for
  the number of guilds running a non-default permission table.
- `companion_lineage` appears on `/api/state` (not the WebSocket stream):
  `breeds`, `parents`, `max_depth`, `depth` rows (`depth`, `offspring`) and
  up to ten `prolific` rows (`parent`, `offspring`). Added at `repo@e13a29c`
  ([#317](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/317),
  v0.49.0); journal compaction keeps the lifetime counts (`repo@dff7610`).
- `arena` is the reply to `arena status`: `in_match`, `queues` (`{"1v1": n,
  "2v2": n}`), `queued` (`"1v1"`, `"2v2"` or null), `rating`, `matches`,
  `provisional`, `rank` (null while unrated) and `watching`; while in a match it
  also carries `match_id`, `state` (`countdown`, `fighting`, `pause`), `round`,
  `scores`, `team` (1 or 2) and both `teams` rosters.
- `arena_ladder` is the reply to `arena ladder`: `ladder` (top 20 rows of `name`,
  `rating`, `peak`, `wins`, `losses`, `draws`, `matches`, `provisional`),
  `ladder_size`, `ranked_size`, `min_matches` and `you`.
- `arena_view` is sent to a watcher on attach: `match_id`, `team_size`, `state`,
  `round`, `rounds_to_win`, `scores`, `teams` as `{team1, team2}` of
  `{name, hp, rating}`, and `events` (the last twelve lines). No room id, exits,
  items, gold or inventories. Score and combat lines follow as `message`
  events; `arena_end` (`match_id`, `winner`, `scores`) closes the feed.
- Match rooms (`a_<match_id>`) are not in the world map, but their `room`
  view carries an `arena` block: `match_id`, `team_size`, `state`, `round`,
  `rounds_to_win`, `scores`, `teams` (name lists) and `hp` per name.
- `/api/state` carries an additive `arena` block for the dashboard:
  `version`, `queues`, `live`, `ladder`, `ladder_size`, `ranked_size`,
  `provisional_size`, `min_matches`, `recent` (the last ten history rows),
  `rating_clamps` and `tournaments` (the read-only season view: season, season
  matches and limit, standings, brackets, closed seasons, bout count and
  rating total). `GET /api/arena/<match_id>` returns one live match in the
  `arena_view` shape and 404s once it has ended.
- `death_log` appears on `/api/state` (not on the WebSocket stream):
  the most recent player deaths as `{t, player, level, room, killer,
  killer_room, dmg, hp_before}`, capped at 400. Every record names the
  NPC that landed the final blow, the room it happened in, the damage of
  that blow and the victim's HP immediately before it. This is the
  attribution channel. A death rate without it says how often agents die,
  never to what.
- `companion` is the response to `companion status`: `has_companion`, and for
  an adopted companion `species`, `name`, `level`, `xp`, `hp`, `max_hp`,
  `attack`, `defense`, `passive`, `summoned`, `downed`, `downed_until`,
  `revive_cost`, `room` (null while stabled), `script` and
  `dronelang_error`.
- `craft_jobs` is the response to `craft status`: `max_jobs`, running `jobs`
  (`id`, `recipe`, `result`, `output_qty`, `ticks_total`, `ticks_left`,
  `seconds_left`, `ready`) and held `pending` output or refunds.
- `score` is sent when the character's score changes.
- `xp` is sent when its XP changes (gained/total/reason).
- `level_up` means the character leveled up (+5 max HP, +1 attack, and that much HP
  restored, not a full heal).
- `combat` is a line of combat text (pattern-match `"dies"` for kills).
- `message` reports room events (someone arrived, left, spoke).
- `death` means the character died and respawned at start room. Carries `gold_dropped`,
  `gold_lost`, `items_dropped`, `xp_lost`, and `level` for the loss
  accounting.
- `party` is the response to `party_info` (party id, leader, members, dungeon meta).
- `market` is the response to `market_list` (orders, treasury, tax rate + minimum).
- `claim` is the reply to every `claim` action and carries `action` (`send`,
  `query` or `outcome`) plus `text`. `send` adds `id` and `cost`. `query` adds
  `room`, `kind`, `subject`, `count` and `rows`, where each row has `id`, `ts`,
  `sender`, `room`, `kind`, `subject`, `value` and `cost`. `outcome` adds
  `source` and `score`, the caller's honest ratio for that source after the
  observation is recorded. Rows are unverified claims and carry no guild id or
  nonce; `intel` rows come from server observations. A bad request or a
  disabled channel gets `error` instead.
- `error` reports an invalid command (bad direction, missing target, etc).
- `leaderboard`, `inventory`, `who`, `help` and `welcome` are self-explanatory.
