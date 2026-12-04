# Fractal Architecture Framework (FAF)

FAF is a specification of conventions and taxonomies (neither a library nor a runtime) governing TypeScript codebase architecture through directory hierarchy and file naming.

- **Declaration**: Explicitly declared architectural constraint integrating FAF conventions. Declarations must be complete, compatible with FAF taxonomy, and never derogate from any FAF norm.
- **Conformance**: Prescriptions marked _recommended_ are non-binding recommendations; every other prescription is a mandatory **norm**. Conformance requires satisfying all norms and all codebase Declarations.

## 1. Principles

A **Fractal Tree** is a codebase subtree rooted at an origin directory identified by a Declaration.

- **Fractal Decomposition**: Model the system via one or more Fractal Trees sharing no files or directories, each an autonomous architectural space dedicated to a specific problem. Files and directories outside all Fractal Trees fall outside FAF taxonomy. Within each Fractal Tree, decompose recursively: at every scale, solve each cohesive sub-problem in a dedicated logical unit under a self-similar organizational structure.
- **Semantic Form**: File and directory hierarchy and naming must reveal every logical unit's architectural purpose, as they directly determine encapsulation boundaries and permitted dependencies.
- **Proportionality**: Decomposition depth and granularity must match the complexity of the problem solved.

## 2. Foundations

- **Dependency Graph**: Within a Fractal Tree, the directed graph whose vertices are Logical Nodes and whose edges connect each source Logical Node to each directly imported target Logical Node. An **import** is any static reference requiring resolution of another codebase file (e.g., `import`, `import type`, `export … from`, `import()` with a literal specifier, `require`, stylesheet `@import` and `url()`).
- **Logical Nodes vs. Foreign Nodes**: Every file in a Fractal Tree is exclusively one:
  - **Logical Node**: Dependency Graph vertex permitted to import, export, or be imported.
  - **Foreign Node**: File excluded from the Dependency Graph by Declaration (never inferred from extension or content), forbidden from any incoming or outgoing import with any codebase file.
- **Asset**: Logical Node whose content is not TypeScript or JavaScript code (e.g., stylesheets, fonts, images, JSON).
- **Symbol**: Each root-scope declaration in a non-Asset Logical Node, in value or type space, exported or unexported (e.g., `const`, `let`, `var`, `function`, `class`, `enum`, `type`, `interface`, `namespace`).
  - **Distinct Symbols**: each binding in multi-variable or destructured declarations; each homonymous declaration subject to declaration merging; each declaration initialized with an imported binding.
  - **Single Symbol**: all overload signatures with the implementation of the same function; an anonymous `export default`.
  - Import declarations introduce no Symbols.
- **Role**: Semantic label qualifying a Logical Node's architectural responsibility. A **catalog Declaration** establishes a closed Role set, distinguishes **Sub-Graph Roles** from ordinary Roles, and for each ordinary Role defines its Rank, distinct exact Category name, Category form (`Fragments` or `Category Nodes`), whether multiple Symbols are permitted, and any **implicit extensions** (Asset extensions bound to one Role; first segment must match no catalog Role or Sub-Graph Role name). With `<name>` having no `.` and `<extension>` as the final segment or a trailing sequence matching an implicit extension (e.g., `.tar.gz`), a Logical Node's Role (except Root Nodes) is:
  - **Explicit**: `<name>.<role>.<extension>` with `<role>` in the catalog (e.g., `button.component.tsx`).
  - **Implicit**: Asset `<name>.<extension>` matching an implicit extension of that Role (e.g., `theme.css`).
  - **Absent**: neither form (e.g., `index.ts`, `example.util.spec.ts`).
- **Execution Sub-Graphs and Sub-Graph Nodes**: Each execution context (runtime, build, test, Storybook) operates on an **Execution Sub-Graph** reachable from its entry Logical Nodes. A **Sub-Graph Role** (e.g., `spec`, `story`) is exclusively explicit and reserved for entry Logical Nodes of dedicated Execution Sub-Graphs; a **Sub-Graph Node** must not be imported by any Logical Node.
- **Logical Domain**: Every directory in a Fractal Tree, forming a transitive semantic boundary over its subtree:
  - **Functional**: isolates a single logical unit (`Fragment`, `Root Fragment`).
  - **Organizational**: does not constitute a single logical unit (`Category`, `Sub-Category`, `Path Sub-Category`, `Layer`, `Root Layer`, `Fractal Branch`, `Foreign Domain`).
