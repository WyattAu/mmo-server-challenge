# ADR-0001: v2's fan-out is coordinator-published and worker-owned

## Status

ACCEPTED (2026-12-26), on branch `v2-workergroups` off `6a5b09e`.

## Context

The campaign's loss chain (the ledger; the post-mortem) and the recon
prior (docs/adr/0000-recon-prior.md) converge on one diagnosis: the
per-tick fan-out costs us 2-4x per player what the 21k-28k entries pay,
and the difference is the ownership model, not the algorithms. All four
top entries converge on: one mutator (or fully worker-owned state), a
spatially sorted 13-byte record table read as contiguous runs, zero
per-tick allocation, GSO trains, and the game layer off the per-tick
path. Our v1 has the same algorithms (the crecs table, the counting
grid, the zero-copy spans) behind the wrong ownership: Arc-shared state
per viewer, Mutex'd sessions, rayon phases over shared structures.

## Decision

The coordinator + workers model (Lantern Wars' shape, the smallest delta
from our code):

1. **The sim thread stays the single mutator.** It runs the game, writes
   tick T+1's board while the workers send tick T's datagrams.
2. **The board is double-buffered and tick-stamped**: one 13-byte row per
   player per tick (id, x, y, flags; the STATE wire layout), swapped at
   the tick barrier. The workers read a consistent tick lock-free.
3. **The network workers own sockets, sessions, and sends.** Worker s
   owns the clients of sockets s mod W (Subota's mapping; Lantern Wars
   gives each worker 2 of 16). The session state (the reliable outbox,
   the acks, the resend timer) moves into the worker: no Mutex.
4. **The reliable messages are pre-framed per client**, touched only by
   the owning worker; the USE replies go out on arrival in the owner's
   own reliable datagram between ticks (Lantern Wars: the late-USE
   replies dropped to zero).
5. **The visibility reads contiguous runs from the board** (the counting
   grid stays); the runs are copied as bytes; the zero-copy spans remain
   the shipped optimization where the runs are large.
6. **Zero allocation in the tick**: the fixed tables, the per-worker
   buffers, the pools; the grow-only arrays for the population.
7. **The differential gate**: the new fan-out produces byte-identical
   STATE bytes to the v1 packed path on the same population before it
   ships (the winners' discipline; our catalog 449).

## What is deleted

The per-viewer `Arc` clones of the shared blocks; the `Mutex<SessState>`
on every session; the rayon phase fan over shared structures; the
fan-prep allocations (94 ms at 1,000 players measured vs the spans'
3.5 ms); the sender-thread handoff (Lantern Wars tried and dropped
dedicated sender threads; the workers send directly).

## What is kept

The core contract (crates/common: the frames, the bot checks); the
counting grid; the survey/nearby split with the same constants; the
absolute tick clock; the admission governor; the bot (the instrument);
the zero-copy spans (as the board-run copy).

## Consequences

- The fan-out parallelism stops scaling through shared structures: the
  workers scale by client count, the board read is lock-free.
- The expected per-player cost: from ~2.6 us toward the winners' ~1.3 us
  (AGI) and ~1.2 us (Subota's fan-out bench); the M2 gate is tick p95
  <= 10 ms at 10,000 players on a quiet box.
- The v1 packed path remains the fallback branch (`6a5b09e`); v2 ships
  only through the differential gate and the conformance.
- The risk register: the barrier correctness (the swap while a worker
  still reads), the visibility completeness at the worker boundary (the
  board is global, so the runs are complete; only the sends are owned),
  the reliable-lane acks riding the client's socket (the owning worker
  handles them), and the ID allocation staying with the sim.

## The measurement (CAMPAIGN-PROCEDURE P3)

The KPI: us/player/tick per worker per phase (getrusage), printed per
100 ticks. The comparison: interleaved (scripts/abrun.sh) against the
v1 head on the same population, summaries by scripts/abanalyze.py, the
claims only above the measured noise floor. The first external label
lands at M2 (tick p95 <= 10 ms at 10k), not later.
