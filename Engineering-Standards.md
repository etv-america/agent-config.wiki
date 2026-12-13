Every new project starts from one of four templates. Each one ships the same gates, and `make check` must pass before a merge.

| Language | Template | Used for | Lint and type checks | Tests |
|---|---|---|---|---|
| Go | [go-template](https://github.com/etv-america/go-template) | Single-binary tools and services | golangci-lint v2 (strict), govulncheck | `go test -shuffle`, race, rapid, go-mutesting, 85 % coverage |
| Python | [python-template](https://github.com/etv-america/python-template) | Data/ML, Python-first SDKs, hooks, prototypes | ruff `ALL`, ty `all = error`, pip-audit | pytest + hypothesis, mutmut, 85 % branch coverage |
| Rust | [rust-template](https://github.com/etv-america/rust-template) | Performance- or safety-critical cores, WebAssembly | clippy (`all` deny, `pedantic`), cargo-deny | proptest, cargo-mutants, 85 % line coverage |
| TypeScript | [typescript-template](https://github.com/etv-america/typescript-template) | The web/UI layer only | Biome, strict `tsconfig`, bun audit | bun test + fast-check, StrykerJS, 85 % coverage |

Each template's `docs/<language>-standard.md` is the full standard.

## Rules that apply to all four

1. **Functional core, imperative shell:** pure logic and immutable values in the core, I/O at the edge.
2. **Red-green-refactor TDD:** property tests for the core, mutation tests on critical pure logic.
3. **Zero silent suppressions:** `make suppressions` and the [[guardrail hooks|Guardrail-Hooks]] reject any ignore that lacks an approval note.
4. **Requirements traceability:** every requirement ID in `docs/requirements.md` is named by a test or a manual check, or listed as deferred.
5. **Concise-first feedback:** compact findings first, detail only when needed, and the full gate before calling work done.
