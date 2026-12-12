# What is tested

The project rule: **if it's promised, it's tested; if it can't be tested
yet, it's marked as open — never quietly skipped.** Every claim on this
site traces back to something in this page. Tests run automatically on
every code push, with both compilers (gcc, clang).

## The test families

### Correctness suite — 21 tests, runs anywhere in a minute

Covers, among others: the basics (files land in the buffer, space is
freed, non-matching files untouched, `BBLITE=0` changes nothing) ·
`fsync` really saves · the dangerous cases: re-writing a checkpoint must
never zero the old one · renaming chains · a deleted file must not come
back · a dead filesystem must exit 70 loudly · a blipping filesystem
must heal itself · restart snapshots (exact bytes, refetch after a
rewrite, stale copy thrown away) · a broken read cache must never fail a
read · a full buffer must slow you down, never crash you.

### MPI tests (2 and 4 ranks, real `mpirun`)

| test | the promise it checks |
|---|---|
| `mpigate` | every rank saves via **plain writes** and via **MPI-IO**; after ONE `MPI_Barrier`, every rank re-reads **every other rank's** files from Lustre and byte-checks them |
| `sharedgate` | N ranks write different pieces of **one file**; after the barrier, the whole file is byte-perfect (one node) |
| `sharedgate`, log mode | the same promise through the piece-files-and-merge machinery |
| `fetchgate` | everyone reads a saved file through the local snapshots, twice: after a rewrite, the read must get the **new** file, never the stale snapshot; and the stats must prove **exactly one Lustre read per file per node** — that's the whole economy of the feature |

Every test also checks that the bytes really went **through** bblite
(the stats must show files staged). Perfect files prove nothing by
themselves — a setup that silently bypassed the buffer writes perfect
files too. That check has already caught real holes (a counting bug, and
a stale test binary that had been quietly testing the wrong MPI).

### What runs automatically (CI) vs what runs by hand

CI on every push: the 21 correctness tests + all MPI tests with gcc and
clang on MPICH/ROMIO, plus a dedicated job repeating every MPI test on
**Open MPI / OMPIO** — the MPI-IO implementation of Open MPI ≥ 5, i.e.
the ROMIO-free future is tested rather than hoped for. By hand,
additionally: Intel MPI, and Open MPI with its performance knobs moved
(aggregator counts and friends).

## The honest scoreboard

| claim | status |
|---|---|
| single-process correctness | **tested** |
| per-rank files via MPI-IO (ROMIO and OMPIO), barrier guarantees | **tested** (both, on every push) |
| restart reads via local snapshots | **tested** (both MPI engines) — each node works independently by design, so many nodes need no new machinery; large-scale check still pending |
| many ranks, one file, one node | **tested** |
| many ranks, one file, **across nodes** | **open** — the next big build item |
| HDF5 drivers, pnetCDF, ADIOS2 BP5, ROMIO hint combinations | **open** — needs the production cluster |
| eliminating stalls on real Lustre (the whole point) | **open** — the money experiment; instrumented and ready (`bench/jitter.sh`), waiting for the cluster day |
| sizing numbers for YOUR cluster | **nobody's job but yours** — `BBLITE_PROBE=1`, two minutes |

## Bugs the tests caught (why this page exists)

- **Re-writing zeroed the old checkpoint.** An incremental re-save
  renamed a sparse temp file over the published old version — the
  checkpoint's beginning became zeros. Caught because the test for
  exactly this scenario was written *before* the fix was attempted.
- **ROMIO went around the buffer.** Intel MPI sends MPI-IO data through
  "skip-the-cache" descriptors; the first version passed those through,
  so MPI-IO silently escaped staging while all tests still passed (their
  files were perfect — that's the trap the staging-proof check exists
  for).
- **The zombie copy job.** Reusing a checkpoint slot correctly discarded
  the old unsaved version, but its queued copy retried forever and
  killed an otherwise-healthy run with exit 70. Caught only in CI, never
  reproduced locally; now test 15.
- **Retry on a closed file.** A re-queued already-saved entry retried on
  a stale handle; the fix trusts the saved-flag. Caught by the
  blip-healing test.

Worth noticing: none of these were typos or type errors — all four were
bugs about **event sequences** (what happens when B occurs after A).
Code review doesn't catch those; a test suite that replays the
sequences does. That's the whole argument for this page.
