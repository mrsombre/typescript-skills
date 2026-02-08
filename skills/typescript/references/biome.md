# Biome Reference

- [Dependencies](#dependencies)
- [Config](#config)
- [pnpm-workspace.yaml](#pnpm-workspaceyaml)
- [Scripts](#scripts)
- [Monorepo Structure](#monorepo-structure)

## Dependencies

```
@biomejs/biome
```

Root devDependency only. Biome handles both formatting and linting — no Prettier or ESLint needed.

```json
"devDependencies": {
  "@biomejs/biome": "latest"
}
```

> After installing, use the local schema from `node_modules` so the config stays in sync with the installed binary — no network dependency, always matches:

## Config

`biome.json` at project root:

```json
{
  "$schema": "./node_modules/@biomejs/biome/configuration_schema.json",
  "vcs": {
    "enabled": true,
    "clientKind": "git",
    "useIgnoreFile": true
  },
  "files": {
    "includes": ["**", "!**/.idea", "!**/.vscode", "!**/tmp", "!**/.claude"]
  },
  "formatter": {
    "enabled": true,
    "lineEnding": "lf",
    "lineWidth": 256,
    "indentStyle": "space",
    "indentWidth": 2
  },
  "javascript": {
    "formatter": {
      "semicolons": "asNeeded",
      "quoteStyle": "single",
      "quoteProperties": "asNeeded",
      "jsxQuoteStyle": "double",
      "trailingCommas": "none",
      "bracketSpacing": true,
      "bracketSameLine": true,
      "arrowParentheses": "always"
    }
  },
  "linter": {
    "enabled": true,
    "rules": {
      "recommended": true
    }
  },
  "assist": {
    "enabled": true,
    "actions": {
      "source": { "organizeImports": "on" }
    }
  }
}
```

Key options:
- `vcs.useIgnoreFile: true` — respects `.gitignore` automatically; `node_modules`, `dist`, `coverage` are already gitignored in most projects so no need to list them in `files.includes`
- `files.includes` — only list dirs that are NOT in `.gitignore` but should still be excluded (e.g. IDE dirs, tool dirs)
- `lineWidth: 256` — wide lines, avoids unnecessary wrapping
- `javascript.formatter` — single quotes, no semicolons, no trailing commas
- `assist.organizeImports: "on"` — auto-sort imports on `biome check --write`
- CSS linting/formatting can be disabled if Tailwind is used: `"css": { "formatter": { "enabled": false }, "linter": { "enabled": false } }`

## pnpm-workspace.yaml

Biome ships a native binary with a postinstall build step. With `strictDepBuilds: true`, you must explicitly allow it:

```yaml
strictDepBuilds: true
allowBuilds:
  '@biomejs/biome': true
```

## Scripts

```json
"format": "pnpm exec biome format --write .",
"lint": "pnpm exec biome lint src",
"check": "pnpm exec biome check --write ."
```

- `format --write` — format only, write in place
- `lint src` — lint only, targets `src/` directory
- `check --write` — format + lint + organize imports in one pass (preferred for CI or pre-commit)

For CI (no writes, fail on issues):

```json
"check:ci": "pnpm exec biome check ."
```

## Monorepo Structure

Install Biome once at root — all packages use the root `biome.json` via hoisting:

```json
"devDependencies": {
  "@biomejs/biome": "latest"
}
```

Per-package scripts call `pnpm exec biome` — the binary is resolved from root `node_modules`:

```json
"lint": "pnpm exec biome lint src"
```

Root orchestration:

```json
"lint": "pnpm run --filter backend --filter frontend --filter shared --parallel --no-bail lint",
"format": "pnpm exec biome format --write ."
```

No per-package `biome.json` needed — root config applies everywhere. To override rules for specific paths, use the `overrides` field in root `biome.json`.
