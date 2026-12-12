# MPI at HPC

bblite was built for the batch world: `mpirun`/`srun`, containers,
node-local staging folders, MPI-IO everywhere. This page is how it
behaves there.

## Environment propagation

The shim is `LD_PRELOAD`; the launcher must carry it plus the `BBLITE_*`
variables to every rank. Both standard paths work:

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

Verify once per site with `BBLITE_VERBOSE=1`: every rank prints its
config line at startup, and any *partially* configured rank tells you
exactly what the launcher dropped.

## Commit points

With `BBLITE_MPI_SYNC=1`:

- `MPI_File_close` → this rank's bytes durable on the store;
- `MPI_Barrier` → **every** rank's bytes visible on the store;
- `MPI_Finalize` / process exit → durable regardless.

The checkpoint idiom all production codes already use —
write → `MPI_Barrier` → (restart possible) — becomes an actual
visibility guarantee with zero code changes. The barrier hook is a
double barrier internally (local drain, then peer wait): on a healthy
store it costs the drain of one checkpoint, once per checkpoint.

!!! tip "Which ranks pay"
    Every rank drains its own files; the second barrier waits for the
    slowest. If only a few ranks write checkpoints (aggregator patterns),
    the barrier is nearly free. If all ranks write GB-scale files, budget
    one drain per interval — the same bytes your direct write costed,
    minus the jitter.

## MPI-IO engines: ROMIO and OMPIO (measured, not assumed)

The gate matrix (see [Validation](validation.md)) runs real MPI-IO paths
under **both engine lineages** — MPICH/ROMIO (the Intel MPI lineage) in
one CI job, Open MPI's **OMPIO** in another. That second one is the
forward-looking half: **Open MPI 5 removed ROMIO; OMPIO is the only
MPI-IO in Open MPI ≥ 5 and in the 6.x future.** bblite needs no
adaptation because it intercepts *below* the engine, at POSIX — verified
byte-exact under OMPIO 5.0.11 at np=2/4, including its MCA data-path
variants (`num_aggregators`, cycle buffer, overwrite amode). What the
two engines do differently, from an observer preload:

- **OMPIO** writes shared files per-rank with `writev` and coordinates
  with `fcntl` POSIX locks on the open descriptor. bblite interposes
  neither — correctly: the fd OMPIO holds *is* the staging inode, so its
  vector writes land in staging like any other, and its locks lock the
  staging inode where the data actually lives.
- **ROMIO** probes the filesystem with an `O_DIRECT` open and, when it
  succeeds, routes *all* MPI-IO data through direct fds; those opens
  match bblite's staging pattern and are staged buffered, so the direct
  path stays inside the system instead of silently around it.
- **ROMIO's** data path may bypass the PLT for some calls. Harmless for
  the same reason `mmap` on a staged fd is harmless — the fd-inode
  design. (It is also why multi-writer mode uses sparse part-files
  rather than record logs: a record format *would* be corrupted by a
  bypassing writer.)

The one engine behavior with a real question mark is **aggregation**: an
aggregator rank writes a *peer's* byte ranges through its own descriptor,
so those bytes stage on the aggregator's node. Single-node this is
invisible (one staging tier per node); the multi-node merge design must
be part-aware in the same sense — an open item, tracked in the roadmap.

## Shared checkpoint files (`BBLITE_LOGMODE=1`)

For files several ranks write at disjoint ranges: per-rank sparse parts
merge at the commit barrier ([Semantics](semantics.md)). Single-node is
gate-tested at np=2/4; multi-node shared files are the open roadmap item
— until that lands, keep shared multi-node dumps on the direct path
(narrow your `BBLITE_PATTERN` accordingly, e.g. per-rank file names).

## Integration with I/O libraries

| stack | behaviour under bblite |
|---|---|
| ADIOS2 BP5 | per-rank sub-files, raw POSIX — staged per rank, commit by exit/barrier; with the [bbstage engine](https://denisbertini.github.io/bbstage-docs/) the staging is inside ADIOS2 instead (pick one, not both) |
| HDF5, POSIX VFD | single file per dump → log mode if multi-rank |
| HDF5, MPI_IO VFD | MPI-IO engine case above (ROMIO or OMPIO, both gated) |
| pnetCDF | MPI-IO engine case above |
| openPMD (ADIOS2 backend) | BP5 case |
| raw POSIX (`pwrite` checkpoints) | primary case, works as-is |

## Containers

Everything is unprivileged: `LD_PRELOAD`, renames, `fsync` on
your own files. No host mounts needed: the staging tier is any folder the
container can write (`/dev/shm` is already inside every container; a disk
tier just needs a writable path like `/tmp`), and the store mount is
whatever the job
already had. This is the operating premise: run the checkpoint path with
no capability above an ordinary user.
