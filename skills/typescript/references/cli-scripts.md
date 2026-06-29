# CLI Scripts Reference

Executable `.ts` scripts (bin tools, one-off commands) run directly by Node.

- [Native Execution + Shebang](#native-execution--shebang)
- [Explicit Import Extensions](#explicit-import-extensions)
- [Constraints](#constraints)

## Native Execution + Shebang

Node **>= 24** runs `.ts` files directly via built-in type stripping — no `tsx`, `ts-node`, or build step. Use a plain `node` shebang:

```ts
#!/usr/bin/env node
```

Prefer this over `#!/usr/bin/env -S pnpm tsx` or `#!/usr/bin/env tsx` — it drops the extra runtime dependency. Make the file executable (`chmod +x`) and expose it via `package.json` `bin`, or run `node script.ts`.

## Explicit Import Extensions

Node's ESM resolver does **not** guess extensions, and type stripping erases types **without rewriting import paths**. So every relative import reached by a directly-executed `.ts` script must carry the explicit `.ts` extension:

```ts
// ✅ resolves
import { type BotProfile, createBotConfig } from '../config/bot-config.ts'

// ❌ ERR_MODULE_NOT_FOUND — Node won't append .ts/.js for you
import { createBotConfig } from '../config/bot-config'
```

- Applies to the **entire import graph** the script reaches, not just the entry file.
- The extension is `.ts` (the file that exists on disk), not `.js` — there is no compiled output.
- Requires `allowImportingTsExtensions: true` in `tsconfig.json` (baseline) so `tsc` accepts the `.ts` specifier.
- Bare/package imports are unaffected — extensions are only for relative paths.

## Constraints

- Type stripping is **erasable-syntax only**: no `enum`, no `namespace` with runtime members, no legacy `experimental` decorators. Set `"erasableSyntaxOnly": true` in `tsconfig.json` to let `tsc` flag non-erasable syntax before Node hits it at runtime.
- This applies to scripts executed by Node directly. Code that goes through a bundler (Vite, esbuild/wrangler) is resolved by the bundler and does not need explicit extensions.
