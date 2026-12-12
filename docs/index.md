# bblite

**Daemonless, 100 % user-space I/O staging that shields HPC simulations —
and the parallel filesystem — from checkpoint jitter.** One
`LD_PRELOAD`, zero root, zero daemons, zero application changes.

Your simulation checkpoints; bblite absorbs each file into a fast folder
on the compute node's own hardware (local disk, or RAM with a budget),
drains it to the shared store asynchronously on lanes it paces and
measures, and defines *exactly* when
the bytes become visible to whom. Works under any I/O stack: ADIOS2,
HDF5, MPI-IO/ROMIO, openPMD, raw POSIX.

```bash
export BBLITE=1
export BBLITE_STORE=/lustre/rz/alice/simout
export BBLITE_STAGING_DIR=/tmp/bblite    # the node's own disk (or RAM + BBLITE_STAGE_MAX_BYTES)
export BBLITE_PATTERN='chkpt* checkpoint*'
LD_PRELOAD=/path/to/libbblite.so mpirun -np 400 ./solver inputs
```

Nothing matches → nothing changes. Unset `BBLITE` and every call is a
passthrough.

## Why this exists

When a simulation checkpoints into a contended Lustre, jitter stalls
every node at the next barrier. Vendor burst buffers fix that with
distributed filesystems and privileged daemons — and add their own ops
burden. The kernel's page cache almost gives you the same protection for
free, but it decides *when* and *how hard* the writeback throttle lands
on your next write, and it never tells you. bblite is the ~thousand lines
of governed buffer logic the page cache lacks: an envelope you can
compute (`drain_rate × Δt ≥ checkpoint_size`), backpressure you can see,
and a durability contract you can state to your users.

## What makes it different (2025 prior-art scan)

| | UnifyFS | IOFive | BBView | **bblite** |
|---|---|---|---|---|
| per-node daemons / job prologue | yes | yes | yes | **none** |
| unprivileged, container-safe | partial | partial | no | **yes** |
| staging + *governed* async drain | yes | yes | close-based | **yes** |
| explicit commit semantics (fsync / barrier / exit) | commit | weak | close | **all three, gated** |
| motivated by kernel-client ops & security, not only bandwidth | ✗ | ✗ | ✗ | **✓** |

The motivation matters: Lustre/GPFS clients are out-of-tree kernel
modules — module signing, kABI breakage on kernel patches, no unprivileged
containers. bblite is built for a world where the checkpoint path needs
**nothing in kernel space**: today that means a POSIX mount you control;
the drain-target abstraction (roadmap v3) lands it on XRootD/eos and S3.

## Two siblings, one architecture

- **[bbstage](https://github.com/denisbertini/ADIOS2)** — the same
  stage-and-drain design *inside* ADIOS2 (engine level, BP5-exact output,
  CI-gated). Use it when you control the I/O library.
- **bblite** — the same architecture *below* the framework, at the libc
  boundary, for the codes you cannot recompile: FLASH, EPOCH, anything
  writing through MPI-IO/HDF5.

## Status

v0.1: correctness-gated, CI on every push (gcc + clang; smoke + MPI
gates under both MPI-IO engines, ROMIO and OMPIO), not yet benchmarked
on a production filesystem — the envelope
numbers on this site come from the companion bbstage campaign and are
marked as such until re-measured. Shared multi-rank checkpoint files work
single-node via log mode; multi-node is the next milestone. Published
checkpoints can be read at local-buffer speed via [node-local snapshots](semantics.md#read-snapshots-fetching-restarts-into-the-buffer-bblite_fetch1).
[Validation gates](validation.md) lists exactly what is proven where.

- Repo: <https://github.com/denisbertini/bblite>
- Roadmap + publication track: `docs/ROADMAP.md` in the repo
