# Validation gates

Nothing on this site is a claim without a test that proves it. The
project's rule (shared with its sibling repos): *a gate that tests
nothing counts as failed, and a cell that cannot pass is documented with
a reason — never skipped silently.*

## The gate families (run on every push, gcc + clang)

### POSIX semantics smoke — 17 tests (`test/smoke.sh`)

spill + staging reclaim at exit · stdio path · fsync durability barrier ·
checkpoint-slot reuse · pattern passthrough · ten-checkpoint cadence
soak · `BBLITE=0` zero-change · **split-publish regression** · shrink
re-publish · sparse grow · **rename chains a→b→c** · unlink-no-resurrect
· stats counters exact · **hard store failure → exit 70, loud** ·
**transient store failure → self-heal** · log-mode merge (single
process) · store-probe mechanics.

### MPI gates (`test/run_mpi.sh`, np=2 and np=4)

| gate | what it proves |
|---|---|
| `mpigate` | every rank checkpoints via **plain POSIX** *and* via **ROMIO MPI-IO**; after ONE `MPI_Barrier`, every rank byte-exact-verifies every rank's files from the store |
| `sharedgate` | N ranks write disjoint 4 MiB ranges of **one shared file**; barrier-commit; full byte-exact verify — same-node |
| `sharedgate` in log mode | the same shared-file assertion through **per-writer sparse parts + extent-overlay merge** |

### CI matrix

`gcc` + `clang`, Ubuntu runners, vanilla MPICH, np=3; discovery guards
(a suite matching zero tests fails the job); failure logs published as
issues so debugging never requires Actions permissions.

## What is proven where — the honest map

| claim | status |
|---|---|
| single-process POSIX/stdio staging semantics | **gated** (smoke) |
| per-rank files with MPI-IO + ROMIO, barrier visibility | **gated** (mpigate: Intel MPI local, MPICH CI) |
| shared file, same node | **gated** (sharedgate ± log mode) |
| shared file, multi-node | **open** — v2 cluster item; log mode is single-node complete by design and says so everywhere |
| ROMIO hint matrix (aggregation on/off, sieving, direct driver), HDF5 drivers, pnetCDF, ADIOS2 BP5 | **open** — v1 exit gate, needs the production MPI/filesystem |
| jitter tail elimination on real Lustre | **open** — money experiment (`bench/jitter.sh` + stats) at cluster day |
| envelope constants on your store | **measured per site** by `BBLITE_PROBE` — reference numbers on [Measurement](measurement.md) are labelled as such |

## Bugs the gates caught (representative, not exhaustive)

- **hole-clobber on re-drain** (v0): incremental publish renamed a
  sparse tmp over the published prefix → checkpoint prefix zeroed.
  Caught by designing the `split` test before fixing anything; guarded
  by smoke 8 since.
- **ROMIO O_DIRECT bypass** (v0): Intel MPI routes MPI-IO data through
  direct fds after a probe; v0 passed those through → MPI-IO silently
  escaped staging. Caught by the first MPI gate + a purpose-built
  observer preload (strace wasn't available).
- **haunting discard**: slot reuse discards an unpublished old version
  loudly, but its queued drain retried forever and killed a recovered
  run with exit 70. Caught by CI (clang job), invisible locally; smoke
  15 made deterministic.
- **stale published entry retry storm**: a requeued already-published
  entry retried on its closed fd; fixed by a fast path that trusts the
  published flag. Caught by the transient-failure test.

None of these were type-system or review catches — they were
*semantic-state* bugs. The gate suite is the review.
