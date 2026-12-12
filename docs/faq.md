# FAQ

**Why not just let Linux cache the writes?**
It does cache them — in RAM, at RAM speed — and then the kernel picks
*when* to dump that RAM onto the network, which lands as a multi-second
freeze on some unlucky later write, and on all your nodes at once when
they all checkpoint at the same time. bblite is that same trick with a
driver who knows what a checkpoint is: steady predictable traffic, a
size you can compute, warnings you can count. The kernel cache is also
the baseline the speedup experiment must beat — it's one of the three
arms of [bench/jitter.sh](https://github.com/denisbertini/bblite/blob/main/bench/jitter.sh),
honestly.

**How is this different from GekkoFS / UnifyFS / IOFive / vendor burst buffers?**
Two fundamental differences, not a matter of degree. **(1) Temporary vs.
durable.** GekkoFS (the RAM-based one) is a *temporary* filesystem:
files are sharded across the RAM of all your job's nodes, absurdly fast
for intermediate data — and deleted when the job ends. That's by design
and perfect for scratch data; but a checkpoint must outlive the job, so
you'd still write it to Lustre yourself. bblite is the opposite animal:
a *relay* whose only job is delivering your real checkpoint files to
your real shared filesystem, whole, with tested rules for when they're
safe. **(2) What your admins must install.** GekkoFS needs background
programs on every node launched by a per-job setup script; UnifyFS and
IOFive need daemons and deployment; vendor boxes need hardware and
kernel clients. bblite needs one `LD_PRELOAD` line as an ordinary user,
works in containers, and answers "when is my checkpoint safe?" with a
tested document instead of a shrug. Are the big ones faster? For the
right job, yes — GekkoFS across-node RAM speed beats any per-node
buffer. Use them when you can install them and your data is disposable.
bblite is for when the checkpoints stall your run *and* installing
cluster-wide machinery isn't happening.

**Why advertise "no daemons" so loudly?**
Because that's the scarce thing. Lustre and GPFS clients are kernel
modules: they break on kernel updates and don't work in unprivileged
containers. Every competing design pays the admin a tax somewhere. The
one thing that has never needed site cooperation is a preload library —
and as kernels get locked down tighter (very visible in AI-cloud
setups), that's becoming the *only* thing.

**What's the relationship to bbstage?**
Same architecture, two floors of the building. bbstage lives *inside*
ADIOS2 (best when you can adopt ADIOS2/openPMD; it writes exact BP5
because it is the writer). bblite lives *underneath* everything, at the
C-library level, for codes you cannot recompile. Both at once = double
copying; pick one.

**Why C++?**
Because bblite has to pose as the C library (the symbols it intercepts
are C), and its users compile Fortran, C, and Python. The core is
C++17, one source file, linking only libc and pthreads — no dependencies
to fight your site's modules stack. Go can't honestly do `LD_PRELOAD`
(its runtime claims the threads); Rust would be the serious alternative
but buys nothing here: every real bug so far was about *sequences of
events* (a re-write zeroing an old checkpoint, a deleted file retrying
forever), and type systems don't type those away. And gcc 8 on RHEL8
exists everywhere; a pinned Rust toolchain is a support ticket.

**Why "each rank writes its own piece file" for shared files instead of a journal of (offset, length) records?**
Because a real file at real offsets works with *every* possible write
mechanism — normal writes, versioned libraries, async I/O — without
intercepting the writes themselves. A journal format gets corrupted by
any write that sneaks past it. And pieces let every rank read back its
own bytes immediately, for free.

**Why does the exit code matter?**
Because it's the only failure signal your scheduler and scripts can
read. Long answer on the [failure
model](failure-model.md#why-exit-code-70-and-why-you-should-care) page —
in short: exiting 0 after losing checkpoints would let Slurm launch your
restart jobs onto missing data; 70 stops the whole chain instead.

**Why `LD_PRELOAD` and not a nicer hook (HDF5 VOL, ADIOS engine, MPI profiler)?**
All three exist, and each covers one library. A fleet of legacy codes
needs something that covers everything — HDF5, MPI-IO, raw writes,
Python — with no rebuilds. One file does it. (Where it helps, the MPI
interception inside is done the professional PMPI way anyway.)

**What happens on a node crash?**
Files still in that node's buffer are lost — same as the kernel cache,
same as every burst buffer product. Your exposure is exactly "since the
last safety moment" (`fsync` / barrier / exit), and the stats file's
copy lag tells you how big that window has been running.

**Does it work without MPI? On a laptop?**
Yes and yes — the MPI tests skip themselves. `make && make test` runs
the whole correctness suite with nothing but a compiler.
