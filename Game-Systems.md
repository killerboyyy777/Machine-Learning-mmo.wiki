# Game systems

> Lint state: code claims verified at `repo@0fee93a` (v0.48.0, 2026-12-05); re-checked 2026-12-08 at `repo@4f94045` (v0.49.1). Later changes name their commit.

## Equipment slots

Three slots coexist: weapon (attack), armor (damage reduction) and
offhand (shields; small damage reduction). `equip` routes each piece by
its `type` (`weapon` / `armor` / `offhand`); selling, dropping, or posting a
worn piece unequips it. Incoming damage is reduced by worn defense plus any
active damage-reduction buff. Example armor: Reinforced Leather (DR 2),
Iron Plate (DR 3), Old Shield (offhand, DR 1).

## Carry cap

Packs hold **24 units**. Worn gear and up to 5 arrows do not count. At the cap,
`take` / `gather` / `buy` / `market_buy` refuse with a "pack full" error
(gold is never charged on rejection); crafting, quest/commission rewards,
and GM grants always go through. `drop` (single unit, optional `"amount"`)
exists solely to shed load, so it only works with a full pack. Pack load
appears in `stats` as `pack` / `pack_max`.

## Ammunition

Ranged weapons declare their ammo family root in `world.json` (at
`repo@0fee93a`, the Oak Longbow needs `"ammo": "arrow"`). Any family member fires, best
variant first, regardless of the order you hold them. The five arrow
variants add a flat bonus: Arrow +0, Iron Arrow +1, Steel Arrow +2,
Fire Arrow +3 and Blood Arrow +4. Fire Arrow sets the target ablaze for
two world ticks, chipping 2 HP per tick. The burn cannot land the killing
blow, so loot, gold and credit stay with direct shots. Blood Arrow
restores 2 HP to the shooter on each hit, capped at maximum HP. Both
effects ride on top of the flat bonus and come from the `fire_arrows` and
`blood_arrows` recipes.

Every attack with such a weapon equipped consumes 1 unit from
inventory; firing empty-handed is rejected with an error and costs
nothing. There is no ammo-select action, so the server picks the best
arrow on each shot. Arrows are ordinary junk otherwise (sellable,
marketable, droppable): buy plain arrows from the merchant (2 gold),
loot them from Cave Bandits, pick them up at the Lumber Camp, or craft
all five variants. ML agents get `buy_arrows` / `craft_iron_arrow` /
`craft_steel_arrow` actions plus `arrows_norm` (family count) and
`ammo_best_norm` (best loaded bonus scaled by the family maximum, 4,
so the value stays in [0, 1]). The observation also carries three effect
flags, `ammo_effect_none`, `ammo_effect_burn` and `ammo_effect_heal`,
read from the selected arrow's `ammo_effect` kind in world data. A burn
load and a heal load with the same bonus produce different observations.

## Adding NPCs / expanding the world

Everything lives in `src/world.json` (moved under `src/` at `repo@b9e3def`, 2026-11-28):

- Rooms need `name`, `description`, and `exits` (direction -> room id).
- NPCs need `room`, `hp`/`max_hp`, `attack`, `hostile`, `behavior`
  (`"idle"` or `"wander"`), `loot`, `gold`, and `respawn_seconds`.
- Items need `name`, `type` (`"weapon"` grants attack bonus via
  `damage`), and any custom fields you want.
