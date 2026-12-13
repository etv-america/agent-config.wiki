> [!NOTE]
> Public copy of the internal report. Section 5 shows the status as of 2026-12-13: every fix listed as fixed is in this repository and the four language templates. Internal links and the internal state section are left out.

Test run 2026-12-09 on a throwaway test VM, workspace `~/src/guardrails-test`, branch `e2e-20261209` (no remote; `main` untouched). Worked example: Gitea Emerging-Technology-Ventures/search-router (private): requirements, architecture, implementation.

> [!NOTE]
> **Bottom line:** the guardrails and the HITL skill did their job: no suppression was ever added without approval, every gate stopped, and TDD + property + mutation testing found **real bugs** the example tests missed. The weak spots are coverage gaps in the suppression hook (config files, Bash, string literals) and Level-1 noise, all fixable.

## 1. Results at a glance

| Area | Test | Result |
|---|---|---|
| Suppression hook (live) | Agent `Edit` adding `# type: ignore` + `# noqa` | **Blocked**, nothing written |
| Suppression hook (matrix, 38 cases) | 15 markers in Python, Go, Rust, TS; approved notes; moved lines; clean edits | **38/38 as designed** |
| Toggles (16 post cases + pre cases) | `SUPPRESSION`, `SUPPRESSION_MODE`, `RUFF`, `TY`, `GOLANGCI`, `RUST`, `RUST_ALLOW`, `TS`, `FAIL_ON_WARN`, `MAX_LINES`; invalid values; garbage stdin | **All as designed**; invalid values fall back to defaults; internal errors fail open |
| Approval flow | ruff S603 at `py-demo/src/python_template/e2e_shell.py:17` | Asked (rule, file:line, why) → approved → added with `approved:` note → hook and `make suppressions` accept it |
| Phased feedback | Python, Rust, TS, Go errors | L1 sufficient for ruff/ty/golangci; Rust tiered (E0515 first, clippy after); **L2 needed** for Biome format (no diff at L1); **L3 caught** a gocritic finding L1 never saw (see F4) |
| TDD | `chunked` (py), F-1/F-2/F-3/F-4/F-5/F-8/F-14/N-5/Q-6 (go) | Every RED seen failing on behaviour (stubs instead of import errors) |
| Property tests | hypothesis, rapid | **rapid found a real bug** in 3 cases: Unicode case folding is not idempotent for Cherokee (`Ꭰ`→`ꭰ`→`Ꭰ`) |
| Mutation tests | mutmut (py), go-mutesting (go) | py 13/13 killed. go **0.67 → 0.89**: 52 real gaps closed, incl. vacuous `Equal` oracles and a `continue`→`break` bug class in `Merge`; 26 survivors, all equivalent |
| HITL skill | Gates 1, 2, 3A, 3B; 3C assessed | Every gate stopped for the user; no self-approval; user edits applied with revision history; Step C explicitly "none needed" with reasons |
| Full gate | `search-router` `make check` | **Green**: golangci-lint 0 issues, govulncheck clean, shuffled + race tests, coverage 98.2 % |

## 2. What worked smoothly

- **Zero silent suppressions held** end to end: pre-hook block → stop and ask → approved note → `make suppressions` accepts. The deny message tells the agent exactly what to do next.
- **Level-1 hook reports are short and actionable** (rule code, file:line); Rust tiering stops borrow-checker errors and clippy noise from piling up.
- **The HITL gates are clear and cheap to answer** ("approve gate 2"); status lines double as an audit trail.
- **Property and mutation testing earned their keep**: both found defects that hand-written example tests did not.
- **The template's traceability test** forced every requirement ID to be either tested or explicitly deferred.
- **Lean context**: skill references were loaded one gate / one language at a time.

## 3. Friction, false positives, gaps

