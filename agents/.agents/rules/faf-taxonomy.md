---
trigger: model_decision
description: "FAF Logical Domains taxonomy (Fragments, Root Fragments, Categories, Sub-Categories, Private Categories, Layers, Root Layers, Fractal Branches, Foreign Domains, Classification Completeness), Role catalog design, Role Reference Model (Ranks 0-12), Category Nodes vs. Fragments form, Atomic/Systemic Sub-Category models, Mimetic Path Structures, Root Fragment / Root Node dependencies, and tree-wide Horizontal Hierarchy models."
---

# FAF Taxonomy & Reference Models

## 1. Logical Domains (Core Rules)

Every Logical Domain may directly contain Foreign Nodes and Foreign Domains; each kind restricts its remaining direct children as follows:

- **Fragments**: Placed exclusively as a direct child of a Category (including Private Category), Sub-Category, or Path Sub-Category. May enclose **Sub-Fragments** only via intermediate Organizational domains (nearest enclosing Fragment = **Parent Fragment**). Direct children: Private Categories, at most one Fractal Branch, and direct-child Logical Nodes (at most one per explicit Role):
  - **Fragment Nodes** (`<fragment>.<role>.<extension>`, explicit non-Sub-Graph Role, where `<fragment>` matches the Fragment directory name): include a mandatory **Master Node** matching the Fragment's Role, which must define and export a single root-scope Symbol (even if the catalog permits multiple Symbols for that Role). Only higher-Rank direct-child Logical Nodes of the same Fragment may import its Fragment Nodes.
  - **Access Node** (`index.ts`): mandatory, unique, Role-absent public interface. Must re-export the Master Node's Symbol, may selectively re-export other Fragment Nodes' Symbols of the same Fragment, must not define its own Symbols, and must not import or re-export anything else.
  - **Sub-Graph Nodes** (`<fragment>.<role>.<extension>`): explicit Sub-Graph Role consuming or observing the Fragment's Fragment Nodes.
  - **Internal Horizontal Hierarchy**: Catalog Ranks govern exclusively direct-child Logical Nodes within a single Fragment, never sibling Categories or other Logical Domains. `index.ts` and Sub-Graph Nodes jointly occupy `maxCatalogRank + 1` (neither may import the other); every non-Master Fragment Node has Rank strictly lower than the Master Node.
