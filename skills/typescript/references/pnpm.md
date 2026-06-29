# pnpm

## Rules

- pnpm >= 11 — ALWAYS add `"pnpm": ">=11"` to root `package.json` `engines`
- ALWAYS use `allowBuilds` (not legacy `onlyBuiltDependencies`/`ignoredBuiltDependencies`)
- ALWAYS set `strictDepBuilds: true` in `pnpm-workspace.yaml`
- NEVER use glob patterns in `pnpm-workspace.yaml` — list each package explicitly
- pnpm is the repository package manager even when a runtime command uses Node, Bun, a browser bundler, or a serverless platform

## Workspaces

Workspace configuration via `pnpm-workspace.yaml`.

### Structure

```
apps/
  backend/          # Backend application
  frontend/         # Frontend application
packages/
  shared/           # Common types and code between apps
  sdk-user/         # Domain-specific SDK (example)
  sdk-sender/       # Domain-specific SDK (example)
```

- ALWAYS name apps by role: `apps/backend`, `apps/frontend`, `apps/sender`, etc.
- ALWAYS use `packages/shared` for common types and code shared between frontend and backend

### pnpm-workspace.yaml

```yaml
packages:
  - apps/backend
  - apps/frontend
  - packages/shared

strictDepBuilds: true

allowBuilds:
  '@biomejs/biome': true
  '@swc/core': true
  esbuild: true
  sharp: true
```

Each package listed explicitly — no wildcards. Add more entries as packages are created.

Only allow packages that are actually in the dependency graph. Common build-script packages include `@biomejs/biome`, `@swc/core`, `esbuild`, `sharp`, `unrs-resolver`, and `better-sqlite3`, but the allowlist is project-specific.

### packages/shared

Shared package for types, utilities, and constants used across apps:

- Export types and interfaces consumed by both frontend and backend
- Export shared validation schemas, constants, enums
- Do NOT put app-specific logic here — only truly shared code
- Both `apps/backend` and `apps/frontend` depend on `packages/shared` via workspace protocol: `"shared": "workspace:*"`

## Build Approvals

With the supported pnpm baseline, lifecycle scripts from dependencies are blocked by default for supply chain security.

### Approve builds

```bash
pnpm approve-builds
```

Interactive prompt to approve/deny each dependency that wants to run build scripts. Results written to `pnpm-workspace.yaml`.

Flag `--global` / `-g` — approve globally installed package dependencies.

### Configuration in pnpm-workspace.yaml

#### `allowBuilds` (recommended)

Single map replacing both `onlyBuiltDependencies` and `ignoredBuiltDependencies`:

```yaml
allowBuilds:
  esbuild: true        # allowed
  core-js: false       # explicitly denied
  nx@21.6.4: true      # version-pinned approval
```

#### Other settings

| Setting | Description |
|---------|-------------|
| `strictDepBuilds` | `true` = fail install if any unreviewed build scripts exist |
| `dangerouslyAllowAllBuilds` | `true` = skip all checks (not recommended) |

### CI / Non-interactive

- `strictDepBuilds: true` — make unreviewed builds a hard error (recommended for CI)
- Manually maintain `allowBuilds` in `pnpm-workspace.yaml` for deterministic CI builds

### Fast-moving packages

When a package needs to bypass release-age policy because it is tightly coupled to a hosted runtime, add a targeted `minimumReleaseAgeExclude` entry instead of weakening the whole workspace:

```yaml
minimumReleaseAgeExclude:
  - runtime-adapter@1.2.3
  - platform-types@4.5.6
```

Use exact package entries. Do not add broad patterns.

## Runtime vs Package Manager

The runtime command and package manager are separate choices.

Examples:

```json
{
  "scripts": {
    "start": "bun run index.ts",
    "dev": "bun run --hot index.ts",
    "type-check": "pnpm exec tsc --noEmit",
    "test": "pnpm exec vitest run"
  }
}
```

This is still a pnpm-managed TypeScript project. Keep the lockfile, workspace orchestration, dependency updates, and toolchain commands on pnpm unless the user explicitly chooses another package manager.

## Update Dependencies

Update all compatible (non-major) dependency versions, install, verify, and report major upgrades.

### Discover packages

```bash
find . ./apps ./packages -maxdepth 2 -name 'package.json' -not -path '*/node_modules/*'
```

Note the list — needed for sort-package-json later.

### Check outdated

```bash
pnpm outdated --compatible          # single package
pnpm outdated -r --compatible       # all workspace packages
```

Lists dependencies with compatible (semver-safe) updates. Capture the full output — the "Latest" column has target versions.

Nothing outdated → inform user and stop.

### Bump version ranges

Use `npm-check-updates` to update `package.json` ranges automatically:

```bash
pnpx npm-check-updates -u                 # bump all to latest (including major)
pnpx npm-check-updates -u --target minor  # bump minor + patch only
pnpx npm-check-updates -u --target patch  # bump patch only
```

Preferred approach: `--target minor` for safe updates, review major bumps separately.

Alternatively, edit `package.json` files manually:

- Update range to include the **Latest** version from the table
- **Do NOT bump major versions** — minor/patch only (e.g. `^1.2.3` → `^1.4.0`, not `^2.0.0`)
- Preserve existing range style (`^`, `~`, exact)
- Update in all workspace packages where the dependency appears

### Install and verify

```bash
pnpm i
```

Then build:

```bash
pnpm bundle
```

### Fix errors

If `pnpm bundle` fails, read errors, fix, and re-run until build succeeds. Common fixes: updated API usage, type changes, peer dependency mismatches.

### Check unused dependencies

```bash
pnpx depcheck
```

Remove any unused dependencies found. If depcheck false-positives on packages that are actually needed, add them to `.depcheckrc`:

```yaml
ignores:
  - "vitest"
  - "@vitest/coverage-v8"
```

### Sort package.json files

Run for each `package.json` discovered earlier:

```bash
pnpx sort-package-json <path/to/package.json>
```

Run individually per package — do NOT glob.

### Report major updates

```bash
pnpm outdated -r
```

Compare against earlier outdated output. List dependencies with available **major** upgrades that were skipped. Present as summary table for user to decide on separately.