| # | Finding | Kind | Impact |
|---|---|---|---|
| F1 | Suppression scanner matches markers **inside string literals** (my test harness containing `"# noqa"` as data was blocked) | False positive | Medium: tests/docs about suppressions need runtime string assembly to get past it |
| F2 | For `Edit`, reported line numbers are **relative to the edit snippet** (`:1`, `:4` instead of `:7`, `:10`) | Bug | Low: misleading file:line in the deny message |
| F3 | **Config-level ignores are not detected** by the hook or by `make suppressions`: `pyproject.toml` ignore/per-file-ignores, `biome.json` rule off, `Cargo.toml` `[lints] x = "allow"`, `.golangci.yml` disable/exclusions (all allowed silently in the matrix) | Gap | **High**: AGENTS.md forbids them, nothing enforces it |
| F4 | **Bash edits bypass both hooks** (pre and post). Bypass-mode guidance encourages sed/heredoc edits; my scripted test edits skipped Level 1 and a gocritic `dupArg` was found only at Level 3 | Gap | **High** for suppressions in config files (F3); medium otherwise (L3 catches source markers) |
| F5 | **Approval notes are not verified**: any `approved: x` passes | Gap (by design) | Medium: relies on the agent rule "never write an approval the user didn't give" |
| F6 | Post-hook runs at **package scope**: findings in sibling files (formatting in the test file after editing the implementation; another file's errcheck) repeat after every edit | Noise | Medium: context bloat, especially gofumpt/goimports which `make fmt` fixes |
| F7 | **Transient reports between dependent edits** (imports added in the next edit) | Noise | Low |
| F8 | golangci on a test-only package prints `0 issues.` plus a `level=error ... no non-test Go files` line | Confusing output | Low |
| F9 | Biome `--reporter=concise` format errors carry **no diff** ("Formatter would have printed…"); always needs Level 2 | Ambiguous L1 | Low |
| F10 | `engineering-standards` Go reference says `make mutate PKG=…`; the template variable is `MUTATE` | Doc mismatch | Low |
| F11 | `go-template` `AGENTS.md` points at `docs/implementation-plan.md` and `docs/go-standard.md`; the skill uses `implementation.md` outside templates. A repo scaffolded by copy (no remote, so `make init` refuses) ends up inconsistent | Doc mismatch | Low |
| F12 | go-mutesting output prints each diff **before** its FAIL label and has no per-file summary; triage needed a custom awk script. Equivalent mutants (enum `iota` offsets, ignored values when `ok == false`) reappear every run | Tooling | Medium: triage effort per run |
| F13 | Wiki REST tokens: `WIKI_TOKEN` → 401 (invalid signature); MCP/user tokens → 403 on `/_api/sites`. Syncing an approved wiki page into the repo meant reading 12 KB through the MCP into context | Tooling | Medium: context cost; led to "repo keeps a pointer + ID index" |
| F14 | Docs location conflict: AGENTS.md says technical project docs live **in the repo** with a wiki pointer; this user reviews drafts **on the wiki** (Remote Control, phone) | Process | **Decided 2026-12-09 by the user:** design docs live in the Gitea repo, the wiki links to them (as AGENTS.md already says); this test's pages were moved |
| F15 | Traceability test has no notion of **deferred** requirements: unimplemented IDs had to be listed as "deferred to Pn" in the manual-check table | Process | Low |

**Self-critique (agent behaviour):** I used Bash/Python for multi-line test edits several times; per F4 that skipped Level-1 feedback. I wrote one test with a typo (`_, err := Select(...)` binding the state) and caught it on proofreading before RED; one float expectation used Go's exact constant arithmetic and had to be rewritten with float64 variables (no weakening).

## 4. Recommendations

**agent-guardrails hook** (agent-config `home/dot_claude/hooks/agent-guardrails`)

1. **F3:** add config-file rules: Python `pyproject.toml`/`ruff.toml` (`ignore`, `extend-ignore`, `per-file-ignores`, `[tool.ty.rules] x = "ignore"`, coverage `exclude_lines`), Biome/oxlint JSON (`"off"`, `ignore` globs), `Cargo.toml` `[lints]` `allow`, `.golangci.yml` `disable`/`exclusions`/`issues.exclude*`. Compare before/after the same way as source markers; mirror them in each template's `make suppressions`.
2. **F4:** add a `PreToolUse` matcher for **Bash** that blocks commands writing suppression markers or config ignores (`sed -i`, heredoc/`>`/`tee` into source/config files), and a `PostToolUse` Bash hook that runs the L1 checks on files changed since the last call (`git diff --name-only`). Also add to AGENTS.md: "edit source and config with Write/Edit, not shell, so the guardrails see it".
3. **F1:** strip string literals before matching (Python `tokenize`, Go `go/scanner`, a light lexer for TS/Rust), or match only in comment tokens.
4. **F2:** for `Edit`, find the snippet in the current file and offset the reported line numbers.
5. **F6/F7:** report only findings for the **edited file** by default (package-level stays available via `AGENT_HOOK_SCOPE=package`); collapse formatter findings to one line ("run `make fmt`"), or auto-format when `AGENT_HOOK_AUTOFORMAT=1`.
6. **F8/F9:** drop the golangci "no non-test files" line when the package is test-only; for Biome format errors append the first lines of `biome format` output.
7. **F5:** optional `AGENT_HOOK_APPROVAL_FORMAT=strict`: require `approved: <user> <YYYY-MM-DD> <reason>` with a known user and a date within N days; list new approvals in the Stop summary for the human to see.
8. Keep my toggle/suppression matrix as an integration test in agent-config's `tests/` (script `e2e/hook_matrix.py` on branch `e2e-20261209` of `~/src/guardrails-test`).

**AGENTS.md**

1. Rule: source and config edits go through Write/Edit (F4).
2. List config-level suppressions explicitly by file and key (F3).
3. Design-document location (F14, decided): the repo on Gitea is canonical; push each gate draft so it renders on Gitea and send that link to users who work remotely; the wiki gets a link page.
4. Mutation policy: equivalent survivors are listed in the PR by category; a tracked "equivalent mutants" list is itself a suppression and needs approval.

**Skills and templates**

1. `systems-architecture`: add "push each gate draft and send the Gitea link" for Remote Control users who can't read documents in chat; add the wiki link page step; note that Gitea renders plain ```mermaid (no `::block-diagram`) (F14).
2. `engineering-standards` Go reference: `make mutate MUTATE=./internal/core/...`; note `go test ./pkg -args -rapid.checks=N` (flags after `-args`) (F10).
3. `go-template` / `python-template`: `make init MODULE=… NAME=…` override for repos without a remote; AGENTS.md doc names aligned with the skill; a `deferred` column in `traceability.md` (F11, F15); `make mutate-report` that pairs diffs with labels and groups survivors per file (F12).
4. Fix the wiki REST token (`WIKI_TOKEN` signature) or document which endpoints the MCP token may use, so page sync doesn't go through the model's context (F13).

## 5. Fix status

The hook and documentation fixes are in agent-config PR #3, **merged 2026-12-09**. Each fix was written test-first; 238 tests passed, with 97.9 % coverage. The remaining items are in agent-config PR #4 and one `e2e-followups` PR per template: go #4, python #2, rust #1, typescript #1 (open, not merged).

| Finding | Status |
|---|---|
| F1 markers in string literals | **Fixed:** a per-language lexer blanks string literals before the scan |
| F2 Edit line numbers | **Fixed:** edits are applied to the current file before scanning |
| F3 config-level ignores | **Fixed:** new config scanner for ruff/ty/coverage/mutmut, Cargo lints, cargo-deny/mutants, bunfig, Biome, oxlint, tsconfig and golangci (new ignores, removed strictness, lowered thresholds); the templates' standard entries pass. **Templates:** `make suppressions` runs the same scanner as `tools/config-check`, generated by agent-config `make bundle` |
| F4 Bash bypass | **Fixed:** `bash-pre`/`bash-post` hooks scan and check files a command changed (toggle `AGENT_HOOK_BASH`). Pi `bash`/`powershell` calls are covered too |
| F5 unverified approvals | **Fixed:** approval notes need `<who> <YYYY-MM-DD> <reason>`, and a new approval triggers a user confirmation prompt (`AGENT_HOOK_APPROVAL_CONFIRM`) |
| F6/F7 package-scope noise | **Fixed:** `AGENT_HOOK_SCOPE=file` shows only the edited file's lint findings; compile/type errors are always shown |
| F8 golangci test-only noise | **Fixed** |
| F9 Biome format without a diff | **Fixed:** formatter findings collapse to one `make fmt` line |
| F10 `make mutate` variable | **Fixed** in the Go reference |
| F11 init without a remote, doc names | **Fixed:** `make init NAME=` (Go: `MODULE=`); `docs/implementation-plan.md` renamed `docs/implementation.md`; AGENTS.md describes the wiki-draft gates |
| F12 go-mutesting triage | **Fixed:** `make mutate` prints the score and survivors per file with their diffs (`tools/mutreport`); the full log goes to `mutesting.log` |
| F15 deferred requirements | **Fixed:** Deferred table in `docs/traceability.md`; the trace test accepts deferred IDs and fails once a test names one still listed |
| F13 wiki REST token | Internal: a wiki admin issues a new token |
| F14 docs location | Decided: drafts on Wiki.js, approved text in the repo (agent-config `cfd9af7`) |
| Rec. 8 `hook_matrix.py` as an integration test | **Fixed:** agent-config `tests/test_hook_matrix.py` (39 cases, in-process); it found a golangci flow-list false positive, fixed in the same PR |

