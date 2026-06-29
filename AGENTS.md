# Agents Rules

## Project Overview

TypeScript skills repository — modular skills extending AI coding agents with TypeScript toolchain and type system knowledge.

## Project Structure

```
skills/
└─ typescript/
   ├─ SKILL.md              # Skill definition (metadata, workflow, checklist)
   └─ references/
      ├─ tsconfig.md         # Baseline tsconfig.json compiler options
      ├─ project-shape.md    # Single package/workspace shape, dependency placement, package boundaries
      ├─ runtime-targets.md  # Node/Bun/browser/action/library runtime knobs
      ├─ scripts.md          # Canonical package.json script contract
      ├─ build-output.md     # Direct TS execution, bundled output, generated artifacts
      ├─ aliases.md          # Path aliases policy (avoid; frontend + shadcn exception)
      ├─ biome.md            # Biome config (replaces ESLint + Prettier)
      ├─ pnpm.md             # pnpm >= 11 rules, workspaces, dependency updates
      ├─ editorconfig.md     # .editorconfig template
      ├─ ci.md               # GitHub Actions checks, coverage, dependency updates
      ├─ cli-scripts.md      # Executable .ts scripts (runtime-native shebangs, explicit import extensions)
      └─ agent-hooks.md      # PostToolUse hooks for Claude Code and GitHub Copilot
```

## Skill: typescript

Configures modern TypeScript project structure, runtime targets, toolchain, scripts, builds, CI, and validation for new or existing projects.

### Core Rules

- Always use `pnpm` as the package manager
- Biome replaces both ESLint and Prettier entirely — never install them
- Config files always use `.js` extension (never `.ts`, `.mjs`, `.cjs`)
- Runtime-specific details stay in adapters: Node, Bun, browser, GitHub Action, serverless, or framework settings should not leak into reusable packages
- Supports workspaces, single apps, libraries, CLIs, GitHub Actions, and runtime-specific apps

### Checklist (evaluated sequentially)

1. **pnpm** — pnpm >= 11, `strictDepBuilds: true`, `allowBuilds` allowlist, no glob patterns in workspace packages
2. **Project Shape** — root toolchain, runtime deps local, explicit workspaces, `workspace:*`, clear exports
3. **TypeScript** — `typescript` in root devDeps only, strict baseline, runtime-specific `target`/`lib`/`types`, references, `type-check`
4. **Runtime Targets** — Node/Bun/browser/action/serverless adapters, direct `.ts` execution, runtime-native shebangs
5. **Scripts** — consistent `type-check`, `check`, `check:ci`, `test`, `build`, `bundle`, `dev`, `start`
6. **Build Output** — `noEmit` validation, separate build configs, generated artifacts ignored or verified
7. **Biome** — `@biomejs/biome` at root, versioned `$schema`, VCS integration, formatter/linter config, generated-file overrides
8. **Testing** — Vitest root deps, runtime-specific configs, coverage/reporting when configured
9. **CI** — Node 24, pnpm 11, non-mutating checks, type-check, test, build/bundle, artifact verification when needed
10. **EditorConfig** — `.editorconfig` at root (UTF-8, LF, 2-space indent, `max_line_length=128`)
11. **Agent Hooks** — PostToolUse hooks on `.ts`/`.tsx` edits running `biome check --write .` then `tsc --noEmit`
12. **Validate** — `pnpm install`, `bundle` or equivalent quality gates, hook simulations

## Development Rules

- Skill definitions live in `SKILL.md` with YAML front matter (`name`, `description`)
- Reference files go in `references/` — detailed configs and templates the skill points to
- Keep references self-contained: each should fully document one tool's configuration
