# Quick start

## Build

```bash
git clone https://github.com/denisbertini/bblite
cd bblite
make            # libbblite.so — gcc or clang, needs only libc/pthread/libdl
make test       # correctness suite (21 tests)
NP=4 make test-mpi   # MPI tests (needs mpicc/mpirun; skips itself if absent)
```

## Wrap an application

```bash
export BBLITE=1
export BBLITE_STORE=/lustre/rz/alice/simout      # only files under this folder are handled
export BBLITE_STAGING_DIR=/tmp/bblite-buffer     # buffer folder on the node's own disk (RAM works with a budget)
export BBLITE_PATTERN='chkpt* checkpoint*'       # filename patterns = "these are checkpoints"
LD_PRELOAD=/abs/path/to/libbblite.so mpirun -np 400 ./solver inputs
```

Three conditions must all hold for a file to be buffered: it lives under
`BBLITE_STORE`, its filename matches `BBLITE_PATTERN`, and `BBLITE=1`.
Everything else — library code, config files, your home directory — is
untouched, byte for byte.

The buffer should hold roughly
`checkpoint_bytes / copy_speed × time_between_checkpoints` of in-flight
data. If it fills up anyway: nothing breaks and nothing hangs — new
checkpoints wait briefly, then get written straight to the shared
filesystem (slower, correct, visible in the stats). On a RAM buffer also
set `BBLITE_STAGE_MAX_BYTES`: RAM bytes count against your job's memory
limit.

### Slurm

```bash
#SBATCH --export=ALL,BBLITE=1,BBLITE_STORE=/pfs/simout,BBLITE_STAGING_DIR=/tmp/bblite-buffer,BBLITE_PATTERN='chkpt*'
srun --multi-prog ...   # or wrap: prl ./solver
```
(`srun` passes the environment through by default; check with
`BBLITE_VERBOSE=1` — every rank prints its settings at startup, and a
rank with missing settings shows exactly what the launcher dropped.)

## See it work

Any checkpointing code works; the repo ships one for the demo:

```bash
mkdir -p /tmp/store /dev/shm/stage
export BBLITE=1 BBLITE_STORE=/tmp/store BBLITE_STAGING_DIR=/dev/shm/stage \
       BBLITE_PATTERN='jb_*' BBLITE_VERBOSE=1
LD_PRELOAD=$PWD/libbblite.so ./writer loop /tmp/store/jb_run 64 6 500
```

Six 64 MiB checkpoints, 500 ms apart. With `BBLITE_VERBOSE=1` you watch
each one land in the buffer, queue up, copy out, and free its space —
while `iostat` shows the store receiving a steady stream instead of six
sudden bursts.

## Check the numbers afterwards

```bash
export BBLITE_STATS=/tmp/store/bblite-stats   # one JSON per process at exit
```

```json
{"pid": 12345, "enabled": 1, "files_staged": 6, "files_published": 6,
 "bytes_published": 402653184, "drain_failures": 0, "perm_failed": 0,
 "watermark_waits": 0, "commit_barriers": 1, "fetches": 1,
 "bytes_fetched": 402653184, "fetch_hits": 5, "fetch_fallbacks": 0,
 "snapshots_evicted": 0, "capacity_passthroughs": 0}
```

`watermark_waits` > 0 means you ran at the edge of your sizing;
`perm_failed` > 0 means a real storage loss you must look at (the run
exits **70** — see [Failure model](failure-model.md)).

## Next

- What exactly is guaranteed to whom → [Semantics](semantics.md)
- Turn on the MPI safety points (`BBLITE_MPI_SYNC=1`) → [MPI at HPC](hpc.md)
- Size your buffer properly → [Measurement](measurement.md)
