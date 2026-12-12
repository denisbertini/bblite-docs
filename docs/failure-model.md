# When things go wrong

One rule decides every case below: **if a checkpoint didn't make it to
the shared filesystem, everybody finds out — schedulers, scripts, you.
A run that lost data never reports success.** Every case here has a
test.

## The two outcomes, in plain words

**A hiccup** (Lustre blips for a few seconds, a failover): bblite
retries the copy with growing pauses, the run never notices, every
checkpoint lands. This is the normal case.

**A real failure** (Lustre stays dead): after limited retries a file is
declared unsavable — loudly, in your logs, and at the next safety
point:

| where you are | what happens |
|---|---|
| you called `fsync` | it returns an error, right there, your code decides |
| you're in an MPI barrier (`BBLITE_MPI_SYNC=1`) | the job stops immediately with **exit code 70** — letting the run continue past a barrier whose data never landed would let peers and the next restart run on stale files |
| the job is exiting | **exit code 70** with the message: *restart from the PREVIOUS checkpoint, NOT from these files* |
| you use the C API (`bblite_commit_all`) | it returns an error and your code decides |

## Why exit code 70 (and why you should care)

When a program ends, the one number it hands back is all that survives:
screens scroll away, but Slurm, your batch script and your workflow
engine read that number. **0 = all good, anything else = something went
wrong.**

- 70 is the traditional Unix number for "unrecoverable failure inside
  the machinery". Any non-zero stops your scripts; 70 additionally
  says *what kind*: the plumbing, not your physics.
- No physics solver uses 70 for its own errors. A job that died with 70
  was stopped by its I/O layer — you know who to blame before opening a
  log.
- **Why not just exit 0?** Because that would be a lie with consequences
  hours later: Slurm marks the job COMPLETED, starts the dependent
  restart jobs, and your next run works for hours on a checkpoint that
  is stale or missing before it notices. Exit 70 stops the chain at
  every link, automatically, even if nobody reads the screens.

## Every failure case, one by one

| what happens | what you'll see | what to do |
|---|---|---|
| Lustre blips (seconds) | nothing at all | nothing; it healed itself (visible with `BBLITE_VERBOSE=1` or in the stats file) |
| Lustre dead all the way to job end | `FINAL FAILURE` per file, exit 70 | restart from the previous checkpoint; the lost files are listed in the stats (`perm_failed`) |
| Lustre dies while one file is half-copied | nothing — the old complete version is still what everyone sees; only temp junk sits around | nothing; it's swept at the next save |
| the compute node dies | checkpoints still buffered there are lost (like the kernel's cache) | restart from the last complete checkpoint on Lustre; check how far behind the copies were (`BBLITE_STATS` timestamps) |
| you overwrite a checkpoint slot while Lustre is down | a loud WARNING: the previous version is dropped (a rotating slot plus a dead filesystem can't keep both) | fix the filesystem; consider more checkpoint slots |
| you misconfigure bblite (switch on but no store/pattern) | one line on stderr, then bblite switches itself off and your run goes direct, as if bblite weren't there | fix the env vars |
| your code `fork()`s | the child writes directly, no staging (no buffer machinery exists there) | usually nothing needed |

## The read side has the opposite rule

Writes fail loudly because an unsaved checkpoint is **lost data**.
Reads have no such risk — the file is always still on Lustre — so on
the read side every local-copy problem just turns into a normal slow
read from Lustre. Your job may lose speed. It can never lose a read
because of bblite.

## What can still hurt you (honest list)

- **A file you keep writing that grows past the free buffer space.** New
  checkpoints already avoid this by bypassing a full buffer, but a file
  *already open* has no such escape hatch: it gets a real
  "no space left" error, which your code sees unchanged (bblite
  swallowing it would silently corrupt your checkpoint — so it doesn't).
  With a RAM buffer, set `BBLITE_STAGE_MAX_BYTES` so the safe bypass
  triggers first.
- **A totally hung filesystem at job exit**: you wait at most one hour,
  then get the loud failure, not an eternal hang.
- **Deliberately bypassing bblite** (writing the final Lustre path with
  `mmap` before the copy lands) — you're outside the system then, and
  the read rule already told you not to be there.
