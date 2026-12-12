# What happens when things break

One rule covers everything below: **a failed checkpoint is a loud,
visible-to-the-scheduler fact — never a quietly missing or stale file.**
Every mechanism exists to make that impossible, and each one has a test.

## From hiccup to hard failure

```
filesystem blip          repeated failures           retries exhausted
      │                         │                          │
      ▼                         ▼                          ▼
copy attempt fails    retry with growing pause    PERMANENT + LOUD:
(EACCES, EIO,        200 ms → 3.2 s, limited      "FINAL FAILURE draining …"
 timeout)            number of tries               the file stays in the
                     (blips heal by themselves)    buffer; every later
                                                   safety point keeps
                                                   reporting the failure
```

## What each safety point does when a file is permanently unsavable

| safety point | what happens |
|---|---|
| `fsync` / `fdatasync` | returns an error (`errno = EIO`) — the writer finds out immediately |
| `MPI_Barrier` / `MPI_File_close` / `MPI_Finalize` (with `BBLITE_MPI_SYNC=1`) | the run **stops on the spot with exit code 70**: continuing past a barrier whose bytes never landed would hand your peers — or the next restart — silently stale data |
| process exit | the job **exits 70** with `FATAL: exiting with checkpoints NOT published — restart from the PREVIOUS checkpoint, NOT from these files` |
| `bblite_commit_all()` | returns an error and lets your code decide |

### Why exactly exit code 70

When a program ends, the one number it hands back is all that survives:
screen output scrolls away, and batch scripts, Slurm and workflow
engines see only **0 = finished honestly, non-zero = something went
wrong**. That number is the entire failure signal.

- **70 is the traditional "unrecoverable internal failure" code** (named
  `EX_SOFTWARE` in the old BSD convention, which reserves 64–78 for
  structured failure kinds). Any non-zero number stops a script; 70
  additionally says *what kind* of failure: infrastructure, not physics.
- **No physics solver uses 70 for its own errors.** A job that dies with
  70 was stopped by its I/O layer — you know who to blame without
  reading a single log line.
- **Exiting 0 here would be a lie with a long tail.** Slurm would call
  the job COMPLETED and start every dependent restart job; a `set -e`
  script would move to the next stage; the restart would run on a
  checkpoint that is stale or missing — and notice hours later. 70
  breaks that chain automatically at every link.

A run that could not save its checkpoints must never report success.
The printed line ("restart from the PREVIOUS checkpoint") plus the
number turn a lost checkpoint into a loud, machine-visible stop — the
one failure a checkpointing system is not allowed to hide.

## Failure cases, one by one

| what happens | bblite's behavior | who finds out |
|---|---|---|
| shared filesystem blips (failover, network hiccup) | the retries absorb it; checkpoints all land | nobody (or you, with `BBLITE_VERBOSE=1`) |
| shared filesystem dead until the job ends | limited retries, then `FINAL FAILURE` per file, exit 70 | the scheduler, the logs, and `perm_failed` in the stats file |
| filesystem dies *during* a copy | the file on the shared filesystem is still the previous complete version (files appear complete-or-not-at-all); only temp junk left behind | future readers: they can never see a half file |
| the **node** dies mid-run | files still waiting in the local buffer are lost — same as the kernel cache and every burst buffer; restarts use the last saved checkpoint. How much exposure you carry = how far behind the copy is, which `BBLITE_STATS` reports | you (documented, and measured) |
| you reuse a checkpoint slot while the filesystem is down | loud WARNING that the previous version is being dropped (a rotating slot plus a dead filesystem cannot keep both) | stderr |
| your code `fork()`s a child | the child does no staging at all — pure pass-through (its buffer threads don't exist) | nothing needed |
| bblite misconfigured (`BBLITE=1` but store/buffer/pattern missing) | prints one line, turns itself off, your program runs normally | stderr |

## Every failure leaves a number, not just a complaint

The stats file (`BBLITE_STATS`) counts everything: `perm_failed`
(checkpoints lost), `drain_failures` (copy attempts that failed),
`watermark_waits` (times a new checkpoint had to wait for the buffer),
`capacity_passthroughs` (checkpoints that skipped a full buffer),
`commit_barriers`, and on the read side `fetches` / `fetch_fallbacks` /
`snapshots_evicted`. Post-run tooling sees the health of the run, not
just whoever was watching the screen.

## The read side: a read never fails because of the cache

Writes fail loudly (exit 70) because a checkpoint that never landed is
**data loss**. Reads have no such risk — the shared filesystem still
holds everything — so the rule flips: **every local-copy problem turns
into a normal read from the shared filesystem**, counted in
`fetch_fallbacks`, job exits 0. Broken snapshot folder, buffer full, the
copying process crashed: your program sees correct bytes and, worst
case, lost speed. (Covered by two smoke tests: blocked snapshot folder,
and zero-room-for-snapshots fallback.)

## What is still genuinely risky (honest list)

- **A buffer that fills up** cannot crash or OOM-kill your job. A new
  checkpoint waits briefly for the background copy; if the buffer stays
  full, that checkpoint is simply written straight to the shared
  filesystem — slower, correct, counted. The old behavior ("wait, then
  let the buffer grow anyway") was withdrawn: on a RAM buffer that path
  ends in a failed write or a killed job — that is how RAM-only burst
  buffers die. What remains genuinely risky: a file **already open**
  that keeps growing past the buffer's free space gets a real ENOSPC
  error, passed to your code unchanged (swallowing it would silently
  lose the data already in the buffer), plus one loud warning naming
  the fixes. With a RAM buffer, `BBLITE_STAGE_MAX_BYTES` makes the safe
  path trigger first.
- **A completely hung filesystem at job exit** hits a 1-hour cap: you
  get a loud timeout + failure, not an eternal hang.
- Writing a staged file's **final path** with `mmap`/`splice`/`sendfile`
  before the background copy lands bypasses bblite entirely (unlikely:
  that path doesn't hold your live bytes yet). A warning is planned;
  until then, the cross-node rule already forbids being there that
  early.
