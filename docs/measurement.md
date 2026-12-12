# Measurement

bblite's numbers discipline, inherited from the companion
[bbstage](https://denisbertini.github.io/bbstage-docs/) campaign: every
rate on this page is *measured somewhere*, the system where it was
measured is named, and nothing from another site is presented as yours.

!!! warning "Reference values, not site values"
    The currency numbers below come from the bbstage campaign on a 2026
    Lustre deployment (8 nodes, 64 ranks, 5 GiB checkpoints). They are
    the **shape** to expect. `BBLITE_PROBE=1` measures *your* store in
    miniature; the money experiment (see the repo roadmap) re-establishes
    everything per site.

## The four constants that decide the design

| quantity | value (reference system) | why it matters |
|---|---|---|
| Page-cache / tmpfs absorption | ~20+ GiB/s | what "absorb at RAM speed" buys; the staging tier must not become the bottleneck |
| Per-stream buffered drain | ~0.43 GiB/s, invariant to offered load | a client-path/OST limit, not congestion ⇒ **lanes, not depth**: width is the only way past it |
| Buffered vs `dd oflag=direct` qd=1 | ~25× | the classic sizing mistake: O_DIRECT qd=1 measures a *floor*, not the currency your engine gets; size envelopes with buffered numbers |
| NVMe SLC cache cliff | 1.4–2.1 GiB/s burst → ~0.35 GiB/s sustained after a few GiB (DRAM-less client NVMe) | why the RAM tier is primary and NVMe overflow is gated on admission control — a second checkpoint landing on the cliff makes things *worse* than Lustre alone |

## The envelope

```
drain_capacity × Δt  ≥  C          (ship what you write, between commits)
S ≥ (1 + h) · C                    (tier headroom h for drain jitter)
drain_capacity ≈ lanes × per_lane_rate   (until the store says stop)
```

`Δt` is your checkpoint interval; `C` your checkpoint size. Everything
else follows:

- `C / lanes` per lane per `Δt` — with 4 lanes at the reference 0.43
  GiB/s/lane, that is ~5 GiB of headroom per 300 s interval at full
  width;
- the **watermark** is the visible degradation edge: at the edge, new
  checkpoint opens wait (bounded, counted in `watermark_waits`); if
  pressure persists, new checkpoints are written straight to the store
  (counted in `capacity_passthroughs`) — never ENOSPC, never OOM,
  never silent loss;
- past the envelope (store slower than the model), the buffer stays
  full and checkpoints keep bypassing it: the job runs at the
  no-bblite baseline — the speedup disappears, the data does not. That
  is the signal to add lanes (if the probe says width still helps),
  enlarge the buffer, or checkpoint less often.

## Probe: measure, do not tune

`BBLITE_PROBE=1` runs once per node (local rank 0) at init:

```
bblite[12345]: probe: 1-stream 412 MiB/s, 4-stream 1580 MiB/s (x3.8
               scaling) -> drain lanes=4
```

One fsync-terminated buffered stream, then four concurrent: the ratio is
the scaling factor the store actually gives; the pool grows to match.
Probe files are hidden dot-files on the store, unlinked after use. This
replaces the tuning constant with a measurement — the same discipline
bbstage's `bbstage-docs` uses for its engine parameters.

## Stats: every decision, countable

`BBLITE_STATS=/prefix` → `/prefix.<pid>.json` at exit:

```json
{"pid": 12345, "enabled": 1, "files_staged": 6, "files_published": 6,
 "bytes_published": 402653184, "drain_failures": 0, "perm_failed": 0,
 "watermark_waits": 0, "commit_barriers": 1, "fetches": 1,
 "bytes_fetched": 402653184, "fetch_hits": 5, "fetch_fallbacks": 0,
 "snapshots_evicted": 0, "capacity_passthroughs": 0}
```

`bytes_published` counts full-image publishes (a re-publish counts its
full size) — it is store *traffic*, not checkpoint *volume*; the
difference tells you how much churn a shrinking/append-heavy pattern
costs. For the paper-grade experiment (per-checkpoint app-time
distributions under injected contention, arms direct / page-cache /
bblite), the instrument is `bench/jitter.sh` + these stats.

## Reading a run's health at a glance

| symptom | reading | action |
|---|---|---|
| `watermark_waits` ≈ 0 across the run | envelope has headroom | none |
| watermark waits grow late in the run | drain < write rate over the interval | more lanes (if the probe says width still scales) or longer interval |
| `capacity_passthroughs` > 0 | buffer stayed full: some checkpoints bypassed it and went direct to the store | bigger or faster buffer tier, more lanes, longer interval — a slow run is the intended failure, not a broken one |
| `drain_failures` > 0 but `perm_failed` = 0 | transient store events, self-healed | note the timestamps vs co-tenant load |
| `files_published` ≫ `files_staged` | re-publish churn (growing/append patterns) | rotate slots instead of appending |
