# Configuration

Everything is environment — no config files, no cluster cooperation, no
daemons to configure. All values read once at process start.

| Variable | Default | Meaning |
|---|---|---|
| `BBLITE` | `0` | Master switch. `0`/unset = 100 % passthrough. |
| `BBLITE_STORE` | — | Absolute store prefix. Only files under it can be staged. |
| `BBLITE_STAGING_DIR` | — | Node-local staging root (tmpfs recommended). Layout mirrors the store-relative tree. |
| `BBLITE_PATTERN` | — | Space-separated globs matched against the file **basename**. Declares what is a checkpoint. |
| `BBLITE_WATERMARK_PCT` | `80` | Staging-filesystem usage (%) at which *new checkpoint opens* wait for the drain (bounded ~30 s, then proceed with a warning — never deadlocks). |
| `BBLITE_DRAIN_LANES` | `4` | Background drain threads. Per-lane throughput is store-per-stream-bound (~0.4 GiB/s measured on the reference system, see [Measurement](measurement.md)); width is how you scale. |
| `BBLITE_MPI_SYNC` | `0` | Interpose `MPI_Barrier` / `MPI_File_close` / `MPI_Finalize` as commit points ([Semantics](semantics.md)). Adds real drain work at every barrier — opt in deliberately. |
| `BBLITE_LOGMODE` | `0` | Multi-writer shared files via per-writer sparse parts + merge at commit. Single-node complete; multi-node pending. |
| `BBLITE_FETCH` | `0` | Read snapshots: a read-only open of a fetch-pattern store file attaches a node-local snapshot (first reader per node copies it once — O_EXCL election, atomic publish — everyone attaches). Snapshot-time freshness per node; writes/unlinks/renames of the path invalidate the local copy. Any fetch problem falls back to the store, counted — a read never fails because of the cache. Whole-file eager by design (restarts); threshold promotion for partial reads is on the roadmap. |
| `BBLITE_FETCH_PATTERN` | = `BBLITE_PATTERN` | Which store files are snapshot-worthy for reads — declare your restart files, keep probe-then-quit readers out. |
| `BBLITE_RETRY_LIMIT` | `8` | Failed-drain retries per file (exponential backoff 200 ms … 3.2 s). Exhaustion is permanent and loud — [Failure model](failure-model.md). |
| `BBLITE_PROBE` | `0` | One process per node (local rank 0) measures the store's buffered currency at init and grows the drain pool to the observed scaling factor; prints its measurement. |
| `BBLITE_STATS` | — | Prefix for a per-process JSON of the decision counters (`<prefix>.<pid>.json`), written at exit; `bblite_stats_dump()` mid-run. |
| `BBLITE_VERBOSE` | `0` | Log staging/drain decisions to stderr. |

## Sizing the staging tier

The tier must hold the data the drain cannot yet have shipped:

```
S ≥ (1 + h) · C          C = bytes staged between drain completions
drain_capacity · Δt ≥ C  (lane count × per-lane currency ≥ demand)
```

With `BBLITE_PROBE=1` the lane count stops being a guess; the envelope
itself is arithmetic — see [Measurement](measurement.md).

## The public API (optional)

For code that can link the shim (or `dlsym` it):

```c
#include "bblite.h"
int  bblite_commit_all(void);   /* 0 = everything durable, -1 = unsound */
void bblite_stats_dump(void);   /* counters now, not just at exit */
```

Use it where an `fsync` on the right fd is inconvenient (libraries that
close early), or to get an error code instead of relying on exit status.

## Interaction notes

- **Containers / unprivileged jobs**: everything works as an ordinary
  user — `LD_PRELOAD`, tmpfs, POSIX renames. No `CAP_SYS_ADMIN`, no
  kernel modules, no setuid helpers.
- **Path semantics**: absolute or cwd-relative paths are understood;
  true `dirfd`-relative opens (`openat` with a real directory fd) are
  passed through with a warning, since resolving them safely requires
  `readlinkat` tricks that are not worth the risk — declare your
  checkpoints by absolute path (HDF5/ADIOS2/MPI-IO all get there anyway).
- **`O_DIRECT`** on a staged file is accepted and staged buffered (the
  hint targets a cache the staging tier does not use; the drain reads
  back buffered, which is the measured fast currency). This is also what
  keeps ROMIO's direct-I/O MPI-IO path inside bblite instead of silently
  around it.
