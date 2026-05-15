# install-experimental-angular-skill

An AI agent's skills for switching Angular projects from stable releases to nightly/experimental builds sourced directly from GitHub **(Unstable)**.

## Overview

This repository contains skill definitions that instruct AI coding agents (such as Claude, Copilot, or similar tools) on how to automate the process of migrating an Angular project's dependencies from the official npm registry to Angular's nightly GitHub build artifacts.

This is useful for developers who want to test Angular's latest unreleased features, report bugs against pre-release builds, or stay on the bleeding edge of the framework.

## Skills

### `use-nightly-angular`

Located in [`use-nightly-angular/SKILL.md`](./use-nightly-angular/SKILL.md)

This skill rewrites `package.json` to replace `@angular/*` version strings with `github:angular/*-builds` entries, then runs the package manager install.

#### Trigger phrases

The skill activates only when the user explicitly asks to switch dependencies, for example:

- "switch to experimental angular"
- "switch to nightly angular"
- "use nightly angular"
- "use experimental angular builds"
- "point my app at angular nightly"
- "use angular from github builds"

> **Note:** This skill does NOT trigger on general questions about experimental Angular APIs, pre-release features, or Angular help in general.

#### What it does

1. Finds `package.json` in the project root (monorepo-aware)
2. Identifies all `@angular/*` packages in `dependencies` and `devDependencies`
3. Replaces version strings with the corresponding nightly GitHub build sources
4. Detects the package manager (`pnpm`, `yarn`, or `npm`) from lockfiles
5. Runs the install with the correct command for the detected package manager
6. Verifies the install by checking `ng version` output for `next` build hashes

#### Package mapping

**dependencies**

| Package | Nightly version |
|---|---|
| `@angular/animations` | `github:angular/animations-builds` |
| `@angular/common` | `github:angular/common-builds` |
| `@angular/compiler` | `github:angular/compiler-builds` |
| `@angular/core` | `github:angular/core-builds` |
| `@angular/forms` | `github:angular/forms-builds` |
| `@angular/platform-browser` | `github:angular/platform-browser-builds` |
| `@angular/platform-browser-dynamic` | `github:angular/platform-browser-dynamic-builds` |
| `@angular/router` | `github:angular/router-builds` |
| `@angular/ssr` | `github:angular/ssr-builds` *(if present)* |
| `@angular/elements` | `github:angular/elements-builds` *(if present)* |
| `@angular/service-worker` | `github:angular/service-worker-builds` *(if present)* |

**devDependencies**

| Package | Nightly version |
|---|---|
| `@angular/cli` | **Keep stable** (nightly breaks pnpm 9+) |
| `@angular/compiler-cli` | `github:angular/compiler-cli-builds` |
| `@angular/build` | `next` (npm dist-tag, no GitHub builds repo) |
| `@angular/language-service` | `github:angular/language-service-builds` *(if present)* |

**TypeScript**

Angular 22 nightly requires TypeScript `~6.0.x`. The skill updates it if the project is still on `~5.x`.

#### pnpm-specific install sequence

pnpm v9+ requires a specific sequence to avoid known blockers with GitHub-sourced packages:

```sh
rm -rf node_modules pnpm-lock.yaml
pnpm install --ignore-scripts
pnpm rebuild @parcel/watcher esbuild lmdb msgpackr-extract
```

## Repository structure

```
install-experimental-angular-skill/
├── use-nightly-angular/
│   └── SKILL.md        # Skill definition for switching to nightly Angular
└── README.md
```

## Requirements

- An Angular project with a `package.json`
- Node.js and a supported package manager (`npm`, `yarn`, or `pnpm`)
- An AI agent that supports skill/instruction files (e.g., Claude with MCP, GitHub Copilot agent mode)

## License

MIT
