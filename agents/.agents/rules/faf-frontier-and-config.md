---
trigger: model_decision
description: "FAF tree frontiers (Public Surface, inter-tree DAG, external local codebase files, Path Aliases) and @morriconeluca/eslint-plugin-faf / faf.config.ts / eslint.config verification rules."
---

# FAF Tree Frontier & Static Verification

## 1. Fractal Tree Frontier & External Relations

- **Public Surface**: Exclusive interface of a Fractal Tree toward external consumers:
  - **Root Fragment origin**: zero, one, or more Root Nodes of the Fractal Tree designated by Declaration.
  - **Root Layer origin**: structurally determined without extra Declaration, comprising exclusively units classified by direct-child Categories of the Root Layer or of Layers/Sub-Layers inside the Root Layer, including their Sub-Categories and Path Sub-Categories (Fragment -> `index.ts`; Category Node -> itself), without crossing into Fragments, Private Categories, or Fractal Branches (including the origin Root Layer's own Fractal Branch).
  - **Frontier invariants**: From outside the Fractal Tree, importing Logical Nodes outside its Public Surface is forbidden (**external opacity**). Exposure in the Public Surface does not alter intra-tree visibility constraints (**internal invariance**).
- **Inter-Tree Relations**: Fractal Trees are isolated by default. Any dependency from a source Fractal Tree to a distinct target Fractal Tree requires a Declaration authorizing `source -> target`. When authorized, any Logical Node of the source Fractal Tree — excluding Fragment Access Nodes — may import exclusively Logical Nodes in the target's Public Surface, subject to re-export prohibitions on the importing node. Inter-tree dependencies must form a **DAG**.
- **External Local Codebase Files** _(modular codebase files outside all Fractal Trees, distinct from external library packages)_:
  - **Outgoing**: Logical Nodes of a Fractal Tree (excluding Fragment Access Nodes) must not import codebase files outside all Fractal Trees unless a Declaration identifies both permitted external paths and authorized Logical Nodes or Logical Domains.
  - **Induced inter-tree dependencies**: Any import path from a Logical Node of one Fractal Tree to a Logical Node of another Fractal Tree traversing exclusively files outside all Fractal Trees constitutes a dependency between those two Fractal Trees.
  - **No re-entry**: No import path traversing files outside all Fractal Trees may re-enter the originating Fractal Tree.
- **External Local Dependency Isolation** _(recommended)_: During incremental adoption or alongside generated local code outside Fractal Trees, confine authorized outgoing local imports exclusively to dedicated **adapter units** (Fragments or Category Nodes in the Category and optional Layer matching the dependency's responsibility), encapsulating each external dependency behind a FAF-conformant contract, Role, and internal Horizontal Hierarchies to isolate future migration or replacement to a single contact point.
- **Path Aliases** _(optional)_:
  - **Anchoring**: Importing via Path Alias a Logical Node in the same Fractal Tree as the importing Logical Node requires a Path Alias whose base target is a Fractal Branch of that Fractal Tree (e.g., `"#shared/*": "./src/_src@shared/*"`).
  - **Invariance**: Path Aliases neither modify the Dependency Graph nor bypass visibility, encapsulation, unidirectionality, acyclicity, or authorization constraints.

## 2. Static Verification (`@morriconeluca/eslint-plugin-faf`)

_Applies only when the codebase uses `@morriconeluca/eslint-plugin-faf` (`faf.config.ts`). Requires Node.js `>= 24` and ESLint `^9.0.0 || ^10.0.0` (Flat Config)._

- **Config Module (`faf.config.ts`)**: Authoritative Declaration source (`faf.config.ts`, or `settings.faf.configFile` resolved from ESLint's working directory or absolute; typed via `TFAFConfig`), loaded via Node `>= 24` native TypeScript type stripping:
  - Must `export default` a synchronous plain serializable object (no functions, class instances, or `Promise`).
  - Nearest `package.json` must not set `"type": "commonjs"`; only erasable TS syntax allowed; relative value imports require explicit on-disk extensions (e.g., `.ts`, not `.js`; `import type` exempt).
  - Configured paths are POSIX paths relative to `faf.config.ts`'s directory without leading `./`, `/`, trailing `/`, `..`, or `\` (`'.'` for that directory itself), except `rootNodes` and `dependencyEdges.from` (direct-child filenames) and `horizontalHierarchies.hierarchy` (direct-child directory names).
- **Schema (`TFAFConfig`)**: `export default { faf: { common?, locals } } satisfies TFAFConfig`. `locals` is a non-empty array of tree entries.
  - **Scope partition**: `locals`-only: `rootLayers`, `rootFragments`, `horizontalHierarchies`. `common`-only: `aliases`. Shared (`common` or `locals`; `locals` replaces `common` property in full without merging): `roles`, `subGraphRoles`, `horizontalHierarchyModels`, `mimeticPathStructures`, `foreignDomains`, `foreignNodes`, `publicRootNodes`, `treeDependencies`, `externalDependencies`.
  - **`rootLayers` / `rootFragments`**: Each `locals` entry declares `rootLayers: string[]`, `rootFragments`, or both. Each `rootFragments` item is `{ path, rootNodes, subRootFragments?, dependencyEdges? }`: `rootNodes` is a 2D array of Rank tiers (`[['env.ts'], ['main.tsx']]` or `[]`, never flat `['main.tsx']`); every direct-child file must be covered by `rootNodes` or `foreignNodes`; `subRootFragments[].path` and `dependencyEdges[].to` are `faf.config.ts`-relative paths (`'src/routes'`), not parent-relative.
  - **`roles` & `subGraphRoles`**: Every tree requires `roles` (Rank `0` upward; elements are `TFAFRole | TFAFRole[]` with `{ name, category, isCategoryNode?, allowMultipleSymbols?, implicitRoleExtensions? }`; dot-prefixed extensions, `isCategoryNode` omitted/`true` when `implicitRoleExtensions` is set). `subGraphRoles` is `{ name: string }[]` (e.g., `[{ name: 'spec' }]`, not `['spec']`).
  - **Hierarchies & Mimetic Paths**: `horizontalHierarchyModels` (`string[][][]`, `>= 2` non-empty Rank tiers of `_kebab-case` Sub-Category names distinct from catalog `category` names); `horizontalHierarchies` (`{ path, hierarchy: string[][] }[]`, `>= 2` non-empty Rank tiers of existing direct children under `path`); `mimeticPathStructures` (`{ paths: string[], actions?: string[] }[]`).
  - **Foreigns & Frontiers**: `foreignDomains: string[]`; `foreignNodes: (string | { paths: string[], patterns: string[] })[]` (globs: case-sensitive `*`, `?`, `**`; no `!` or `{}`; patterns without `/` match filenames at any depth under `paths`, patterns with `/` match `paths`-relative paths); `publicRootNodes: string[]`; `treeDependencies` / `externalDependencies`: `{ from: string[], to: string[] }[]`.
- **Path Aliases**: Resolved from `package.json` `"imports"` (preferred for new setups; in the config file's directory) or `faf.common.aliases` (mutually exclusive — declaring both is an error; `faf.common.aliases` keys disallow trailing `/` and `*`, e.g., `'#shared': 'src/_src@shared'`); `tsconfig.json` `paths` is not read by the plugin.
- **Static Verification Boundaries (`faf/conformity`)**: Verifies structural conformity only (not the architectural norms of `AGENTS.md` §5) and rejects constructs that static analysis cannot verify (`unverified/*`), including non-literal `import()` or `require()`, CommonJS `module.exports`/`exports` and `export =`, unresolved import specifiers, cyclic Root Fragment or inter-tree dependency authorizations, and symbolic links inside Fractal Trees.
- **ESLint Setup**: Parse `faf.config.ts` with a TypeScript parser (automatic with `faf.configs.recommended` alongside `tseslint.configs.recommended`) and do not exclude `faf.config.ts` via `ignores` or `files` filters (excluding it drops config-anchored diagnostics). `faf/conformity` is diagnostic-only (provides no autofixes, though running `eslint --fix` for other rules is safe).
