---
name: typescript
description: Configure tsconfig.json, Biome (linting + formatting), Vitest, EditorConfig, pnpm, and agent hooks for TypeScript projects. Use when scaffolding new projects, auditing existing configs, setting up linting/formatting/testing, managing pnpm dependencies/workspaces/build-approvals, updating dependencies, or adding post-edit hooks.
---

# TypeScript

Configure TypeScript toolchain — compiler, linting, formatting, testing — for new or existing projects.

## Project Types

| Type | Structure | Config style | Detect |
|------|-----------|-------------|--------|
| **Monorepo** | `apps/` + `packages/` | `tsconfig.base.json` + per-package extends, root biome.json | `packages` field in `pnpm-workspace.yaml` |
| **App** | Flat, `src/` in root | Self-contained, no base configs | Single app, no workspace `packages` |
| **Library** | Flat, `src/` in root | Self-contained, no base configs | Library package, no workspace `packages` |

> `pnpm-workspace.yaml` may exist in any project type for `allowBuilds` config (pnpm v11+). Check for `packages` field to detect monorepo.

## Rules

- ALWAYS use `pnpm`
- Biome handles both formatting and linting — no ESLint or Prettier needed
- ALWAYS use `.js` extension for config files (e.g. `vite.config.js`, `vitest.config.js`) — never `.ts`, `.mjs`, `.cjs`

## Workflow

### New Project

1. Ask user: project type — `monorepo`, `app`, or `library`
2. Create configs matching checklist below
3. Run validate step

### Existing Project

1. Scan project state and determine project type
2. Follow checklist — verify and fix misalignments

## Checklist

**Full review**: follow all sections sequentially.
**Targeted**: jump to specific section if user requests.

For each section:
1. Run quick checks first — do NOT read reference files yet
2. All pass → report `✓`, move to next section
3. Any fail → STOP, report failures to user, then read the section's reference file for fixing
4. After fix → re-run quick checks, confirm all pass before moving on

### pnpm

Quick checks:
- [ ] `pnpm` >= 11 — `"pnpm": ">=11"` in root `package.json` `engines`
- [ ] `pnpm-workspace.yaml` exists — `strictDepBuilds: true` set
- [ ] `allowBuilds` used (not `onlyBuiltDependencies`/`ignoredBuiltDependencies`)
- [ ] No glob patterns in `pnpm-workspace.yaml` packages — explicit paths only
- [ ] Monorepo: `packages` field lists all workspace packages explicitly

Full reference: `references/pnpm.md`

### TypeScript

Quick checks:
- [ ] `typescript` in root `devDependencies` only — never in workspace packages
- [ ] `tsconfig.json` exists (app/library) or `tsconfig.base.json` at root (monorepo)
- [ ] `strict: true` enabled
- [ ] `target` and `module` appropriate for runtime (e.g. `ES2022`)
- [ ] Monorepo: each package has `tsconfig.json` extending base via `"extends"`
- [ ] Monorepo: root `tsconfig.json` uses `references` to all packages
- [ ] Each TypeScript workspace declares `type-check` in its `package.json`: `tsc --noEmit`
- [ ] Root `package.json` declares `type-check`: `pnpm run -r --parallel --if-present --no-bail type-check`
- [ ] Specific workspace type-checking is run from the root with `pnpm run --filter <name> type-check`

Full reference: `references/tsconfig.md`

### Path Aliases

Quick checks:
- [ ] No path aliases by default — relative imports (`./`, `../`) in backend, libraries, and frontend app code
- [ ] No `baseUrl` in any `tsconfig.json` (deprecated in TS6, removed in TS7)
- [ ] Exception: a frontend using shadcn/ui may keep `@/* → ./src/*` — only for shadcn-generated components
- [ ] Frontend alias (if present) declared in `tsconfig.json` `paths` AND resolved via `vite-tsconfig-paths` in `vite.config.js` + `vitest.config.js`
- [ ] Shared/published packages never use app aliases — use package imports (`workspace:*`)

