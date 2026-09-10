# GPU execution reference

Use this reference for execution syntax and edge cases. The installed CLI's
`--help` output is authoritative for its complete option set. Prices are
USD/hour. Durations accept a bare integer (seconds) or a `s`, `m`, `h`, `d`
suffix.

## Global options

These may appear before the command or among its options, but never after the
literal `--` separator used by `amics run` or `amics serve`.

| Flag | Default |
|---|---|
| `--api-key KEY` | `AMICS_API_KEY`, else the stored credentials; avoid normal use because argv can leak into process listings, shell history, and CI logs |
| `--control-url URL` | `AMICS_CONTROL_URL`, `AMICS_API_BASE_URL`, else `https://api.amics.ai` |
| `--timeout SECONDS` | `30` (not applied to output streaming) |
| `--help` / `-h`, `--version` / `-v` | — |

Prefer `AMICS_API_KEY` or the stored credentials. Use `--api-key` only when a
caller can keep the process arguments private.

## `amics login`

`amics login [--no-browser]`. Writes
`$AMICS_CREDENTIALS_FILE`, else `$XDG_CONFIG_HOME/amics/credentials.json`, else
`~/.config/amics/credentials.json`. The file must stay a regular file with no
group or other permission bits or loading fails, so `chmod 600` it after any
copy.

## `amics gpu options`

Read-only. Prints a table of independent options by default; pass `--json` for a
JSON array or `--available` to omit options that are not currently launchable.
Each option is one exact GPU family, count, memory, and location with its price,
live capacity depth, observation time, and expiry. The platform does not rank
unlike families. The agent chooses using the workload's requirements and
explains the tradeoff before asking for approval.

An option is a current observation, not a reservation or provider offer ID.
After submission, every initial launch and Spot recovery queries fresh physical
capacity while preserving the run's exact GPU family, count, minimum VRAM,
location, host class, and price ceiling.

```bash
amics gpu options \
  --gpus 1 --min-vram 24 \
  --max-runtime 30m --max-hourly-price 1.50
```

| Flag | Default | Rule |
|---|---|---|
| `--available` | off | show only options launchable from live capacity or quota signals |
| `--json` | off | emit structured JSON instead of a table |
| `--gpu FAMILY` | unset | filter to one exact family |
| `--gpus N` | `1` | integer ≥ 1; GPUs on **one** machine — execution is single-node, so multi-node distributed training is out of scope |
| `--min-vram GB` | `0` | integer ≥ 0 |
| `--storage GB` | `50` | integer 1–10,000; attached disk per machine, included in the hourly price ceiling |
| `--location LOC` | unset | exactly `europe` or `united_states` |
| `--host CLASS` | `any` | exactly `datacenter` or `any` |
| `--max-hourly-price USD` | unset | decimal > 0 |
| `--max-runtime DURATION` | **`3600`** | — |

Leave `--location` unset to use capacity anywhere. Option results use `other`
for capacity outside the two explicit coarse location constraints.
The default `any` host class permits both datacenter and verified
community-operated capacity. Community hosts may have weaker physical and
operational security. Use `--host datacenter` for sensitive source or forwarded
environment values, and apply the same host constraint to discovery and execution.
Use the same `--storage` size for discovery and execution. Include model weights,
dependencies, temporary downloads, and outputs; existing compute must already
have enough disk and is not resized.

The returned `gpu_family` is a display label. Remove spaces before passing it
to `amics run --gpu` (`RTX 3090` becomes `RTX3090`). The run API accepts only
letters, numbers, `.`, `_`, and `-` in this identifier.

## `amics run`

Accepts the GPU constraint flags above, but acquisition requires an explicit
`--gpu FAMILY`, plus:

