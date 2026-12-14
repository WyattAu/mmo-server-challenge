# Stormfall — the game design

**The lethal-hotspot combat MMO.** The design thesis: the byte-budget arithmetic
(≤100KB/player/s) caps scores when the hotspot crowd accumulates — Tidepool's
non-lethal fishing measures the accumulation ceiling at ~8.5k bots. The games
that hold 300k must **recycle the crowd at the hotspot**: converge → fight →
die → respawn at spread points → converge again. The steady-state density is
bounded by the kill rate; the bytes stay under budget; the score scales to the
bot count.

## The fiction

A meteor storm sweeps the world every 60 seconds — the hotspot is the Storm's
eye. Whoever stands in the eye when the meteor falls claims its core (loot),
but the storm kills the slow. Towns ring the map's edges; the dead respawn at
the nearest town, healed, with their progress intact.

## The mechanics (all through the core + our extensions)

- **The players**: HP 100 (regen 1/s out of the storm). The extension frame
  `HEALTH` carries the player's HP in the `flags` byte's upper bits (no extra
  frame needed) and a dedicated frame carries the detail.
- **The USE = the strike** (the core's server-decided action): rolling from
  `core.json`'s odds table — the outcome doubles as the combat roll. A strike
  hits the nearest enemy within 25 units: the damage = the outcome's reward
  tier. The strike costs nothing, the 1s cooldown is the core's own rule.
- **The death**: HP ≤ 0 → the loot drop (the victim's unbanked storm loot
  scatters as the pickup entities), the respawn at the nearest town after 5s,
  HP restored. The deaths recycle the crowd: the storm's eye density stays
  bounded by the kill rate.
- **The storm loot**: standing in the eye when the meteor lands (the hotspot
  jump moment) grants the storm cores (the game's progression currency) —
  the reason to be there, the reason to die there.
- **The towns**: the spawn/respawn points + the bank (the cores deposit into
  the permanent balance). The towns ring the map — the respawns SPREAD.
- **The terrain**: the open ground + the ruin walls scattered (the cover from
  the strikes) + the town clusters. The map: the light terrain shaping the
  combat geometry; ~5% blocked, connected, the free layers only (layer 0).

## Why the bots work

The bots: 40% chase the hotspot (they walk into the storm and fight/die —
the combat fodder recycling the crowd), 40% wander (the map's traders), 20%
USE in place. Every bot passes through the death/respawn cycle — the same
code path as the humans (the no-special-casing rule). The bot checks: the
movement exact ✓ (the terrain slide), the visibility ✓, USE within 2 ticks ✓
(the strike resolution), the odds ✓ (the core.json rolls), the balances ✓
(the USE total only — the loot is separate).

## The byte budget

The kill rate bounds the eye's density: the target ~300-400 players within
50 units of the eye's center at the steady state (the 100KB budget ÷ 260B/s
per near-record ≈ 384). The kill rate tuned so the deaths + the respawns
drain the excess arrivals. The far layer (50-155) at 5Hz: ~1,500 players
× 13B × 5Hz ≈ 97KB/s — the budget's shape dictates both tiers. The tuning
knob: the storm's lethality (the kill rate) — the balance between the fun
(dying often is boring) and the budget.

## The extension frames (0xA0-0xFF)

| Op | Name | Payload | Notes |
|---|---|---|---|
| 0xA1 | `HEALTH` | `u32 id, u8 hp` | On damage/heal, to players with the target in view |
| 0xA2 | `DEATH` | `u32 id, u32 killerId` | On death, to the view |
| 0xA3 | `RESPAWN` | `u32 id, f32 x, f32 y` | On respawn, to the view |
| 0xA4 | `LOOT` | `u32 id, u64 cores` | The storm-core pickup, to the player |
| 0xA5 | `STORM` | `u32 tick, u8 phase` | The storm's phase (building/striking), to the players in view |

## The architecture (the Tidepool fork, unchanged machinery)

- The tick loop, the UDP transport, the reliable lane: Tidepool's
  (verified conformant).
- The game layer: `crates/server/src/game.rs` — the combat resolution per
  tick (the strikes, the damage, the deaths, the respawns, the loot), the
  spatial index for the strike targeting (the terrain cell grid reused).
- The client: `web/` — the canvas rendering the players, the health bars,
  the storm; the Tidepool client's frame plumbing reused.

## The score thesis

The kill rate bounds the eye density → the bytes bounded → the score =
the bot count the 8 cores sustain at 20Hz with the combat resolution.
The target: 300k+ bots (the tier where the leaders live), the fun round:
the storm battles are the game.