Full reference: `references/aliases.md`

### CLI Scripts

Quick checks:
- [ ] Executable `.ts` scripts use `#!/usr/bin/env node` (Node >= 24 native type stripping) — not `tsx`/`ts-node`
- [ ] Relative imports in directly-run `.ts` scripts include explicit `.ts` extensions (Node ESM won't resolve otherwise)
- [ ] `allowImportingTsExtensions: true` set so `tsc` accepts `.ts` specifiers
- [ ] `erasableSyntaxOnly: true` set so non-erasable syntax (`enum`, runtime `namespace`) is flagged before runtime

Full reference: `references/cli-scripts.md`

### Biome

Quick checks:
- [ ] `@biomejs/biome` in root `devDependencies`
- [ ] `pnpm-workspace.yaml` has `allowBuilds: '@biomejs/biome': true` (required with `strictDepBuilds: true`)
- [ ] `biome.json` exists at project root with `$schema` pointing to local `node_modules/@biomejs/biome/configuration_schema.json`
- [ ] `vcs.enabled: true` and `vcs.useIgnoreFile: true` set (respects `.gitignore`)
- [ ] `formatter.lineWidth: 256` and `indentStyle: space`, `indentWidth: 2`
- [ ] `javascript.formatter` configured: `semicolons: asNeeded`, `quoteStyle: single`, `trailingCommas: none`
- [ ] `linter.rules.recommended: true` enabled
- [ ] `assist.actions.source.organizeImports: "on"` set
- [ ] Each workspace intended for Biome declares `check` in its `package.json`: `biome check --write .`
- [ ] Root `package.json` declares `check`: `pnpm run -r --parallel --if-present --no-bail check`
- [ ] Monorepo: single root `biome.json`, no per-package configs
- [ ] Specific workspace formatting/linting is run from the root with `pnpm run --filter <name> check`

Full reference: `references/biome.md`

### Testing

Quick checks:
- [ ] `vitest` and `@vitest/coverage-v8` in root `devDependencies` only — never in workspace packages
- [ ] `.depcheckrc` ignores `vitest` and `@vitest/coverage-v8`
- [ ] `vitest.config.js` used for test config — never `.ts`, `.mjs`, `.cjs`
- [ ] Each workspace with tests declares `test` in its `package.json`: `vitest`
- [ ] Root `package.json` declares `test`: `pnpm run -r --parallel --if-present --no-bail test`
- [ ] Specific workspace tests are run from the root with `pnpm run --filter <name> test`

Full reference: `references/testing.md`

### EditorConfig

Quick checks:
- [ ] `.editorconfig` exists at project root
- [ ] `root = true` set
- [ ] `charset = utf-8`, `end_of_line = lf`, `indent_style = space`, `indent_size = 2`
- [ ] `trim_trailing_whitespace = true`, `insert_final_newline = true`

Full reference: `references/editorconfig.md`

### Agent Hooks

Quick checks:
- [ ] If `.claude/settings.json` or `.github/hooks/` exists, review hook setup
- [ ] Hooks match only `.ts`/`.tsx` edits
- [ ] Hooks run `pnpm exec biome check --write .` (whole project, for import sort), then `pnpm exec tsc --noEmit` for the edited file only
- [ ] Final type-check step checks `tsc` exit status directly
- [ ] Hooks exit non-zero when lint/type errors remain

Full reference: `references/agent-hooks.md`

### Validate

Steps:
- [ ] Run `pnpm install` if `node_modules` missing
- [ ] Run `pnpm run type-check` — must pass
- [ ] Run `pnpm run test` if tests are configured — must pass
- [ ] Run `pnpm exec biome check .` — must pass (covers format + lint; no auto-write)
- [ ] If agent hooks are configured, run one fail and one pass simulation to confirm gating
- [ ] Fix any errors before completing
