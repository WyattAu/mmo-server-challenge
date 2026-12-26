# The recon prior: what the 21k-28k entries actually do

> The CP-1 artifact (CAMPAIGN-PROCEDURE). Written 2026-12-26 from the
> four top submissions' public READMEs and benchmark tables. Every claim
> cites its artifact. This document is v2's design input; the design ADR
> is docs/adr/0001.

## The scoreboard (the PR comments, parsed by tools/benchdb.py)

| Entry | Best score | Language | PR |
|---|---|---|---|
| Subota | 28,000 | Goose -> C | arjaythedev/mmo-server-challenge#18 |
| AGI is here, bro | 27,000 (the ramp reached 28k) | Rust (the Tidepool fork) | #20 |
| FantasyPilotMike | 22,000 | .NET 11 (Akka tried, dropped) | #22 |
| Lantern Wars | 21,000 | (Rust lineage) | #28 |
| Stormfall (ours) | 9,000 (8k-10k across six seeds) | Rust (the Tidepool fork) | #14 |

## The convergent architecture (all four, independently)

1. **One mutator or worker-owned state; no locks in the per-tick path.**
   Lantern Wars: a coordinator thread owns the game state and publishes
   the snapshot; the network workers own their sockets and read it.
   FantasyPilotMike: "a dedicated tick thread is the only mutator"
   (Akka.NET tried and dropped). Subota: each worker owns its sessions,
   players, and buffers outright, sharing no memory. AGI: the reliable
   per-client queues are touched only by the fan-out, so no locks.
2. **The spatially sorted 13-byte record table; the visibility reads
   contiguous runs.** Subota: 32u cells, rows are the STATE wire layout,
   "a run of rows is copied into a datagram as it is". AGI: 25u rows +
   x buckets, "sending straight from the table: the kernel reads records
   from there and only the 30-byte header is copied". Lantern Wars: the
   counting-sort grid, "copying whole runs of records". Ours: the crecs
   table + the counting grid + the spans (the same algorithms, built on
   Arc-shared state).
3. **The two-tier visibility: near every tick, the far on a staggered
   survey.** Subota: 50u every tick, 150u every 4th staggered per
   viewer. AGI: near + "only possible crossings are checked" (the
   enter/leave band around the last survey). Lantern Wars: cell-by-cell
   surveys compared with the last one. Ours: NEAR 50 / AOI 150 / the
   survey 4 (the constants already match).
4. **Zero per-tick allocation.** Subota: no malloc at all. Lantern Wars:
   "snapshots are pooled and refilled". Ours: the pools exist but the
   fan prep allocates and clones Arcs per viewer.
5. **GSO trains.** Subota: one sendmmsg entry per 40-segment 1395-byte
   train. AGI: 46-segment direct packing. Ours: MAX_SEGS 40 (present).
6. **The game layer off the per-tick path.** Subota: the client
   integrates the dose itself; AGI: "game features ride on replies to
   player actions"; Lantern Wars: the game layer stays off the path.
   Ours: the depth systems measured at zero tick cost (the same call).
7. **Crowd-shaping maps.** Subota: 16 plots 3,000u apart so migrations
   walk in parallel lanes (the migration peak halved: 78-92k -> 44-53k
   KB/s). Lantern Wars: nine plots with clear roads "because obstacles
   beside a moving crowd make it zigzag, and that costs bandwidth".
   Ours: the archipelago (the same instinct, measured less).

## The measured per-player costs

- Ours: the 9k hold at 45,683 B/player/s = ~176 records/tick; the tick
  p95 26ms at 10k on the ramp = ~2.6 us/player/tick.
- Subota: the bench_vis at 26k standing = 4.02 ms per worker
  (select+copy, AVX2) for ~3,250 players = ~1.2 us/player/tick in the
  fan-out; the label holds 28,000.
- AGI: the 23,000 hold at tick p95 30 ms = ~1.3 us/player/tick; with
  fan-out v3 the ramp reached 28,000.
- The gap to close: 2-4x per player, from the ownership and the
  allocation, not from the algorithms (all four entries' algorithms are
  the same family ours is in).

## Their caveats (the honesty worth copying)

- Subota: "the load generator was short of CPU in all of these runs" —
  the generator's saturation is part of the data.
- AGI: the profiles show the fan-out "bound by memory stalls rather than
  arithmetic" — the diagnosis that redirects optimization from SIMD to
  ownership.
- AGI cites Hell Casino (PR #3) for the techniques they adopted: the
  recon culture, practiced.
- Lantern Wars: "we also tried and dropped dedicated sender threads,
  work stealing" — the negative results published.

## The implications for v2 (the design ADR carries the decision)

1. Keep the sim as one mutator; publish the board double-buffered.
2. The network workers own their sockets, sessions, and sends: no Arc,
   no Mutex, no allocation in the fan-out.
3. The pre-framed reliable messages per client; the USE replies on
   arrival by the owning worker.
4. The board runs are the spans we already proved; the copy is the only
   cost left.
5. The differential tests: the new fan-out must produce byte-identical
   STATE bytes to the v1 packed path on the same population before it
   ships (the winners' discipline).
