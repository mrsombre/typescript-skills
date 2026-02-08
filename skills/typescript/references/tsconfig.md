# tsconfig.json Reference

- [Baseline Config](#baseline-config)
- [Context Knobs](#context-knobs) — Node, Frontend, Tests, JSX, aliases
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
- App alias: `"baseUrl": "."`, `"paths": { "@/*": ["./src/*"] }`
- Shared libraries: avoid app aliases; use package imports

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
