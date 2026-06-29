# tsconfig.json Reference

- [Baseline Config](#baseline-config)
- [Context Knobs](#context-knobs) — Node, Frontend, Tests, JSX, aliases
- [Scripts](#scripts)
- [Monorepo Structure](#monorepo-structure)
- [App / Library (Flat)](#app--library-flat)

## Baseline Config

```jsonc
{
  "$schema": "https://json.schemastore.org/tsconfig",
  "compilerOptions": {
    "module": "ESNext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "verbatimModuleSyntax": true,
    "allowImportingTsExtensions": true,
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true,
    "noImplicitReturns": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "useDefineForClassFields": true,
    "noEmit": true
  }
}
```

## Context Knobs

- Node backend: `"target": "ES2022"`, `"lib": ["ES2022"]`, `"types": ["node"]`
- Frontend: `"target": "ES2022"`, `"lib": ["ES2022", "DOM", "DOM.Iterable"]`, `"types": ["vite/client"]`
- Tests: add `"vitest/globals"` to `types`
- JSX: set `"jsx": "react-jsx"` only when TSX files exist
- Path aliases: avoid by default — use relative imports. Frontend + shadcn/ui is the only exception (`"paths": { "@/*": ["./src/*"] }`, no `baseUrl`). See `references/aliases.md`

## Scripts

Every TypeScript project or workspace declares `type-check` in its `package.json`:

```json
"type-check": "tsc --noEmit"
```

In a monorepo, run one workspace type-check from the root by filtering to that package name:

```bash
pnpm run --filter backend type-check
```

The root `package.json` uses `type-check` as the aggregate command. It runs every declared workspace `type-check` script in parallel and keeps going so all type errors are surfaced in one pass:

```json
"type-check": "pnpm run -r --parallel --if-present --no-bail type-check"
```

## Monorepo Structure

- Root `tsconfig.base.json`: baseline compiler options only
- Package `tsconfig.json`: extend base and set `target`, `lib`, `types`, `include`, `exclude`

```jsonc
{
  "extends": "../../tsconfig.base.json",
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["ES2022"],
    "types": ["node", "vitest/globals"]
  },
  "include": ["src"],
  "exclude": ["node_modules"]
}
```

## App / Library (Flat)

Use one self-contained `tsconfig.json` with baseline options plus context knobs.

```jsonc
{
  "compilerOptions": {
    // baseline options...
    "target": "ES2022",
    "lib": ["ES2022"],
    "types": ["node", "vitest/globals"]
  },
  "include": ["src"]
}
```
