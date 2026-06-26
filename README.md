# TypeScript Skills

A collection of modular skills that extend AI coding agents with TypeScript toolchain knowledge — tsconfig.json, Biome (linting + formatting), Vitest, pnpm, EditorConfig, and agent hooks.

## Available Skills

| Skill | Description |
|-------|-------------|
| `typescript` | TypeScript toolchain — tsconfig.json, Biome (linting + formatting), Vitest, EditorConfig, pnpm, and agent hooks. Includes strict mode, module resolution, project references, workspace test orchestration, and PostToolUse hooks for Claude Code and GitHub Copilot. |

## Installation

All skills from GitHub:

```shell
pnpx skills add https://github.com/mrsombre/typescript-skills.git -y -a claude-code codex gemini-cli github-copilot
```

A specific skill:

```shell
pnpx skills add https://github.com/mrsombre/typescript-skills.git --skill typescript -y -a claude-code codex gemini-cli github-copilot
```

## Related Skills

```shell
# TypeScript advanced types — generics, conditional types, mapped types, template literals, utility types
pnpx skills add https://github.com/wshobson/agents --skill typescript-advanced-types -y -a claude-code codex gemini-cli github-copilot

# Frontend design patterns and UI best practices
pnpx skills add https://github.com/anthropics/skills --skill frontend-design -y -a claude-code codex gemini-cli github-copilot

# shadcn/ui component library
pnpx skills add https://github.com/shadcn/ui --skill shadcn -y -a claude-code codex gemini-cli github-copilot

# Tailwind design system
pnpx skills add https://github.com/wshobson/agents --skill tailwind-design-system -y -a claude-code codex gemini-cli github-copilot

# React best practices by Vercel
pnpx skills add https://github.com/vercel-labs/agent-skills --skill vercel-react-best-practices -y -a claude-code codex gemini-cli github-copilot

# Component composition patterns by Vercel
pnpx skills add https://github.com/vercel-labs/agent-skills --skill vercel-composition-patterns -y -a claude-code codex gemini-cli github-copilot
```
