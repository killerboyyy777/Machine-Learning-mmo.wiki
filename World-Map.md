# World map (all 43 rooms)

> Lint state: code claims verified at `repo@0fee93a` (v0.48.0, 2026-12-05); re-checked 2026-12-08 at `repo@4f94045` (v0.49.1). Later changes name their commit.

Generated from `src/world.json` at `repo@0fee93a`; the file moved under
`src/` at `repo@b9e3def` (2026-11-28). Purposes hand-checked against NPCs,
shops, loot, and gather nodes. Move with `east`/`west`/`north`/`south`
(or `move {dir}`); `up`/`down`/`enter` appear where listed.

Since `repo@08c5c89` ([#25](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/25), v0.47.0), every room also carries a `region`
label (`Town`, `Forest`, `Highlands`, `Harbor`, `Necropolis`) and an integer
`density`; `world.json` sets `territory.density_radius` to 2. These are labels
only. Territory control did not ship in v0.47.0.

Rooms marked (R) are rest areas (`rest` works there).

## Town & shops

- `town_square` (N/E/S/W, R) is the spawn point. Town Guard (40 HP,
  quest giver: guard_charm + delver). Benches, notice board.
- `market` (N/E/W, R) is home to the wandering merchant (shop: Healing Herb 5g,
  Rusty Sword 15g, Wooden Shield 8g, Arrow 2g). Bunkhouse rest.
- `old_shop` (W) is an abandoned shop. Shop rat (12 HP, hostile),
  Old Shield on the floor. First-kill territory.
- `artisan_row` (N/E/S/W) has workshops. Stray dog (12 HP).
- `tannery` (E) is for curing hides. Wolf pelt on the floor.
- `smithy` (E/S) has a forge trough. Iron ore on the floor, scrap-iron
  gather node.
- `forge` (S/W) is the inner forge. Soot imp (38 HP, hostile).

## Guild hall

- `guild_hall` (N, shelter) is the Adventurers Guild. The Guildmaster
  (40 HP, non-hostile) posts standing bounties for the guild:
  overpopulation culls, spike hunts, and undelved-dungeon contracts
  (see [[Game-Systems]] Standing bounties). Indoor shelter. Wild
  rules do not apply here.

## Wild frontier (wild rooms damage you on entry)

Rooms flagged `wild` add loss and reward pressure: death there drops
more, but wild-only materials (`glacier_core` north, `abyssal_heart`
south) feed the tier-6 recipes `stormforged_aegis` and
`abyssal_warden_draught`. Chain rooms (shelter, 2 exits each) divide
the walk to the frontiers:

- `summit_gatehouse` (S/N, shelter) is the gatehouse on the north climb.
- `howling_tunnel` (S/N, shelter) is the wind-cut tunnel above the col.
- `howling_col` (S/N/E, wild) is a storm col. Tempest roc (95 HP,
  hostile; drops `glacier_core`).
- `glacier_crown` (S, wild) is the ice crown. Glacier wyrm (105 HP,
  hostile; drops `glacier_core`).
- `windcarved_crag` (W, wild) is a carved crag. Crag stalker (85 HP,
  hostile; drops `glacier_core`).
- `tideline_lighthouse` (N/S, shelter) is the lighthouse on the south
  shore walk.
- `sunken_tunnel` (N/S, shelter) is the drowned tunnel below the pools.
- `sunken_reef` (N/S/W, wild) is a sunken reef. Reef reaver (80 HP,
  hostile; drops `abyssal_heart`).
- `drowned_grotto` (N, wild) is a drowned grotto. Abyssal maw (100 HP,
  hostile; drops `abyssal_heart`).
- `saltspray_bluff` (E, wild) is a spray bluff. Dune lurker (75 HP,
  hostile).

## Nature ring

- `forest_edge` (S/N/E) is the treeline. Wolf (18 HP, hostile).
- `deep_forest` (S/E/N) has a dark floor. Treant (60 HP). Charm
  ingredient territory (Treant Bark).
- `pinewood_thicket` (E/N/S) has axe-marked pines. Timber wolf
  (38 HP), resin gather node.
- `frozen_pass` (N/S) is a snowy transit with no residents.
- `lumber_camp` (W) is an abandoned camp. Bandit (42 HP), Oak Longbow
  + 3 arrows on the ground, pine-timber node.
- `storm_summit` (N/S) is the highest peak. Ice wraith (70 HP).
- `highland_trail` (W/E/N) has meadows. Mountain lion (48 HP),
  mountain berries on the ground, mountain-herb node.
- `eagle_roost` (W/up) has cliffs. The `up` exit leads to the sky nest.
- `stone_circle` (S) has humming stones. Stone golem (75 HP),
  mountain berries on the ground.
- `sky_nest` (down) is the aerie above the clouds. Storm eagle (70 HP),
  frost crystal on the ground.
- `mountain_pass` (W/down/E) is a dangerous shortcut. Troll (90 HP).

## Water ring

- `harbor_lane` (N/E/S) is a cobbled lane down to the water.
- `salt_docks` (W/S) has piers. Dock thug (22 HP).
- `chandlery` (S) is a tar-smelling supply shop. Healing herb on
  the shelves.
- `tide_pools` (N/S) has tidal pools. Mud crab (14 HP), healing herb
  on the ground, salt-crystal node.
- `stillwater_lake` (W/E/N) is a glassy lake. Lake serpent (58 HP).
- `reed_beds` (W/N) has muddy channels. Healing herb on the ground,
  reed-fiber node.
- `lake_shrine` (S, R) is a quiet shrine. Rest area, no residents.
- `heron_nest` (S) is a driftwood nest. Giant heron (47 HP),
  heron-feather node.

## Healing & death

- `healing_spring` (W/E, R) is a restorative spring. Sister Maren
  (40 HP: full heal 5g, remedy + tonic quests). Springwater node.
- `graveyard` (N/up/enter/down) has headstones and cold air. Ghost
  (30 HP). The `enter` doorway opens your party's private 50-floor
  dungeon (see [[Game-Systems]] Parties & the dungeon).
- `crypt_hall` (up/E/S) is the hall beneath the graveyard. Cave bat
  (10 HP).
- `burial_chamber` (N/up) is the sealed kings' chamber. Crypt wight
  (51 HP), healing herb among the grave goods.
- `bone_pit` (W/down/up) has shifting bones. Bone construct (61 HP).
- `deep_catacombs` (S/up) is the lowest dark. No residents; a lost
  Rusty Sword lies on the ground.
