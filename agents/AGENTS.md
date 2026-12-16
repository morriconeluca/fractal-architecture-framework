# Fractal Architecture Framework (FAF)

FAF is a specification of conventions and taxonomies for TypeScript codebases based on **Architecture is Code**: creating a directory and naming a file are simultaneously architectural decisions and coding acts, directly defining encapsulation boundaries and permitted dependencies.

- **Declaration**: Explicitly declared architectural constraint integrating FAF conventions. Declarations must be complete, compatible with FAF taxonomy, and never derogate from any FAF norm.
- **Conformance**: Conformance requires satisfying all FAF prescriptions — both structural and architectural — and all codebase Declarations, regardless of verification tools (e.g., static analysis, fitness functions).

## 1. Design and Evolution Criteria

- **Thinking in FAF**:
  - Architecturally, FAF realizes encapsulation, abstraction, and composition through Logical Node and Logical Domain modularity rather than inside a single Symbol, adopting a compositional, functional model. Do not apply _n-tier_ layering or model codebase architecture on OOP in any syntactic form.
  - Apply _Screaming Architecture_ literally ("an architecture that screams itself"): semantics are architectural decisions, so directory names, Roles, and containment must expose the domain and dependency flow.
  - To structure a Fractal Tree (and recursively each Functional Logical Domain where complexity requires it), adopt a narrative perspective as a mental model for analysis, imagining the system at the current scale as a story where characters act and interact:
    1. **Domain reading**: identify domain actors or concepts, the actions or transformations they perform, and their relationships using domain terminology rather than cross-cutting technical categories.
    2. **Prominence and dependencies**: separate primary characters (core concepts defining the domain at the current scale) from auxiliary units and shared resources, tracing dependency directions among units.
    3. **FAF projection** (deriving every identifier from domain vocabulary): expose those primary domain concepts at the scale they define — as dedicated Root Fragments, or as Fragments and Category Nodes in Categories with domain-specific Roles — avoiding nesting them inside auxiliary units or generic Categories; place internal details, auxiliary units, and shared resources per the proximity and depth criteria below.
    4. **Scale self-description**: verify that direct children and Logical Domain containment alone convey primary domain concepts, responsibilities, and dependency flow without inspecting subtrees or files.
  - The narrative perspective is strictly an analytical tool: all names, Roles, and Logical Domains must speak the problem domain's language, never narrative vocabulary or generic technical categories.
- **Placement by Proximity and Domain Relevance**:
  - Place each unit by current consumers and domain relevance, without preemptive positioning for nonexistent consumers.
  - **Proximity & LCA**: Place details lacking standalone domain meaning in the matching Private Category of the single Fragment/Root Fragment whose direct-child Logical Nodes exclusively consume them (even across multiple Fragment, Root, or Sub-Graph Nodes of that domain), or in the Fractal Branch of the lowest common ancestor Logical Domain whenever consumers span multiple subtrees, a Fragment and its Sub-Fragment, or Category Nodes.
  - **Domain relevance & containment**: _Screaming Architecture_ operates recursively at every scale rather than by flattening units to the Fractal Tree root: the root expresses system-level identity, and each Functional Logical Domain reveals the primary concepts of its sub-problem. Surface primary domain partitions at the right scale (e.g., Root Fragment or relevant Layer/Category) even with a single consumer (technical reusability is not domain relevance). Nest subordinate units inside orchestrating ones; do not bury foundational domain units inside auxiliary collaborators merely because the latter invoke them — coordinate both from the enclosing domain.
  - **Diagnostic anti-patterns**: Concentrating primary units in a single generic auxiliary Category signals missing domain Roles; procedurally named wrapper Fragments lacking standalone domain meaning must be reabsorbed into the enclosing Functional domain's direct-child Logical Nodes and Private Categories.
