# Quick start

## 1. Build

```bash
git clone https://github.com/denisbertini/bblite
cd bblite
make                 # one file: libbblite.so (gcc or clang; MPI not needed)
make test            # the correctness suite (21 tests, runs in a minute)
NP=4 make test-mpi   # optional MPI tests (skips itself if mpicc is absent)
```

## 2. Wrap your run

Three settings tell bblite what to do; the preload turns it on:

```bash
export BBLITE=1
export BBLITE_STORE=/lustre/rz/alice/simout   # where checkpoints normally go
export BBLITE_STAGING_DIR=/tmp/bblite-buffer  # buffer folder on the node's own disk
export BBLITE_PATTERN='chkpt* checkpoint*'    # which files are checkpoints
LD_PRELOAD=/abs/path/to/libbblite.so mpirun -np 400 ./solver inputs
```

A file is buffered only if **all three** match: it lives under the store
folder, its name matches your pattern, and `BBLITE=1`. Everything else —
libraries, configs, home directories — is byte-for-byte untouched.

### Slurm

```bash
#SBATCH --export=ALL,BBLITE=1,BBLITE_STORE=/pfs/simout,BBLITE_STAGING_DIR=/tmp/bblite-buffer,BBLITE_PATTERN='chkpt*'
srun ./solver      # srun passes the environment through by default
```

Check once on your system with `BBLITE_VERBOSE=1`: every rank prints its
settings at startup, and a misconfigured rank shows what the launcher
dropped.

## 3. See it do its thing

The repo ships a toy checkpointing program, or use your own:

```bash
mkdir -p /tmp/store /dev/shm/stage
export BBLITE=1 BBLITE_STORE=/tmp/store BBLITE_STAGING_DIR=/dev/shm/stage \
       BBLITE_PATTERN='jb_*' BBLITE_VERBOSE=1
LD_PRELOAD=$PWD/libbblite.so ./writer loop /tmp/store/jb_run 64 6 500
```

Six 64 MiB checkpoints, half a second apart. With `BBLITE_VERBOSE=1`
you watch each one land in the buffer, queue, copy out, and free its
space — while `iostat` shows Lustre (here `/tmp/store`) receiving a
steady stream instead of six bursts.

## 4. Look at the numbers afterwards

```bash
export BBLITE_STATS=/tmp/store/bblite-stats    # one JSON per process at exit
```

```json
{"pid": 12345, "enabled": 1, "files_staged": 6, "files_published": 6,
 "bytes_published": 402653184, "drain_failures": 0, "perm_failed": 0,
 "watermark_waits": 0, "commit_barriers": 1, "fetches": 1,
 "bytes_fetched": 402653184, "fetch_hits": 5, "fetch_fallbacks": 0,
 "snapshots_evicted": 0, "capacity_passthroughs": 0}
```

The full key list is on the [numbers
page](measurement.md#the-stats-file-every-decision-countable). The two
to glance at first: `perm_failed` > 0 means real data loss (the run
already exited **70**), and `watermark_waits` /
`capacity_passthroughs` > 0 mean your buffer was too small for your
rhythm — nothing broke, you just lost some of the speedup.

## What size buffer do I need?

Roughly: **what you write between checkpoints, plus room to breathe.**

```
buffer size  ≥  1.5 × checkpoint bytes per node
copy threads × copy speed × checkpoint interval  ≥  checkpoint bytes
```

If the second line fails, your buffer stays full and checkpoints start
going direct to Lustre — slow again, but safe. Set `BBLITE_PROBE=1` once
and bblite measures your filesystem's real copy speed and sizes the
threads itself. Details: [numbers & sizing](measurement.md).

## Next

- What exactly is guaranteed to whom → [when your data is safe](semantics.md)
- Turn the MPI barrier into a real safety point → `BBLITE_MPI_SYNC=1`, see [MPI & batch jobs](hpc.md)
