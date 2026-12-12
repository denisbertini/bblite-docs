# MPI & batch jobs

How bblite behaves in the real batch world: `srun`/`mpirun`, containers,
and the two MPI file-I/O implementations.

## Getting the settings to every rank (the #1 setup mistake)

`LD_PRELOAD` and the `BBLITE_*` variables must reach **every rank**, not
just the login node. The standard one-liner per system:

=== "Slurm"

    ```bash
    #SBATCH --export=ALL,BBLITE=1,BBLITE_STORE=...,BBLITE_STAGING_DIR=...,BBLITE_PATTERN=...
    srun ./solver          # inherits by default
    ```

=== "Open MPI"

    ```bash
    mpirun -x BBLITE -x BBLITE_STORE -x BBLITE_STAGING_DIR \
           -x BBLITE_PATTERN -x LD_PRELOAD  ./solver
    ```

=== "MPICH / Intel MPI"

    ```bash
    # environment is inherited; pin the critical one if your site scrubs it
    mpirun -genv LD_PRELOAD /abs/libbblite.so ./solver
    ```

**Check once per site**, with `BBLITE_VERBOSE=1`: every rank prints its
settings at startup. A rank printing `disabled` is a rank the launcher
stripped — you'll see exactly which variable got dropped.

Also note: the preload path must be **absolute** (`/abs/path/...`, not
`./...`) — remote ranks resolve relative paths against their own
directories.

## The barrier you already have, now with guarantees

Checkpoint codes always do: write → `MPI_Barrier` → "restart is
possible from here". With `BBLITE_MPI_SYNC=1` that sentence becomes
true:

| call | guarantee when it returns |
|---|---|
| `MPI_File_close` | this rank's bytes are on the shared filesystem |
| `MPI_Barrier` | **everyone's** bytes are on the shared filesystem |
| `MPI_Finalize` (and process exit) | everything saved, period |

What it costs: the barrier internally waits for the slowest rank's
background copies — roughly one checkpoint's copy time, once per
checkpoint. The same bytes a direct write costs you, minus the stalls.
If only a few ranks write (aggregator-style codes), it's nearly free.

## Shared checkpoint files across ranks

Many ranks, one file: per-rank pieces merged at the barrier — works on
one node ([details](semantics.md)), tested. Across nodes: still open
roadmap work, so until then keep multi-node shared dumps out of your
pattern (per-rank names) and they go direct, untouched.

## Which I/O library are you on?

| your stack | what to expect |
|---|---|
| plain C/Fortran writes | the primary case — works as-is |
| HDF5 (single-writer) | one file per dump, buffered; use log mode if several ranks write it |
| HDF5 via MPI-IO, pnetCDF | MPI-IO case — works under both engines (tested) |
| ADIOS2 / openPMD | per-rank files, buffered per rank. (If you can switch to the [bbstage engine](https://denisbertini.github.io/bbstage-docs/), it does the buffering inside ADIOS2 instead — pick one, never both.) |

## Containers

Everything runs as an ordinary user: no special mounts, no privileges.
The buffer just needs a folder the container can write (`/dev/shm`
exists in every container; a disk buffer needs a writable `/tmp` or
similar), and the store is whatever the job already mounts.

---

## For the curious: how the two MPI-IO engines behave

(You do not need this section to run bblite correctly; it's here because
"does it really work under MPI-IO?" deserves receipts.)

There are two MPI-IO implementations in the wild. bblite is tested under
**both**, in CI, byte-exact — and needed zero changes for either, because
it sits *below* them, intercepting plain file operations that both
engines ultimately make.

- **ROMIO** (MPICH, Intel MPI, and Open MPI ≤ 4): before writing, it
  probes the filesystem with a "skip-the-cache" (`O_DIRECT`) open and,
  if that works, routes all MPI-IO data that way. bblite recognizes
  those opens and buffers them normally — the early version passed them
  through and MPI-IO silently escaped staging; that bug is what made the
  staging-proof test mandatory. ROMIO also sometimes calls the kernel
  directly, skipping the usual library entry points; harmless here,
  because bblite tracks *file handles*, not function calls — however a
  write arrives, it lands in the right file.
- **OMPIO** (Open MPI ≥ 5 — ROMIO was removed there, so this is the
  future): writes shared files per rank with `writev` and coordinates
  with `fcntl` file locks. bblite intercepts neither, correctly: the
  file handle OMPIO holds *is* the buffer file, so its writes land
  there like everyone else's and its locks lock the file where the data
  actually is. Verified under Open MPI 5.0.11 including its tunables
  (aggregator count, cycle buffer, overwrite mode).
- The one engine behavior with an open question is **aggregation**: an
  aggregator rank writing a *peer's* bytes through its own handle parks
  those bytes in the aggregator's node buffer. Invisible on one node;
  the multi-node merge must learn to account for it — tracked on the
  roadmap.
