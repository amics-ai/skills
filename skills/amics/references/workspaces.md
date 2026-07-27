# Durable workspaces

A default run gets only warm, ephemeral cache that disappears when the machine
stops. A workspace is block storage that outlives compute — and bills
continuously from creation until deletion, whether or not anything is running.

Creating one is therefore a **spend** decision needing the same explicit approval
as compute, and deleting one is an irreversible data-loss decision.

## Quote before creating

```bash
amics workspace quote --capacity-gb 100 --location europe
```

`--capacity-gb` is an integer ≥ 1, defaulting to `100`. `--location` is exactly
`europe` or `united_states`. Report the quoted hourly storage rate and get it
approved before the next step.

## Create and record the ID

```bash
amics workspace create --name research --capacity-gb 100 --location europe
```

`--name` is required. Record the returned `id` — it is how every later command
and run reaches this workspace.

## Attach to a run

```bash
amics run --workspace WORKSPACE_ID \
  --gpu auto --min-vram 24 \
  --max-hourly-price 1.50 --max-runtime 30m --yes \
  -- uv run train.py
```

The workspace's hourly storage rate is subtracted from `--max-hourly-price`
first, so the ceiling must cover storage *and* compute. If storage alone consumes
the whole budget the run errors before acquiring anything. A `--location` that
disagrees with the workspace's own location is rejected. The run waits up to 600
seconds for the workspace to become available. `--workspace` also works alongside
`--compute`.

## Inspect and manage

```bash
amics workspace list                              # JSON array
amics workspace get WORKSPACE_ID
amics workspace snapshots WORKSPACE_ID            # JSON array
amics workspace rename WORKSPACE_ID --name NEW_NAME
```

The workspace ID is positional and must come before any flag.

## Delete

```bash
amics workspace delete WORKSPACE_ID --yes
```

Deletion is irreversible. Non-interactive deletion requires `--yes`; an
interactive prompt accepts only `y` or `yes`. Prints `{"id":…,"status":…}`.

Delete only a workspace the user explicitly asked to remove. Stopping compute
never deletes an attached workspace, so a workspace left behind keeps billing
indefinitely — say so when a run that created one finishes.
