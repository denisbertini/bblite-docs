# Numbers, and how to get yours

bblite's rule about numbers: **every speed on this page was measured
somewhere, the machine where it was measured is named, and nobody
presents another site's numbers as yours.**

!!! warning "Reference values, not your values"
    The speeds below were measured during the companion
    [bbstage](https://denisbertini.github.io/bbstage-docs/) campaign on a
    2026 Lustre system (8 nodes, 64 ranks, 5 GiB checkpoints). Treat them
    as the *shape* to expect on a modern Lustre. `BBLITE_PROBE=1`
    measures **your** filesystem in a few seconds; the real speedup
    experiment (repo roadmap) re-establishes everything per site.

## Four measured facts that shaped the design

| fact (reference system) | value | why it matters |
|---|---|---|
| saving into RAM (kernel cache / tmpfs) | ~20+ GiB/s | the local buffer must never be the bottleneck — RAM clears that easily |
| one plain copy stream to Lustre | ~0.43 GiB/s, **regardless of how hard you push** | this is a per-client/per-server limit, not congestion — so you go *wider* (more parallel copies), never *deeper* |
| normal buffered write vs `dd oflag=direct` | ~25× difference | a classic sizing trap: a direct-I/O single-stream test measures a *floor*, not the speed your application actually gets. Size your buffer with buffered numbers |
| an NVMe's cache runs out | 1.4–2.1 GiB/s briefly → ~0.35 GiB/s afterwards (cheap client NVMe, after a few GiB) | why a RAM buffer is the fast option and an NVMe buffer must be paced: a checkpoint landing in the slow zone is *worse* than going straight to Lustre |

## How big does the buffer need to be?

```
copy_capacity × Δt  ≥  C        ship everything you write, between checkpoints
S ≥ (1 + h) · C                 buffer size with headroom h for copy pauses
copy_capacity ≈ threads × per_stream_speed    (until the filesystem says stop)
```

`Δt` = your checkpoint interval, `C` = checkpoint size per node. Then:

- per stream per interval you ship `C / threads` — with 4 streams at the
  reference 0.43 GiB/s that is about 5 GiB per 300 s interval;
- the **watermark** is where degradation becomes visible: at the limit a
  new checkpoint briefly waits for the background copy (counted in
  `watermark_waits`); if the buffer stays full, new checkpoints go
  straight to the shared filesystem (counted in
  `capacity_passthroughs`) — never a failed write, never an OOM, never
  silent loss;
- beyond that limit (filesystem slower than the model): the buffer stays
  full and checkpoints keep bypassing it. Your job runs at the
  no-bblite speed — the speedup disappears, the data does not. That is
  your signal: more streams (if the probe says width still helps), a
  bigger buffer, or checkpoint less often.

## The probe: measure instead of guessing

`BBLITE_PROBE=1` measures once per node at startup:

```
bblite[12345]: probe: 1-stream 412 MiB/s, 4-stream 1580 MiB/s (x3.8
               scaling) -> drain lanes=4
```

It writes one stream to your store (each file finished with a real
`fsync`), then four at once. The ratio tells you how much your
filesystem actually gains from parallelism, and bblite sizes its copy
threads to match. The probe files are hidden temp files, deleted after.
This replaces a guessed tuning constant with a measurement — the same
discipline the bbstage pages use.

## The stats file: every decision, countable

`BBLITE_STATS=/prefix` writes `/prefix.<pid>.json` per process at exit:

```json
{"pid": 12345, "enabled": 1, "files_staged": 6, "files_published": 6,
 "bytes_published": 402653184, "drain_failures": 0, "perm_failed": 0,
 "watermark_waits": 0, "commit_barriers": 1, "fetches": 1,
 "bytes_fetched": 402653184, "fetch_hits": 5, "fetch_fallbacks": 0,
 "snapshots_evicted": 0, "capacity_passthroughs": 0}
```

`bytes_published` counts everything sent to the store (re-writing a slot
counts in full) — it is store *traffic*, not checkpoint *volume*; the
difference tells you what an append-heavy pattern costs you. The real
speedup experiment — checkpoint time distributions with vs without
bblite under injected filesystem contention — runs with
`bench/jitter.sh` plus exactly these counters.

## Your run's health at a glance

| what you see | what it means | what to do |
|---|---|---|
| `watermark_waits` ≈ 0 all run | the sizing has headroom | nothing |
| watermark waits growing late in the run | the copy can't keep up over one interval | more streams (if the probe agrees), or a longer checkpoint interval |
| `capacity_passthroughs` > 0 | buffer stayed full; some checkpoints went straight to the store | bigger or faster buffer, more streams, longer interval — a *slow* run is the designed outcome here, not a broken one |
| `drain_failures` > 0 but `perm_failed` = 0 | the filesystem had blips; retries healed them | compare timestamps with cluster load |
| `files_published` ≫ `files_staged` | lots of re-writing of the same file | rotate checkpoint slots instead of overwriting one |
