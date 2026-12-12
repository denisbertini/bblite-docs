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

## What makes it different from the big burst-buffer systems

Systems like UnifyFS, IOFive, or vendor boxes do the same basic trick
and often do it faster. The catch is always the same: they need an
administrator — background programs on every node, kernel modules, job
setup scripts. bblite deliberately trades some peak bandwidth for
needing **none of that**: one ordinary user, one environment setup, one
`.so` file, works inside containers. Plus it comes with the written,
tested promise above ("when is my checkpoint safe"), which most of them
leave vague. If your site already runs UnifyFS happily, you may not need
this; if you can't install that, you can.

One last honesty note: this "no-daemon + tested-safety-promise"
combination is *our claim* to novelty (2025 survey of the field), and we
re-check it before publishing anything.

## The two siblings

- **[bbstage](https://github.com/denisbertini/ADIOS2)**: the same idea
  built *inside* ADIOS2, for codes that can adopt ADIOS2/openPMD.
- **bblite** (this tool): the same idea *underneath* everything else, for
  the codes you cannot recompile — FLASH, EPOCH, HDF5, raw Fortran I/O.

Use one, never both at once.

- Repo: <https://github.com/denisbertini/bblite>
- Roadmap: `docs/ROADMAP.md` in the repo
