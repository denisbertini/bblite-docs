# bblite

**Checkpoints that don't freeze your simulation.** bblite catches your
checkpoint files, parks them on the compute node's own fast disk, and
lets your physics continue — while the files are copied to Lustre in the
background, at a speed the network can actually handle.

One setup line (`LD_PRELOAD`), no code changes, nothing for the admins
to install.

## What you get

- Your writers finish at local speed instead of waiting on Lustre.
- No surprise multi-minute freezes in the middle of your run (that's the
  Linux kernel dumping its cache — bblite replaces that chaos with a
  steady background stream).
- A checkpoint appears on Lustre **complete, or not at all**. Never a
  half file.
- When the storage is truly dead, your job **stops loudly** instead of
  pretending the checkpoint was saved.
- Restart reads get faster too: each node copies a restart file once and
  everyone on that node reads the local copy.

## Try it in one minute

```bash
make
export BBLITE=1
export BBLITE_STORE=/lustre/user/runs          # where checkpoints normally go
export BBLITE_STAGING_DIR=/tmp/bblite          # a folder on the node's own disk
export BBLITE_PATTERN='chkpt*'                 # which files are checkpoints
LD_PRELOAD=/abs/path/libbblite.so mpirun -np 256 ./solver
```

Files that don't match your pattern are completely untouched. Unset
`BBLITE` and everything behaves exactly like before.

## How it works — five steps

1. Your code writes `chkpt_042` as always. bblite quietly redirects the
   bytes into `/tmp/bblite` (your node's own disk — fast).
2. Your code closes the file and moves on. From its point of view the
   checkpoint is done.
3. In the background, bblite copies the file to Lustre — slowly, evenly,
   a few files at a time.
4. When the copy finishes, bblite renames it into place in one step. To
   the rest of the world the file simply pops into existence, whole.
5. If Lustre can't be reached after many tries, the job dies with exit
   code 70 and one clear message: use the previous checkpoint. It never
   lets a lost checkpoint look like a success.

## Is it safe? The three questions that matter

- **"I just wrote a checkpoint — is it saved?"** Not while it sits in
  the local buffer. `fsync` (or your MPI barrier with `BBLITE_MPI_SYNC=1`,
  or the process exiting) is the moment it becomes really saved. See
  [when your data is safe](semantics.md).
- **"Can another node read my checkpoint too early?"** Yes, if you let
  it. One rule: read a node's checkpoint only after that node has
  `fsync`'d it, exited, or passed the sync barrier. Normal checkpoint
  codes already have that barrier.
- **"What if a node dies?"** Files still sitting in that node's buffer
  are lost — the same thing that happens with the kernel's cache and
  with every burst-buffer product. That's what the `fsync` moment is
  for.

## What works, what doesn't yet — no fine print

Works and is machine-tested: single-process and per-rank checkpoint
files, files shared by ranks on one node, restart reads, both MPI
libraries (ROMIO and Open MPI's OMPIO), gcc and clang, on every push.

Not yet: many ranks sharing one file **across nodes**, and — the big
one — **nobody has measured the speedup on a real production Lustre
yet.** All speed numbers on this site come from the companion bbstage
campaign and say so. The cluster day that turns "designed to be faster"
into "measured to be faster" is scheduled, not run. See [what is
tested](validation.md).

## How this differs from the big burst-buffer systems

People usually ask "which is fastest?" — the more useful question is
**"where do my files end up, and what does my site have to install to
get them there?"** Because the big systems are genuinely different
animals:

|  | what you must install | where your files end up |
|---|---|---|
| **GekkoFS** (and BeeOND) | background programs on every node, started by a per-job setup script | **nowhere — they are temporary by design.** Your files live in the RAM of the whole job (or node NVMe), blazing fast, and are **destroyed when the job ends**. Made for giant *intermediate* data; your final checkpoint still has to be written to Lustre by you, as always |
| **UnifyFS, IOFive** | per-node daemons + job setup (and their own I/O conventions for the smart features) | on Lustre if you use their checkpoint mechanisms — but you deploy the whole machinery, cluster-wide, to get there |
| **Vendor boxes** (DDN IME, IBM, Cray/Dell NMP) | admin-installed hardware or kernel clients | on a *second fast filesystem* that behaves like Lustre — a real system to buy, wire, and administer |
| **bblite** | **nothing** — one `LD_PRELOAD` line, ordinary user | **your own Lustre folder**, files complete-or-absent, with the safety points written down and tested |

Read the middle column once more: the fundamental split is not speed,
it's **temporary vs. durable**. A RAM filesystem like GekkoFS is the
right tool when the pain is *scratch data your job churns through and
throws away* — nothing persists anything, and that's the feature. But a
checkpoint exists precisely to outlive the job, and getting it safely
onto the shared filesystem is the whole product. That's the category
bblite occupies — the relay, not the playground.

And the honest caveats: the big systems are faster where they shine
(GekkoFS reads and writes intermediate data at RAM speed *across nodes*,
which per-node bblite cannot and does not claim). If your site already
runs them well, use them. bblite is for the very common other case:
**checkpoints stall your run, and installing a cluster-wide system isn't
on the table** — no root, containers, locked-down kernels, or simply no
two-year approval process.

One last honesty note: this "no-daemon + tested-safety-promise +
relay-to-your-own-filesystem" combination is *our claim* to novelty
(2025 survey of the field), and we re-check it before publishing
anything.

## The two siblings

- **[bbstage](https://github.com/denisbertini/ADIOS2)**: the same idea
  built *inside* ADIOS2, for codes that can adopt ADIOS2/openPMD.
- **bblite** (this tool): the same idea *underneath* everything else, for
  the codes you cannot recompile — FLASH, EPOCH, HDF5, raw Fortran I/O.

Use one, never both at once.

- Repo: <https://github.com/denisbertini/bblite>
- Roadmap: `docs/ROADMAP.md` in the repo
