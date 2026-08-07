---
name: amics
description: Run a local project on remote GPU compute with Amics — quote live capacity, get approved spend bounds, execute one literal command, follow or reconnect to durable output, cancel, and release. Use when the user wants remote GPU execution for a training or batch script, mentions amics, needs an experiment loop on leased compute, or needs durable workspace storage.
---

# Amics: bounded remote GPU execution

Amics runs **one literal command** on a remote GPU, against a one-way
**snapshot** of the local project. The agent, the repository, git credentials,
and model credentials stay local.

Every acquisition spends real money. The gate before any acquisition is a pair
of approved **bounds**: a maximum hourly price and a maximum runtime.

## Setup

Check whether the Amics CLI is available:

```sh
command -v amics >/dev/null 2>&1
```

If it is missing, stop and ask the user to run:

```sh
curl -fsSL https://downloads.amics.ai/cli/install.sh | sh
```

Do not install it on their behalf. After the user confirms installation, check
again. If a later command reports that authentication is required, ask the user
to run `amics login`.

The CLI is the interface. There is no Amics MCP server; do not configure one. A
future MCP adapter must preserve this workflow's approval, idempotency, and
lifecycle rules.

## Workflow

1. **Shape the workload.** Settle the exact argv, GPU count, minimum VRAM, and a
   realistic runtime. Prefer `--gpu auto` and name a family only when the
   workload requires one.

2. **Quote it.** `amics gpu recommend` reads live capacity, mutates nothing, and
   spends nothing:

   ```bash
   amics gpu recommend --gpu auto --min-vram 24 --max-runtime 30m
   ```

   Report the returned `gpu_family`, `location`, and
   `estimated_hourly_price_microusd` (divide by 1,000,000 for USD/hour). A
   recommendation is not approval. If an explicit family is unavailable, the
   error may contain an `alternative`; report it and quote that alternative,
   but never treat it as approval to acquire different hardware.

3. **Get the bounds approved.** Ask for an explicit maximum hourly price and
   maximum runtime, plus a warm-lease duration when the work is iterative. This
   step is done once the user has named both a price ceiling and a runtime
   ceiling, or a standing project policy already fixes both. A request to see
   what is available carries no approval to acquire.

4. **Run with the bounds.** `--yes` is the **receipt** for approval that already
   happened; it never manufactures approval.

   ```bash
   amics run \
     --gpu auto --min-vram 24 \
     --max-hourly-price 1.50 --max-runtime 30m \
     --yes \
     -- uv run train.py
   ```

   Invoke this from the project directory — the source root defaults to `.`.
   Everything after `--` is passed literally; reach for `-- sh -lc '...'` only
   when pipes, redirects, or shell expansion are genuinely intended.

5. **Read the outcome.** Default output streams the remote process's raw
   stdout/stderr and exits with the remote exit code. Interpret the CLI's exit
   status before deciding anything:

   | Exit | Meaning |
   |---|---|
   | 0–255 | remote process exit code, or `128 + signal`, when a terminal run result reports it |
   | 130 | CLI reports the run status `cancelled` |
   | 70 | CLI reports a failed run with no exit code (infrastructure or lease expiry) |
   | 75 | run status is `unknown`, or the control plane was unreachable |
   | 64 | local CLI, validation, credential, snapshot, or 4xx error; nothing was acquired |

   Remote processes can themselves return `64`, `70`, `75`, or `130`. When a
   run ID exists, inspect `amics runs get RUN_ID` and use its `status`,
   `exit_code`, `termination_signal`, and `failure` fields before deciding
   whether the result is a remote process outcome or a reserved CLI outcome.
   Without a run ID, treat the reserved CLI meanings above as authoritative.

6. **On interruption, reconnect — never resubmit.** A second `amics run` buys a
   second machine and may execute the command twice. Reattach with
   `amics runs logs RUN_ID --follow` and inspect with `amics runs get RUN_ID`.

## Invariants

- **Never replay an `unknown` run automatically.** Its command may already have
  executed. Read `amics runs get RUN_ID` and the retained output, then ask the
  user whether any non-idempotent side effect makes a fresh run unsafe.
- **Forward secrets only by name.** `--env HF_TOKEN` sends the local value
  without recording it. Never place a credential in argv, and never add agent,
  git, SSH, or cloud credentials to the source.
- **The snapshot is one-way and immutable for a run.** Remote changes never
  return to the local tree and are never the next run's input. Amics is not a
  local CUDA device, an SSH session, or a mounted filesystem.
- **Auto-acquired compute stops after the command.** Extend it only with a
  bounded `--keep-warm` lease. Compute the user supplied via `--compute ID` is
  never stopped implicitly.
- **`--json` drops all remote process output.** It emits only the terminal run
  object. Use default output or `--quiet` whenever the process bytes matter.

## References

- [references/gpu-execution.md](references/gpu-execution.md) — every command,
  flag, default, validation rule, output mode, exit code, run state, and
  snapshot limit. Read this before writing any `amics` invocation not copied
  verbatim from above.
- [references/workspaces.md](references/workspaces.md) — durable storage that
  outlives compute. Read when data must survive the run.
- [references/iteration-loop.md](references/iteration-loop.md) — many
  experiments over one warm lease. Read before the second run against the same
  project.
