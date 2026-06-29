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
      ├─ aliases.md          # Path aliases policy (avoid; frontend + shadcn exception)
      ├─ biome.md            # Biome config (replaces ESLint + Prettier)
      ├─ pnpm.md             # pnpm >= 11 rules, workspaces, dependency updates
      ├─ editorconfig.md     # .editorconfig template
      ├─ cli-scripts.md      # Executable .ts scripts (Node >= 24 shebang, explicit import extensions)
      └─ agent-hooks.md      # PostToolUse hooks for Claude Code and GitHub Copilot
```

## Skill: typescript

Configures the full TypeScript toolchain for new or existing projects.

### Core Rules

- Always use `pnpm` as the package manager
- Biome replaces both ESLint and Prettier entirely — never install them
- Config files always use `.js` extension (never `.ts`, `.mjs`, `.cjs`)
- Supports three project types: **monorepo**, **app**, **library**

### Checklist (evaluated sequentially)

1. **pnpm** — pnpm >= 11, `strictDepBuilds: true`, `allowBuilds` allowlist, no glob patterns in workspace packages
2. **TypeScript** — `typescript` in root devDeps only, `strict: true`, correct `target`/`module`, monorepo `references`, `type-check` script
3. **Biome** — `@biomejs/biome` at root, versioned `$schema`, VCS integration, formatter/linter config, `format`/`lint`/`check` scripts
4. **EditorConfig** — `.editorconfig` at root (UTF-8, LF, 2-space indent, `max_line_length=128`)
5. **Agent Hooks** — PostToolUse hooks on `.ts`/`.tsx` edits running `biome check --write .` then `tsc --noEmit`
6. **Validate** — `pnpm install`, `type-check`, `biome check`, hook simulations

## Development Rules

- Skill definitions live in `SKILL.md` with YAML front matter (`name`, `description`)
- Reference files go in `references/` — detailed configs and templates the skill points to
- Keep references self-contained: each should fully document one tool's configuration
