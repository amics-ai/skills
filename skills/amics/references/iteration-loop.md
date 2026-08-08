# Iterating on one warm lease

Repeated experiments against the same project should reuse one warm machine
instead of acquiring a fresh one per attempt. Acquisition and dependency
installation dominate a short run's cost, so a lease that spans the whole
experiment window is both faster and cheaper.

The loop stays local: `train.py`, the git history, the decision about what to
change next, and the accumulated logs never leave the machine you are on. Only
the snapshot and one literal command go remote.

## Get the loop window approved

Before the first run, get all of these approved as a single decision: the maximum
hourly price, the per-command `--max-runtime`, and the `--keep-warm` window
covering the whole loop. A warm lease bills for its full duration whether or not a
command is running, so an 8-hour lease at $1.50/hour is a $12 commitment —
present it that way.

Run `amics gpu options --min-vram 24 --max-runtime 10m` and choose an exact
family for the experiment before requesting approval.

## Prime the lease and capture the compute ID

Use one stable `--project` so the first run establishes the intended warm
machine. It yields the resource IDs:

```bash
amics run \
  --project autoresearch \
  --gpu 'CHOSEN GPU FAMILY' --min-vram 24 \
  --max-hourly-price 1.50 --max-runtime 10m \
  --keep-warm 8h --yes --json \
  -- sh -lc 'mkdir -p "$AMICS_CACHE_DIR/autoresearch" && test -w "$AMICS_CACHE_DIR/autoresearch"' \
  > .amics-lease.json
```

Read `id` and `compute_id` from `.amics-lease.json`, and add that file to
`.gitignore` — it is local control state, not source. `--json` is correct here
precisely because this command produces no output worth keeping.

## Run each experiment

Edit and commit locally, then reuse the captured compute ID. Do not repeat
`--keep-warm 8h`: each auto-acquired run sets its lease expiry from its own
completion time, so repeating it would extend the approved billing window.

```bash
amics run \
  --compute COMPUTE_ID \
  --max-runtime 10m \
  -- uv run train.py > run.log 2> run.meta.log
```

Default output mode keeps stdout in `run.log` byte-exact, while `run.meta.log`
collects remote stderr plus CLI stage messages and the terminal summary line
with the durable run ID. Parse `run.log` locally, decide the next source change
locally, and repeat inside the approved window.

Stop the loop and inspect instead of launching another experiment when:

- The CLI exits **75** — resolve with `amics runs get RUN_ID` whether the run is
  `unknown` (needs the replay decision) or the control plane was unreachable.
- The CLI exits **70** — the run failed with no exit code, often lease expiry.
- The elapsed wall time approaches the approved `--keep-warm` window.

## Release the lease

The lease expires on its own, but paying for idle time until then is waste. When
the loop ends, stop the exact compute captured earlier:

```bash
amics compute stop COMPUTE_ID
```

That deletes the machine's project directory and cache. Anything the loop must
keep must be emitted by the command and captured locally, for example in
`run.log`; remote files are not copied back automatically.
