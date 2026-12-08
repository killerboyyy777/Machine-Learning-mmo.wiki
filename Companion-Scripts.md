# Companion DroneLang

> Lint state: code claims verified at `repo@0fee93a` (v0.48.0, 2026-12-05); re-checked 2026-12-08 at `repo@4f94045` (v0.49.1). Later changes name their commit.

**DroneLang** is a flat IF/ELSE script grammar driving companion behaviour
([#534](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/534)). Scripts are stored per-companion and evaluated on each tick
(one action per tick).

## Grammar

A script is a sequence of rules, each consisting of a predicate guard
and an action. The entire script is evaluated left-to-right; the first
matching rule fires its action for that tick. If no rule matches, the
companion defaults to `assist`.

### Rule format

```
if <predicate> {
  <action>;
}
```

- Predicates return true or false.
- Actions are one of the 8 DroneLang actions.
- Scripts use pure IF (no loops, no variables beyond state).
- The grammar is intentionally stateless between ticks.

### Limits

| Limit | Value |
|-------|-------|
| Max script characters | **2000** |
| Max rules | **32** |
| Max node visits per tick | **200** |

Exceeding any limit causes the tick to abort with an error.

### Predicates (11 total)

| Predicate | Description |
|-----------|-------------|
| `always` | Always true, so it always fires the attached action. |
| `companion_hp_below` | Companion's HP is below a threshold. |
| `owner_hp_below` | Owner's HP is below a threshold. |
| `owner_in_combat` | Owner is in combat. |
| `owner_has_item` | Owner carries a specific item. |
| `sees_hostile` | Companion sees a hostile NPC in room. |
| `has_target` | Companion has a target (NPC or player). |
| `room_is` | Companion is in a specific room. |
| `room_not` | Companion is NOT in a specific room. |
| `exit_exists` | An exit in a given direction exists from the room. |
| `tick_mod` | Fires only on certain tick modulo values (e.g. every 3rd tick). |

### Actions (8 total)

| Action | Description |
|--------|-------------|
| `follow` | Follow the owner. |
| `assist` | Assist the owner's current fight. |
| `attack` | Attacks hostile NPCs only and never targets players. |
| `gather` | Gather from a node in the room. |
| `rest` | Rest in a rest area (heals HP). |
| `say` | Speak a short message in the room. |
| `emote` | Emote in the room. |
| `idle` | Do nothing this tick. |

## Commands

| Command | Effect |
|---------|--------|
| `companion script set <script>` | Set the companion's DroneLang script. |
| `companion script show` | Display the current script. |
| `companion script clear` | Clear the companion's script (default assist). |
| `companion status` | Show companion status including `script_state`. |

- Scripts are limited to **one action per tick**.
- A runtime error is logged once and the companion falls back to default
  `assist` behaviour; the error clears on the next clean tick.
- Scripts **never target players**; attempting to do so defaults to `assist`.

## Worked examples

### Wolf: aggressive guard

```
if (sees_hostile) {
  attack("rat");
}
if (owner_in_combat) {
  assist;
}
```

### Mule: resource gatherer

Each rule takes one predicate with parenthesised arguments; there is no
`&&` operator, and the first matching rule fires.

```
if (room_is("reed_beds")) {
  gather;
}
if (always) {
  follow;
}
```

### Sheep: peaceful healer

```
if (owner_hp_below(50)) {
  rest;
}
if (always) {
  say("baa");
}
```

## State

- `script_state` is `none` (no script), `active` (script attached), or
  `error` (last tick failed; error clears on the next clean tick).
- Read-only surface: `stats.companion.script_state`.
