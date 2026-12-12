# Semantics

The core claim of bblite is not speed — it is that the speed comes with a
**stated, tested contract**. This page is the contract; every row is
covered by a gate ([Validation](validation.md)).

## Consistency model

| boundary | guarantee |
|---|---|
| same process, staged file | full read-your-writes: reads, `stat` and reopens are served from staging until the drain |
| writer calls `fsync` / `fdatasync` | real durability barrier: blocks until the bytes are `fdatasync`'d on the store, renamed into place, directory `fsync`'d |
| writer process exit | **commit barrier**: every staged file is drained or the process does not exit (bounded, then loud failure — see [Failure model](failure-model.md)) |
| other nodes, before any of the above | *no guarantee, by design.* Do not read a peer's checkpoint mid-drain |
| node crash before writer exit | staged-only data is lost — identical to every burst buffer and to the page cache. Durability begins at `fsync`/exit |
| store crash mid-drain | atomic publish (tmp-write + `rename` + dir `fsync`): the final name never points at partial data. A crash may leave `.bblite-tmp.*` litter, never corruption |

## The cross-node rule

> Another rank or job must never read a file while its writer's drain is
> pending.

Same-process visibility is complete; cluster visibility begins at each
writer's `fsync` or exit. For MPI programs this is almost always free —
checkpoint codes already have a barrier after writing. Give that barrier
teeth:

### `BBLITE_MPI_SYNC=1` — the commit point moves to your MPI program

bblite interposes (no MPI headers compiled in, ABI detected at runtime):

| call | upgraded meaning |
|---|---|
| `MPI_File_close` | this rank's staged bytes are **durable on the store** when it returns |
| `MPI_Barrier` | **every rank's** bytes are **visible on the store** when it returns (double-barrier commit: drain locally, then wait for peers' drains) |
| `MPI_Finalize` | everything durable before the runtime goes away |

The exit barrier stays as the belt to the braces. The interpose is
resolve-and-forward when staging is off or `BBLITE_MPI_SYNC=0` — your MPI
semantics are never changed by installing the library.

`fsync` semantics under MPI-IO are subtle; the barrier hook is the one
checkpoint libraries actually need: **write → `MPI_Barrier` → everyone
can restart from any rank's file**.

## Checkpoint slot reuse

Writing checkpoint *N+1* over the same path (`O_TRUNC`) first completes
the drain of version *N*. If the store is unavailable and version *N*
cannot be published, bblite **warns loudly** and discards it: a rotating
slot with a dead store loses the older version by design — the WARNING
line exists so nobody misses it.

## Log mode: shared files across ranks (`BBLITE_LOGMODE=1`)

A checkpoint file written by many ranks at disjoint byte ranges (the
shape of every MPI-IO collective dump) cannot be one node-local copy per
writer — that would be *M* partial local files with no completion point.
Log mode changes the staging shape:

1. each process writes into **its own sparse part-file** on the staging
   tier, at native offsets (any write path works: libc, versioned libc,
   aio — the fd *is* the staging inode);
2. at the commit rendezvous (MPI barrier / `bblite_commit_all()` / exit)
   one process — first to create an exclusive generation marker —
   **merges all parts** by overlaying their data extents into the final
   image, publishes it atomically, and consumes the parts; everyone
   else's commit is a no-op success;
3. until the merge, each rank sees its own bytes; after it, everyone
   reads the merged image from the store.

Scope, stated honestly: **single-node complete** — the marker and part
discovery are node-local. Multi-node requires part discovery and
merge-owner election over a shared channel; that is the open roadmap
item, and the [validation page](validation.md) marks exactly which
claim is proven where.

## Read snapshots: fetching restarts into the buffer (`BBLITE_FETCH=1`)

The same copy machinery, run in reverse: the first process on a node to
open a fetch-pattern file for reading copies it from the store into the
staging tier once (O_EXCL election, `tmp → fdatasync → atomic rename`),
and **every rank on that node reads the local copy** at local-buffer
speed. The
app's fd *is* the snapshot fd — reads, `fstat`, `dup` are native, there
is no per-read routing to get wrong.

| question | answer |
|---|---|
| what exactly do I see? | the store contents at **fetch time**, atomically complete — the store only ever holds published generations (atomic rename), so a snapshot can never catch a torn checkpoint |
| for how long? | immutable for the job on that node; a **write, `unlink`, or `rename`** of the path through bblite invalidates the local copy, and the next read refetches the new generation |
| multi-node? | each node fetches independently — no coordination, because reads of immutable data share no state. Freshness is per node: fetch after any commit point that made the generation visible |
| what if the fetch fails? | **the read never fails because of the cache**: election lost, copy error, tier at watermark — all fall back to reading the store, counted in `fetch_fallbacks`. This is the deliberate mirror of the write-side doctrine (writes die loud, reads degrade silently) |
| capacity? | snapshots live only under `.bblite-snap`, so LRU eviction can never touch undrained writes; at the watermark, snapshots are evicted **before** a checkpoint open ever pauses. Durability outranks speed |

Scope, honest as always: whole-file eager fetch serves the **declared
restart** case. An analysis job that opens 100 GB to read 512 bytes must
not trigger a fetch — keep it out of `BBLITE_FETCH_PATTERN` (threshold
promotion for partial reads is a roadmap item). Predictive readahead is
deliberately *not* shipped — see the [FAQ](faq.md).

## What is deliberately *not* promised

- reads by *other* processes of a not-yet-drained file (see the rule);
- durability across a **node** crash before the commit point (there is
  no replication in the staging tier — that is a `CloseMode`-style
  extension, not v0.1);
- `mmap`-based writes to a staged file (staged fd → works on the staging
  copy; to the final path pre-drain → bypasses bblite; instrumented
  warning is on the roadmap);
- mid-file overwrite *visibility* for readers before commit.

The design rule behind all four: **every future hook may only add
visibility, never change what was already promised.**
