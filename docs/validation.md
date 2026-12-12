# Validation gates

Nothing on this site is a claim without a test that proves it. The
project's rule (shared with its sibling repos): *a gate that tests
nothing counts as failed, and a cell that cannot pass is documented with
a reason — never skipped silently.*

## The gate families (run on every push, gcc + clang)

### POSIX semantics smoke — 21 tests (`test/smoke.sh`)

spill + staging reclaim at exit · stdio path · fsync durability barrier ·
checkpoint-slot reuse · pattern passthrough · ten-checkpoint cadence
soak · `BBLITE=0` zero-change · **split-publish regression** · shrink
re-publish · sparse grow · **rename chains a→b→c** · unlink-no-resurrect
· stats counters exact · **hard store failure → exit 70, loud** ·
**transient store failure → self-heal** · log-mode merge (single
process) · **fetch snapshots** (exact bytes, one fetch per generation,
invalidation, no resurrection of deleted files) · **fetch fallback doctrine**
(broken cache never fails a read) · **watermark priority** (snapshots yield
to undrained writes) · **capacity passthrough** (a full buffer makes runs
slower, never crashed — pressure can't become an OOM kill).

### MPI gates (`test/run_mpi.sh`, np=2 and np=4)

| gate | what it proves |
|---|---|
| `mpigate` | every rank checkpoints via **plain POSIX** *and* via **MPI-IO**; after ONE `MPI_Barrier`, every rank byte-exact-verifies every rank's files from the store |
| `sharedgate` | N ranks write disjoint 4 MiB ranges of **one shared file**; barrier-commit; full byte-exact verify — same-node |
| `sharedgate` in log mode | the same shared-file assertion through **per-writer sparse parts + extent-overlay merge** |
| `fetchgate` | publish → barrier → all ranks **read through node-local snapshots** byte-exactly (two generations: rewrite must REFETCH, never serve the stale snapshot); stats additionally assert the **fetch economy**: exactly one store copy per generation per node |

Every gate additionally carries a **staged-traffic proof**: the run's
`BBLITE_STATS` must show `files_staged > 0`. Byte-exact output alone
proves nothing about the path the bytes took — an engine silently
*bypassing* staging writes perfect files too. (This proof immediately
earned its keep: it exposed a log-mode counter hole, and the runner now
prints each gate binary's `libmpi` linkage after a stale gate linked
against the wrong MPI silently tested the wrong engine.)

### CI matrix

`gcc` + `clang` (smoke + MPI gates on vanilla **MPICH/ROMIO**) plus a
dedicated job repeating the full MPI gate set under **Open MPI / OMPIO**
— the only MPI-IO in Open MPI ≥ 5, i.e. the ROMIO-free future is gated,
not assumed. np=3 on 2-core runners; discovery guards (a suite matching
zero tests fails the job); failure logs published as issues so debugging
never requires Actions permissions. Locally the matrix has also run on
Intel MPI (ROMIO lineage) and Open MPI 5.0.11 with OMPIO MCA variants
(aggregator count, cycle buffer, overwrite amode).

## What is proven where — the honest map

| claim | status |
|---|---|
| single-process POSIX/stdio staging semantics | **gated** (smoke) |
| per-rank files with MPI-IO + ROMIO, barrier visibility | **gated** (mpigate: Intel MPI local, MPICH/ROMIO CI) |
| per-rank files with MPI-IO under **OMPIO** (Open MPI ≥ 5, no ROMIO) | **gated** (mpigate + sharedgate ± log mode: Open MPI 5.0.11 local incl. MCA variants, Open MPI CI job) |
| restart reads through **node-local snapshots** | **gated** (fetchgate: 2 generations byte-exact + fetch economy from stats, ROMIO+OMPIO np=2/4) — fetch is per-node independent by design, so multi-node needs no new protocol; cluster-scale verification still pending |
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
