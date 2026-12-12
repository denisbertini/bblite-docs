# Failure model

One rule governs everything below: **a failed checkpoint is a loud,
scheduler-visible fact — never a silently stale or missing file.** Every
mechanism exists to make violations of that rule impossible, and each is
gated by a test.

## The ladder

```
store hiccup            per-attempt failure           retry budget gone
     │                          │                             │
     ▼                          ▼                             ▼
drain fails         exponential backoff            PERMANENT + LOUD:
(EACCES, EIO,       200 ms → 3.2 s, bounded        "FINAL FAILURE draining …"
 timeout)          by BBLITE_RETRY_LIMIT           file stays staged; every
                    (transient: self-heals)         later commit point keeps
                                                    reporting failure
```

## What each commit point does with a permanent failure

| commit point | behaviour |
|---|---|
| `fsync` / `fdatasync` | returns `-1` with `errno = EIO` — the writer sees it immediately |
| `MPI_Barrier` / `MPI_File_close` / `MPI_Finalize` (`BBLITE_MPI_SYNC=1`) | the run **dies with exit code 70** at the commit point: continuing past a barrier whose bytes did not land would hand peers (or the restart) silently stale data |
| process exit | the job **exits 70** with `FATAL: exiting with checkpoints NOT published — restart from the PREVIOUS checkpoint, NOT from these files` |
| `bblite_commit_all()` | returns `-1` and lets you decide |

Exit code **70** (EX_SOFTWARE) is the point: batch schedulers, workflow
engines and your own `set -e` scripts all see it. A run that cannot
publish its checkpoints must not exit 0.

## Failure scenarios, end to end

| scenario | what happens | who learns |
|---|---|---|
| store briefly unavailable (failover, network blip) | retries absorb it; cadence continues; all checkpoints land | nobody (or `BBLITE_VERBOSE`) |
| store dead until job end | bounded retries, `FINAL FAILURE` per file, exit 70 | scheduler, logs, `perm_failed` in stats |
| store dies mid-write | atomic publish ⇒ final name still points at the previous complete version; tmp litter only | next reader: never sees a partial file |
| node dies mid-job | undrained staging is lost — same as page cache and every burst buffer; restarts use the last published checkpoint | you (the gap is documented, and drain lag is what `BBLITE_STATS` shows you) |
| checkpoint slot reused while store is down and old version unpublished | loud WARNING: previous version discarded (a rotating slot with a dead store cannot keep both) | stderr |
| `fork()`ed child | staging disabled in the child (pure passthrough — drain threads do not exist there) | nothing needed |
| bblite itself misconfigured (`BBLITE=1` with missing store/staging/pattern) | prints one line, disables itself, application runs normally | stderr |

## What "perm_failed" costs you

Nothing silently: the counters in `BBLITE_STATS` carry `perm_failed`,
`drain_failures` (attempts), `watermark_waits`, `capacity_passthroughs`
(checkpoints that skipped a full buffer), `commit_barriers`, and on
the read side `fetches` / `fetch_fallbacks` / `snapshots_evicted` —
failure state is visible to post-run tooling, not just to whoever
scrolls stderr.

## The read side: never fail because of the cache

The write side dies loudly (exit 70) because un-published checkpoints
are a **data-loss** risk. The read side has no such risk — the store
already holds everything — so its doctrine inverts: **every fetch
problem degrades to a direct store read**, counted in `fetch_fallbacks`,
job exits 0. A broken snapshot namespace, a watermark starve-out, a
winner whose process crashed mid-copy: the application sees correct
bytes and, at worst, lost speed. Gated by smoke 19–20 (blocked snapshot
tier and watermark-zero fallback).

## Residual risks (honest list)

- **Staging tier pressure** cannot crash or OOM your job. A new
  checkpoint waits briefly for the background copy to catch up; if the
  buffer stays full, that checkpoint skips the buffer and is written
  directly to the shared filesystem (slower, correct, counted as
  `capacity_passthroughs`). The old behavior — "wait, then let the
  buffer grow anyway" — was withdrawn: on a RAM buffer that path ends
  in ENOSPC mid-write or an OOM kill, which is how RAM-only burst
  buffers die. What remains genuinely risky: a file **already open**
  that grows past the tier hits ENOSPC; the error goes to your code
  unchanged (bblite cannot swallow it without losing the bytes already
  staged) plus one loud warning naming the fixes. On a RAM buffer,
  `BBLITE_STAGE_MAX_BYTES` makes the safe path trigger first.
- The **1 h cap** on the exit barrier converts a hung store into a loud
  timeout warning + failure path, not an eternal hang.
- `mmap`/`splice`/`sendfile` to a staged file's **final path** before the
  drain bypasses everything (unlikely: the final path does not hold the
  live bytes until publish). Instrumented warning planned; until then,
  the cross-node rule already forbids reading it that early.
