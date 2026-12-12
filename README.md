# Base — Meta Template for Full-Stack Web Systems

**English** | [Português](README.pt-BR.md)

A **language-agnostic** base repository for starting full-stack web systems in a monorepo. This repository is **not a project**: it is the foundation you instantiate once you pick the language and stack of the real project.

## Why it exists

Every new project repeats the same decisions: how to organize the layers, where tests live, how to write commits, where to record decisions. This template settles all of that and leaves open only what really changes from project to project: the language and the tools.

## Principles

1. **Language-agnostic.** Nothing here assumes Node, Python, Go or any other runtime. The choice happens at instantiation.
2. **Always-current versions.** The AI looks up the latest stable version of each tool on the web before installing it and records it in `docs/STACK.md`.
3. **MVC architecture** on the backend, with strict boundaries between layers.
4. **Test-first, always.** No production code without a failing test first (red, green, refactor).
5. **Docs in Portuguese, code in English.** Documentation, ADRs and `CLAUDE.md` are written in Brazilian Portuguese. Files, variables, functions and commits are in English.

## How to use it

### 1. Clone it as the base of your project

```bash
git clone <this-repo-url> my-project
cd my-project
rm -rf .git && git init
```

### 2. Instantiate

Open Claude Code in the folder and run:

```
/init-project <language>
```

Examples: `/init-project TypeScript`, `/init-project Python`, `/init-project Go`.

The AI will:

1. Look up the current stable versions of the runtime, MVC framework, ORM, test framework, linter, formatter and monorepo manager.
2. **Present the proposed stack, with versions and links, and wait for your approval.** Nothing is installed before that.
3. Install and configure linting, tests and scripts.
4. Build a minimal example of each MVC layer through TDD, proving the red-green cycle works end to end.
5. Fill in `docs/STACK.md` and `docs/SETUP.md` and record the stack in ADR 0001.

### 3. Work

After that, use the everyday commands:

| Command | What it does |
| --- | --- |
| `/commit <BranchName>` | Creates a `DDMM-Name` branch from main, commits, opens a PR and merges |
| `/review` | Review checklist (MVC, tests, conventions) |
| `/update-docs` | Syncs the documentation with the code |

`/init-project` also creates a `/test` command at the end of the instantiation, once the real stack commands are known.

Each feature follows the TDD flow defined in [`CLAUDE.md`](CLAUDE.md). There is no separate command for it: ask for the feature and the AI applies the red, green, refactor cycle.

## Superpowers skills

`.claude/settings.json` enables the [Superpowers](https://github.com/obra/superpowers) plugin (MIT License) from the official Claude Code plugin marketplace. It adds skills for planning, TDD, systematic debugging and code review, which fit the test-first flow of this template.

When you open the project in Claude Code and trust the folder, the plugin is enabled from that setting. If it does not show up in `/plugin`, install it by hand:

```
/plugin install superpowers@claude-plugins-official
```

The rules in [`CLAUDE.md`](CLAUDE.md) still take precedence over any skill. If a skill suggests something that conflicts with them, `CLAUDE.md` wins.

## Structure

```
docs/         Living documentation in Portuguese (architecture, testing, conventions, ADRs)
.claude/      Claude Code setup: commands, subagents and rules
apps/api/     MVC backend (empty until instantiation)
apps/web/     Frontend (empty until instantiation)
packages/     Code shared between api and web (contracts, configs)
tests/e2e/    End-to-end tests (unit and integration tests live next to the code)
infra/        Docker and CI pipeline
scripts/      Utility scripts (setup, seed, etc.)
```

## Read before you start

- [`CLAUDE.md`](CLAUDE.md): the rules the AI follows in this repository
- [`.claude/rules/`](.claude/rules/): the writing standard for each file type (model, controller, service, view, page, migration, helper and more)
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md): the MVC design and the data flow
- [`docs/TESTING.md`](docs/TESTING.md): the test-first strategy
- [`docs/CONVENTIONS.md`](docs/CONVENTIONS.md): naming, branches and commits

## License

[MIT](LICENSE) © 2026 Gabriel Canarin Salazar.