- **Horizontal Hierarchy**: Declaration assigning natural-number **Ranks** ($0, 1, 2, \dots$) to direct-child siblings of one parent Logical Domain (either Logical Nodes or Logical Domains, never mixed), authorizing dependencies exclusively within its set from Rank $N$ to strictly lower Rank $M$ ($M < N$). Permitted exclusively on: (1) direct-child Logical Nodes of a Fragment, (2) Root Nodes of a Root Fragment (at most one hierarchy), (3) non-private sibling Categories, (4) sibling Sub-Categories excluding Path Sub-Categories (including inside a Private Category), or (5) sibling Layers (including Sub-Layers) — never on sibling Fragments, Category Nodes, Private Categories, or Path Sub-Categories.
- **Naming**: Unless prescribed otherwise below, identifiers use `kebab-case` with FAF syntactic delimiters. Fractal Tree origin directories, Root Fragments (_recommended_: omit `_`), Root Nodes, Foreign Domains (_recommended_: `_` prefix unless externally constrained), and Foreign Nodes have free naming. Otherwise, leading `_` marks **Organizational** domains and **Functional** domains omit `_`.

## 3. Dependency Graph Laws

- **Directed Acyclic Graph (DAG)**: The Dependency Graph must be acyclic.
- **Peer Separation**: Dependencies between Logical Nodes in subtrees of sibling Logical Domains, or between sibling Logical Nodes in the same Logical Domain, are forbidden unless authorized by an applicable Horizontal Hierarchy or specific Logical Domain visibility rules.
- **Symbol Uniqueness**: Every non-Asset, non-Sub-Graph Logical Node with an explicit Role defines at most one Symbol coherent with its Role unless the catalog Declaration permits multiple Symbols for that Role; additional Symbols each require a dedicated Logical Node. Even when permitted, only mutually inseparable Symbols within one responsibility may coexist (autonomous Symbols require distinct Logical Nodes or Sub-Fragments), and mechanical derivability (e.g., validation schema and inferred type) never merges distinct responsibilities into one Logical Node/Role.
  - _Recommended_: permit multiple Symbols only for auxiliary/correlated Roles (e.g., `constant`, `mock`, `recipe`, `schema`, `styled`, `type`, `util`), and do not bypass separation of responsibilities by bundling distinct domain logic into one Symbol.
- **No Re-Export**: Every Logical Node with an explicit Role is forbidden from re-exporting imported Symbols.

## 4. Logical Domains (Core Rules)

Every Logical Domain may directly contain Foreign Nodes and Foreign Domains; each kind restricts its remaining direct children as follows:

- **Fragments**: Placed exclusively as a direct child of a Category (including Private Category), Sub-Category, or Path Sub-Category. May enclose **Sub-Fragments** only via intermediate Organizational domains (nearest enclosing Fragment = **Parent Fragment**). Direct children: Private Categories, at most one Fractal Branch, and direct-child Logical Nodes (at most one per explicit Role):
  - **Fragment Nodes** (`<fragment>.<role>.<extension>`, where `<fragment>` matches the Fragment directory name): include a mandatory **Master Node** matching the Fragment's Role, which must define and export a single root-scope Symbol (even if the catalog permits multiple Symbols for that Role). Only higher-Rank direct-child Logical Nodes of the same Fragment may import its Fragment Nodes.
  - **Access Node** (`index.ts`): mandatory, unique, Role-absent public interface. Must re-export the Master Node's Symbol, may selectively re-export other Fragment Nodes' Symbols of the same Fragment, must not define its own Symbols, and must not import or re-export anything else.
  - **Sub-Graph Nodes** (`<fragment>.<role>.<extension>`): explicit Sub-Graph Role observing the Fragment's Fragment Nodes.
  - **Internal Horizontal Hierarchy**: Catalog Ranks govern exclusively direct-child Logical Nodes within a single Fragment, never sibling Categories or other Logical Domains. `index.ts` and Sub-Graph Nodes jointly occupy `maxCatalogRank + 1` (neither may import the other); every non-Master Fragment Node has Rank strictly lower than the Master Node.
