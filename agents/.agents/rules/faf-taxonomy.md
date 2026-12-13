---
trigger: model_decision
description: "FAF Role catalog design, Role Reference Model (Ranks 0-12), Category Nodes vs. Fragments form, Atomic/Systemic Sub-Category models, Mimetic Path Structures, Root Fragment / Root Node dependencies, and tree-wide Horizontal Hierarchy models."
---

# FAF Taxonomy Details & Reference Models

## 1. Role Catalog & Category Form

- **Role Catalog Design** _(recommended)_:
  - Define only Roles needed to distinguish recurring domain responsibilities from auxiliary ones — avoiding both collapsing primary domain units into a generic auxiliary Role (hiding their nature and preventing Fragments from composing Fragment Nodes of that Role) and introducing speculative, single-unit, purely infrastructural, or syntax/class-mirroring Roles (Role expresses responsibility and Rank; unit-specific purpose belongs in the Fragment or Logical Node name).
  - Assign a strictly lower Rank solely when Fragment Nodes of those Roles can coexist in one Fragment with direct or transitive dependency; assign equal Rank to non-interacting auxiliary Roles; align primary Master-Node-only Roles at the highest catalog Rank so distinct primary responsibilities compose via Access Nodes.
  - Split conceptual/technical families across contractual boundaries (source Fragment Nodes from which contracts like `type` derive vs. consumers depending on those contracts) to prevent intra-Fragment cycles (e.g., `constant` < `type` < `config`/`mock`; `style`/`module`/`recipe` < `type` < `styled`; `schema`/`contract` < `type` < `handler`/`route`).
- **Category Form Selection** _(recommended)_: Use `Category Nodes` form when units require neither Fragment Node/Sub-Fragment composition nor dedicated Sub-Graph Nodes (e.g., `constant`, `model`, `type`, `config`, `mock`), and `Fragments` form otherwise.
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

## 2. Sub-Category Reference Models

_(Illustrative tree-wide Horizontal Hierarchy models; active only if declared.)_

- **Atomic Design** (UI components): Rank 0 `_atoms`, Rank 1 `_molecules`, Rank 2 `_organisms`, Rank 3 `_templates` (_recommended_: classify `pages` via a sibling Category with a distinct Role, e.g., `_pages/` with Role `page`, rather than as a component Sub-Category).
- **Systemic Design** (logical, algorithmic, or infrastructural domains): Rank 0 `_primitives`, Rank 1 `_compounds`, Rank 2 `_aggregates`, Rank 3 `_systems`, Rank 4 `_ecosystems`.

## 3. Mimetic Path Structure

Declaration on a Category of Fragments (**Parent Category**; forbidden on a Category of Category Nodes) mapping an external hierarchical address space (e.g., HTTP/REST endpoints, programmatic UI routes, CLI commands, event topics, RPC/IPC namespaces) inside Category taxonomy — unlike Root Fragments, which satisfy external filesystem-scanned router contracts (e.g., Next.js, Astro):

- **Path Sub-Categories**: Organizational direct children (other than Fractal Branch or Foreign Domains) of the Parent Category or another Path Sub-Category; forbid Access Nodes; map 1-to-1 to address segments and propagate unchanged the Parent Category's Role (overriding catalog Category-name matching):
  - **Static**: `_<segment>/` (`<segment>` in `kebab-case`, exempt from plural naming).
  - **Dynamic**: `_[<parameter>]/` (`<parameter>` in `kebab-case`).
- **Path Fragments**: Fragments (taking the Parent Category's Role) placed as direct children of the Parent Category (root coordinate) or of a Path Sub-Category (coordinate path), implementing the unit at that coordinate without replacing segment Path Sub-Categories. Named per one mutually exclusive declared mode on the Parent Category:
  - **With Action Catalog**: closed **Action Catalog** declared on the Parent Category; named `<action>-<target>` in `kebab-case` (`<action>` in Action Catalog, `<target>` identifying the entity/resource; overlapping compound `kebab-case` actions resolve by longest matching prefix in the Action Catalog).
  - **Without Action Catalog**: named `<target>` in `kebab-case`.
- **Direct Children & Constraints**: Within Parent Category or Path Sub-Category, Path Sub-Categories and Path Fragments may coexist; at most one Fractal Branch; Category Nodes and Horizontal Hierarchies over Path Sub-Categories are forbidden.

## 4. Root Fragment Dependencies & Tree-Wide Horizontal Hierarchy Models

- **Inter-Root-Fragment Dependencies**: Across distinct Root Fragments of the same Fractal Tree, dependencies between Root Nodes are permitted only via a Declaration authorizing source Root Nodes of a source Root Fragment to target Root Nodes of other Root Fragments. Multiple sources and targets authorize every source–target pair; target membership is unchanged; authorizations permit without requiring imports and grant neither reverse nor transitive edges.
- **Tree-Wide Sub-Category Models**: In addition to per-parent Horizontal Hierarchies, Sub-Categories admit **Fractal-Tree-wide models** partitioning Sub-Category names (distinct from all catalog Category names) across at least two distinct Ranks, instantiating a Horizontal Hierarchy in every Category or Sub-Category where direct-child Sub-Categories with those names appear.
