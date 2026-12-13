The guardrails live in `home/dot_claude/hooks/agent-guardrails/`: the imperative shell `guardrails.py` and the pure core in `guardrails_core/`. Claude Code runs them with `uv run --script`. Pi gets the same checks through `home/dot_pi/agent/extensions/agent-guardrails/`.

## What they do

| Hook | When | Effect |
|---|---|---|
| `pre` | PreToolUse on Write/Edit/MultiEdit | Blocks a **new** suppression that has no approval note. Covers source markers (`# noqa`, `# type: ignore`, `//nolint`, `#[allow(...)]`, `@ts-ignore`, `eslint-disable`, coverage pragmas, …) and config-level ignores (ruff `ignore`, ty rules, coverage `omit` or a lower `fail_under`, Cargo `[lints]` `allow`, cargo-deny `ignore`, Biome/oxlint `off`, tsconfig strict options off, golangci `disable`/`exclusions`). Asks the user to confirm any new `approved:` note |
| `post` | PostToolUse on Write/Edit/MultiEdit | Runs the project's configured checks on the edited file (ruff + ty; golangci-lint; `cargo check` then clippy; Biome/oxlint + tsc) and returns a short report. Lint findings are for the edited file only; compile and type errors are reported anywhere |
| `bash-pre` / `bash-post` | Around Bash (and Pi `bash`/`powershell`) | Files a command changed get the same scan and checks |

An approved suppression carries the approval on the same line: `approved: <who> <YYYY-MM-DD> <reason>`. Agents may never write an approval the user didn't give.

## Toggles (`env` in `settings.json`)

| Variable | Default | Meaning |
|---|---|---|
| `AGENT_HOOK_SUPPRESSION` | `1` | Suppression scan on/off |
| `AGENT_HOOK_SUPPRESSION_MODE` | `deny` | `deny` blocks; `ask` asks the user |
| `AGENT_HOOK_APPROVAL_CONFIRM` | `1` | Ask the user to confirm a new `approved:` note |
| `AGENT_HOOK_RUFF`, `AGENT_HOOK_TY`, `AGENT_HOOK_GOLANGCI`, `AGENT_HOOK_RUST`, `AGENT_HOOK_TS` | `1` | Per-tool checks after an edit |
| `AGENT_HOOK_RUST_ALLOW` | `1` | Also block `#[allow]`/`#[expect]` in Rust |
| `AGENT_HOOK_BASH` | `1` | The Bash hooks |
| `AGENT_HOOK_SCOPE` | `file` | `file`: lint findings of the edited file only; `package`: the whole package |
| `AGENT_HOOK_FAIL_ON_WARN` | `0` | Treat warnings as failures |
| `AGENT_HOOK_MAX_LINES` | `30` | Maximum report length |

## Tests

`make check` runs ruff, ty and pytest (283 tests, including `tests/test_hook_matrix.py`: 39 toggle and suppression cases run in-process), plus the Pi adapter tests with node. `config_check.py` is the config-ignore scanner bundled as a standalone script (`make bundle`); the language templates vendor it as `tools/config-check` for `make suppressions`.
