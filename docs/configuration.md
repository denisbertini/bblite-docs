# Settings

Everything is environment variables — no config files, no daemons,
nothing for the admins. Read once when your process starts.

## The five you need

| Variable | Meaning |
|---|---|
| `BBLITE=1` | The switch. Without it, nothing happens, ever. |
| `BBLITE_STORE=/lustre/.../runs` | The shared folder your checkpoints normally live in. Only files under it are ever touched. |
| `BBLITE_STAGING_DIR=/tmp/bblite` | The buffer: a folder on the **node's own** hardware. The node's local disk (often `/tmp` — check with `df`) is the safe default. RAM (`/dev/shm`) is faster but counts against your job's memory limit — pair it with `BBLITE_STAGE_MAX_BYTES`. |
| `BBLITE_PATTERN='chkpt* dump_*'` | Wildcards naming your checkpoint files. Everything that doesn't match is untouched — this is your safety net against catching config files or logs. |
| `BBLITE_MPI_SYNC=1` | Turn your existing MPI barrier / file-close into a real safety point ([what that means](semantics.md)). Each barrier then does real copying work — turn it on on purpose. |

## Sizing and safety valves

| Variable | Default | Meaning |
|---|---|---|
| `BBLITE_WATERMARK_PCT` | `80` | How full the buffer may get (percent) before a new checkpoint briefly waits for the background copies (max ~30 s). If it stays full, new checkpoints go **straight to the shared filesystem** instead — slower, safe, counted. "Full" watches the worst of: buffer-disk usage, your job's memory limit (RAM buffer case), and the budget below. |
| `BBLITE_STAGE_MAX_BYTES` | `0` | A hard byte budget for the buffer. Set it whenever the buffer lives in RAM — going over your job's memory doesn't slow the job, it gets it killed, and this number makes bblite back off *before* that. `0` = bblite watches the disk and your job's memory limit itself. |
| `BBLITE_DRAIN_LANES` | `4` | How many files the background copier handles at once. `BBLITE_PROBE=1` sets this from a measurement instead of a guess. |
| `BBLITE_RETRY_LIMIT` | `8` | How hard to try when a copy fails (pauses grow 0.2 s → 3.2 s). Exhausted = permanent, loud failure ([when things go wrong](failure-model.md)). |

## Features off by default

| Variable | Default | Meaning |
|---|---|---|
| `BBLITE_LOGMODE` | `0` | Many ranks writing **one file** (each a different part): per-rank pieces merged at the safety moment. Works on one node; across nodes still in progress. |
| `BBLITE_FETCH` | `0` | Restart speed-up: first reader per node copies the file into the buffer once, everyone reads locally; any problem just reads from Lustre instead ([details](semantics.md#reading-restart-files-faster-bblite_fetch1)). |
| `BBLITE_FETCH_PATTERN` | = `BBLITE_PATTERN` | Which files are worth copying for reads — list your restart files; keep quick peek-at-a-hdf5-header jobs out. |

## See-what's-happening tools

| Variable | Default | Meaning |
|---|---|---|
| `BBLITE_VERBOSE` | `0` | Print every staging decision to stderr. Use it once per site to see what's happening (and what the launcher forgot to pass). |
| `BBLITE_STATS=/path/prefix` | — | Write one JSON of counters per process at exit. [What the numbers mean](measurement.md#the-stats-file-every-decision-countable). |
| `BBLITE_PROBE` | `0` | Measure *your* shared filesystem at startup (1 stream vs 4) and size the copier accordingly. Prints the measurement. |

## Fine print (rare cases)

- **Containers / no privileges**: everything works as an ordinary user —
  no kernel modules, no admin helpers, no special mounts. This is the
  whole premise of the tool.
- **Odd path styles**: normal paths (absolute or relative to your folder)
  are understood. Opens relative to an open *directory handle* (very
  rare) are passed through with a warning rather than guessed at — write
  checkpoints with normal paths, which HDF5/ADIOS2/MPI-IO all do.
- **`O_DIRECT`** (telling the OS "skip the cache"): accepted and handled
  the normal buffered way inside the buffer — the hint is about a cache
  the buffer doesn't use, and reading back buffered is the measured fast
  way. This is also what keeps ROMIO's direct-I/O path inside bblite
  instead of silently around it.

## The C API (only if your code can call it)

```c
#include "bblite.h"
int  bblite_commit_all(void);   /* 0 = everything saved, -1 = not saved */
void bblite_stats_dump(void);   /* write the counters now, not just at exit */
```

For codes that want an explicit safety moment (libraries that close
files early where an `fsync` is awkward) or an error code instead of a
process exit status. `LD_PRELOAD` users never need this.
