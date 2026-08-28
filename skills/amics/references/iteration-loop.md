# Iterating on one warm lease

Repeated experiments against the same project should reuse one warm machine
instead of acquiring a fresh one per attempt. Acquisition and dependency
installation dominate a short run's cost, so a lease that spans the whole
experiment window is both faster and cheaper.

Treat debugging, smoke testing, dependency or model compatibility checks,
tuning, and benchmarking as repeated experiments when their result may lead to
a changed snapshot or command. Decide this before the first acquisition;
without `--keep-warm`, the first machine correctly stops when its command ends.

The loop stays local: `train.py`, the git history, the decision about what to
change next, and the accumulated logs never leave the machine you are on. Only
the snapshot and one literal command go remote.

## Get the loop window approved

Before the first run, get all of these approved as one envelope: maximum hourly
price, per-command `--max-runtime`, host class, and the `--keep-warm` window
covering the whole loop. Maximum exposure is the hourly ceiling multiplied by
the command runtime plus warm window. A 10-minute command followed by an 8-hour
warm window at $1.50/hour is therefore up to $12.25, whether or not another
command uses the idle lease. Present it that way.

Run `amics gpu options --min-vram 24 --max-runtime 10m` and choose an exact
family for the experiment before requesting approval.
If the lease uses `--host datacenter`, carry that flag through every run that
sends a new source snapshot or environment value to the lease.

## Prime the lease and capture the compute ID

Use one stable `--project` so the first run establishes the intended warm
machine. For a small debug loop, make this the first real command, then read its
`compute_id` with `amics runs get RUN_ID`. A dedicated prime is useful only when
a longer loop needs local lease state:

```bash
amics run \
  --project autoresearch \
  --gpu CHOSEN_GPU_IDENTIFIER --min-vram 24 \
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
