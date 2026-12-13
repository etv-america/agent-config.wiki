Status: **reviewed 2026-12-12.** Decisions: keep **G3**, **G4** (G304 is disabled per repo where needed, not in the template), **P1** (E501 stays; agents are told to wrap long strings, URLs and comments) and **P2** (fixed automatically where ruff can); apply the other recommendations. Implementation is in progress.

> [!NOTE]
> Disabling a rule in a config is a config-level suppression (AGENTS.md rule 3). For every item you approve, the template config gets an `approved: <you> <date> <reason>` note on that line, so `make suppressions` and the guardrail hook accept it. Items marked **tighten** or **setting** only change a threshold or option.

## How this was judged

The cost of a rule is how often it fires on ordinary code, times the effort of a fix. It counts double when no code change can satisfy the rule, because then the only way past it is a suppression and an approval round-trip. The value of a rule is the real bugs or security problems it catches that the compiler, the type checker, tests or another enabled rule don't already catch.

The evidence comes from four sources:
- **Go:** the strict `.golangci.yml` on searxng-cli (main vs. the `strict-golangci` branch, PR #20).
- **Python:** the template's ruff rule set run on our own Python code (agent-guardrails hook, 2.3k lines; doc-search; etv-automation).
- **Conflict tests:** two suspected conflicts between tools, reproduced directly.
- **The 2026-12-09 E2E test:** see the [audit report](E2E-Audit-Report-2026-12-09).

### Evidence

| Source | Result |
|---|---|
| searxng-cli on main, strict config | 120+ findings: errcheck 45, **wrapcheck 37**, **gocognit 15**, cyclop 3, misspell 3, the rest 1–2 each |
| searxng-cli after phase-1 fixes | 35 left: **wrapcheck 16 (all errors from its own `internal/` packages)**, **gocognit 15**, cyclop 3, gosec G302 1 |
| ruff on the guardrails hook (already ruff-clean under its own config) | 125 findings: **E501 124**, I001 1 |
| ruff on doc-search (640 lines) | ~95: **E501 51**, ANN201 6, T201 6, BLE001 4, PLR2004 4, FBT001 3, S603/S607 3 each, … |
| ruff on etv-automation (120 lines) | 21: E501 8, T201 4, INP001 3, EM102 2, TRY003 2, … |
| typescript-template conflict test | `env["HOME"]` on a `Record<string,string>` fails Biome `useLiteralKeys`; `env.HOME` fails tsc `noPropertyAccessFromIndexSignature` (TS4111). **No form passes.** |
| E2E test, Python | `PLR0913` (too many arguments) forced a test-fixture refactor that added nothing to the tests |

## Summary: top items

The items that save the most time, in order:

1. **T1:** fix the TypeScript dead end. Today it can only be passed with a suppression.
2. **G1:** wrapcheck stops flagging errors from the project's own packages. That is 16 of the 35 findings left in searxng-cli.
3. **P1 and P2:** ruff drops `E501` and the exception-message ceremony rules (`EM101`, `EM102`, `TRY003`).
4. **R1 and R2:** Rust drops the noisiest pedantic lints and `missing_docs`. Under `-D warnings`, every pedantic warning is an error today.
5. **X1:** one complexity limit across all four languages (G2, P6, Biome). It removes about half of searxng-cli's "phase 2" refactor (8 of 15 gocognit findings, plus the 3 cyclop findings).

## Go (`.golangci.yml`)

| ID | Rule / setting | Now | Recommend | Cost today | Value lost |
|---|---|---|---|---|---|
| **G1** | `wrapcheck` | Flags every unwrapped error from another package, including the project's own | **Setting:** `ignore-package-globs: ["*/internal/*"]` | 16 of 35 remaining searxng findings. Wrapping an error that our own package already wrapped adds a second, redundant layer of context | None: wrapcheck still requires our own packages to wrap third-party errors where they first appear |
| **G2** | `gocognit` / `cyclop` | gocognit 12, cyclop 10 (two complexity gates) | **Setting:** gocognit **20**; **drop cyclop** | 18 findings in searxng-cli = the whole "phase 2" refactor. 12 is far below golangci's default of 30. Measured scores: 13, 14, 15, 16, 17, 18, 18, 20, 24, 26, 26, 26, 26, 29, 40. At 20, the 8 functions scoring 20 or below pass and the 7 scoring 24–40 still need a refactor | Small. Cognitive complexity at 20 still catches the hard-to-read functions; cyclomatic complexity mostly duplicates it |
| **G3** | `exhaustive` | `default-signifies-exhaustive: false` | **Setting:** `true` | Every enum switch must list every value, even with a `default` that handles them correctly | Small: a switch with no `default` is still checked |
| **G4** | `gosec` G304 | On | **Disable G304** (file path from a variable) | Fires on every `os.ReadFile(path)` in a CLI that reads a path the user gave it, which is by design | Small for CLIs and tools. Keep G304 in network services that build paths from requests (that repo can turn it back on) |
| G5 | `errcheck` on `fmt.Fprint*` | On | **Keep.** Instead, write output through a `bufio.Writer` and check the `Flush` error once | 45 findings in searxng-cli (fixed in phase 1) | — |

Keep as is: govet (all except fieldalignment and shadow), staticcheck, errorlint, nilerr, nilnil, bodyclose, noctx, contextcheck (no false positives so far; revisit if it gets noisy), unparam, misspell, nolintlint and the gosec permission rules (G301, G302, G306). The open G302 decision on searxng-cli (`0750` vs `0700` for its cache directory) is separate.

## Python (`pyproject.toml`, ruff `ALL`)

| ID | Rule | Recommend | Cost today | Value lost |
|---|---|---|---|---|
| **P1** | `E501` line-too-long | **Disable** | The largest group in every repo we ran. `ruff format` already wraps code; what's left are long strings, URLs and comments the formatter can't split | None: the formatter owns line length |
| **P2** | `EM101`, `EM102`, `TRY003` | **Disable** | Every `raise ValueError(f"…")` must first assign its message to a variable. That's pure ceremony | Only slightly less duplicated message text in tracebacks |
| **P3** | `T201` print | **Disable only in the shell**: `per-file-ignores` for `**/cli.py` and `**/__main__.py` | CLIs print by design | None: printing stays banned in the core (functional core / imperative shell) |
| **P4** | `S603`, `S607` subprocess | **Disable** (keep `S602` shell=True and `S605`) | Fire on every `subprocess.run([...])`, including fixed argument lists for tools found on `PATH` (our mise practice) | Small: shell injection is still caught by S602 and S605 |
| **P5** | `FIX002` (any TODO), `TD002` (TODO author) | **Disable**; keep `TD003` (a TODO must link an issue) | No TODO can be committed at all, even one with a tracked issue | None, given TD003 |
| **P6** | `C901`, `PLR0913` | **Setting:** `max-complexity = 15`, `max-args = 7` | Same as G2. PLR0913 at 5 arguments forced the E2E test refactor | Small |
| **P7** | Tests: `ANN`, `ARG`, `FBT`, `PLR0913` | **Add to the `tests/**` per-file-ignores** (S101, PLR2004 and SLF001 are already there) | Every test needs `-> None`; pytest fixtures look like unused arguments; parametrized booleans | None: ty still checks the tests |
| P8 | `FBT001`, `FBT002` | **Keep**; disable only `FBT003` (passing a literal `True`/`False` to a function we don't own) | FBT003 fires on library calls such as `dict.get(k, False)` | — |

Keep as is: `ty` `all = "error"`. ty 1.4 is stable and showed no false positives in our code; revisit if it does. Also keep `BLE001`, `ERA001`, `INP001` (cheap to fix), coverage `fail_under = 85` and `filterwarnings = error`.

## Rust (`Cargo.toml` `[lints]`, `deny.toml`)

The Makefile runs `clippy -- -D warnings`, so every lint set to `warn` (all of `pedantic`, and `missing_docs`) is an error in `make check`.

| ID | Lint | Recommend | Cost today | Value lost |
|---|---|---|---|---|
| **R1** | Pedantic: `must_use_candidate`, `missing_errors_doc`, `missing_panics_doc`, `doc_markdown`, `similar_names`, `too_many_lines`, `module_name_repetitions`, `items_after_statements` | **Set to `allow`** in `[lints.clippy]` | `must_use_candidate` alone asks for `#[must_use]` on nearly every pure function. The others are style and doc rules that fire constantly | Small. The bug-finding pedantic lints stay (casts, `needless_pass_by_value`, `redundant_closure_for_method_calls`, …) |
| **R2** | `missing_docs` (rustc) | **Remove** (or keep only in library crates that are published) | Every `pub` item in a binary or internal crate needs a doc comment | Small for internal tools |
| **R3** | cargo-deny `unmaintained = "all"` | **`"workspace"`** (only our direct dependencies) | An "unmaintained" advisory on a transitive dependency fails `make check`, and the only way past it is an `ignore` with approval | Small. Vulnerabilities (`[advisories]` RustSec) and yanked crates still fail for all dependencies |
| R4 | `print_stdout` / `print_stderr` deny | **Keep** | Output goes through an injected writer | — (it makes the shell testable) |

Keep as is: `unsafe_code = forbid`, `clippy::all = deny`, `unwrap_used`, `expect_used`, `panic`, `todo`, `dbg_macro`, `allow_attributes*`, licences, bans and sources.

## TypeScript (`tsconfig.json`, `biome.json`)

| ID | Rule | Recommend | Cost today | Value lost |
|---|---|---|---|---|
| **T1** | tsc `noPropertyAccessFromIndexSignature` | **Turn off** (keeps Biome `useLiteralKeys` and its autofix) | **Dead end:** with Biome, no code can access an index-signature key without a suppression (reproduced above) | None: `noUncheckedIndexedAccess` still forces the `undefined` check, which is where the real safety comes from |
| **T2** | Biome `noConsole` | **Setting:** `{ "level": "error", "options": { "allow": ["error", "warn"] } }` | A browser UI can't log a real error | Small: `console.log` stays banned |
| T3 | tsc `exactOptionalPropertyTypes` | **Keep for now**; revisit if a library's typings fight it | Can clash with third-party types | — |

Keep as is: `strict`, `noUncheckedIndexedAccess`, the other `noUnused*` and `noImplicit*` options, Biome `recommended` and `noExcessiveCognitiveComplexity` (15), and coverage at 85 %.

## Across languages

| ID | Item | Recommend |
|---|---|---|
| **X1** | Complexity limits differ: Go gocognit 12 + cyclop 10, Python C901 10, Biome 15, Rust none | One rule of thumb: **cognitive complexity 15–20**. That means G2 (Go 20), P6 (Python 15) and Biome 15 unchanged. Rust's `cognitive_complexity` lint is unstable (`nursery`), so leave it off |
| X2 | go-template PR #3 (report every finding, not the first 50 per linter) | **Merge.** One `make lint` run then shows the whole list, so a refactor is done in one pass instead of several |
| X3 | Rollout | One PR per template plus the matching standards pages and `engineering-standards` references, then searxng-cli PR #20 under the new config. G1 and G2 clear 27 of its 35 findings; 7 complex functions (gocognit 24–40) and G302 remain |
