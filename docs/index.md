# bblite

**A burst buffer that needs no administrator. Your checkpoints land in a
folder on the compute node's own hardware, then copy themselves to the
shared filesystem in the background while your physics keeps running.**
One `LD_PRELOAD`. No root, no daemons, no changes to your code.

When your simulation writes a checkpoint, bblite catches the file, saves
it to a fast local folder you choose (the node's own disk, or RAM with a
set budget), and copies it to Lustre slowly and steadily in the
background. Your solver finishes writing at local speed and moves on.
bblite also states *exactly* when each file is complete and visible to
whom — that promise is written down and tested. It works under any I/O
library: ADIOS2, HDF5, MPI-IO/ROMIO, openPMD, plain C/Fortran writes.

```bash
export BBLITE=1
export BBLITE_STORE=/lustre/rz/alice/simout
export BBLITE_STAGING_DIR=/tmp/bblite    # the node's own disk (or RAM + BBLITE_STAGE_MAX_BYTES)
export BBLITE_PATTERN='chkpt* checkpoint*'
LD_PRELOAD=/path/to/libbblite.so mpirun -np 400 ./solver inputs
```

Files that do not match your pattern are untouched. Unset `BBLITE` and
everything runs exactly as before.

## Why this exists

When hundreds of nodes checkpoint at once onto a busy Lustre, the
congestion stalls every node at the next barrier, and you pay for idle
CPUs and GPUs. Commercial burst buffers fix this, but they install
privileged software on every node. Linux's own write cache almost gives
you the same protection for free — but the kernel chooses *when* to dump
the cache, usually at the worst moment, and it never tells you it is
about to. bblite is the part the kernel cache lacks: a buffer with a
size you can compute (`copy_speed × time_between_checkpoints ≥
checkpoint_size`), warning signs you can see, and a clear statement of
when your data is safe.

## What makes it different (literature/systems check, 2025)

| | UnifyFS | IOFive | BBView | **bblite** |
|---|---|---|---|---|
| background daemons on every node / job setup scripts | yes | yes | yes | **none** |
| runs as an ordinary user, inside containers | partly | partly | no | **yes** |
| local save + background copy with paced traffic | yes | yes | only "file closed" | **yes** |
| explicit "when is my checkpoint safe" points (fsync / barrier / exit) | partly | weak | only "file closed" | **all three, tested** |
| motivated by avoiding kernel modules, not only bandwidth | ✗ | ✗ | ✗ | **✓** |

The motivation matters: Lustre and GPFS clients are kernel modules —
fragile across kernel updates, and they do not fit in unprivileged
containers. bblite assumes a world where the checkpoint path needs
**nothing inside the kernel**. Today it writes to any filesystem you can
mount; the roadmap adds direct writes to object stores (XRootD/eos, S3)
with no mount at all.

## Two siblings, one idea

- **[bbstage](https://github.com/denisbertini/ADIOS2)** — the same
  save-locally-copy-later design *inside* ADIOS2 (it writes exactly the
  BP5 format, since it is the ADIOS2 engine itself). Use it when you
  control the I/O library.
- **bblite** — the same idea *below* everything, at the C-library level,
  for the codes you cannot recompile: FLASH, EPOCH, anything writing
  through MPI-IO or HDF5.

Never run both under each other — that just copies files twice.

## Status

Version 0.1: correctness-tested, with automated tests on every code push
(gcc + clang; the MPI tests run under both MPI-IO engines, ROMIO and
OMPIO). It has **not been benchmarked on a production filesystem yet** —
the speed numbers on this site come from the companion bbstage campaign
on a reference Lustre system and are labeled as such everywhere. Many
ranks sharing one checkpoint file work on a single node; across nodes it
is the next milestone. Published checkpoints can be read at local-buffer
speed via [node-local snapshots](semantics.md#read-snapshots-fetching-restarts-into-the-buffer-bblite_fetch1).
The [tests page](validation.md) lists exactly what is proven and where.

- Repo: <https://github.com/denisbertini/bblite>
- Roadmap: `docs/ROADMAP.md` in the repo