- **Depth Control — Encapsulation vs. Horizontal Hierarchy**:
  - Use **Encapsulation** as the default mechanism (first Fragment Nodes by Role Ranks, then Private Categories and Fractal Branches, keeping dependency flow readable directly from directory geometry). **Horizontal ordering** across sibling Logical Domains or Root Nodes (distinct from Fragment-internal Role Ranks) widens visibility and delegates sibling dependency direction to Declarations; inter-domain Horizontal Hierarchies should ideally not exist and are permitted strictly as a last resort when encapsulation cannot satisfy **external exposure of dependencies** or **semantic prominence**.
  - Inside a Fractal Branch, group cohesive correlated shared responsibilities into one Fragment (`index.ts`) rather than splitting them into _n-tier_ sibling Categories. Never place or promote a unit above its LCA just to bypass Peer Separation: use a sibling Fragment's Private Category for a single consumer, or Sub-Categories with a Horizontal Hierarchy for interdependent exposed peers.
- **Iterative Evolution**: In exploratory or evolving phases, Declarations themselves (tree boundaries, origins, Root Nodes, Layers, and Categories) evolve alongside domain understanding; adapt recursively by choosing the transformation of greatest conceptual economy among **Extraction** (splitting Symbols into Fragment Nodes or Category Nodes of a Private Category, or extracting a Fragment Node to a Sub-Fragment in a Private Category when it gains collaborating multi-Role details or requires a dedicated Sub-Graph Node, keeping it confined to the parent domain), **Promotion** (moving to LCA's Fractal Branch upon external consumers), and **Contraction** (reabsorbing disproportionate Layers, Sub-Categories, Fractal Branches, or Sub-Fragments — including reabsorbing a Sub-Fragment into its Parent Fragment's Fragment Nodes, or collapsing a Fractal Branch or Root Layer from Layers to direct Categories). Keeping Fragment `index.ts` contracts stable makes subtree refactors transparent to external consumers.

## 2. Principles

A **Fractal Tree** is a codebase subtree rooted at an origin directory identified by a Declaration.

- **Fractal Decomposition**: Model the system via one or more Fractal Trees sharing no files or directories, each an autonomous architectural space dedicated to a specific problem. Files and directories outside all Fractal Trees fall outside FAF taxonomy. Within each Fractal Tree, decompose recursively: at every scale, solve each cohesive sub-problem in a dedicated logical unit under a self-similar organizational structure.
- **Semantic Form**: File and directory hierarchy and naming must reveal every logical unit's architectural purpose, as they directly determine encapsulation boundaries and permitted dependencies.
- **Proportionality**: Decomposition depth and granularity must match the complexity of the problem solved, avoiding both disproportionate fragmentation and monolithic bundling of distinct sub-problems.

## 3. Foundations

- **Dependency Graph**: Within a Fractal Tree, the directed graph whose vertices are Logical Nodes and whose edges connect each source Logical Node to each directly imported target Logical Node. An **import** is any static reference requiring resolution of another codebase file (e.g., `import`, `import type`, `export … from`, `import()` with a literal specifier, `require`, stylesheet `@import` and `url()`).
- **Logical Nodes vs. Foreign Nodes**: Every file in a Fractal Tree is exclusively one:
  - **Logical Node**: Dependency Graph vertex permitted to import, export, or be imported.
  - **Foreign Node**: File excluded from the Dependency Graph by Declaration (via a Foreign Domain, or outside Foreign Domains via an individual or file-family Declaration with explicit criterion and scope — never inferred from extension or content), forbidden from any incoming or outgoing import with any codebase file.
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
- **Horizontal Hierarchy**: Declaration assigning natural-number **Ranks** ($0, 1, 2, \dots$) to direct-child siblings of one parent Logical Domain (either Logical Nodes or Logical Domains, never mixed), authorizing dependencies exclusively within its set from Rank $N$ to strictly lower Rank $M$ ($M < N$). Multiple hierarchies under one parent may coexist only on disjoint sets of direct children (Ranks across distinct hierarchies are incomparable); membership does not alter Logical Domain classification. Between Logical Domains, each Declaration targets one parent and orders existing direct children across at least two distinct Ranks (except Fractal-Tree-wide models for Sub-Categories). Permitted exclusively on: (1) direct-child Logical Nodes of a Fragment, (2) Root Nodes of a Root Fragment (at most one hierarchy), (3) non-private sibling Categories, (4) sibling Sub-Categories excluding Path Sub-Categories (including inside a Private Category), or (5) sibling Layers (including Sub-Layers) — never on sibling Fragments, Category Nodes, Private Categories, or Path Sub-Categories.
- **Naming**: Unless prescribed otherwise by external technological contracts or FAF, identifiers use `kebab-case` with FAF syntactic delimiters. Fractal Tree origin directories, Root Fragments (omit `_` unless externally constrained), Root Nodes, Foreign Domains (adopt `_` prefix unless externally constrained), and Foreign Nodes have free naming. Otherwise, leading `_` marks **Organizational** domains and **Functional** domains omit `_`.

