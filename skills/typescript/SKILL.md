---
name: typescript
description: Configure tsconfig.json, Biome (linting + formatting), EditorConfig, pnpm, and agent hooks for TypeScript projects. Use when scaffolding new projects, auditing existing configs, setting up linting/formatting, managing pnpm dependencies/workspaces/build-approvals, updating dependencies, or adding post-edit hooks.
---

# TypeScript

Configure TypeScript toolchain — compiler, linting, formatting — for new or existing projects.

## Project Types

| Type | Structure | Config style | Detect |
|------|-----------|-------------|--------|
| **Monorepo** | `apps/` + `packages/` | `tsconfig.base.json` + per-package extends, root biome.json | `packages` field in `pnpm-workspace.yaml` |
| **App** | Flat, `src/` in root | Self-contained, no base configs | Single app, no workspace `packages` |
| **Library** | Flat, `src/` in root | Self-contained, no base configs | Library package, no workspace `packages` |

> `pnpm-workspace.yaml` may exist in any project type for `allowBuilds` config (pnpm v10+). Check for `packages` field to detect monorepo.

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
- [ ] `pnpm` >= 10 — `"pnpm": ">=10"` in root `package.json` `engines`
- [ ] `pnpm-workspace.yaml` exists — `strictDepBuilds: true` set
- [ ] `allowBuilds` used (not `onlyBuiltDependencies`/`ignoredBuiltDependencies`)
- [ ] No glob patterns in `pnpm-workspace.yaml` packages — explicit paths only
- [ ] Monorepo: `packages` field lists all workspace packages explicitly

Full reference: `references/pnpm.md`

### TypeScript

Quick checks:
- [ ] `typescript` and `tsx` in root `devDependencies` only — never in workspace packages
- [ ] `tsconfig.json` exists (app/library) or `tsconfig.base.json` at root (monorepo)
- [ ] `strict: true` enabled
- [ ] `target` and `module` appropriate for runtime (e.g. `ES2022`)
- [ ] Monorepo: each package has `tsconfig.json` extending base via `"extends"`
- [ ] Monorepo: root `tsconfig.json` uses `references` to all packages
- [ ] `type-check` script exists in `package.json`: `tsc --noEmit`
- [ ] Monorepo root type-check script: `pnpm run -r --parallel --no-bail type-check`

Full reference: `references/tsconfig.md`

### Biome

Quick checks:
- [ ] `@biomejs/biome` in root `devDependencies`
- [ ] `pnpm-workspace.yaml` has `allowBuilds: '@biomejs/biome': true` (required with `strictDepBuilds: true`)
- [ ] `biome.json` exists at project root with `$schema` pointing to local `./node_modules/@biomejs/biome/configuration_schema.json`
- [ ] `vcs.enabled: true` and `vcs.useIgnoreFile: true` set (respects `.gitignore`)
- [ ] `formatter.lineWidth: 256` and `indentStyle: space`, `indentWidth: 2`
- [ ] `javascript.formatter` configured: `semicolons: asNeeded`, `quoteStyle: single`, `trailingCommas: none`
- [ ] `linter.rules.recommended: true` enabled
- [ ] `assist.actions.source.organizeImports: "on"` set
- [ ] `format` script: `pnpm exec biome format --write .`
- [ ] `lint` script: `pnpm exec biome lint src`
- [ ] `check` script: `pnpm exec biome check --write .` (format + lint + import sort combined)
- [ ] Monorepo: single root `biome.json`, no per-package configs
- [ ] Monorepo root lint orchestration uses `pnpm run --filter` or `pnpm run -r` with `--parallel --no-bail`

Full reference: `references/biome.md`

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
- [ ] Run `pnpm exec biome check .` — must pass (covers format + lint; no auto-write)
- [ ] If agent hooks are configured, run one fail and one pass simulation to confirm gating
- [ ] Fix any errors before completing

## Recommended Skills

```bash
# Advanced TypeScript types (generics, conditional, mapped, template literal, utility types)
npx skills add https://github.com/wshobson/agents --skill typescript-advanced-types -y -a claude-code codex gemini-cli github-copilot
```