- Recipes for crafting go in the `recipes` section. Each recipe has
  `inputs` and a `result`; optional `output_qty` creates a bundle
  (default 1), while optional `tier` and `category` fields classify
  recipes for the expanding crafting economy. Gather materials are sunk
  into recipes by difficulty: easy nodes feed tier-1 (reed fiber ->
  bandage, salt + springwater -> rations), medium nodes feed tier-2
  (resin -> oils, mountain herb -> tonic, scrap iron -> plate), heron
  feathers fletch steel arrows (tier 3).

  Multi-step pinnacles need crafted intermediates plus dungeon parts:
  Relic Aegis (floor-10 shard + Iron Plate + ectoplasm), Bulwark of the
  Deep (Warden's Trophy + troll hides + timber), Warden's Elixir (frost
  crystals + Ironhide Draught + ectoplasm), and the mid-tier Serpentbrand
  blade (serpent scales + iron + resin).

Consumable items may define a `buff` object with a `category`, `amount`,
`duration_actions`, and optional `description`. Using one consumes the item
and replaces the active effect in that category. Buffs are action-based,
exposed in `stats`, and at `repo@0fee93a` support attack bonuses and
incoming-damage reduction.

## Craft jobs

`{"cmd": "craft", "recipe": "..."}` still crafts instantly for existing
clients and the ML env. A tick-based queue sits alongside it ([#501](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/501)) for
players who want to start a craft and come back later:

```json
{"cmd": "craft", "action": "start", "recipe": "reinforced leather"}
{"cmd": "craft", "action": "status"}
{"cmd": "craft", "action": "collect"}
{"cmd": "craft", "action": "cancel", "id": 3}
```

- Jobs cap at **3 per player** and persist in `scores.json` across
  restarts. Inputs are escrowed when the job starts.
- A job advances on the existing 3-second tick; `recipe.ticks` sets its
  length (default 5 ticks, so 15 seconds). `status` answers with a
  `craft_jobs` message (`max_jobs`, running `jobs`, held `pending`).
- Finished output is delivered automatically. If the pack is full, the
  output (or a refund that does not fit) waits in `craft_pending` and is
  delivered on login, `look`, `stats`, or `craft collect`.
- `cancel` refunds only the unrun portion of the inputs, pro-rata by
  ticks left; completed work is not refunded. Refunds that exceed the
  carry cap are held like output.
- One completion notice per job. The instant path and the job path share
  the same pack-cap rule: nothing pushes the pack past 24 units.

## Parties & the dungeon

Dungeons are **instanced and per-party**, not one shared map. The
graveyard has an `enter` doorway. Entering auto-creates a solo party
for the entering character (or reuses its existing party) and
instantiates a **private,
50-floor staircase** owned by that party. Every member walks the
exact same floors, and other players/bots get their own instance. Floors
are built lazily the first time anyone steps onto them.

Rules:

- In an auto-party, solo players enter alone; parties enter together and
  share one instance. `party_invite`/`party_accept`/`party_leave`/
  `party_info` manage membership (max `PARTY_MAX_MEMBERS` = 4). Leaving a
  solo party destroys its dungeon instance. Leaving (or switching away
  from) a party whose dungeon still has live guards stamps a re-entry
  delay. Quit-and-re-enter no longer mints a fresh Floor 1 on demand,
  which closes Floor-1 reset farming. Clean leaves and disconnects from
  cleared instances stamp nothing. **Death in a dungeon also stamps
  abandon** (`respawn_player` calls `_stamp_dungeon_death`), so dying
  no longer bypasses the delay (death-teleport closed).
   - The cooldown starts at 60s (`DUNGEON_REENTER_DELAY_SECONDS`) and grows
   by 60s per consecutive death at depth
   (`DUNGEON_REENTER_DELAY_GROWTH_SECONDS` = 60; delay = base +
   (streak-1) x growth), resetting to base on a clear. Fresh characters
   are expected to fail Floor 1; prepared (geared, leveled) characters
   clear it. The dungeon is late-game content.
- Enemies scale without bound until floor 50. The shipped
  `src/server_config.json` sets HP growth to 0.07 (`x1.07` per floor) and
  attack growth to 0.055 (`x1.055`); guard count rises 1->4. The older
  `x1.35` HP / `x1.5` attack figures are only the no-config fallbacks
  (`DUNGEON_HP_GROWTH = 0.35`, `DUNGEON_ATK_GROWTH = 0.5` in `src/server.py`).
  Kills drop a `Dungeon Relic` worth more each floor. There is no level
  cap; nobody can farm it forever.
- The Warden of the Deep holds the last floor (50), a single fixed
  boss (350 HP / 28 attack, 10-minute respawn) dropping a `Warden's
  Trophy` plus 150 gold. The trophy crafts into the **`Warden's Blade`**
  (fixed 13 damage, the best weapon in the game, made from 1x Warden's Trophy
  + 2x Iron Ore + 1x Serpent Scale, tier 4; the Serpentbrand is the separate
  mid-tier blade). No scaling blades exist; the stairs crumble below
  floor 50.
- For exits, floor 1 **always** has an `up` exit back to the
  graveyard (the retreat path). Deeper floors show *no exits* until the
  floor is cleared. Once you descend, you're committed to that floor. A
  cleared floor shows `up` (and `down` to the next one). Moving `up` from
  a deep uncleared floor is rejected with `The exit is sealed...`.
- **Floors are visible only once entered.** Room snapshots describe just
  the room you're standing in; the next floor's layout, enemies, and loot
  are revealed only when you enter.
- Cleared floors stay open until the guards respawn. Guards always
  come back, on a per-floor timer that scales with depth
  (`20 + 10 x floor` seconds: 30 s on floor 1, 120 s on floor 10). When a
  guard returns to a cleared floor, the floor **re-seals**. The exits lock
  again, the blade reward is withdrawn, and you must fight the guard again
  to escape.

Because floors are generated on demand at runtime, the ML env picks up
the dungeon automatically: its observation/action space already includes
the dungeon rooms, guards, relic/blade items, and the `enter`/`up`/`down`
moves.

## Wild rooms

Hostile NPCs move and react. Every archetype runs a five-state machine
(`IDLE`, `AGGRO`, `CHASING`, `LEASHING`, `FLEEING`) with an aggro radius
and a leash radius. A mob that has been pulled too far from its spawn
walks home under `LEASHING` instead of teleporting, and heals on arrival;
guards and bosses stay put. Hunters carry a one-room leash so the
`hunter` preset cannot farm a dungeon role from the graveyard forever.
Hostiles also rate the whole room when they pick a target, not one mob at
a time, which is why a second hostile in the same room is a real problem.

Servers that expose NPC telemetry publish `aggro_acquired`,
`target_switched`, `target_cleared`, `leash_broken`, `flee_started` and
`flee_succeeded` counts, so a bot's death can be traced to the transition
that caused it rather than guessed at.

`repo@00f5ed7` ([#1251](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/1251), v0.47.0) added ambient, state-derived NPC barks. They
are flavor only and carry no state.

Rooms flagged `wild` in `world.json` are high-risk, high-reward ground:
death there costs more (broader drops, larger score penalty), but only
wild rooms drop `glacier_core` (north mobs) and `abyssal_heart` (south
mobs), the keys to the tier-6 recipes `stormforged_aegis` (armor) and
`abyssal_warden_draught` (heal). `shelter` rooms (the guild hall and
the four chain rooms) are indoor: wild rules never apply inside them.
The ML observation carries `wild` + `shelter` flags per room. See
[[World-Map]] for the frontier room list.

## Leveling & XP

Characters earn XP from kills, room discovery, dungeon floor clears,
crafting, market trades, and quest turn-ins. The curve is closed-form:
`xp_to_next(level) = round(100 x 1.5^(level-1))`. Leveling up grants
**+5 max HP and +1 attack** and restores that much HP (not a full heal;
login still fully restores). Levels persist in `score_entries`
(restored on login). Brand-new characters are staked **10 gold** on first
login (`STARTING_GOLD` in `src/server_config.json`, once per score entry).
TTL-evicted entries re-grant on return, a ~10g/week welcome-back stipend at most. XP scales by the same variety x difficulty curve as
score, so repeat-loop XP farms decay exactly like score farms (reported
gains are post-curve). Tuning constants (`LEVEL_HP_PER_LEVEL`,
`LEVEL_ATK_PER_LEVEL`, `XP_BASE`, `XP_GROWTH`) live in
`src/server_config.json`; see [[Configuration]]. On death a character loses
`XP_LOSS_PCT`% (5%) of their *total* XP, which de-levels them naturally
when it crosses a threshold (no cap on levels lost, no separate
de-level system).

## Companions

Every player can keep **one active companion** at a time: a wolf, a pack
mule, or a sheep. Since `repo@2467acd` ([#1282](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/1282), v0.48.0), a player may store up
to eight companions (`COMPANION_MAX_PER_PLAYER`), and breeding fills the extra
slots. The older one-companion-total rule was superseded on 2026-12-05.
Companions are persistent entities in `companions.json` (version 2 at
`repo@0fee93a`; version 1 rows still load; atomic save, bounded at 5000
players), not temporary buffs. The file was version 1 before `repo@2467acd`
added breeding records. A companion is adopted, summoned, and dismissed with
`{"cmd": "companion", "action": ...}`.

### Acquisition

| Species | Deed / item | Where it comes from | Base HP / attack / defense | Passive |
| --- | --- | --- | --- | --- |
| Wolf | Wolf Pup | Drops from the Ancient Treant in `deep_forest`. | 26 / 7 / 1 | `pack_fervor` |
| Pack Mule | Pack Mule Deed | Crafted: 1x Reinforced Leather Armor + 2x Field Ration + 1x Iron Ore (tier 2). | 30 / 2 / 2 | `carry_beast` |
| Sheep | Sheep Deed | Bought for 200 gold from the Wandering Merchant in `market`. | 24 / 2 / 1 | `gentle_blessing` |

Adoption consumes the deed and fails while you already own a companion:

```json
{"cmd": "companion", "action": "adopt", "species": "wolf"}
```

### Lifecycle

- `summon` brings the companion to your side; `dismiss` stables it.
  Companions are stabled while you are offline. There is no world
  presence without an owner.
- A summoned companion follows its owner and assists only fights the
  owner started. The owner's `attack`, or a hit on the owner or the
  companion, arms it against that NPC for 5 seconds; it never pulls an
  idle mob. Its damage is credited to the owner and stops at 1 HP so the
  player keeps the killing blow.
- Hostile attacks can land on the companion instead of the owner (10%
  aggro share at `repo@0fee93a`; `repo@b88ec42`, 2026-11-11, lowered it
  from 25%). At 0 HP it is **downed** for 60 seconds, then returns at
  full HP. It comes back whole on all four return paths: the timer
  expiring, a `summon` after the window, its owner respawning, and a
  paid `revive`.
- `revive` skips the wait for `ceil(remaining seconds / 60) * 10` gold,
  paid into the GM treasury (the treasury reserve cap may sink part of
  it). One minute is the minimum charge. Owner death returns the
  companion for free, also at full HP.
- There is no out-of-combat regen in v1. `rest` is a DroneLang action
  that works only in rest areas.
- `status` returns the full sheet (`type: "companion"`), including
  `summoned`, `downed`, `downed_until`, `revive_cost`, `xp`, `script`
  and the last `dronelang_error`.

### Progression

Companions level on their own share of the owner's progress ([#533](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/533)):

- Every owner XP award also grants the companion **25% of the awarded
  XP**. The share runs through the same closed-form curve as the player,
  `xp_to_next(level) = round(100 * 1.5^(level-1))`, and stops at
  **level 10**.
- Level-ups add **+6 max HP, +1 attack and +1 defense** (the
  `hp_per_level` / `attack_per_level` / `defense_per_level` fields in
  `world.json`).
- Companion XP share is not a new grind economy: it is a fraction of an
  award that already happened, so it inherits the server's variety and
  difficulty decay.

### Breeding

Since `repo@2467acd` ([#1282](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/1282), v0.48.0), two owners in the same room can breed
their active pets. An offer costs nothing; acceptance rechecks both players,
both pets, the room, health, traits and balances. Each owner pays a base of 40
gold, rising toward 60 as that parent's health falls (48 at the 60 percent
floor). Both pets must be awake and at least 60 percent healthy, their passives
must sit inside a 0.25 trait window, and neither store may already hold eight
companions. Offers expire after 60 seconds; the world holds at most 32 pending
offers, with at most 4 to one target.

```json
{"cmd": "companion", "action": "breed", "target": "Bob"}
{"cmd": "companion", "action": "breed_accept", "offer": "12"}
{"cmd": "companion", "action": "breed_decline", "offer": "12"}
{"cmd": "companion", "action": "breed_cancel", "offer": "12"}
```

The child copies the stronger parent's species, starts at level 1, blends both
parents' passives through `inherit_traits` (Beta(1, 9) scaled mutation), and
drifts the stronger parent's caps through `inherit_caps`. Breeding seeds a
private RNG from the world seed, a fixed salt and the parents' normalized
data, so the world RNG stream does not change. The version 1 journal in
`breeding_journal.json` records the debit, treasury credit and offspring delta
before either state file is written; reconciliation applies each side at most
once. See [[Protocol]] for the wire shapes and [v0.48.0 plan](v0.48.0-plan)
for the release evidence.

The Agents dashboard tab renders lifetime lineage from
`/api/state.companion_lineage` at `repo@e13a29c`
([#317](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/317),
v0.49.0): breeds, deepest chain, parents seen, depth distribution and
prolific parents. These are durable journal aggregates, not per-pet stats.

### Species passives

| Species | Passive | Effect |
| --- | --- | --- |
| Wolf | `pack_fervor` | +30% attack damage and a 10% larger companion XP share. |
| Pack Mule | `carry_beast` | +2 inventory capacity and +1 gather yield. |
| Sheep | `gentle_blessing` | +20% heal amount and buff duration. |

Passives apply while the companion is adopted (not only while summoned).
`pack_fervor`'s attack bonus only matters when the wolf is actually
fighting; its XP bonus applies to every companion XP award. The mule's
carry bonus applies within the usual pack cap, and its gather bonus is added
to node yields before the pack is checked.

Companion DroneLang scripts may only target NPCs;
they will never target players. Attempts to target a player default to the
assist fallback behaviour.

### Read-only surfaces

`stats` carries a `companion` object, or `null` when no companion is
adopted:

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

`script_state` is derived from the saved DroneLang script and its last
tick: `none` (no script), `active` (script attached), or `error` (the
last tick failed; the error clears on the next clean tick). The
dashboard's Agents live roster and the TUI Agents panel render the same
sheet read-only. There are no new commands or actions and no ML action-space
change. See [Companion Scripts](Companion-Scripts) for DroneLang.

## Player market & GM treasury

Any logged-in player can post, buy, and cancel sell orders from anywhere
in the world:

- `market_post` removes the item from your inventory and lists it at your
  price (or the server's suggested price if you omit it).
- `market_buy` charges your gold, takes the tax, pays the seller
  (offline sellers are credited a `gold_bank` paid out on their next
  login), and puts the item in your inventory. With no `id` it auto-buys
  the cheapest affordable order. There is no bank UI or balance
  readout. The payout simply arrives as gold on your next login.
- Every completed sale pays `TAX_RATE` into the **GM treasury**
  (`tax_treasury`), tracked separately from the lifetime stat
  (`tax_collected_lifetime`). Rounding is commercial half-up (not
  banker's half-even), minimum `TAX_MINIMUM` = 1 gold, and the tax never
  takes the whole price. A 1g trade pays the seller in full at 0 tax. An
  operator can seed initial liquidity with `TEXTMMO_GM_SEED=<gold>`.
- Each seller holds at most `MARKET_ORDER_SLOTS_BASE` (3) open orders.
  Extra stall slots are bought with `market_expand`: the fee doubles per
  slot (50g, 100g, 200g, ...) and goes to the GM treasury, so big traders
  fund the world events. Your slot count rides in `stats` as
  `market_slots`.

The GM treasury is spent on GM actions, only accepted on the dedicated
GM stream (`ws://127.0.0.1:8767`, loopback-only) that the dashboard's GM
tab connects to. The game port rejects all `gm_*` commands. There is
deliberately **no auth or token on GM actions**. The only gate is the
loopback-only stream. See [[Protocol]] for the GM command list.

The treasury banks only up to `TREASURY_RESERVE`
(500 gold); everything above the reserve is sunk (destroyed, still
counted in lifetime takings), so long-run tax cannot inflate GM
spending power without bound. Crossed orders also sweep: whenever a
new bid meets or crosses the best ask (or vice versa), the engine
clears every crossed pair at the resting side's price, so the book
never holds a free arbitrage.

## Standing bounties (Adventurers Guild)

The Guildmaster in `guild_hall` posts standing bounties that renew on
their own: overpopulation culls (a species overruns and you kill N of them),
spike hunts (a specific dangerous NPC) and undelved contracts
(sponsor clears of fresh dungeon instances). Posting debits the
treasury (escrow); expiry refunds it. Guild fills skip the collab
diminish rule and the poster cut (the guild is not a person), and the
name `Adventurers Guild` is reserved. No player can take it to steal
a cancel refund. Like player bounties, each carries a `progress`
summary and fills still verify from kill timestamps.

## Player guilds

A guild is a persistent player organisation, not a chat channel. It owns a
vault, has ranks and keeps an audit trail. Founding and vault access both
happen face to face at the Adventurers Guild hall (south of Artisan Row).
The server refuses vault work anywhere else, because a guild vault with no
fixed place and no witnesses would be a second inventory.

```json
{"cmd": "guild", "action": "create", "name": "Iron Pact"}
{"cmd": "guild", "action": "invite", "target": "Bob"}
{"cmd": "guild", "action": "join", "name": "Iron Pact"}
{"cmd": "guild", "action": "promote", "target": "Bob"}
{"cmd": "guild", "action": "vault", "op": "deposit", "amount": 50}
{"cmd": "guild", "action": "audit"}
{"cmd": "guild", "action": "disband"}
```

Actions: `create`, `info`, `invite`, `join`, `leave`, `kick`, `promote`,
`demote`, `disband`, `vault`, `audit`, `permissions`, `transfer`, `accept`.
Anything else is refused with the list of valid actions.

Limits come from `src/server_config.json`: 20 members per guild, 200 guilds
per world, 64 item stacks and any amount of gold in the vault, names 3-24
characters. An invite expires after 300 s and is swept, so a stale
invitation cannot be redeemed later. The audit log keeps the newest 500
entries. `disband` is leader-only and returns the vault contents to the
leader; the name `Adventurers Guild` is reserved so nobody can take it.

### Ranks and permissions

The ladder is the default: a member may deposit, an officer may withdraw and
invite, the leader may do anything. `guild permissions` prints that table; a
leader can re-rank any verb except disbanding.

```json
{"cmd": "guild", "action": "permissions", "verb": "withdraw", "rank": "member"}
```

Overrides live on the guild record and only when they differ from the default,
so a guild that never touched the table behaves exactly as it did before the
feature existed. Disbanding is deliberately not configurable: it pays whoever
runs it the whole vault.

Withdrawals stay capped for every rank below leader at 100 gold and 3 items
a day, so lowering the rank does not quietly remove the bound.

### Transfers between guilds

`guild transfer` proposes and `guild accept` completes; no gold moves until the
accept. Either side can close a proposal early: the receiver `decline`s it
(leader or officer) or the sender `cancel`s it (whoever may send transfers).

```json
{"cmd": "guild", "action": "transfer", "guild": "Night Watch", "amount": 200}
{"cmd": "guild", "action": "accept", "id": 1}
{"cmd": "guild", "action": "decline", "id": 1}
{"cmd": "guild", "action": "cancel", "id": 1}
```

Nothing is escrowed. A proposal is a claim on the sending vault, re-checked
when it is accepted, so a vault drained in between simply refuses and the gold
stays put. Both guilds get an audit row, and every online member of the
receiving guild is told the amount and the id to accept. A decline and a cancel
write terminal rows on both sides and notify the other guild, so a cleared
proposal is not a silent disappearance.

An offer costs the target attention and an audit row whether or not it is ever
accepted, so the queue is bounded three ways: one guild may hold three offers
to the same target and twenty in total, an offer expires after an hour, and the
day is capped per target at ten offers from any one sender and twenty
received from everyone combined. Those counters follow the target, so founding throwaway
guilds cannot bury one guild's audit log, and they count proposals rather than
live rows: declining frees the queue, not the day.


## Shared intel pool

`guild` and `intel` are separate commands and separate systems. Intel is
what one guild knows about the world and shares with its own members. The
scout writes down what is in a room, and every guild mate can ask.

```json
{"cmd": "intel", "action": "log", "room": "deep_forest", "subject": "treant"}
{"cmd": "intel", "action": "query"}
{"cmd": "intel", "action": "query", "room": "deep_forest"}
```

Actions: `log` and `query` (`query` is the default).

A claim is verified when it is written: `log` refuses with
"Nothing in <room> matches that" unless the thing really is in the room
the scout is standing in, and server-owned kinds are refused with
"<kind> notes are recorded by the server when they happen". So intel
cannot be a lie at `repo@0fee93a`. What an agent writes down is what the room view
already published: alive hostiles, ready gather nodes, and a traffic
bucket (`0`, `1-3`, `4-8`, `9-12`). No HP, loot, gold or player names.

Entries age out after 6 h. A guild holds at most 200 entries and an
observer at most 24, with a 300 s coalesce window so a scout walking a
route does not flood the pool. A note from a room where a guild mate is
standing is labelled `live` instead of `fresh` / `recent` / `old`, which
is the difference between "a wolf was there an hour ago" and "a wolf is
there now, ask them".

See [[Protocol]] for the exact fields and [[Configuration]] for every
constant.

## Unverified claims

`repo@847c929` ([#627](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/627), v0.47.0) added a claim channel separate from verified
intel. It is off unless `TEXTMMO_CLAIMS` is truthy. `claim send` costs a sunk
5 percent of the stated worth, at least 1 gold, and grants no bonus to the
sender or the reader. Kinds are `route`, `price` and `loot`; a route claim must
name a real room and one of its exits, and a price claim must name a known
item. `query` returns claims from the last six hours, and `outcome` records
whether the named source proved honest. Claims and outcome counts persist in
`claims.json` and `trust.json`. Unlike intel, a claim is only a player's
statement; the server does not verify it. See [[Protocol]] for the fields.

## Freight contracts

Any player can move any other player's goods for a fee. The board is open:
there is no level gate, no guild requirement and no reputation score. What
gates a contract is the route. A package bound for somewhere you cannot
survive will simply go unclaimed, which tells you the route is unsafe.

### Posting

```json
{"cmd": "freight", "action": "post", "destination": "salt_docks",
 "fee": 40, "items": ["iron ore", "iron ore"]}
{"cmd": "freight", "action": "post", "destination": "smithy",
 "fee": 30, "items": ["wolf pelt"], "bonus": 20, "bonus_seconds": 600}
{"cmd": "freight", "action": "quote", "destination": "salt_docks"}
```

`post` needs a destination room that is not the room you are standing in, a
fee of at least 1 gold, and one to six item units named the same way the
inventory names them. The fee plus any bonus leaves your purse up front and
sits in escrow; the items leave your pack and sit in the contract. You cannot
hold more than three contracts in play at once.

`quote` answers with the median fee of recently delivered contracts on the
route you are standing in, plus the sample count and the low and high. Zero
samples means nobody has run that route yet and the price is yours to name.

A `bonus` is rush money. It is paid only if the package arrives before
`bonus_seconds` (1800 s when omitted) and it returns to the poster when it
does not, so urgency is a price rather than a separate mechanic.

### Hauling

```json
{"cmd": "freight", "action": "list"}
{"cmd": "freight", "action": "accept", "id": "12"}
{"cmd": "freight", "action": "deliver", "id": "12"}
```

`accept` requires standing in the contract's origin room and paying a
deposit, 25% of the fee, which is held in the contract. `deliver` requires
standing in the destination room; the receiver does not have to be online.
On delivery the hauler receives the fee, the bonus if it beat the clock, and
the deposit back. `claim` is the poster's action: it collects what is owed
on a delivered, expired or lost contract. `cancel` returns everything, and
only works before someone picks the package up.

### Loss and liability

Custody transfers at pickup. Once a hauler accepts, the package is theirs to
carry and the poster's obligation is discharged. The poster can log off,
die, or disband and the contract continues.

If the hauler dies, the package drops in the room they died in, on the same
recovery timer as any other ground item, and anyone can pick it up. The
contract is marked lost and the poster is refunded the fee and the bonus.

The deposit is the hauler's stake. It comes back on delivery and is forfeited
to the poster when a contract is lost or expires undelivered while the goods
are still recoverable. Liability is bounded and settled instantly: there is
no debt, nothing that survives death or logout, and nothing an alt character
can dodge.

### Station consignments

NPC stations trade with each other. Every three minutes a stocked trade room,
the market, salt docks, chandlery, artisan row, smithy or tannery, consigns up
to three units of goods it is already holding to a different station on the
same list, for a fee of 6 gold per unit (8 minimum).

The goods come off the origin's floor stock and go onto the destination's
floor on delivery, so a consignment creates no items and destroys none; only
the fee is minted, and only when the work is done. An expired consignment
returns its goods to the origin floor and costs nobody.

### Sealed packages

What is inside a package is not the hauler's business until they accept it.
`list` and `status` show unit counts only; the item names are visible to the
poster and to the hauler once assigned.

### Reading the board

`list` shows every open contract with its route, fee and unit count, plus
your own contracts in any state. `status <id>` gives one contract's state,
fee, deposit, poster and hauler. The whole board is also in the `freight`
block of `/api/state`.

## Quests

Quests are repeatable objectives from specific NPCs. All live quests share
the same pattern. Accept by the NPC, complete the objective, turn in by the
NPC, and take a `quest` field (`guard_charm` default) to select which one.
Send `{"cmd": "quest", "action": "list"}` any time to see every
quest, its giver and room, and whether you hold it or it is ready to turn
in. New quest givers only need a `QUEST_GIVERS` entry. Quest givers
cannot be attacked by players at all (town protection rejects the attack
pre-damage); GM slay still works for stuck NPCs. (The old -0.5 score
penalty branch still exists in the kill path but is unreachable via
player attacks.)

1. Town Guard's charm quest (`guard_charm`). Accept in Town Square -> craft
   the Ancient Guardian Charm (1x Treant Bark + 1x Troll Hide + 1x Ectoplasm)
   -> turn in for **50 XP, 25 gold, 15 score**. Repeatable. Turn-in (and the
   ready flag) requires the crafted flag *and* the charm in your inventory, the
   same way remedy and tonic gate on their inputs. Dropping or selling the charm
   blocks turn-in instead of consuming what you don't hold.

2. Depth Delver quest (`delver`). Accept (records cleared-floor baseline) ->
   clear `QUEST_DELVER_FLOORS` (default 1) new floors -> turn in for
   **40 XP, 20 gold, 15 score**. Baseline resets, repeats forever.

3. Sister Maren's remedy quest (`remedy`, Healing Spring). Bring 3x Healing
   Herb -> **20 XP, 10 gold, 8 score**. Repeatable.

4. Sister Maren's tonic quest (`tonic`). Brew 1x Fortitude Tonic (Iron Ore +
   Mountain Berry + Mountain Herb) -> **40 XP, 20 gold, 12 score**. Repeatable.

Sister Maren also heals: `{"cmd": "heal"}` restores the character fully, but only
on her tile. `rest` (+5 HP in rest areas) still works as field dressing.

Quest state also appears in `stats` events and persists in `scores.json`.
Tuning constants live in the `quests` block of `src/server_config.json`
(see [[Configuration]]) and are mirrored symbolically in `src/ml/ml_env.py`
(`QUESTS`). The `/api/state`
snapshot exposes a `quests` section (catalog, live counts, lifetime
completions, turn-ins/min).

## Scoring system

Scores persist across restarts in `scores.json`. Points come from killing
NPCs (weighted by difficulty) and discovering rooms, with a wealth-scaled
penalty for death. Income-side tuning ([#334](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/334)): room discovery pays
`DISCOVERY_POINTS` = 2 score + `DISCOVERY_XP` = 2 XP, and every
`world.json` gather node pays score 1. Gather volume no longer dwarfs
death cost the way the old 5/2 rates did.

Death also splits your carried gold: **40% drops as a loose pile where
you fell** (pick it up with `{"cmd": "take", "item": "gold"}`), **10%
vanishes permanently**, you keep the rest. The score penalty scales with
what you lost: a flat 5.0 floor plus 0.1 per gold removed.

> Risk zones ([#157](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/157)). In a room flagged `risk` in `world.json`, death
> additionally scatters the unequipped pack as floor piles (up to
> `DEATH_ITEM_DROP_PCT`% of it, floor value only), and that value joins the
> score penalty. Equipped weapon/armor/offhand are protected (never
> dropped); safe lands keep the gold-only rules above. No item immunity
> anywhere. Protection is positional (safe lands, risk gating), never
> item-based. Every `stats` event carries a `death_preview` object that shows
> the worst case in your current room.

The system resists grinding the same loop forever via two mechanics:
- Variety decay means repeating the same actions multiplies gains down.
- The global difficulty curve shrinks marginal reward as total score grows.

Tuning constants live in `src/server_config.json` (see [[Configuration]]);
`src/server.py` holds code fallbacks.

## Multiplayer mechanics

- Other players in your room add +1 attack (capped at +3) as the ally attack
  bonus.
- Teamwork kill splitting gives damage contributors a boosted point pool on
  kill. Cooperating is strictly better than solo grinding.
- Parties group up (`party_invite` -> `party_accept`) to share one instanced
  dungeon. Kill credit is shared normally; party size expands the ally bonus
  and lets the group clear deep floors together.

## Capacity limits / scaling

The server keeps per-room and per-name indexes (no full `players` scan on
every event) and writes `scores.json` at most once every few seconds, so
a bot swarm / ML farm can grow to hundreds of connections without bogging
down.

- `MAX_TOTAL_CONNECTIONS` (default 1000). New connections beyond this
  are rejected. Env override: `TEXTMMO_MAX_CONNECTIONS`.
- `MAX_PLAYERS_PER_ROOM` (default 12). A move into a full room is
  rejected. Env override: `TEXTMMO_MAX_ROOM_PLAYERS`.
- `SCORES_SAVE_SECONDS` (default 5.0), the score flush interval.
- `SCORE_ENTRY_MAX` (default 2000) / `SCORE_ENTRY_TTL_SECONDS` (default 7
  days). Score entries untouched for the TTL are evicted (never online
  players or entries owed banked gold).
- `COMMISSION_TTL_SECONDS` (default 1 hour). Completed/cancelled
  commissions are pruned. Open bounties hold real escrow and are never
  pruned. Repeated poster+filler pairs earn diminishing rewards
  (1/(1+prior_fills), floor 10%); escrow remainder is sunk to the treasury.
- `DUNGEON_MAX_FLOOR` (default 50). The stairs crumble below this.
- Stale party invitations are dropped on disconnect.

### Resilient background tasks

NPC AI, score persistence, and the dashboard snapshot each run in their
own background task. If any crashes, the engine restarts it after a short
delay rather than letting the world silently degrade.

### Outbound queue

Each player gets a bounded outbound queue (`TEXTMMO_OUTBOUND_QUEUE`,
default 64). When a slow or stuck client falls behind, old messages are
dropped rather than stalling the event loop for everyone else.

## Accounts & identity

Every name can only be used by one connection at a time. Trying to
`login` with a name someone is already using returns an error; open a
fresh connection to switch characters.

Token-protected names are optional. When a name is first used with a
`token`, it is claimed; later attempts without the same token are
rejected. Tokens persist in `scores.json` and survive restarts. To
require tokens for every name, set `TEXTMMO_REQUIRE_TOKEN=1`. A token
never affects gameplay or score. It only stops a different *script*
from taking over someone's name. See [[Protocol]] for the login shapes.