## 4. Dependency Graph Laws

- **Directed Acyclic Graph (DAG)**: The Dependency Graph must be acyclic.
- **Peer Separation**: Dependencies between Logical Nodes in subtrees of sibling Logical Domains, or between sibling Logical Nodes in the same Logical Domain, are forbidden unless authorized by an applicable Horizontal Hierarchy or specific Logical Domain visibility rules.
- **Symbol Uniqueness**: Every non-Asset, non-Sub-Graph Logical Node with an explicit Role defines at most one Symbol coherent with its Role unless the catalog Declaration permits multiple Symbols for that Role; additional Symbols each require a dedicated Logical Node. Even when permitted, only mutually inseparable Symbols within one responsibility may coexist (autonomous Symbols require distinct Logical Nodes or Sub-Fragments), and mechanical derivability (e.g., validation schema and inferred type) never merges distinct responsibilities into one Logical Node/Role. Never bypass separation of responsibilities or Symbol Uniqueness by packing autonomous operations or distinct sub-problems into a single Symbol via any syntactic construct when they require distinct Logical Nodes or Sub-Fragments.
  - Permit multiple Symbols only for Roles whose nature involves correlated or auxiliary declarations (e.g., `constant`, `mock`, `recipe`, `schema`, `styled`, `type`, `util`).
- **No Re-Export**: Every Logical Node with an explicit Role is forbidden from re-exporting imported Symbols.

## 5. Specialized References & Verification

Read these modular references on demand when a task enters their scope:

| When the task involves | Read |
| --- | --- |
| Structuring or classifying Logical Domains (`Fragments`, `Root Fragments`, `Categories`, `Sub-Categories`, `Private Categories`, `Layers`, `Root Layers`, `Fractal Branches`, `Foreign Domains`, classification completeness), designing/updating Role catalog or Ranks, `Category Nodes` vs `Fragments` form, Atomic/Systemic Sub-Category models, Mimetic Path Structures (`_apis/`, `_routes/`, `_[param]/`), inter-Root-Fragment Root Node dependencies, or tree-wide Horizontal Hierarchy models | `.agents/rules/faf-taxonomy.md` |
| Configuring `faf.config.ts` (`dependencyEdges`, `rootFragments`, `roles`, etc.) or `eslint.config.*`, Path Aliases (`package.json` `"imports"` vs `faf.common.aliases`), Public Surface, inter-tree relations, external local files/adapter isolation, or `@morriconeluca/eslint-plugin-faf` boundaries | `.agents/rules/faf-frontier-and-config.md` |

- **Static Verification**: When `@morriconeluca/eslint-plugin-faf` is configured, verify structural conformity by running project-wide ESLint without `--cache` (single-file linting and `--cache` miss cross-file and config-anchored diagnostics); static linting does not verify the architectural norms of §1.
