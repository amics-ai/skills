---
name: amics
description: Run and manage bounded remote GPU workloads with Amics. Use for remote training, batch commands, LLM or HTTP serving, live GPU options, reconnection, cancellation, release, and warm-lease iteration.
---

# Amics: bounded remote GPU execution

Amics runs **one literal command** on a remote GPU, against a one-way
**snapshot** of the local project. The agent and its saved login stay local.
The selected snapshot and environment values named with `--env` go remote.

Every acquisition spends real money. The gate before acquisition is an approved
**envelope**: maximum hourly price, command runtime, host class, and a warm
reuse window when applicable.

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

1. **Shape the workload.** Settle the exact argv, GPU count, minimum VRAM,
   architecture or feature requirements, disk size, host class, and a realistic runtime.
   Set `--storage GB` for attached disk (default 50 GB; range 1–10,000 GB).
   Budget for model weights, dependencies, downloads, and outputs. Pass the
   same size to `gpu options` and `run` or `serve` so quotes include that disk.
   This selects capacity for acquisition; it does not resize existing compute
   or provide persistent storage.
   The default host class is `any`, which includes datacenter and verified
   community-operated hosts. Use `--host datacenter` when the user requests it
   or the source or environment values require datacenter-only handling.
   For Python
   dependencies, prefer a checked-in `pyproject.toml` plus `uv run`; for a
   one-run dependency use `uv run --with PACKAGE`. A package installed only
   into the remote source copy will not be present in the next snapshot.
   For one-run PyTorch dependencies, do not use `uv run --with`: it does not
   select wheels for the remote driver. For tools, use `uv tool run
   --torch-backend auto --from PACKAGE COMMAND`; for scripts, check in a shell
   script that runs `uv venv`, `uv pip install --torch-backend auto PACKAGE`,
   then `exec .venv/bin/python SCRIPT`.
   Classify the work as iterative before acquiring compute. Debugging, smoke
   testing, compatibility checks, tuning, and benchmarking are iterative when
   the result may lead to another snapshot or command. Read the iteration-loop
   reference before the first run, not after the first machine has stopped.

2. **Inspect options.** `amics gpu options` reads live capacity, mutates nothing,
   and spends nothing:

   ```bash
   amics gpu options --min-vram 24 --max-runtime 30m --json
   ```

   The result is a list, not a ranking. Compare exact families using the
   workload's real requirements, then explain the choice. Do not call GPUs
   equivalent from VRAM or price alone; architecture, precision support,
   bandwidth, and workload behavior may differ. Report `gpu_family`,
   `gpu_memory_gb`, `location`, `hourly_price_microusd`, `live_capacity_depth`,
   and `valid_until` for the relevant options.
   Treat these results as observations, not reservations. Acquisition and Spot
   recovery resolve fresh machines against the approved GPU family, count,
   minimum VRAM, location, host class, and price ceiling. They may select a
   different machine or backing provider, but never a different GPU family.
   When datacenter-only handling is required, pass `--host datacenter` here and
   on `amics run` so discovery and acquisition use the same constraint.

   Catalog `gpu_family` values are display labels. Before acquisition, remove
   spaces to form the `--gpu` identifier (`RTX 3090` becomes `RTX3090`; `RTX PRO
   6000 Blackwell` becomes `RTXPRO6000Blackwell`). Do this before the first
   `amics run`; do not submit the display label and retry after validation.

3. **Inspect readiness before spending.** Trace the exact entry point through
   its imports, optional features, configuration, and setup commands. Compare
   those requirements with the dependency manifest, lockfile, Python version,
   system packages, and GPU requirements for the remote target. Local work is
   source and configuration inspection, plus checks that the local platform
   supports without installing the workload's runtime. Use the project's
   package manager to resolve for the remote OS and architecture where
   supported. Running the workload locally is not a prerequisite: a MacBook
   needs neither NVIDIA hardware nor CUDA nor locally importable GPU packages.
   Classify checks requiring the target runtime or hardware as remote-only,
   rather than treating their absence locally as a blocker.
   Check that the entry point, manifests, local dependencies, and required
   configuration survive the snapshot rules in the GPU execution reference.
   Confirm required environment values are present by name without printing
   them, and identify how remote data and model weights will be accessed.
   **Parallelize independent asset downloads.** When preparing setup for any
   workload, download independent models, datasets, and other files concurrently,
   starting with four transfers. Prefer the downloader's existing concurrency
   support; for direct HTTP files, curl supports `--parallel --parallel-max 4`.
   Keep dependency-ordered installation steps sequential and account for nested
   downloader concurrency. Preserve authenticated access, bounded retries, and
   a nonzero setup exit if any required download fails. Download to temporary
   paths, validate expected checksums when available, then rename completed files
   into place; reuse only verified cached files. Wait for every required asset
   before starting the workload. Lower concurrency if rate limits or disk/network
   contention appear; measure setup time before increasing it.
   Prepare the project's smoke command, or the smallest bounded check of the
   actual workload, for remote execution in step 5. Report **passed**
   (inspection evidence or command and result), **blocked**
   (concrete failure), and **remote-only** (check deferred to the GPU).
   This step is complete when feasible local checks pass, known blockers are
   fixed in the local source or dependency declarations, and each remote-only
   check has a bounded execution plan. Local success is not GPU verification.

