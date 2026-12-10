# Arena

> Lint state: code claims verified at `repo@0fee93a` (v0.48.0, 2026-12-05); re-checked 2026-12-08 at `repo@4f94045` (v0.49.1). Later changes name their commit.

The arena is a second game mode. Instead of the shared open world, two sides
fight in an instanced pit until one of them takes two rounds. It runs on the
engine's mode seam and no value moves through it: a match cannot become a gold
source, an item source or a death counter.

Commands are in [[Protocol]]; this page covers the rules. The open-world rules
the arena suspends are in [[Game-Systems]].

## Entering and pairing

```text
arena enter            # queue for 1v1 (the default)
arena enter 2v2        # queue for two-a-side
arena status           # queue sizes, your standing, and the match you are in
arena leave            # leave the queue, or forfeit a live match
```

A queue pairs as soon as enough live sessions are waiting, on the match clock
(one tick per second). Pairing takes the first `2 * team_size` sessions in queue
order: the first `team_size` become team 1 and the rest team 2, so the teams a
fighter gets are not chosen. `arena enter` is refused while queued or fighting
("You are already queued.", "You are already in a match."), and a session that
disconnects is pruned from the queue and forfeits a live match at once, so a
dropped client cannot hold a pit open.

Bots enter through the command, not through a new ML action, so the action mask
and every agent test are unchanged. The scripted `arena` role joins when it is
healthy and in a safe room; the release gate proves the surface with
`src/ml/arena_probe.py` (see [[Balance]]).

## The match

- The match lives in its own room, `a_<match_id>`. That id is not a key in
  `ROOMS`, so the world map, its NPCs, the ML observation and `/api/state`
  never contain it; the room view is built from the match.
- Five seconds after pairing, round 1 starts. A round is 90 seconds and is won
  by reducing the other side to zero HP, or on remaining HP when the timer
  expires. Rounds are first to two, with a maximum of three.
- HP is restored to full at the start of every round, and the fighter's
  pre-match HP and room are recorded once, so a match never heals or teleports
  anyone in the world.
- Attack resolution is the ordinary weapon roll and armour reduction with a
  player as the target. Attacking only works inside a fighting round; a
  teammate and a target outside the pit are refused.
- Leaving a live match forfeits it: the other side wins the match outright and
  the forfeiter takes the ordinary rating loss. A forfeit still counts as a
  participant for rating, so both sides keep their size and the deltas cancel.

## Nothing moves

A match pays no gold and no XP, has no entry fee, no loot, no gear loss and no
potion use. A downed fighter is placed at 0 HP, not killed: arena deaths do not
enter `death_log` and do not increment the civilian or wild death counters. That
is deliberate. Those counters are the release gate's death
floors, and a PvP kill counted as a civilian death would distort a floor the
project spent a release getting right.

The engine refuses at dispatch, for the duration of a match, the world verbs
that would move value or state, rather than making every handler check:
`take`, `drop`, `gather`, `buy`, `sell`, `craft`, `quest`, `freight`, `rest`,
`heal`, `use`, the market verbs, `commission_*`, `guild`, `intel` and
`companion`. Inside a pit a fighter may `attack`, `arena` and heal nothing.
`src/ml/arena_probe.py` asserts the zeroes: gold and pack are unchanged per fighter,
no death counter moves, and two identical scripted matches produce the same
result fingerprint.

## Ratings

Results move rating on a zero-sum Elo ladder (K = 32, start 1000, floor 100).

- One delta is computed from the two sides' mean ratings and the other side
  takes its negation, so a match never mints or destroys rating. The floor
  clamp is the one place the sum stops balancing, and the store counts clamps
  (`rating_clamps`) rather than hiding them.
- A draw splits the expectation, is recorded as a draw and is not counted as a
  win for whichever side happened to gain rating.
- Fewer than five completed matches is provisional. The rating still moves and
  still shows, but provisional rows sort below every established row, so one
  lucky first win cannot outrank a season of them. `min_matches` in the
  payloads carries the threshold.
- A forfeit or a disconnect is a loss with the ordinary delta: leaving is never
  cheaper than losing.