- **Root Fragments** (e.g., `src/`, `app/`): Placed exclusively as a Fractal Tree origin or direct child of another Root Fragment (declared explicitly; has no Master Node or Access Node semantics — any direct-child filename, including `index.ts`, is a Root Node only if declared). Direct children: declared child Root Fragments, Private Categories, at most one Fractal Branch, and **Root Nodes** (exhaustively declared; every other direct-child file must be declared as a Foreign Node; Role-absent regardless of filename; exempt from Role Ranks, Symbol Uniqueness, and No Re-Export). Within the same tree, Root Nodes may only be imported by authorized Root Nodes.
- **Categories** (_recommended_: plural name): Any directory matching a catalog Category name (unless Path Sub-Category or Foreign Domain) imposes its Role. Placed exclusively under a Root Layer, Layer, or Fractal Branch (non-private), or under a Fragment/Root Fragment (**Private Category**); forbids `index.ts` and direct-child absent/mismatched Roles. Per Role tree-wide, takes one mutually exclusive form: **Fragments** (`_components/button/`) or **Category Nodes** (explicit `_types/user.type.ts` or implicit `_styles/theme.css`). Logical Nodes with an implicit Role are permitted only as Category Nodes; any Role with implicit extensions must adopt `Category Nodes` form tree-wide. Roles with `Category Nodes` form forbid Fragment encapsulation and dedicated Sub-Graph Nodes for that Role, while remaining valid in explicit form as non-Master Fragment Nodes.
  - **Sub-Categories** (_recommended_: plural name): Organizational children (other than Fractal Branches, Foreign Domains, or Path Sub-Categories) of a Category (**Parent Category**) or Sub-Category matching no catalog Category name; propagate Parent Category's Role and form, forbid `index.ts`, and are mutually exclusive with direct Fragments/Category Nodes.
  - **Private Categories**: Under a Fragment/Root Fragment, importable externally exclusively by direct-child Logical Nodes of the parent domain (in a Fragment: Fragment Nodes and Sub-Graph Nodes, excluding `index.ts`; in a Root Fragment: Root Nodes); strictly unidirectional (cannot import parent's direct-child Logical Nodes).
- **Layers & Root Layers**: Cross-Role Organizational domains (bind/impose no Role). A **Root Layer** (e.g., `src/`) is a Fractal Tree origin (every tree origin is either a Root Fragment or Root Layer). **Layers** (`Sub-Layers` inside Layers) reside only under a Root Layer, Fractal Branch, or Layer, never as siblings of Categories/Sub-Categories. Each holds at most one Fractal Branch and exclusively one of non-private Categories or (Sub-)Layers.
- **Fractal Branches** (`_<scope>@shared/`, where `<scope>` = parent name without leading `_`, max one per parent): Placed under any Logical Domain except another Fractal Branch or Foreign Domain; holds exclusively one of non-private Categories or Layers. Accessible only to Logical Nodes in the parent domain's subtree (excluding Fragment `index.ts`), importing exclusively units classified by direct Categories or Layers/Sub-Layers' Categories, including their Sub-Categories and Path Sub-Categories (Fragment -> `index.ts`; Category Node -> itself) without crossing into Fragments, Private Categories, or nested Fractal Branches; strictly unidirectional (cannot depend, directly or indirectly, on the parent's direct-child Logical Nodes or other subtrees).
- **Foreign Domains** (e.g., `_tooling/`): Direct child of any Logical Domain identified by Declaration; the Declaration covers its entire subtree automatically without individual enumeration, admitting exclusively Foreign Nodes and Foreign Domains and overriding Category-name matching at that path.
- **Classification Completeness**: Every file and directory in a Fractal Tree must be uniquely classified. In Layer-eligible containers (`Root Layer`, `Layer`, `Fractal Branch`), `_`-prefixed directories not classified as Categories, Fractal Branches, or Foreign Domains are Layers.
- **Tree Frontier & Path Aliases**: Fractal Trees are isolated by default: external imports into a tree are restricted to its Public Surface, and a tree's Logical Nodes (never Fragment Access Nodes) may import from another Fractal Tree (via its Public Surface) or local codebase files outside all Fractal Trees (distinct from external library packages) only when authorized by Declaration. Intra-tree Path Aliases must anchor directly to a Fractal Branch (e.g., `"#shared/*": "./src/_src@shared/*"`).

## 5. Design and Evolution Criteria

All prescriptions in this section are _recommended_ (non-binding).

- **Thinking in FAF**:
  - Architecturally, FAF realizes encapsulation and abstraction through file and Logical Domain modularity rather than class hierarchies, adopting a compositional, functional model. Do not apply _n-tier_ layering or model codebase architecture on OOP class/inheritance design.
  - Apply _Screaming Architecture_ literally ("an architecture that screams itself"): semantics are architectural decisions, so directory names, Roles, and containment must expose the domain and dependency flow.
  - To structure a Fractal Tree (and recursively each Functional Logical Domain where complexity requires it), analyze the domain as a narrative model of characters acting and interacting:
    1. **Domain reading**: identify domain actors or concepts, the actions or transformations they perform, and their relationships using domain terminology rather than cross-cutting technical categories.
    2. **Prominence and dependencies**: separate primary characters (core concepts defining the domain at the current scale) from auxiliary units and shared resources, tracing dependency directions among units.
    3. **FAF projection** (deriving every identifier from domain vocabulary): expose primary characters at the scale they define — as dedicated Root Fragments, or as Fragments and Category Nodes in Categories with domain-specific Roles — avoiding nesting them inside auxiliary units or generic Categories; place internal details, auxiliary units, and shared resources per the proximity and depth criteria below.
    4. **Scale self-description**: verify that direct children and Logical Domain containment alone convey primary characters, responsibilities, and dependency flow without inspecting subtrees or files.
- **Placement by Proximity and Domain Relevance**:
  - Place each unit by current consumers and domain relevance, without preemptive positioning for nonexistent consumers.
  - **Proximity & LCA**: Place details lacking standalone domain meaning in the matching Private Category of the single Fragment/Root Fragment whose direct-child Logical Nodes exclusively consume them (even across multiple Fragment, Root, or Sub-Graph Nodes of that domain), or in the Fractal Branch of the lowest common ancestor Logical Domain whenever consumers span multiple subtrees, a Fragment and its Sub-Fragment, or Category Nodes.
  - **Domain relevance & containment**: Surface primary domain partitions at the right scale (e.g., Root Fragment or relevant Layer/Category) even with a single consumer (technical reusability is not domain relevance). Nest subordinate units inside orchestrating ones; do not bury foundational domain units inside auxiliary collaborators.
  - **Diagnostic anti-patterns**: Concentrating primary units in a single generic auxiliary Category signals missing domain Roles; procedurally named wrapper Fragments lacking standalone domain meaning should be reabsorbed into the enclosing Functional domain's direct-child Logical Nodes and Private Categories.
- **Depth Control — Encapsulation vs. Horizontal Hierarchy**:
  - Prioritize **Encapsulation** (first Fragment Nodes by Role Ranks, then Private Categories and Fractal Branches) over **Horizontal ordering** (use Horizontal Hierarchies across domains/Root Nodes solely for **external exposure of dependencies** or **semantic prominence**).
  - Inside a Fractal Branch, group cohesive correlated shared responsibilities into one Fragment (`index.ts`) rather than splitting them into _n-tier_ sibling Categories. Never place or promote a unit above its LCA just to bypass Peer Separation: use a sibling Fragment's Private Category for a single consumer, or Sub-Categories with a Horizontal Hierarchy for interdependent exposed peers.
- **Iterative Evolution**: Structural refactoring in exploratory phases is natural; adapt recursively via **Extraction** (splitting Symbols into Fragment Nodes or Category Nodes of a Private Category, or extracting a Fragment Node to a Sub-Fragment in a Private Category), **Promotion** (moving to LCA's Fractal Branch upon external consumers), or **Contraction** (reabsorbing disproportionate Layers, Sub-Categories, Fractal Branches, or Sub-Fragments). Keeping Fragment `index.ts` contracts stable makes subtree refactors transparent to external consumers.

## 6. Specialized References & Verification

Read these modular references on demand when a task enters their scope:

| When the task involves | Read |
| --- | --- |
| Designing/updating Role catalog or Ranks, `Category Nodes` vs `Fragments` form, Atomic/Systemic Sub-Category models, Mimetic Path Structures (`_apis/`, `_routes/`, `_[param]/`), inter-Root-Fragment Root Node dependencies, or Horizontal Hierarchy edge cases | `.agents/rules/faf-taxonomy.md` |
| Configuring `faf.config.ts` (`dependencyEdges`, `rootFragments`, `roles`, etc.) or `eslint.config.*`, Path Aliases (`package.json` `"imports"` vs `faf.common.aliases`), Public Surface, inter-tree relations, external local files/adapter isolation, or `@morriconeluca/eslint-plugin-faf` boundaries | `.agents/rules/faf-frontier-and-config.md` |

- **Static Verification**: When `@morriconeluca/eslint-plugin-faf` is configured, verify full conformity with project-wide `eslint .` without `--cache` (single-file linting and `--cache` miss cross-file and config-anchored diagnostics).
