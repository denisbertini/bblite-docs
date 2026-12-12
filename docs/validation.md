# Tests (what is proven, and how)

Nothing on this site is a claim without a test that proves it. The
project rule (shared with its sibling repos): *a test that tests nothing
counts as failed, and a test that cannot run is documented with a reason
— never skipped in silence.*

## The test families (run on every code push, gcc + clang)

### POSIX correctness suite — 21 tests (`test/smoke.sh`)

the basics: spill to buffer + space freed at exit · stdio writes ·
`fsync` really saves · reusing a checkpoint slot · non-matching files
untouched · a 10-checkpoint run in a row · `BBLITE=0` changes
nothing · **regression: re-writing must never zero a published
prefix** · file shrinks and re-saves · sparse growth · **rename chains
a→b→c** · a deleted file cannot come back · stats counters exact ·
**dead filesystem → exit 70, loudly** · **blipping filesystem → heals
itself** · multi-piece merge (single process) · **restart snapshots**
(exact bytes, one fetch per file version, invalidation on write/delete,
a deleted file is not resurrected) · **snapshot fallback** (a broken
cache never fails a read) · **buffer priority** (snapshots are deleted
before an unsaved checkpoint is ever delayed) · **full-buffer overflow
valve** (a full buffer makes runs slower, never crash them — pressure
cannot become an OOM kill).

### MPI tests (`test/run_mpi.sh`, np=2 and np=4)

| test | what it proves |
|---|---|
| `mpigate` | every rank checkpoints via **plain writes** *and* via **MPI-IO**; after ONE `MPI_Barrier`, every rank re-reads and byte-checks every rank's files from the shared filesystem |
| `sharedgate` | N ranks write different 4 MiB ranges of **one shared file**; barrier = commit; full byte-check — same node |
| `sharedgate` in log mode | the same shared-file check, done through **per-writer piece files + merge** |
| `fetchgate` | save → barrier → all ranks **read through the local snapshots** and byte-check (twice: after a rewrite the read must REFETCH the new version, never serve the stale snapshot); the stats additionally prove the economy: **exactly one fetch from the shared filesystem per file version per node** |

Every run also carries a **proof the bytes went through bblite**: the
stats must show `files_staged > 0`. Perfect output files alone prove
nothing about the path they took — an engine quietly *bypassing* the
buffer writes perfect files too. (This proof paid for itself immediately:
it exposed a log-mode counting hole, and the runner now prints which
`libmpi` each test binary linked against, after a stale binary silently
tested the wrong MPI.)

### CI matrix

`gcc` + `clang` (correctness suite + MPI tests on vanilla
**MPICH/ROMIO**), plus a dedicated job repeating the whole MPI set under
**Open MPI / OMPIO** — the only MPI-IO in Open MPI ≥ 5, i.e. the
ROMIO-free future is tested, not hoped for. np=3 on small runners;
"matched zero tests" fails the job; failure logs are published as GitHub
issues so debugging needs no special permissions. Locally the matrix has
also run on Intel MPI (ROMIO family) and Open MPI 5.0.11 with OMPIO
tunables varied (aggregator count, cycle buffer, overwrite mode).

## What is proven where — the honest map

| claim | status |
|---|---|
| single-process correctness (POSIX/stdio) | **tested** (correctness suite) |
| per-rank files with MPI-IO + ROMIO, barrier visibility | **tested** (Intel MPI locally, MPICH/ROMIO in CI) |
| per-rank files with MPI-IO under **OMPIO** (Open MPI ≥ 5) | **tested** (Open MPI 5.0.11 locally incl. tunable variants, Open MPI CI job) |
| restart reads through **local snapshots** | **tested** (2 file versions byte-exact + one-fetch economy from stats, both MPI engines, np=2/4) — each node fetches independently by design, so multi-node needs no new protocol; large-scale verification still pending |
| many ranks, one file, same node | **tested** (with and without log mode) |
| many ranks, one file, **across nodes** | **open** — v2 cluster item; log mode is single-node-complete by design and says so everywhere |
| ROMIO hint matrix (aggregation on/off, sieving, direct driver), HDF5 drivers, pnetCDF, ADIOS2 BP5 | **open** — v1 exit gate, needs the production MPI + filesystem |
| stall elimination on real Lustre | **open** — the money experiment (`bench/jitter.sh` + stats) at cluster day |
| buffer sizing numbers for YOUR store | **measured per site** by `BBLITE_PROBE`; the reference numbers on [Measurement](measurement.md) are labeled as such |

## Bugs the tests caught (a few examples)

- **re-write zeroed the old checkpoint** (v0): an incremental re-save
  renamed a sparse temp file over the published prefix → the beginning
  of the checkpoint became zeros. Found by writing the failing test
  before attempting the fix; guarded by smoke test 8 since.
- **ROMIO went around the buffer** (v0): Intel MPI routes MPI-IO data
  through direct descriptors after probing; the first version passed
  those through — MPI-IO silently escaped staging. Caught by the first
  MPI test plus a purpose-built observer library (strace wasn't
  available).
- **the haunted discard**: reusing a slot dropped an unsaved old version
  (loudly, correctly), but its queued copy retried forever and killed an
  otherwise-recovered run with exit 70. Caught by CI (clang job),
  invisible locally; smoke test 15 makes it deterministic.
- **zombie retry**: an already-saved file that got re-queued retried on
  its closed descriptor; fixed with a fast path that trusts the
  saved-flag. Caught by the blip-recovery test.

None of these were caught by code review or the type system — they were
bugs about *sequences of events*. The test suite is the review.
