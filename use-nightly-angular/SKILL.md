---
name: use-nightly-angular
description: >
  Rewrites package.json to replace @angular/* version strings with nightly
  github:angular/*-builds entries, then runs install.

  TRIGGER only on explicit dependency-switching intent:
  - "switch to experimental angular"
  - "switch to nightly angular"
  - "use nightly angular"
  - "use experimental angular builds"
  - "point my app at angular nightly"
  - "use angular from github builds"

  DO NOT trigger on:
  - Questions about experimental Angular APIs or features ("how do I use experimental signal forms")
  - Questions about what's new or pre-release in Angular ("what experimental APIs exist")
  - General Angular help, even if the word "experimental" or "nightly" appears
  - Any prompt that does not clearly ask to change package.json dependencies
---

<use-nightly-angular-instructions>
The user wants to switch the current Angular project to use nightly/experimental Angular builds.

## Your task

1. **Find `package.json`** in the current working directory (or the Angular project root if in a monorepo).

2. **Read it** and identify which `@angular/*` packages are present in both `dependencies` and `devDependencies`.

3. **Replace the version strings** for any Angular packages found, using this exact mapping:

   **dependencies:**
   | Package | Replace version with |
   |---|---|
   | `@angular/animations` | `github:angular/animations-builds` |
   | `@angular/common` | `github:angular/common-builds` |
   | `@angular/compiler` | `github:angular/compiler-builds` |
   | `@angular/core` | `github:angular/core-builds` |
   | `@angular/forms` | `github:angular/forms-builds` |
   | `@angular/platform-browser` | `github:angular/platform-browser-builds` |
   | `@angular/platform-browser-dynamic` | `github:angular/platform-browser-dynamic-builds` |
   | `@angular/router` | `github:angular/router-builds` |
   | `@angular/ssr` | `github:angular/ssr-builds` *(only if already present)* |
   | `@angular/elements` | `github:angular/elements-builds` *(only if already present)* |
   | `@angular/service-worker` | `github:angular/service-worker-builds` *(only if already present)* |

   **devDependencies:**
   | Package | Replace version with |
   |---|---|
   | `@angular/cli` | **KEEP STABLE** — nightly breaks pnpm 9+ (see Known Issues) |
   | `@angular/compiler-cli` | `github:angular/compiler-cli-builds` |
   | `@angular/build` | `next` (npm dist-tag) — no GitHub builds repo exists for this package |
   | `@angular/language-service` | `github:angular/language-service-builds` *(only if already present)* |

   Also update **TypeScript** to match the nightly compiler requirement:
   - Angular 22 nightly requires TypeScript `~6.0.x` — update it if still on `~5.x`
   - Check the required range by attempting a build; the error message states the exact requirement

4. **Write the updated `package.json`** using the Edit tool.

5. **Detect the package manager** by checking for lockfiles:
   - `pnpm-lock.yaml` → use pnpm (follow the pnpm-specific steps below)
   - `yarn.lock` → use `yarn`
   - `package-lock.json` → use `npm install`
   - default → `npm install`

6. **Run install:**

   **For npm/yarn:** run the install command normally.

   **For pnpm (v9+):** use this exact sequence to avoid all known blockers:
   ```
   rm -rf node_modules pnpm-lock.yaml
   pnpm install --ignore-scripts
   pnpm rebuild @parcel/watcher esbuild lmdb msgpackr-extract
   ```

7. **Verify** by running `node_modules/.bin/ng version` and confirming Angular framework packages show a `next` version (e.g. `22.x.x-next.0+sha-...`).

8. **Report** which packages were swapped and confirm the install succeeded.

## Important notes
- Only replace packages that are already present — do not add new ones
- Do not touch non-Angular packages (zone.js, rxjs, etc.) — except TypeScript (upgrade to match compiler requirement)
- These GitHub repos are pre-compiled nightly artifacts, not source repos — they install like normal npm packages
- After install, the app should work normally; these nightlies are production-shaped builds

## Known Issues (pnpm 9+)

### `@angular/cli` nightly breaks pnpm 9+
`github:angular/cli-builds` has transitive dependencies using short git hashes. pnpm 9+ rejects these with `ERR_PNPM_GIT_AMBIGUOUS_REF` and there is no bypass. Always keep `@angular/cli` at its stable version. The framework packages (core, common, router, etc.) are what matter for nightly experimentation.

### `@angular/build` has no GitHub nightly repo
`github:angular/build-builds` does not exist. Use the `next` dist-tag from npm instead (`"@angular/build": "next"`). This is necessary — keeping `@angular/build` at its old stable version will fail with a peer dependency version mismatch error when `ng serve` / `ng build` runs.

### TypeScript version mismatch
The Angular nightly compiler requires a newer TypeScript than the stable release. Angular 22 nightly requires TypeScript `^6.0.0`. Update `typescript` in `devDependencies` to `~6.0.3` (or whatever `latest` is on npm).

### pnpm `ERR_PNPM_ABORTED_REMOVE_MODULES_DIR_NO_TTY`
Happens when `node_modules` exists and pnpm tries to purge it without a TTY. Fix: delete `node_modules` and the lockfile manually before running install.

### pnpm `ERR_PNPM_IGNORED_BUILDS`
pnpm 9+ requires interactive approval for packages with native build scripts. `pnpm.onlyBuiltDependencies` in `package.json` does not bypass this in pnpm 11. Fix: install with `--ignore-scripts` then run `pnpm rebuild @parcel/watcher esbuild lmdb msgpackr-extract` explicitly.

### `git-checks=false` in `.npmrc` does NOT fix `ERR_PNPM_GIT_AMBIGUOUS_REF`
These are two separate checks. The ambiguous-ref error has no config bypass.
</use-nightly-angular-instructions>
