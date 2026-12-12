# FAQ

## Positioning

**Why not just the page cache?**
It absorbs at ~20 GiB/s (measured) and then the kernel decides *when* and
*how hard* the writeback throttle lands on some later, unrelated write.
bblite absorbs into a tier it owns and drains on a schedule it controls —
same absorb speed, but the envelope is arithmetic you can compute, the
backpressure is visible (`watermark_waits`), and the store sees a
smoothed load. The page cache is the baseline the [money
experiment](https://github.com/denisbertini/bblite/blob/main/bench/jitter.sh)
must beat on tails, and is honestly listed as one of its three arms.

**How is this different from UnifyFS / IOFive / BBView?**
Same family, different trade. Those systems are fast and proven, and run
per-node daemons with a job prologue (or a kernel-assisted mount).
bblite's differentiators are: **zero daemons, zero prologue, zero
privilege** (deployable inside a container on a cluster you don't
administer), an explicit commit-semantics surface (`fsync` / barrier /
exit, all gate-tested), and a drain-target abstraction heading to
user-space object stores. Where the claim gets thin — bandwidth at
extreme node counts — the published systems are the experts; bblite
competes on deployability + governed semantics, and says so.

**Why "daemonless" as a headline?**
Because the operational argument, not the bandwidth argument, is what the
field underserves: Lustre/GPFS clients are out-of-tree kernel modules
(fragile across kernel patches, hostile to containers); daemon fleets
need schedulers, prologues and site cooperation. "One env var + one
`.so`, works as an ordinary user" is a different deployment species, and
in the AI-cloud kernel-hardening era it is the deployable one.

**Why a separate project from the bbstage ADIOS2 engine?**
Different interception level, different users. bbstage serves codes that
can adopt ADIOS2 (engine-level, zero syscall games, BP5-exact). bblite
serves the 20-year-old codes you cannot recompile — same architecture
(stage locally, drain governed, publish atomically, commit explicitly),
at the libc boundary, paying for its generality with the POSIX semantics
surface (the hazard table on [Semantics](semantics.md)).

## Technical choices

**Why C and not something younger?**
The core is C++17 compiled to one translation unit linking only
libc/pthread/libdl — with C at the boundary because we impersonate libc
(C symbols, C ABI) and consumers range over Fortran, C, Python. Go
cannot honestly be `LD_PRELOAD`ed (runtime thread model); Rust is the
only defensible alternative and stays on the hardening list — but the
bugs found so far were semantic-state bugs (hole-clobber publishes,
haunting discards) that no type system typed away, and gcc is guaranteed
on every target where a pinned Rust toolchain is a support ticket.
C++20 specifically buys this codebase close to nothing while raising
the compiler floor below what site toolchains (RHEL8-generation gcc 8/9)
provide.

**Why sparse part-files and not (offset,len) record logs for multi-writer?**
Measured: ROMIO-style writers can bypass the PLT. A record format would
be corrupted by those writes; a real fd at real offsets is
interception-independent (any path — libc, versioned libc, aio — lands
correctly). Records would also force read-modify machinery for the
app-visible file view; parts give read-your-writes for free.

**Why exit code 70 when the store is dead?**
Because the alternative — exiting 0 with un-published checkpoints — lets
a workflow schedule a "restart" from stale data. 70 makes the loss
everywhere visible: schedulers, `set -e`, you. Runs that prefer to keep
computing on older restart points can use `bblite_commit_all()` and
decide themselves.

**Why `LD_PRELOAD` instead of an HDF5 VOL / ADIOS engine / MPI profiling library?**
All three are real, narrower options — and narrower is worse for a
legacy fleet: VOL needs HDF5 rebuilt, engines need code changes, the PMPI
path needs the app to link MPI dynamically anyway. `LD_PRELOAD` covers
the whole stack (HDF5, MPI-IO, raw POSIX, Python) with one artifact.
Inside that artifact, the MPI interpose *is* done PMPI-style (no headers,
ABI-detected) when it helps.

## Operations

**What happens on a node crash?**
Staged-but-undrained data is lost — identical to the page cache and to
every burst-buffer system. `fsync` (or a barrier with
`BBLITE_MPI_SYNC=1`) is the durability line: before it, a node loss costs
at most the current checkpoint; `BBLITE_STATS` drain lag tells you how
much exposure you are carrying between commits.

**Can I use it on a laptop / CI / CI-without-MPI?**
Yes: `make && make test` needs only a C++ compiler; the MPI gates skip
themselves when `mpicc` is absent. bblite's own CI runs the full matrix
on vanilla MPICH.

**Is the name taken?**
There is an unrelated R package called `bblite` (Tableau log reader). The
systems name is qualified in writing as *"bblite: daemonless user-space
burst buffering"*; renaming is on the pre-publication checklist
(decision in `docs/ROADMAP.md` §8).

**Does the read side prefetch? A Markov chain would be impressive.**
It would also be the most-rejected idea in storage research for this
exact domain (MAD2/MAD3, CoCache, the whole adaptive-readahead family).
Three concrete reasons, not aesthetics: (1) restart reads are a
*declaration* — the app knows it wants the whole file, and
`BBLITE_FETCH_PATTERN` states with certainty what a model would infer
with error; (2) under MPI-IO the offsets you observe are ROMIO/OMPIO
aggregation internals, not the application's logical order — the
predictor models the wrong program; (3) we measured that significant
parts of the data path bypass the PLT, so even the training trace is
incomplete. And a mispredict is not free here: it burns the staging
capacity that undrained writes own first. What we do ship is the honest
alternative: declarative eager fetch, roadmap threshold-promotion for
partial reads, and (cluster day) a read-trace recorder so prediction can
be judged on real traces with a hit-rate curve instead of shipped on
hopes.

**Where is the paper?**
Two-track, in `docs/ROADMAP.md` §7: the bbstage engine is publication-
ready on shipped + measured evidence; bblite deposits an arXiv tech
report when the money experiment lands, and targets a main systems
conference when multi-node shared files (v2) graduate from prototype.
