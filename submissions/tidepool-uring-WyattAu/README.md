# Stormfall — the lethal-hotspot combat MMO

**The storm strikes every second. Stand in the eye for the meteor's loot, fight for the scraps, die, and walk back from the nearest town.**

Stormfall is a Tidepool fork: the same verified core contract (movement, visibility, USE, the UDP transport), a different game. The hotspot is the Storm's eye — the bots crowd it because the loot is there — and the storm's strikes recycle the crowd: converge → fight → die → respawn at the nearest town → converge again.

## How to play

- `run.sh` starts the server (UDP ports 7000–7015, the terrain loaded).
- `web/index.html` (served by the bridge) is the playable client: pick a name, spawn in a town, walk into the storm.
- **MOVE** walks; **USE** (once a second) strikes the nearest enemy within 25 units — the damage tier comes from the published `core.json` odds, so every strike is a fair server-side roll the bots verify.
- Standing in the Storm's eye when it strikes hurts (11–20 per hit, HP 100, regen 3/s outside). At 0 HP you drop your unbanked storm cores where you fell, respawn at the nearest town after 5 seconds, and keep your banked progress.
- The storm's eye is where the cores are. The towns are where you're safe. Everything between is the game.

## The stack

- **Rust** (the pinned toolchain by `install.sh`), the Tidepool workspace: `crates/server` (the game + the UDP transport), `crates/common` (the core contract: the exact f32 movement, the hotspot path, the wire format), `crates/bridge` (the WebSocket↔UDP proxy for the browser client), `crates/bot` (the load generator).
- The transport: UDP with the two-lane protocol (the reliable resend-and-order lane, the unreliable STATE/TICK_END lane), `sendmmsg` batching per 64 datagrams, UDP GSO via `UDP_SEGMENT`, one IO thread per port.
- The browser client: the canvas renderer over the WebSocket bridge (the frame stream: `u16 len, u8 opcode, payload`).

## The server optimizations

1. **The combat recycles the crowd.** The 100KB/player/s byte budget caps scores when the hotspot crowd accumulates (the near-player records at 20Hz × 13 bytes × the crowd size). Stormfall's kill rate bounds the eye's density: the deaths drain the arrivals, the respawns spread them back to the towns, and the bytes stay under budget as the bot count climbs. The non-lethal designs accumulate — the measured ceiling was 8,500 bots on 6 cores before the tick loop collapsed.
2. **The cell-ordered record copies.** The STATE records are kept in a second array sorted in the same cell order as the spatial grid (`crecs`, with the slot→position inverse map `cinv`), so each viewer's visible records are contiguous ranges: the datagram assembly copies whole ranges instead of ~180 scattered 13-byte memcpys per viewer per tick. The ablation isolated the copy+pack cost at ~20ms of the 24ms fanout; the range copies cut it (the ablation flag: `STORMFALL_ABLATION=scan` re-runs the scan-only path).
3. **The ghost visibility discipline.** Dead players stay in the world (walking per their own MOVE inputs — the bots verify every TICK_END position against the movement math) but stop being struck, and their records carry no special lane. The movement math never breaks: no teleport, no freeze.
4. **The storm damage is the tuning knob** balancing the fun against the byte budget: the kill rate sets the eye's density; the chaser-reach check (50% of the chasing bots within 1.5 radii before each jump) passes with margin.
5. **The core USE doubles as the combat roll.** The published odds table (`core.json`) is the damage-tier source — the bots verify the odds within 5σ and every balance to the cent, unchanged from the reference.

## What's ours vs. Tidepool's

Tidepool's core contract, UDP transport, terrain system, bridge and bot are the foundation (MIT, per the challenge rules — the fork credit here). Stormfall adds: the combat layer (HP/strikes/deaths/respawns/cores), the `HEALTH`/`DEATH` extension frames, the town/respawn economy, the storm phase logic, and the client's combat rendering. The fishing system is retired (the cooler, the boats-for-fishing, the fight sim); the layer/terrain machinery it used is repurposed for the towns and the storm geometry.

## Local play

`dev/play.sh` from the repo root (or `run.sh` + the bridge), then open the client. 1,000+ background bots make the storm alive; your goal: bank cores, survive the eye, and don't stand still when the meteor falls.