4. **Get the envelope approved.** Ask for an explicit maximum hourly price,
   maximum runtime, and host class, plus a warm-lease duration when the work is
   iterative. This step is done only when the user or a standing project policy
   fixes every applicable field. State the maximum exposure: hourly ceiling
   multiplied by command runtime plus warm duration. A request to see what is
   available carries no approval to acquire.

5. **Smoke-test new or changed workloads.** Remote setup and checks are paid;
   include them in the approved runtime and lease window. In the environment
   that will execute the workload, check installed dependency consistency,
   import the packages used by the selected code path, and execute one
   representative unit: for training, load a sample and run a forward/backward
   step; for inference, load the model and generate a small output. Exercise
   required native extensions and precision modes. GPU detection alone does
   not complete this step; require successful execution and valid output.
   Gate the full command on smoke-test success in the same invocation where
   practical. For separate runs, follow the iteration-loop reference to reuse
   the approved warm compute and reproduce the tested dependency versions.
   For `serve`, validate startup in its own environment and send a small real
   request after readiness before sending full traffic; `serve` cannot reuse
   warm compute. On failure, inspect retained output, fix the local source or
   setup, and rerun the affected checks within the envelope. Revalidate after
   relevant code, dependency, model, runtime, or GPU changes.

6. **Run within the envelope.** `--yes` is the **receipt** for approval that already
   happened; it never manufactures approval.

   ```bash
   amics run \
     --gpu CHOSEN_GPU_IDENTIFIER --min-vram 24 \
     --max-hourly-price 1.50 --max-runtime 30m \
     --yes \
     -- uv run train.py
   ```

   Invoke this from the project directory — the source root defaults to `.`.
   Everything after `--` is passed literally; reach for `-- sh -lc '...'` only
   when pipes, redirects, or shell expansion are genuinely intended.
   For iterative work, put the approved `--keep-warm` on the first real run,
   retain its `compute_id`, and pass `--compute COMPUTE_ID` on retries. Never
   reacquire while that approved lease remains usable.

7. **Read the outcome.** Default output streams the remote process's raw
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

8. **On interruption, reconnect — never resubmit.** A second `amics run` buys a
   second machine and may execute the command twice. Reattach with
   `amics runs logs RUN_ID --follow` and inspect with `amics runs get RUN_ID`.

For an HTTP or LLM server, use `amics serve` instead of `amics run`. Get the
same price and host approval, require an explicit TTL, and make the command bind
its application port (default `8000`):

```bash
amics serve --gpu CHOSEN_GPU_IDENTIFIER \
  --max-hourly-price 1.50 --ttl 8h --yes -- \
  uv tool run --torch-backend auto --from vllm vllm serve Qwen/Qwen3-8B --port 8000
```

The command prints an authenticated base URL. Poll `amics services get
SERVICE_ID` until `service.status` is `ready`; use `amics services stop
SERVICE_ID` for early release. Requests use the local Amics API key, which is
removed before forwarding to the application.

## Invariants

- **Never replay an `unknown` run automatically.** Its command may already have
  executed. Read `amics runs get RUN_ID` and the retained output, then ask the
  user whether any non-idempotent side effect makes a fresh run unsafe.
- **Forward secrets only by name.** `--env HF_TOKEN` sends the local value
  without recording it. It does not hide the value from the remote host. Never
  place a credential in argv, and never add agent, git, SSH, or cloud credentials
  to the source.
- **All verified hosts are the default.** This includes community-operated
  machines, which may have weaker physical and operational security. Use
  `--host datacenter` for sensitive source or secrets, or when the user asks for
  datacenter-only capacity.
- **Capacity is refreshed without changing the approved shape.** Do not pin or
  infer a physical offer from `gpu options`, and do not widen the GPU family,
  location, host class, or price ceiling after a failed acquisition.
- **The snapshot is one-way and immutable for a run.** Remote changes never
  return to the local tree and are never the next run's input. Amics is not a
  local CUDA device, an SSH session, or a mounted filesystem.
- **Auto-acquired compute stops after the command.** Extend it only with a
  bounded `--keep-warm` lease. Compute the user supplied via `--compute ID` is
  never stopped implicitly.
- **`--json` drops all remote process output.** It emits only the terminal run
  object. Use default output or `--quiet` whenever the process bytes matter.

## References

- [references/gpu-execution.md](references/gpu-execution.md) — execution flags,
  output recovery, run states, snapshot behavior, and limits. Read the relevant
  section when a request needs flags or recovery behavior not covered above.
- [references/iteration-loop.md](references/iteration-loop.md) — many
  experiments over one warm lease. Read before the first acquisition whenever
  a changed snapshot or command may need a retry.