| Flag | Default | Rule |
|---|---|---|
| `--project ID` | derived from the git remote, else the path | `^[A-Za-z0-9][A-Za-z0-9._-]{0,95}$` |
| `--source PATH` | `.` | snapshot root; `~` is expanded |
| `--compute ID` | unset | use compute the user already owns |
| `--max-runtime DURATION` | `3600` | **must be ≥ 60 seconds** |
| `--keep-warm DURATION` | `0` | rejected together with `--compute` |
| `--env NAME` | none | repeatable, name only; fails if unset locally |
| `--detach` | off | leave the run executing; the server deadline is unchanged |
| `--yes` | off | approval receipt |
| `--quiet` / `--json` / `--jsonl` | human | mutually exclusive |

`--stop-compute` is **not** a `run` flag; it belongs to `amics runs cancel`.

Everything after `--` is literal argv. A bare positional form also works
(`amics run python train.py`), but prefer `--` so nothing is mistaken for a flag.

### Acquisition validation

When `--compute` is absent:

- No TTY and no `--yes` → `non-interactive acquisition requires --yes`.
- `--yes` (or no TTY) without `--max-hourly-price` → error.
- `--yes` (or no TTY) without `--max-runtime` → error.

The accepted constraints form one immutable acquisition policy for that run
generation. Do not resubmit or change families when a physical Spot offer
vanishes; reconnect to the existing run so managed recovery can continue with
fresh compatible capacity.

So a CI invocation needs all three of `--yes`, `--max-hourly-price`, and
`--max-runtime`. With `--compute ID`, none of the three is required and
`--keep-warm` is rejected. `--max-hourly-price` covers the selected compute plus
its provider-attached runtime disk; if the selected capacity exceeds it, the CLI
errors before acquiring anything. An
interactive prompt accepts only `y` or `yes`.

### Output modes

| | stage messages | process bytes | terminal result |
|---|---|---|---|
| default | stderr, `amics: …` lifecycle stages | raw, to stdout/stderr | stderr summary line |
| `--quiet` | suppressed | raw, to stdout/stderr | suppressed |
| `--json` | suppressed | **discarded** | one JSON run object on stdout |
| `--jsonl` | `{"type":"stage",…}` | `{"type":"output",…}` with `payload_base64` | `{"type":"run","run":{…}}` |

Output frames carry base64 because process bytes need not be UTF-8. All JSON has
alphabetically sorted keys.

The CLI exits with the remote exit code in **every** mode, not only `--quiet`.
`--detach` prints a bare run ID on stdout in default mode only; under `--json` or
`--jsonl` it prints an object, and under `--quiet` it prints nothing.

When a `run` fails under `--json` or `--jsonl`, the error arrives on **stdout** as
`{"code":…,"message":…,"type":"error"}`. Every other failure goes to stderr as
`amics: MESSAGE`.

## `amics runs`

The subcommand and run ID are positional and must precede any flag —
`amics runs logs --follow RUN_ID` fails.

```bash
amics runs get RUN_ID
amics runs logs RUN_ID [--cursor OPAQUE_CURSOR] [--follow] [--jsonl]
amics runs cancel RUN_ID [--generation N] [--stop-compute]
```

- `runs logs` **without** `--follow` fetches a single 500-frame page and ignores
  the next cursor, so long runs are silently truncated. Use `--follow` to reach
  the end, or page manually by passing the last frame's `cursor` back in.
- Human-readable `--follow` streams command-output frames. `--jsonl` preserves
  the structured command-output frame schema.
- Cursors are opaque and scoped to one run generation. Never construct or parse
  one; a cursor from an earlier generation is rejected.
- `runs cancel` defaults `--generation` to the run's current generation. It
  cancels the command only; `--stop-compute` also stops the machine, so use it
  only with explicit intent.

## `amics serve`

Starts a bounded HTTP service using the same snapshot, GPU, price, host, and
approval rules as an auto-acquired run.

```bash
amics serve --gpu FAMILY --max-hourly-price USD --ttl DURATION \
  [--port PORT] [--health-path PATH] [--env NAME] --yes -- COMMAND [ARG...]
```

`--ttl` is required and must be at least 60 seconds. `--port` defaults to
`8000`; `--health-path` defaults to `/health`. Supplied compute, warm leases,
and structured output modes are not supported. The printed URL accepts the
same Amics API key and forwards requests without exposing that key to the app.

