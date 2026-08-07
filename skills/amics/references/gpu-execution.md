# GPU execution reference

Every default, enum, and validation rule below is enforced by the CLI. Prices are
USD/hour. Durations accept a bare integer (seconds) or a `s`, `m`, `h`, `d`
suffix.

## Global options

These must appear **before** the command word (`amics --timeout 60 run …`, never
`amics run --timeout 60`).

| Flag | Default |
|---|---|
| `--api-key KEY` | `AMICS_API_KEY`, else the stored credentials; avoid normal use because argv can leak into process listings, shell history, and CI logs |
| `--control-url URL` | `AMICS_CONTROL_URL`, `AMICS_API_BASE_URL`, else `https://api.amics.ai` |
| `--timeout SECONDS` | `30` (not applied to output streaming) |
| `--help` / `-h`, `--version` / `-v` | — |

Prefer `AMICS_API_KEY` or the stored credentials. Use `--api-key` only when a
caller can keep the process arguments private.

## `amics login`

`amics login [--no-browser]`. `--no-browser` must be the next token. Writes
`$AMICS_CREDENTIALS_FILE`, else `$XDG_CONFIG_HOME/amics/credentials.json`, else
`~/.config/amics/credentials.json`. The file must stay a regular file with no
group or other permission bits or loading fails, so `chmod 600` it after any
copy.

## `amics gpu recommend`

Read-only. Always prints one JSON object; it has no output-mode flags. Success
returns the recommendation. Failure returns an error object on stdout. When an
explicit family is unavailable and another family satisfies the remaining
constraints, the error includes that live recommendation as `alternative`.
Present it to the user or re-run with `--gpu auto`; never acquire the alternative
without the normal price and runtime approval.

```bash
amics gpu recommend \
  --gpu auto --gpus 1 --min-vram 24 \
  --preference balanced --max-runtime 30m --max-hourly-price 1.50
```

| Flag | Default | Rule |
|---|---|---|
| `--gpu FAMILY` | `auto` | `auto` means no family constraint |
| `--gpus N` | `1` | integer ≥ 1; GPUs on **one** machine — execution is single-node, so multi-node distributed training is out of scope |
| `--min-vram GB` | `0` | integer ≥ 0 |
| `--location LOC` | unset | exactly `europe` or `united_states` |
| `--preference P` | `balanced` | exactly `balanced`, `cost`, or `speed` |
| `--max-hourly-price USD` | unset | decimal > 0 |
| `--max-runtime DURATION` | **`3600`** | — |

## `amics run`

Accepts every `gpu recommend` flag above, plus:

| Flag | Default | Rule |
|---|---|---|
| `--project ID` | derived from the git remote, else the path | `^[A-Za-z0-9][A-Za-z0-9._-]{0,95}$` |
| `--source PATH` | `.` | snapshot root; `~` is expanded |
| `--compute ID` | unset | use compute the user already owns |
| `--workspace ID` | unset | attach a durable workspace; may combine with `--compute` |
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

So a CI invocation needs all three of `--yes`, `--max-hourly-price`, and
`--max-runtime`. With `--compute ID`, none of the three is required and
`--keep-warm` is rejected. `--max-hourly-price` covers the selected compute plus
its provider-attached runtime disk plus any attached workspace's storage rate; if
the recommendation exceeds it, the CLI errors before acquiring anything. An
interactive prompt accepts only `y` or `yes`.

### Output modes

| | stage messages | process bytes | terminal result |
|---|---|---|---|
| default | stderr, `amics: …` | raw, to stdout/stderr | stderr summary line |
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
- Cursors are opaque and scoped to one run generation. Never construct or parse
  one; a cursor from an earlier generation is rejected.
- `runs cancel` defaults `--generation` to the run's current generation. It
  cancels the command only; `--stop-compute` also stops the machine, so use it
  only with explicit intent.

## `amics compute stop`

```bash
amics compute stop COMPUTE_ID
```

Prints only `{"id":…,"status":…}`. Retries a transient state-change conflict up
to five times. After compute stops, its default project directory and cache are
deleted; any attached durable workspace survives and keeps billing.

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

Hard limits: 50,000 files, 2 GB per file, 3.5 GB total. A symbolic link anywhere
in the selected Git paths is a fatal error unless `.amicsignore` excludes it;
outside Git, any symbolic link is fatal before ignore rules are applied.

Repeatedly snapshotting a large dataset is the wrong shape for this tool. Keep
data in a durable workspace or external storage and let the snapshot carry code.

## Remote environment

`$AMICS_WORKSPACE`, `$AMICS_CACHE_DIR`, `$UV_CACHE_DIR`, `$HOME/.cache`, and the
`uv` cache map into the machine's project directory. They survive only while that
compute stays warm, unless a durable workspace is attached. `--env NAME` values
are sealed server-side: run records return environment *names* only.
