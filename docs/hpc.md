# MPI at HPC

bblite was built for the batch world: `mpirun`/`srun`, containers,
per-node buffer folders, MPI-IO everywhere. This page is how it behaves
there.

## Getting the settings to every rank

bblite is loaded with `LD_PRELOAD`; the launcher must carry it and the
`BBLITE_*` variables to every rank. The standard way on each system:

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

Check once per site with `BBLITE_VERBOSE=1`: every rank prints its
settings at startup, and a rank that got a partial setup tells you
exactly what the launcher dropped.

## Safety points in MPI

With `BBLITE_MPI_SYNC=1`:

- `MPI_File_close` → this rank's bytes are on the shared filesystem;
- `MPI_Barrier` → **every** rank's bytes are visible on the shared
  filesystem;
- `MPI_Finalize` / process exit → saved no matter what.

The pattern every production checkpoint code already has — write →
`MPI_Barrier` → restart is now possible — becomes a real guarantee with
zero code changes. Internally the barrier is two waits (finish my copies,
then wait for everyone else's): on a healthy filesystem it costs about
one checkpoint's copy time, once per checkpoint.

!!! tip "Which ranks pay that cost"
    Every rank copies out its own files; the second wait is for the
    slowest. If only a few ranks write (aggregator-style codes), the
    barrier is nearly free. If all ranks write gigabyte files, budget one
    copy round per interval — the same bytes a direct write costs you,
    minus the stalls.

## MPI-IO engines: ROMIO and OMPIO (tested, not assumed)

The test matrix (see [Validation](validation.md)) runs real MPI-IO paths
under **both engine families** — MPICH/ROMIO (what Intel MPI uses) in one
CI job, Open MPI's **OMPIO** in another. The second one matters for the
future: **Open MPI 5 removed ROMIO; OMPIO is the only MPI-IO in Open MPI
≥ 5 and in the coming 6.x.** bblite needed no adaptation, because it
intercepts *below* the engine, at the plain-POSIX level — verified
byte-exact under OMPIO 5.0.11 at np=2/4, including its tunable data-path
variants (aggregator count, cycle buffer, overwrite mode). What the two
engines do differently, from direct measurement:

- **OMPIO** writes shared files per rank with `writev` and coordinates
  with `fcntl` locks on the file descriptor. bblite intercepts neither —
  correctly: the descriptor OMPIO holds *is* the buffer file, so its
  writes land in the buffer like anyone else's, and its locks lock the
  file where the data actually is.
- **ROMIO** tests the filesystem with an `O_DIRECT` open and, when that
  succeeds, sends *all* MPI-IO data through direct descriptors; bblite
  recognizes those opens, buffers them the normal way, so the direct
  path stays inside the system instead of silently going around it.
- **ROMIO** also calls the kernel directly for parts of its data path.
  Harmless, for the same reason `mmap` on a buffered descriptor is
  harmless: bblite routes *file descriptors*, not function calls — every
  operation lands on the right file no matter which code path issued it.

The one engine behavior with an open question is **aggregation**: an
aggregator rank can write a *peer's* byte ranges through its own
descriptor, so those bytes end up in the aggregator's node buffer. On one
node that's invisible (one buffer per node); the multi-node merge design
has to handle it — an open item, tracked in the roadmap.

## Many ranks writing one file (`BBLITE_LOGMODE=1`)

Each rank writes its own piece; pieces merge at the barrier
([Semantics](semantics.md)). Tested on one node at np=2/4; multi-node
shared files are the open roadmap item — until that lands, keep
multi-node shared dumps on the direct path (name per rank, or narrow
`BBLITE_PATTERN` so they don't match).

## Your I/O library — what to expect

| stack | behaviour under bblite |
|---|---|
| ADIOS2 BP5 | per-rank files, plain writes — buffered per rank, saved at exit/barrier; with the [bbstage engine](https://denisbertini.github.io/bbstage-docs/) the buffering lives inside ADIOS2 instead (pick one, never both) |
| HDF5, POSIX VFD | one file per dump → log mode if several ranks write it |
| HDF5, MPI_IO VFD | MPI-IO engine case above (ROMIO or OMPIO, both tested) |
| pnetCDF | MPI-IO engine case above |
| openPMD (ADIOS2 backend) | BP5 case |
| plain C/Fortran writes (`pwrite`) | the primary case, works as-is |

## Containers

Everything needs no privileges: `LD_PRELOAD`, temp files, renames,
`fsync` on your own files. No host mounts needed: the buffer can be any
folder the container can write (`/dev/shm` is already inside every
container; a disk buffer just needs a writable path like `/tmp`), and
the store mount is whatever the job already had. That is the whole
operating premise: run the entire checkpoint path with no more authority
than an ordinary user.
