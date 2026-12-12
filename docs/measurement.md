# Numbers & sizing

Two questions live on this page: **how fast are things, really?** and
**how do I size my buffer?** One ground rule first: every number below
was measured on a *specific reference machine*, and is labeled as such.
Your cluster will differ — `BBLITE_PROBE=1` measures yours in seconds.

!!! note "Reference numbers, not your numbers"
    The reference speeds come from the companion
    [bbstage](https://denisbertini.github.io/bbstage-docs/) campaign: a
    2026 Lustre system, 8 nodes, 64 ranks, 5 GiB checkpoints. Believe the
    *shape* (what's fast, what's slow, what doesn't scale), measure the
    values on your own machine.

## What the hardware actually does (reference system)

- **Writing into RAM: ~20+ GiB/s.** Absurdly fast. The buffer should be
  RAM-backed whenever it's safely affordable.
- **One plain copy to Lustre: ~0.43 GiB/s — no matter how hard you
  push.** This is a per-stream limit of the filesystem itself, not
  congestion. You don't fix it by pushing harder on one file; you fix it
  by copying **several files at once**. Four streams got ~4× on the
  reference system. This single fact is why bblite copies with several
  threads, not one queue.
- **A local NVMe drive is fast only until its built-in cache fills:
  ~2 GiB/s for the first few gigabytes, then ~0.35 GiB/s** — Lustre
  speed, arriving mid-write at exactly the wrong moment. So a big NVMe
  buffer is safe and good, but it must be paced (bblite does) and
  measured (the probe does), never treated like RAM.
- **A gotcha when you benchmark yourself:** a single-stream direct-I/O
  test (like `dd oflag=direct`) measures a *floor*, ~25× below what
  normal buffered writes get. Size your buffer with normal-write
  numbers, or you'll install a ten-times-too-small buffer.

## Sizing, in two lines

```
buffer size        ≥ 1.5 × (checkpoint bytes per node)
threads × speed × checkpoint_interval  ≥ checkpoint bytes per node
```

Line 1: the buffer holds the current checkpoint plus what's still being
copied out, with slack. Line 2: the background copies must be able to
empty the buffer within one checkpoint interval, or backlog grows every
checkpoint and eventually overflows.

Worked example, reference numbers: 2 GiB checkpoints every 300 s. Four
streams × 0.43 GiB/s = 1.7 GiB/s → 510 GiB shipped per interval ≥ 2 GiB
needed. Comfortable. A single stream would *just* work at 0.43 GiB/s →
129 GiB — fine until one blip eats the margin. Buffer: ≥ 3 GiB.

## And when it's not enough?

Nothing crashes. In order: new checkpoints wait for the copier (brief,
counted as `watermark_waits`) → if the buffer stays full, new
checkpoints skip it and go straight to Lustre (counted as
`capacity_passthroughs`) → your run keeps going at exactly the speed it
had without bblite. **The designed failure of a too-small buffer is a
slow run, never a broken one.** Signals to act on: more threads (only
if the probe says your Lustre still scales with them), bigger buffer, or
checkpoint less often.

## The probe: two minutes, your machine, real numbers

`BBLITE_PROBE=1` (one process per node, at startup) writes one test
stream to your store, then four, and prints:

```
bblite[12345]: probe: 1-stream 412 MiB/s, 4-stream 1580 MiB/s (x3.8
               scaling) -> drain lanes=4
```

Four streams gave 3.8× here — so your Lustre scales, use 4 threads. If a
site's probe showed x1.1, more threads would be pointless and the buffer
needs to be bigger instead. Test files are hidden temp files, deleted
afterwards. This replaces "copy someone's tuning constant" with "measure
your box".

## The stats file: every decision, countable

`BBLITE_STATS=/prefix` writes one JSON per process at exit:

```json
{"pid": 12345, "enabled": 1, "files_staged": 6, "files_published": 6,
 "bytes_published": 402653184, "drain_failures": 0, "perm_failed": 0,
 "watermark_waits": 0, "commit_barriers": 1, "fetches": 1,
 "bytes_fetched": 402653184, "fetch_hits": 5, "fetch_fallbacks": 0,
 "snapshots_evicted": 0, "capacity_passthroughs": 0}
```

| key | plain meaning |
|---|---|
| `files_staged` / `files_published` | how many files entered the buffer / made it to Lustre |
| `bytes_published` | total traffic sent to Lustre (a re-written slot counts again — the gap vs your checkpoint volume is your re-write tax) |
| `drain_failures` / `perm_failed` | copy attempts that failed / files declared unsavable (>0 ⇒ the run exited 70) |
| `watermark_waits` | how often a new checkpoint had to wait for the copier |
| `capacity_passthroughs` | checkpoints that skipped a full buffer and went direct |
| `commit_barriers` | how often a safety point (barrier/exit) did real work |
| `fetches` / `bytes_fetched` / `fetch_hits` | restart files copied locally / bytes / local-cache hits |
| `fetch_fallbacks` | restart reads that went to Lustre because the local copy wasn't possible (speed lost, nothing else) |
| `snapshots_evicted` | old restart snapshots deleted to make room |

## Is my run healthy? (look here first)

| what you see | what it means | what to do |
|---|---|---|
| waits and passthroughs all zero | everything fits; you're in the comfortable regime | nothing |
| `watermark_waits` growing late in the run | copying can't keep up with one interval | more threads (if probe agrees) or longer interval |
| `capacity_passthroughs` > 0 | buffer stayed full; some checkpoints went direct | bigger/faster buffer — remember: slow is the designed outcome, not broken |
| `drain_failures` > 0, `perm_failed` = 0 | the filesystem blipped and retries healed it | compare timestamps with cluster load, then relax |
| `files_published` ≫ `files_staged` | you keep re-writing the same file | rotate checkpoint slots instead of overwriting one |
