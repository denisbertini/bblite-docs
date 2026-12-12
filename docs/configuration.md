# Configuration

Everything is environment variables — no config files, no cluster
cooperation, nothing to install. All values are read once when the
process starts.

| Variable | Default | Meaning |
|---|---|---|
| `BBLITE` | `0` | Master switch. Unset or `0` = every file operation passes straight through. |
| `BBLITE_STORE` | — | The shared-folder (e.g. Lustre path) your checkpoints normally live in. Only files under it are ever handled. |
| `BBLITE_STAGING_DIR` | — | The buffer folder, on the compute node's **own** storage — not the network. Use the node's local disk (often `/tmp`; check with `df`). `/dev/shm` (RAM) works and is faster, but RAM counts against your job's memory limit — see `BBLITE_STAGE_MAX_BYTES`. Inside the buffer, the store's folder structure is mirrored. |
| `BBLITE_PATTERN` | — | Space-separated filename patterns (wildcards). This is your declaration of what counts as a checkpoint. |
| `BBLITE_WATERMARK_PCT` | `80` | How full the buffer may get (percent) before a *new* checkpoint briefly waits for the background copy to catch up (at most ~30 s). "Full" means the worst of three readings: buffer-disk usage, your job's memory limit (when the buffer is RAM), and the budget below. If it stays full, new checkpoints skip the buffer and are written **straight to the shared filesystem** — the plain slow path, counted in the stats. bblite never OOM-kills your job. |
| `BBLITE_STAGE_MAX_BYTES` | `0` | A hard size budget for the buffer, in bytes. When set, this number alone decides fullness. `0` (default) = bblite decides: buffer-disk usage, plus the job's memory limit when the buffer sits in RAM. |
| `BBLITE_DRAIN_LANES` | `4` | Background copy threads. Each thread is limited by what one stream to your filesystem does (~0.4 GiB/s on the reference system, see [Measurement](measurement.md)); more threads is how you go faster. |
| `BBLITE_MPI_SYNC` | `0` | Let `MPI_Barrier` / `MPI_File_close` / `MPI_Finalize` act as safety points ([Semantics](semantics.md)). Each barrier then does real copy work — turn it on on purpose. |
| `BBLITE_LOGMODE` | `0` | Many ranks writing ONE file: each writes its own piece, pieces merge at the safety point. Complete on one node; across nodes still pending. |
| `BBLITE_FETCH` | `0` | Restart speed-up: when a program opens a listed file for reading only, the first reader on each node copies it once from the shared filesystem into the buffer (chosen by an exclusive-marker election, renamed into place so partial copies are invisible), and everyone reads the local copy. The copy reflects the file as of fetch time, per node; writing/deleting/renaming the path drops the local copy. Any problem falls back to reading the shared filesystem, counted — a read never fails because of the cache. Whole-file on purpose (restarts); partial fetching is on the roadmap. |
| `BBLITE_FETCH_PATTERN` | = `BBLITE_PATTERN` | Which files are worth copying for reads — list your restart files, keep quick peek-and-exit readers out. |
| `BBLITE_RETRY_LIMIT` | `8` | How many times a failed copy retries per file (pauses grow 200 ms … 3.2 s). Running out is permanent and loud — [Failure model](failure-model.md). |
| `BBLITE_PROBE` | `0` | One process per node measures how fast YOUR shared filesystem copies (1 stream, then 4) and sets the thread count to match; prints its measurement. |
| `BBLITE_STATS` | — | Prefix for a per-process JSON file of counters (`<prefix>.<pid>.json`), written at exit; `bblite_stats_dump()` writes one mid-run. |
| `BBLITE_VERBOSE` | `0` | Print staging/copy decisions to stderr. |

## How big should the buffer be?

It must hold what the background copies haven't shipped yet:

```
S ≥ (1 + h) · C          C = bytes written between copy completions
copy_speed × Δt ≥ C      (threads × per-stream speed ≥ what you write)
```

`BBLITE_PROBE=1` measures your filesystem's real per-stream speed and
scaling, so the arithmetic uses measurements, not guesses — see
[Measurement](measurement.md).

One warning for RAM buffers (`/dev/shm`): the kernel charges every
buffer byte to *your job's* memory limit, and going over it doesn't slow
the job down gently — the OOM killer deletes the job. That is why bblite
reads your job's actual memory limit and treats it as fullness too, and
why setting `BBLITE_STAGE_MAX_BYTES` explicitly is cheap insurance. If
the node has spare local-disk space, that is the safer home for the
buffer — and the recommended one.

## The C API (optional)

For code that can link against the shim (or `dlsym` it):

```c
#include "bblite.h"
int  bblite_commit_all(void);   /* 0 = everything saved, -1 = not saved */
void bblite_stats_dump(void);   /* write the counters now, not just at exit */
```

Use it where calling `fsync` on the right file is awkward (libraries
that close early), or when you want an error code instead of relying on
the exit status.

## Fine print

- **Containers / unprivileged jobs**: everything works as an ordinary
  user — `LD_PRELOAD`, temp files, renames. No `CAP_SYS_ADMIN`, no
  kernel modules, no setuid helpers.
- **Paths**: absolute and working-directory-relative paths are
  understood. Opens relative to an open *directory handle* (rare;
  `openat` with a real fd) are passed through with a warning — resolving
  those safely isn't worth the risk; write your checkpoints with normal
  paths (HDF5/ADIOS2/MPI-IO all do anyway).
- **`O_DIRECT`** on a buffered file is accepted and saved the normal
  buffered way (direct I/O is a hint about a cache the buffer doesn't
  use; reading it back buffered is the measured fast way). This is also
  what keeps ROMIO's direct-I/O path inside bblite instead of silently
  around it.