```bash
amics services get SERVICE_ID
amics services stop SERVICE_ID
```

Wait for `service.status: ready` before sending traffic. The TTL stops the
service and releases its compute; `services stop` does so early.

## `amics compute stop`

```bash
amics compute stop COMPUTE_ID
```

Prints only `{"id":…,"status":…}`. Retries a transient state-change conflict up
to five times. After compute stops, its project directory and cache are deleted.

## `amics compute upload`

```bash
amics compute upload COMPUTE_ID LOCAL_FILE --to /absolute/destination/path \
  [--overwrite] [--json]
```

Uploads one local regular file to the active source or workspace while its
command continues. The destination parent must already exist. `--overwrite`
replaces an existing file; `--json` prints only the completion object, while
human progress goes to stderr. Ctrl-C cancels the upload session without
stopping compute and exits `130`.
The control plane and runtime must be updated before compute starts; an
existing running lease cannot gain uploads in place.

## Exit codes

| Code | Meaning |
|---|---|
| 0–255 | remote process exit code, or `128 + signal`, when a terminal run result reports it |
| 130 | CLI reports run status `cancelled` |
| 75 | CLI reports run status `unknown`, or a transport/5xx control-plane failure |
| 70 | CLI reports a failed run with neither exit code nor signal |
| 64 | CLI validation, parse, credential, snapshot, or 4xx error |

Remote processes can themselves return `64`, `70`, `75`, or `130`. When a run ID
exists, run `amics runs get RUN_ID` and use `status`, `exit_code`,
`termination_signal`, and `failure` to distinguish a remote process result from
a reserved CLI outcome. Without a run ID, use the reserved CLI meanings above.
For code `75`, a real run in `unknown` state needs the replay decision, while an
unreachable control plane may mean no run exists at all.

## Run states

`queued`, `acquiring`, `syncing`, `starting`, `running`, `succeeded`, `failed`,
`cancelling`, `cancelled`, `unknown`. Terminal states are `succeeded`, `failed`,
`cancelled`, and `unknown`.

Never replay an `unknown` run automatically. Read `amics runs get RUN_ID`,
inspect the retained output, and ask the user whether any non-idempotent side
effect makes a new run unsafe.

The first Ctrl-C requests cancellation of the current generation and polls status
for up to 30 seconds. A second Ctrl-C kills the local process by signal; server
state stays inspectable via `amics runs get`.

## What gets snapshotted

Inside a git repository: tracked plus untracked files after standard ignore
rules, then `.amicsignore` (gitignore syntax, including `!` negation). Outside
git: regular files under the source root. Outside Git, traversal rejects a
symbolic link before `.amicsignore` can filter it; remove or relocate the link,
or snapshot a Git worktree where the ignore rules can exclude it.

Always excluded: any path under `.aws`, `.docker`, `.git`, `.gnupg`, `.kube`, or
`.ssh`; and `.env` (plus `.env.*` except `.env.example`, `.env.sample`,
`.env.template`), `.envrc`, `.netrc`, `.npmrc`, `.pypirc`, `credentials`,
`credentials.json`, `auth.json`, and SSH private keys.

The service accepts at most 25,000 files and 1 GiB of total uncompressed snapshot
content. The CLI also rejects an individual file above 2 GB, more than 50,000
files, or more than 3.5 GB before upload; the stricter service limit is the
effective boundary. A symbolic link anywhere in the selected Git paths is a
fatal error unless `.amicsignore` excludes it; outside Git, any symbolic link is
fatal before ignore rules are applied.

Commands and warm leases may each be at most 24 hours. A run retains at most
64 MiB of output.

Repeatedly snapshotting a large dataset is the wrong shape for this tool. Keep
data in external storage and let the snapshot carry code.

## Remote environment

`$AMICS_WORKSPACE`, `$AMICS_CACHE_DIR`, `$UV_CACHE_DIR`, `$HOME/.cache`, and the
`uv` cache map into the machine's project directory. They survive only while that
compute stays warm. `--env NAME` values
are sealed server-side: run records return environment *names* only.
