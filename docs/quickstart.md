# Quick start

## Build

```bash
git clone https://github.com/denisbertini/bblite
cd bblite
make            # libbblite.so — gcc or clang, deps: libc, pthread, libdl
make test       # POSIX semantics suite (21 tests)
NP=4 make test-mpi   # MPI gates (needs mpicc/mpirun; skips when absent)
```

## Wrap an application

```bash
export BBLITE=1
export BBLITE_STORE=/lustre/rz/alice/simout      # only files under this are staged
export BBLITE_STAGING_DIR=/tmp/bblite-buffer     # buffer folder on the node's own disk (RAM works with a budget)
export BBLITE_PATTERN='chkpt* checkpoint*'       # basename globs = "this is a checkpoint"
LD_PRELOAD=/abs/path/to/libbblite.so mpirun -np 400 ./solver inputs
```

Three conditions must all hold for a file to be staged: under
`BBLITE_STORE`, basename matching `BBLITE_PATTERN`, `BBLITE=1`. Anything
else is byte-for-byte passthrough — library code, config files, shared
libraries, your home directory.

Make sure the buffer can hold roughly
`ceil(checkpoint_bytes / drain_rate × Δt)` of in-flight data. If it
fills up, nothing breaks and nothing hangs: new checkpoints wait briefly
for the background copy, and if the pressure persists they are written
straight to the shared filesystem — slower, correct, visible in the
stats. On a RAM buffer, also set `BBLITE_STAGE_MAX_BYTES`: RAM bytes
are charged to your job's memory limit.

### Slurm

```bash
#SBATCH --export=ALL,BBLITE=1,BBLITE_STORE=/pfs/simout,BBLITE_STAGING_DIR=/tmp/bblite-buffer,BBLITE_PATTERN='chkpt*'
srun --multi-prog ...   # or wrap: prl ./solver
```
(`srun` propagates the environment by default; verify with
`BBLITE_VERBOSE=1` — each rank prints its config at startup.)

## See it work

Any checkpointing code works; the repo ships one for the demo:

```bash
mkdir -p /tmp/store /dev/shm/stage
export BBLITE=1 BBLITE_STORE=/tmp/store BBLITE_STAGING_DIR=/dev/shm/stage \
       BBLITE_PATTERN='jb_*' BBLITE_VERBOSE=1
LD_PRELOAD=$PWD/libbblite.so ./writer loop /tmp/store/jb_run 64 6 500
```

Six 64 MiB checkpoints, 500 ms apart. With `BBLITE_VERBOSE=1` you watch
each one staged at local-disk speed, queued, drained, freed — while
`iostat` sees the store absorb a steady stream instead of six bursts.

## Check the numbers afterwards

```bash
export BBLITE_STATS=/tmp/store/bblite-stats   # per-rank JSON at exit
```

```json
{"pid": 12345, "enabled": 1, "files_staged": 6, "files_published": 6,
 "bytes_published": 402653184, "drain_failures": 0, "perm_failed": 0,
 "watermark_waits": 0, "commit_barriers": 1, "fetches": 1,
 "bytes_fetched": 402653184, "fetch_hits": 5, "fetch_fallbacks": 0,
 "snapshots_evicted": 0, "capacity_passthroughs": 0}
```

`watermark_waits` > 0 means you ran at the envelope edge; `perm_failed`
> 0 means a store problem you must see (the run exits **70** — see
[Failure model](failure-model.md)).

## Next

- Decide your visibility contract → [Semantics](semantics.md)
- Turn on MPI commit points (`BBLITE_MPI_SYNC=1`) → [MPI at HPC](hpc.md)
- Size the envelope properly → [Measurement](measurement.md)