- **Root Fragments** (e.g., `src/`, `app/`): External tool frontiers (e.g., bundler entry points, file-system routing) or primary top-level functional partitions surfaced directly at the Fractal Tree root without hiding them under intermediate domains lacking standalone meaning. Placed exclusively as a Fractal Tree origin or direct child of another Root Fragment (declared explicitly; has no Master Node or Access Node semantics — any direct-child filename, including `index.ts`, is a Root Node only if declared). Direct children: declared child Root Fragments, Private Categories, at most one Fractal Branch, and **Root Nodes** (exhaustively declared; every other direct-child file must be declared as a Foreign Node; Role-absent regardless of filename; exempt from Role Ranks, Symbol Uniqueness, and No Re-Export). Within the same tree, Root Nodes may only be imported by authorized Root Nodes (within the same Root Fragment via its single declared Horizontal Hierarchy, or across distinct Root Fragments via Declaration).
- **Categories** (prefer plural names): Any directory matching a catalog Category name (unless Path Sub-Category or Foreign Domain) imposes its Role. Placed exclusively under a Root Layer, Layer, or Fractal Branch (non-private), or under a Fragment/Root Fragment (**Private Category**); may directly contain at most one Fractal Branch and forbids `index.ts` and direct-child absent/mismatched Roles. Per Role tree-wide, takes one mutually exclusive form: **Fragments** (`_components/button/`) or **Category Nodes** (explicit `_types/user.type.ts` or implicit `_styles/theme.css`). Logical Nodes with an implicit Role are permitted only as Category Nodes; any Role with implicit extensions must adopt `Category Nodes` form tree-wide. Roles with `Category Nodes` form forbid Fragment encapsulation and dedicated Sub-Graph Nodes for that Role, while remaining valid in explicit form as non-Master Fragment Nodes.
  - **Sub-Categories** (prefer plural names): Organizational children (other than Fractal Branches, Foreign Domains, or Path Sub-Categories) of a Category (**Parent Category**) or Sub-Category matching no catalog Category name; propagate Parent Category's Role and form, forbid `index.ts`, and are mutually exclusive with direct Fragments/Category Nodes.
  - **Private Categories**: Under a Fragment/Root Fragment, importable externally exclusively by direct-child Logical Nodes of the parent domain (in a Fragment: Fragment Nodes and Sub-Graph Nodes, excluding `index.ts`; in a Root Fragment: Root Nodes); strictly unidirectional (cannot import parent's direct-child Logical Nodes).
- **Layers & Root Layers**: Cross-Role Organizational domains (bind/impose no Role). A **Root Layer** (e.g., `src/`) is placed exclusively as a declared Fractal Tree origin (every tree origin is either a Root Fragment or Root Layer). **Layers** (`Sub-Layers` inside Layers) reside only under a Root Layer, Fractal Branch, or Layer, never as siblings of Categories/Sub-Categories. Each holds at most one Fractal Branch and exclusively one of non-private Categories or (Sub-)Layers.
- **Fractal Branches** (`_<scope>@shared/`, where `<scope>` = parent name without leading `_`, max one per parent): Placed under any Logical Domain except another Fractal Branch or Foreign Domain; holds exclusively one of non-private Categories or Layers. Accessible only to Logical Nodes in the parent domain's subtree (excluding Fragment `index.ts`), importing exclusively units classified by direct Categories or Layers/Sub-Layers' Categories, including their Sub-Categories and Path Sub-Categories (Fragment -> `index.ts`; Category Node -> itself) without crossing into Fragments, Private Categories, or nested Fractal Branches; strictly unidirectional (cannot depend, directly or indirectly, on the parent's direct-child Logical Nodes or other subtrees).
- **Foreign Domains** (e.g., `_tooling/`): Direct child of any Logical Domain identified by Declaration; the Declaration covers its entire subtree automatically without individual enumeration, admitting exclusively Foreign Nodes and Foreign Domains and overriding Category-name matching at that path.
- **Classification Completeness**: Every file and directory in a Fractal Tree must be uniquely classified. In Layer-eligible containers (`Root Layer`, `Layer`, `Fractal Branch`), `_`-prefixed directories not classified as Categories, Fractal Branches, or Foreign Domains are Layers.

## 2. Role Catalog & Category Form

- **Role Catalog Design**:
  - Define only Roles needed to distinguish recurring domain responsibilities from auxiliary ones — avoiding both collapsing primary domain units into a generic auxiliary Role (hiding their nature and preventing Fragments from composing Fragment Nodes of that Role) and introducing speculative, single-unit, purely infrastructural, or syntax/class-mirroring Roles (Role expresses responsibility and Rank; unit-specific purpose belongs in the Fragment or Logical Node name).
  - Assign a strictly lower Rank solely when Fragment Nodes of those Roles can coexist in one Fragment with direct or transitive dependency; assign equal Rank to non-interacting auxiliary Roles; align primary Master-Node-only Roles at the highest catalog Rank so distinct primary responsibilities compose via Access Nodes.
  - Split conceptual/technical families across contractual boundaries (source Fragment Nodes from which contracts like `type` derive vs. consumers depending on those contracts) to prevent intra-Fragment cycles (e.g., `constant` < `type` < `config`/`mock`; `style`/`module`/`recipe` < `type` < `styled`; `schema`/`contract` < `type` < `handler`/`route`).
- **Category Form Selection**: Use `Category Nodes` form when units require neither Fragment Node/Sub-Fragment composition nor dedicated Sub-Graph Nodes (e.g., `constant`, `model`, `type`, `config`, `mock`), and `Fragments` form otherwise.
- **Role Reference Model** _(illustrative; active only as adopted by Declaration — select or adapt Roles to fit the codebase's domain and stack)_:
  - **Rank 0** _(Static Primitives)_: `constant`, `font`, `image`
  - **Rank 1** _(Declarative Definitions)_: `markup`, `model` (logic-free data structures/tables), `module` (CSS Modules), `style` (CSS)
  - **Rank 2** _(Style Variants & Schemas)_: `recipe`, `schema`
  - **Rank 3** _(Declarative Endpoint, Procedure, and Event Specs)_: `contract`
  - **Rank 4** _(Static Types)_: `type`
  - **Rank 5** _(Typed Production Constructs)_: `config`, `error`, `styled`
  - **Rank 6** _(Simulation Data)_: `mock`
  - **Rank 7** _(Pure Functional Processing)_: `util`
  - **Rank 8** _(Preconfigured Instances)_: `instance`
  - **Rank 9** _(External Data & Service Connectors)_: `api`, `repository` (cohesive persistence/data access)
  - **Rank 10** _(Local Coordination)_: `handler`, `hook`
  - **Rank 11** _(Application Coordination)_: `component`, `context`, `job`, `layout`, `middleware`, `page`, `route`, `router`, `store`
  - **Rank 12** _(Implicit `maxCatalogRank + 1` — not declared in catalog Role Ranks)_: `index.ts` (Access Node), `spec` (Sub-Graph), `story` (Sub-Graph)

## 3. Sub-Category Reference Models

_(Illustrative tree-wide Horizontal Hierarchy models; active only if declared.)_

- **Atomic Design** (UI components): Rank 0 `_atoms`, Rank 1 `_molecules`, Rank 2 `_organisms`, Rank 3 `_templates` (classify `pages` via a sibling Category with a distinct Role, e.g., `_pages/` with Role `page`, rather than as a component Sub-Category).
- **Systemic Design** (logical, algorithmic, or infrastructural domains): Rank 0 `_primitives`, Rank 1 `_compounds`, Rank 2 `_aggregates`, Rank 3 `_systems`, Rank 4 `_ecosystems`.

## 4. Mimetic Path Structure

Declaration on a Category of Fragments (**Parent Category**; forbidden on a Category of Category Nodes) mapping an external hierarchical address space (e.g., HTTP/REST endpoints, programmatic UI routes, CLI commands, event topics, RPC/IPC namespaces) inside Category taxonomy — unlike Root Fragments, which satisfy external filesystem-scanned router contracts (e.g., Next.js, Astro):

- **Path Sub-Categories**: Organizational direct children (other than Fractal Branch or Foreign Domains) of the Parent Category or another Path Sub-Category; forbid Access Nodes; map 1-to-1 to address segments and propagate unchanged the Parent Category's Role (overriding catalog Category-name matching):
  - **Static**: `_<segment>/` (`<segment>` in `kebab-case`, exempt from plural naming).
  - **Dynamic**: `_[<parameter>]/` (`<parameter>` in `kebab-case`).
- **Path Fragments**: Fragments (taking the Parent Category's Role) placed as direct children of the Parent Category (root coordinate) or of a Path Sub-Category (coordinate path), implementing the unit at that coordinate without replacing segment Path Sub-Categories. Named per one mutually exclusive declared mode on the Parent Category:
  - **With Action Catalog**: closed **Action Catalog** declared on the Parent Category; named `<action>-<target>` in `kebab-case` (`<action>` in Action Catalog, `<target>` identifying the entity/resource; overlapping compound `kebab-case` actions resolve by longest matching prefix in the Action Catalog).
  - **Without Action Catalog**: named `<target>` in `kebab-case`.
- **Direct Children & Constraints**: Within Parent Category or Path Sub-Category, Path Sub-Categories and Path Fragments may coexist; at most one Fractal Branch; Category Nodes and Horizontal Hierarchies over Path Sub-Categories are forbidden.

## 5. Root Fragment Dependencies & Tree-Wide Horizontal Hierarchy Models

- **Inter-Root-Fragment Dependencies**: Across distinct Root Fragments of the same Fractal Tree, dependencies between Root Nodes are permitted only via a Declaration authorizing source Root Nodes of a source Root Fragment to target Root Nodes of other Root Fragments. Multiple sources and targets authorize every source–target pair; target membership is unchanged; authorizations permit without requiring imports and grant neither reverse nor transitive edges.
- **Tree-Wide Sub-Category Models**: In addition to per-parent Horizontal Hierarchies, Sub-Categories admit **Fractal-Tree-wide models** partitioning Sub-Category names (distinct from all catalog Category names) across at least two distinct Ranks, instantiating a Horizontal Hierarchy in every Category or Sub-Category where direct-child Sub-Categories with those names appear.
