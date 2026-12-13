This repository is a public, sanitized snapshot of the configuration ETV (Emerging Technology Ventures) uses for its AI coding agents: Claude Code, Codex and Pi. The configuration is deployed per user with [chezmoi](https://www.chezmoi.io/).

## What is in it

| Part | What it does |
|---|---|
| `AGENTS.md` | One baseline for every agent: safety rules, documentation practice, the preferred tech stack and the code-quality rules |
| Host profiles | One file per machine, layered after the baseline. Only an example is published |
| [[Guardrail hooks\|Guardrail-Hooks]] | Claude Code hooks (and a Pi extension) that block silent lint suppressions and run the project's checks after every edit |
| Skills | `engineering-standards` (one reference per language), `systems-architecture` (requirements → architecture → implementation with a human gate at each step), `idea-lab`, plus tool skills |
| [[Engineering standards\|Engineering-Standards]] | Four language templates (Go, Python, Rust, TypeScript) with the same gates: `make check`, coverage, mutation tests, zero silent suppressions |

## Layers

```mermaid
flowchart TD
  A["AGENTS.md (central, all agents)"] --> B["host profile (hosts/&lt;hostname&gt;.md)"]
  B --> C["project CLAUDE.md / AGENTS.md (in each repo)"]
  C --> D["CLAUDE.local.md (personal, untracked)"]
```

## Findings

- [[E2E audit report, 2026-12-09|E2E-Audit-Report-2026-12-09]]: an end-to-end test of the hooks, the standards and the design skill on a real project, with 15 findings and their fixes.
- [[Lint rule review, 2026-12-12|Lint-Rule-Review-2026-12-12]]: strict lint rules measured on our own code, and which of them cost much and catch little.

## Install

See the [README](https://github.com/etv-america/agent-config#new-machine--user). In short: `chezmoi init <this repo>`, `chezmoi diff`, `chezmoi apply`. Then add a host profile for your machine (`home/.chezmoitemplates/hosts/example.md` shows the shape).

## Left out of the public copy

These parts aren't published: the internal host inventory, real host profiles, and ETV-only operations skills (Proxmox, helpdesk, Entra, OpenProject, SearXNG). The history isn't published either; each public release is a single snapshot commit. Internal URLs (our Gitea and Wiki.js) still appear where they explain how the pieces fit together.
