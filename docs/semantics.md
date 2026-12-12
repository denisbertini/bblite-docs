# What you can rely on (semantics)

bblite's promise is not speed — it is that the speed comes with a
**written promise that is tested**. This page is that promise. Every row
is covered by an automated test ([tests](validation.md)).

## What you see, and when

| situation | what you can rely on |
|---|---|
| the process that wrote a staged file reads it back | sees its own data immediately, always — reads, `stat`, reopening all come from the local copy until the background copy finishes |
| the writer calls `fsync` / `fdatasync` | a real safety point: the call blocks until the bytes are written to the shared filesystem, moved into their final name in one step, and confirmed there. After `fsync` returns, the file survives everything except losing the shared filesystem itself |
| the writer process exits | bblite does not let the process leave until every staged file has reached the shared filesystem (or it fails loudly — see [Failure model](failure-model.md)) |
| **another node** tries to read before any of the above | **no promise, by design.** Never read a peer's checkpoint while its copy to the shared filesystem may still be running |
| the compute node crashes before the writer exits | files that were only in the local buffer are lost — same as the kernel's write cache and every burst buffer system. "Safe" starts at `fsync` or process exit |
| the shared filesystem crashes mid-copy | a file appears on the shared filesystem complete, or not at all — never half-written (bblite writes a temporary name, then renames in one step). A crash may leave `*.bblite-tmp.*` junk; it cannot leave a corrupted checkpoint |

## The cross-node rule

> One rule: never read a file while the machine that wrote it may still
> be copying it out.

Inside the writing process, everything is always visible. To the rest of
the cluster, a file becomes real at the writer's `fsync` or exit. For
MPI programs this costs nothing extra — checkpoint codes already put a
barrier after writing. bblite just gives that barrier real meaning:

### `BBLITE_MPI_SYNC=1` — your MPI barrier becomes a safety point

bblite recognizes these MPI calls (it detects them at runtime; nothing
of your MPI library is replaced at compile time):

| call | what it now guarantees |
|---|---|
| `MPI_File_close` | this rank's checkpoint bytes are on the shared filesystem when it returns |
| `MPI_Barrier` | **every rank's** bytes are visible on the shared filesystem when it returns (internally: each rank finishes its own copies, then everyone waits for the others) |
| `MPI_Finalize` | everything safe before MPI goes away |

The process-exit guarantee stays as an extra safety net anyway. And
without `BBLITE_MPI_SYNC=1` these calls are passed straight through
untouched — installing bblite never changes your MPI behavior.

The pattern every checkpoint code already has — write → `MPI_Barrier` →
restart becomes possible — is exactly what this turns into a real,
tested guarantee, with zero code changes.

## Reusing one checkpoint slot

Writing checkpoint N+1 over the same filename first finishes the copy of
version N. If the shared filesystem is down and version N cannot be
saved, bblite **warns loudly** and drops it: a rotating slot with a dead
filesystem cannot keep both versions, and the loud warning is there so
nobody misses that the old one is gone.

## Many ranks writing ONE file (`BBLITE_LOGMODE=1`)

A file that many ranks write, each a different byte range (this is what
every MPI-IO collective write does), cannot be one local copy per writer
— that would be M half-files with no moment of completion. Log mode
changes the scheme:

1. each process writes into **its own sparse part-file** in the local
   buffer, at the real offsets (works with any write method — the file
   descriptor itself points at the part-file, so no interception of
   individual writes is needed);
2. at the commit moment (MPI barrier / `bblite_commit_all()` / process
   exit) one process wins an exclusive election marker, **merges all
   parts** into the final file, makes it visible in one step, and removes
   the parts; for everyone else the commit is a clean no-op;
3. before the merge each rank sees its own bytes; after it, everyone
   reads the merged file from the shared filesystem.

Scope, stated plainly: **complete on a single node.** The election and
the part-file discovery are node-local. Across nodes they need a shared
communication channel — that is the open roadmap item, and the [tests
page](validation.md) marks exactly which claim is proven where.

## Read snapshots: fetching restarts into the buffer (`BBLITE_FETCH=1`)

The same machinery, running backwards. When the first process on a node
opens a restart file for reading, bblite copies it once from the shared
filesystem into the local buffer (the copy is written under a temporary
name and renamed into place, so nobody can ever read a partial
snapshot). **Every rank on that node then reads the local copy** at
local speed. The file descriptor your program gets *is* the snapshot —
reads, `fstat`, `dup` are all native; nothing is rerouted per read.

| question | answer |
|---|---|
| what exactly do I see? | the file as it was on the shared filesystem **at the moment of the fetch**, guaranteed complete — the shared filesystem only ever holds whole files, so a snapshot can never catch a half-written checkpoint |
| for how long? | fixed for the job on that node. If anything writes, deletes, or renames that path through bblite, the local copy is dropped and the next read fetches the new version |
| across nodes? | every node fetches on its own — no coordination needed, because many readers of an unchanging file share nothing. Freshness is per node: fetch after the moment the file became visible (`fsync` / barrier / writer exit) |
| what if the local copy fails? | **a read never fails because of the cache.** Lost the election, copy error, buffer full — bblite just reads from the shared filesystem instead, and counts it (`fetch_fallbacks`). Note the deliberate asymmetry: writes fail loudly (lost checkpoint = data loss), reads degrade quietly (worst case: slow) |
| does it eat my buffer? | snapshots live only under `.bblite-snap`, so cleaning them up can never touch an unsaved checkpoint; when the buffer fills, snapshots are deleted **before** any checkpoint is ever delayed. Safety outranks speed |

Scope: this copies the **whole file** on purpose — restarts read whole
files. An analysis job that opens 100 GB to read 512 bytes must not
trigger a copy: keep such files out of `BBLITE_FETCH_PATTERN` (smarter
partial fetching is a roadmap item).

## What is deliberately *not* promised

- another process reading a file whose background copy is still running
  (that is the rule above);
- surviving a **node crash** before `fsync`/exit — the local buffer is
  not replicated anywhere (replication is a possible future extension,
  not v0.1);
- writing to a staged file with `mmap`: mapping the descriptor you got
  from bblite works (it is the local copy); writing the *final* path
  with `mmap` before the copy lands bypasses bblite (a warning is on the
  roadmap; until then, the cross-node rule already forbids reading that
  path that early);
- seeing mid-file overwrites on the shared filesystem before the commit
  point.

The design rule behind all four: **any future improvement may only add
visibility, never remove a promise already made.**
