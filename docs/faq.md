# FAQ

## Positioning

**Why not just let the Linux kernel cache do this?**
It absorbs at ~20 GiB/s (measured) — and then the kernel chooses *when*
to dump that cache onto the network, usually landing the stall on some
later, unrelated write, and never warning you. bblite uses a buffer it
owns and copies out on a schedule it controls: same absorbing speed, but
the size you need is arithmetic you can do, the pressure warnings are
counted (`watermark_waits`), and the shared filesystem sees a steady
stream instead of bursts. The kernel cache is also the baseline the
speedup experiment
([bench/jitter.sh](https://github.com/denisbertini/bblite/blob/main/bench/jitter.sh))
must beat on bad-customer tails — it is honestly listed as one of the
experiment's three arms.

**How is this different from UnifyFS / IOFive / BBView?**
Same family, different trade. Those systems are fast and proven; they
run background programs on every node, with job-setup scripts (or a
special mount). bblite's trade is: **no background programs, no setup
scripts, no privileges** (it deploys inside a container on a cluster you
don't administer), explicit tested safety points (`fsync` / barrier /
exit), and copy destinations that are heading to plain network object
stores. Where the claim gets thin — raw bandwidth at extreme node counts
— the established systems are the experts; bblite competes on "installs
as an ordinary user" plus "a promise you can test", and says so.

**Why lead with "daemonless"?**
Because the operational argument, not the bandwidth argument, is what
this field lacks. Lustre/GPFS clients are kernel modules (fragile across
kernel updates, hostile to containers); background-program fleets need
schedulers, setup scripts and site cooperation. "One environment setup +
one `.so` file, works as an ordinary user" is a different kind of
deployable — and in the current era of locked-down kernels (in AI clouds
especially) it is the one that fits.

**Why a separate project from the bbstage ADIOS2 engine?**
Different layer, different users. bbstage serves codes that can adopt
ADIOS2 (it works inside the engine, no syscall tricks, byte-exact BP5).
bblite serves the 20-year-old codes you cannot recompile — same idea
(save locally, copy out paced, files appear complete-or-not-at-all,
explicit safety points), applied at the C-library level, paying for that
generality with the file-semantics fine print (the table on
[Semantics](semantics.md)).

## Technical choices

**Why C++ and not something newer?**
The core is C++17 in one translation unit, linking only
libc/pthread/libdl — with C at the boundary because bblite pretends to
be the C library (C symbols, C ABI), and its users range over Fortran,
C, and Python. Go cannot honestly be `LD_PRELOAD`ed (its runtime wants
the threads); Rust is the only serious alternative and stays on the
maybe-list — but every real bug found so far was a bug about *program
state* (a re-publish zeroing a checkpoint prefix, a discarded old
version retrying forever), and no type system types those away. Also:
gcc exists everywhere; a pinned Rust toolchain is a support ticket. And
C++20 specifically would buy this codebase nothing while raising the
compiler requirement past what site toolchains (RHEL8-era gcc 8/9)
provide.

**Why "each writer gets a sparse piece of the file" and not an (offset,
length) log for multi-writer files?**
Because a real file descriptor at real offsets works with *every* write
path — plain libc, versioned libc, async I/O — without intercepting the
writes themselves. A log format would be corrupted by any write arriving
through a path the log can't see. A log would also force read-and-merge
machinery just to let ranks read the file back; the piece-files give
read-your-own-writes for free.

**Why exit code 70 when the store is dead?**
The exit number is the only failure signal that survives your scrolling
screens — schedulers, workflow engines and `set -e` scripts see nothing
else. Exit 0 with un-saved checkpoints would be a lie with a long tail:
Slurm fires the dependent restart jobs, the workflow advances, and the
restart runs for hours on stale or missing data before noticing. 70 is
the traditional "unrecoverable infrastructure failure" code
(`EX_SOFTWARE`, from the BSD `sysexits.h` convention), and no solver
uses it for its own errors — so a job that dies with 70 was stopped by
its I/O layer, visibly and at every downstream link. Runs that prefer to
keep computing on older restart points can use `bblite_commit_all()`
and decide themselves.

**Why `LD_PRELOAD` instead of an HDF5 VOL connector / an ADIOS engine /
an MPI profiling library?**
All three are real options — and all are narrower, which is bad for a
fleet of legacy codes: VOL needs HDF5 rebuilt, engines need code
changes, and the MPI profiling path needs the app to link MPI
dynamically anyway. `LD_PRELOAD` covers the whole stack (HDF5, MPI-IO,
raw writes, Python) with one file. Inside that file, the MPI
interception *is* done the professional way (PMPI-style, detected at
runtime, no headers needed) where it helps.

## Operations

**What happens if a node crashes?**
Checkpoints still sitting in that node's buffer are lost — exactly like
the kernel's write cache and every burst-buffer system. `fsync` (or a
barrier with `BBLITE_MPI_SYNC=1`) is the safety line: before it you can
lose at most the current checkpoint, and the copy lag in `BBLITE_STATS`
tells you how much exposure you are carrying between safety points.

**Can I use it on a laptop / CI / CI without MPI?**
Yes: `make && make test` needs only a C++ compiler; the MPI tests skip
themselves when `mpicc` is missing. bblite's own CI runs the full matrix
on vanilla MPICH.