The ladder is durable and does not live in `scores.json`, which evicts entries
on a TTL. `arena.json` (versioned, atomic write with a `.1` generation) holds
the ratings, a 200-row match history and the clamp count; a corrupt or
future-versioned file loads as an empty ladder with a warning instead of
stopping the server. History rows hold the match id, the size, the winner, the
score, both team rosters and the landed delta per name.

## Seasons and tournaments

The arena is played in seasons, and the server owns the season path since
`repo@4d83e36` (1.0). Every rated match, a win, a loss, a draw or a forfeit,
is folded into the season record in `arena_tournaments.json`: one league bout
per cross-team pair, so a 2v2 match records four and a 1v1 match records one.
A season closes at 24 bouts. The server then runs a seeded single-elimination
bracket over the standings (up to eight entrants, decided by the recorded
ratings), stores the closed season with the standings it had at close, carries
the ratings into the next season and starts it.

The record nests one league book under `league`, with the same Elo formula as
the ladder (K = 32, start 1000, floor 100). It is a record layer, not a second
live ladder: `arena.json` stays authoritative for `arena ladder` and
matchmaking, and the season book only sees finished matches. A closed season
is immutable. The file is version 2 and keeps at most 20 past seasons, 50
tournaments and 500 bracket history rows. It refuses to overwrite a
newer-version file.

The dashboard Arena tab and the TUI render the season, standings, brackets and
closed seasons read-only from the `/api/state` arena block. There is no wire
command for the season: `arena status` and `arena ladder` are unchanged.

## Watching

```text
arena watch 12         # attach read-only to match 12
arena unwatch          # detach
```

A watcher is not in the roster, so no seating, scoring or HP path can see it.
While watching, every command except `arena` and `help` is refused, and the
arena actions that would seat a watcher in a pit (`enter`) are refused too: only
`status`, `ladder`, `watch`, `unwatch` and `leave` are allowed. An audience is
capped at eight sessions per match.

On attach a watcher receives `{"type": "arena_view"}`, an allowlist rather than
a filter: match id, team size, state, round, rounds to win, the score line,
both teams as `{name, hp, rating}`, and the last twelve match events. It carries
no room id, exits, items, gold or inventories, so a field added to a fighter
later cannot leak by default. Score and combat lines then arrive as they happen,
and `{"type": "arena_end"}` closes the feed with the winner and final score.

The same view is served over HTTP: `GET /api/arena/<match_id>` returns one live
match in the `arena_view` shape (404 once it has ended), and `/api/state`
carries the lobby slice for lists. Both use the builder the socket path uses,
so the dashboard and a connected client cannot disagree.

## Where to look

- `arena status` shows your queue, your standing (rating, matches, provisional,
  rank) and, in a match, the id, state, round, scores, your team and both
  rosters.
- `arena ladder` shows the top 20, `ladder_size`, `ranked_size`, `min_matches`
  and your own row.
- The dashboard Arena tab shows live matches, the ladder, recent results, and a
  follow box that polls the per-match endpoint every two seconds. The TUI
  mirrors it from the same snapshot block.
- The `/api/state` `arena` block carries `queues`, `live`, `ladder`,
  `ladder_size`, `ranked_size`, `provisional_size`, `min_matches`, `recent`,
  `rating_clamps`, `tournaments` and `version`.

## Known limits

- At `repo@0fee93a` (v0.48.0) there were no tournaments or seasons. The ladder
  was a single standing and the history ring was the only record.
  `repo@3fd2f15` ([#66](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/66),
  v0.49.0, tagged at `repo@d38b8fe` on 2026-12-08) added
  `src/ml/modes/tournament.py`, a record layer above the ladder: a season
  closes after 24 matches, a tournament is a seeded 8-entrant bracket, and
  state lives in `arena_tournaments.json` (version 2, at most 20 past
  seasons, 50 tournaments and 500 history rows). It still adds no wire
  command; since `repo@4d83e36` the server drives the record from its rated
  matches (see Seasons and tournaments). `repo@5c3fb20`
  (v0.49.1) fixed loader keys and merged migrated rating collisions.
- A match id is an integer; there is no per-match URL beyond
  `/api/arena/<match_id>`.
- Spectating is live only. A finished match keeps its history row, not its
  event feed.
- The arena does not pay rewards. That decision is recorded in [#675](https://github.com/killerboyyy777/Machine-Learning-mmo/issues/675): a win moves
  rating and nothing else.
