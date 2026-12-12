# When is my data safe?

bblite makes your run faster by delaying the real write to Lustre. This
page answers the only question that delay raises: **when can I actually
trust a checkpoint file — and who else can see it yet?** Everything here
is backed by an automated test ([what is tested](validation.md)).

## The short version

- **The writing process** always sees its own files, instantly, in full.
- **Lustre (and everyone on the cluster)** sees a file only after one of
  three moments: the writer calls `fsync`, the writer's MPI barrier
  passes (with `BBLITE_MPI_SYNC=1`), or the writer exits.
- In between, do not let another node read the file. That's the whole
  rule.

## "Is my checkpoint saved?" — the three safety moments

| moment | what it means |
|---|---|
| you call `fsync` (or `fdatasync`) | the call waits until the file is truly on Lustre, in its final name. When it returns: saved. |
| your MPI barrier passes, with `BBLITE_MPI_SYNC=1` | after this barrier, **every** rank's checkpoints are on Lustre and readable by everyone. Your checkpoint code already has this barrier — the flag just gives it teeth. |
| your process exits | bblite refuses to let the process leave until everything it buffered has been saved (or it fails loudly, exit 70). |

Before any of those moments, your checkpoint lives only on the local
node. That is a choice, not an accident: it's where the speed comes
from.

## "What if something crashes?"

| event | consequence |
|---|---|
| Lustre dies while copying | bblite retries; files you already `fsync`'d are fine; if saving is impossible forever, the job stops with exit 70 ([details](failure-model.md)). |
| a file is half-copied when Lustre dies | you never see a half file. bblite copies under a temp name and renames in one step at the end — a broken checkpoint is invisible, just missing. |
| the compute node dies | anything still only in the local buffer is lost. Same as the kernel's own cache and every other burst buffer. Your exposure = one interval of checkpoints, minus whatever you `fsync`'d. |
| you restart from an old checkpoint after such a loss | that's the normal recovery, and bblite's failure messages tell you it's the right move ("restart from the PREVIOUS checkpoint"). |

## "I have one filename and many ranks write it"

**Many ranks, different parts of one file, same node** (`BBLITE_LOGMODE=1`):
each rank writes its own piece into the buffer; at the safety moment one
rank merges all pieces into the real file and saves it in the
complete-or-nothing way. Tested, works.

**Same across several nodes: not yet.** The pieces on different nodes
can't currently find each other. Until that lands, keep multi-node
shared files out of the pattern (name them per rank, or don't match
them) and they go straight to Lustre, untouched.

## Reading restart files faster (`BBLITE_FETCH=1`)

The same idea, backwards, for restarts. When your job opens a listed
file **just for reading**:

1. the first process on each node copies the file from Lustre into the
   node's buffer, once;
2. everyone on that node reads the local copy at local-disk speed;
3. the copy is a snapshot: it never changes mid-job, and if anything
   writes or deletes the original, the stale snapshot is thrown away and
   the next read fetches the new version.

Two promises worth remembering:

- **A read never fails because of this cache.** If the local copy can't
  happen for any reason, bblite just reads from Lustre as usual — slow
  but correct. (Writes fail loudly because losing them is data loss;
  reads fail softly because the data is always still on Lustre.)
- **The snapshot is as fresh as the moment you opened it.** Each node
  decides that moment for itself, so start reading after the safety
  moment that made the file real.

It copies whole files, on purpose — restarts read whole files. An
analysis job that opens 100 GB to look at 512 bytes should not match
this pattern; keep such files out of `BBLITE_FETCH_PATTERN`.

## Deliberately not promised (so you never rely on it by accident)

- Another process reading a file whose background copy hasn't happened
  yet — the rule above.
- Surviving a **node crash** before a safety moment — the buffer is not
  mirrored anywhere.
- Writing to a staged file with `mmap`: mapping the file handle you got
  from bblite works (that's the buffer copy); poking at the final Lustre
  path directly with `mmap` before the copy lands bypasses bblite — a
  warning is planned, but the rule above already forbids being there
  that early.

The design law behind all of this: **future versions may only add
guarantees, never quietly remove one.**
