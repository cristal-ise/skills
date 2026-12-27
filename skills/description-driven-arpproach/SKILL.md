---
name: description-driven-approach
description: >-
  Architect, implement, and refactor evolvable, runtime-reconfigurable, and
  fully traceable software systems using the Description-Driven Approach (DDA).
  Use when building systems with evolving requirements, dynamic LifeCycles,
  versioned data schemas, runtime migration, state-machine-governed Actions,
  role/permission access control, task-based UIs and command-oriented APIs,
  audit/provenance trails, or constrained DSLs that pair with coding agents.
---

# Description-Driven Approach (DDA)

The **Description-Driven Approach (DDA)** is an architectural style for
**evolvable systems** that must adapt to changing requirements over long
lifespans without downtime, recompilation, or redeployment. Instead of
hard-coding domain models, business processes, and relationships into static
application code, a DDA system stores **versionable, runtime-modifiable
descriptions** (model-as-data) alongside -- and managed separately from -- their
runtime instances.

---

## 1. Core Architectural Foundations

### 1.1 DDA vs. Traditional Model-Driven Engineering (MDE)
- **MDE** typically treats models as static design-time blueprints for code
  generation, risking misalignment between the model and running code.
- **DDA** treats descriptions as **living first-class objects** in the same
  runtime environment as the data they describe. Applications run directly on
  top of the descriptions, enabling **deferred commitment** (changing a type's
  design even after instances exist and are actively executing `LifeCycles`).

### 1.2 Two-Dimensional Abstraction Model
Every DDA system combines two orthogonal abstractions:
1. **Vertical (Model Abstraction - `is-an-instance-of`)**:
   - **L0 - Instance Layer**: Domain objects and operational data instances
     (e.g., a physical part, order, or patient record).
   - **L1 - Model Layer**: Descriptions that define the structure, schema, and
     `LifeCycle` of L0 instances.
   - **L2 - Meta-Model Layer**: The modeling formalism defining what a
     Description, `LifeCycle`, `CompositeAction`, `Action`, `StateMachine`, or
     `Schema` is.
   - **L3 - Meta-Meta-Model Layer**: The root self-hosting modeling level
     supporting interoperability and extensibility of the meta-model itself.
2. **Horizontal (Descriptive Abstraction - `is-described-by`)**:
   - Separates **Base-Level** (`Data` / `Instance`) from **Meta-Level**
     (`Meta-Data` / `Description`) at each vertical layer.
   - Captures **mesodata** (information emerging during design and system use)
     and allows descriptions and instances to **evolve independently and
     asynchronously**, so multiple versions of a model or `LifeCycle` can
     coexist in production simultaneously.

---

## 2. Four Pillars & Pattern Reification

A DDA system rests on four architectural pillars:
1. **Multi-layered meta-modeling** (L0-L3).
2. **Reflective meta-level architecture**: Implicit system aspects are
   **reified** (promoted to explicit, causally connected first-class
   meta-objects). Manipulating a meta-object immediately affects system
   behavior.
3. **Explicitly reified semantic relationships**: Associations are promoted to
   first-class objects with their own state and propagation rules, removing
   dependency boilerplate from application code:
   - **Aggregation** *(Structural - Tree Pattern)*: Part-whole hierarchies;
     propagates operations (copy, delete, move) from parent to child by default.
   - **Generalization** *(Structural - Tree Pattern)*: Superclass-subclass
     inheritance; propagates attributes, methods, and optionally versioning.
   - **Describes** *(Behavioral - Type Object Pattern)*: Links base-level
     objects/models to meta-level descriptions. **Non-transitive by default** -- the
     domain explicitly governs whether versioning a description versions its
     existing instances.
   - **Dependency** *(Behavioral - Publisher-Subscriber & Mediator Patterns)*:
     Localizes change notification, inter-object communication, and consistency
     control to the relationship object itself.
4. **Unification via the Reified Graph Pattern**: Structural compositions and
   behavioral dependencies -- both within a layer (base-level graph, meta-level
   graph) and between layers (`Describes` graph) -- are represented uniformly as
   a **Graph** of **Nodes** and **Relationships**.

---

## 3. Canonical Domain Model (CRISTAL-iSE & Domain-Driven Design (DDD) Alignment)

### 3.1 Uniformity Principle: Everything Is an `Item`
Unlike systems that implement meta-models in a completely separate mechanism
from their instances, a canonical DDA system implements **both Descriptions (L1)
and Instances (L0) using the exact same internal model**: the **`Item`**
(Domain-Driven Design (DDD) Aggregate Root).
- An **Item Description** is itself an `Item` whose `LifeCycle` manages the
  description's data and includes an instantiation `Action` that creates new L0
  `Items`.
- An **`Agent`** is also an `Item` that holds `Roles` and executes `Actions`,
  sharing the same `Item` identity, `ItemAliases`, `Properties`, `LifeCycle`,
  `Outcomes`, and `Event` provenance.
- Because descriptions, agents, and instances share one representation, they
  share the same versioning, persistence, querying, and replication mechanisms.

### 3.2 `Item` Internal Structure & Domain Primitives

> **Technology & Terminology Notes**:
> - **JSON / JSON Schema vs. CRISTAL-iSE XML / XSD**: Prefer **JSON** for
>   `Outcomes` and **JSON Schema** for `Schemas` in modern DDA
>   implementations. *(Comment: The reference CRISTAL-iSE framework uses
>   **XML** and **XSD** for Outcomes and Schemas, along with XPath for
>   outcome-driven triggers.)*
> - **LifeCycle & Action vs. CRISTAL-iSE Workflow & Activity**: DDA
>   standardizes on **`LifeCycle`**, **`CompositeAction`**, and **`Action`**.
>   *(Comment: CRISTAL-iSE uses **Workflow** and **Activity** for these
>   concepts.)*

| Primitive | Role / Classification | Responsibility |
| --- | --- | --- |
| **Item** | Aggregate Root | Primary unit of abstraction (data, process, agent, role, or description). Enforces `LifeCycle` invariants. |
| **ItemAlias** | Value Object | User-defined (domain-defined), path-like name of an `Item` (e.g., `/users/kovax` or `/desc/Actions/DeliverOrder`). An `Item` may have one or more `ItemAliases`. |
| **LifeCycle** | Entity | The top-level `CompositeAction` of an `Item`, enforcing valid execution order from creation to completion. |
| **CompositeAction** | Entity | A directed graph composing `Actions` and/or nested `CompositeActions` into a reusable sub-process. The `Item`'s `LifeCycle` is its top-level `CompositeAction`. |
| **Action** | Entity | Atomic execution step governed by a `StateMachine`, specifying required parameters, `Schema`, and authorized `Roles`/`Agents`. May be transactional or non-transactional. |
| **StateMachine** | Entity / Description | Defines `Action` behavior, including the valid `States` and `Transitions` required to execute it. |
| **Script** | Entity / Description | Versioned piece of logic stored as an `Outcome` conforming to a `Script` `Schema` (defining input parameters/types, output variable, imports, language, and script text). Executed during `Action` transitions or `LifeCycle` branching. |
| **Query** | Entity / Description | Versioned backend query stored as an `Outcome` and associated with an `Action`, implemented in the database's supported query language and executed on the database server to return a structured `Outcome` (used to initialize an `Outcome` or run automatically like a `Script`). |
| **Agent** | Actor / Entity Root | An `Item` that holds `Roles` and executes `Actions` (human user or external computational process via API). |
| **Role** | Entity | Defines a list of `Permissions` assigned to `Agents` to govern what they can execute. |
| **Permission** | Value Object | Authorization rule to execute an `Action` and its `Transition` within the context of an `Item` type. Uses 4 segments: `<itemType>:<actionName>:<transitionName>:<itemId>` (supports `*` wildcards and regex, e.g., `*:*:*:*` permits any action in the system). |
| **Event** | Domain Event | Immutable record of every `Action` state transition; forms the provenance audit trail. |
| **Outcome** | Value Object | Structured document (preferably **JSON**; *CRISTAL-iSE uses XML*) produced by a completion `Event`, validated against a `Schema`. |
| **Schema** | Entity / Description | Defines the structure and validation constraints of an `Outcome` (preferably **JSON Schema**; *CRISTAL-iSE uses XML Schema / XSD*). |
| **Viewpoint** | Value Object | Pointer to a specific version of an `Item`'s `Outcome` (e.g., `latest` or a pinned description version). |
| **Property** | Value Object | Name/value pair typing and labeling an `Item`, denormalized for fast querying. |
| **Collection** | Aggregate | Structural grouping linking `Items` together via typed slots. |

### 3.3 Execution Semantics: StateMachines, Access Control, Scripts/Queries, Domain Addressing, Task-Based UI & Migration
- **StateMachine-Driven Action Execution**: Every `Action` executes according
  to an explicit `StateMachine` that defines its `States` (e.g., `Waiting`,
  `Started`, `Complete`) and allowed `Transitions`. Every valid `Transition`
  emits an `Event`; completion transitions validate and persist an `Outcome`
  against the `Action`'s `Schema`. `CompositeActions` (including the top-level
  `LifeCycle`) coordinate execution ordering across their child `Actions` and
  nested `CompositeActions`.
- **`Script` & `Query` Execution**: For optimization, an `Action` can be marked
  as **transactional** or **non-transactional**. When an `Action` is
  transactional, its `Script` executes **server-side** within the database
  transaction; otherwise, it executes **client-side** outside the transaction
  (in the `Agent` process). `Queries` execute on the **database server** to
  initialize or produce a `Schema`-validated `Outcome`.
- **Role & Permission Enforcement**: Every state change is performed by an
  authenticated `Agent` (an `Item` that holds `Roles` and executes `Actions`).
  Before any `Action` `Transition` is executed, the kernel evaluates the acting
  `Agent`'s `Roles` against the 4-segment `Permission` pattern:
  `<itemType>:<actionName>:<transitionName>:<itemId>`.
  - Wildcards (`*`) and regular expressions are supported per segment (e.g.,
    `*:*:*:*` grants unrestricted access; `Order:DeliverOrder:Complete:*`
    permits completing `DeliverOrder` on any `Order` item).
- **Domain Addressing via `ItemAlias`**: While `Items` have immutable
  internal identities (e.g., UUIDs), `ItemAlias` provides a stable,
  domain-meaningful, path-like name (e.g., `/users/kovax`,
  `/desc/Actions/DeliverOrder`) used for human navigation, DSL references, and
  `Collection` organization. A single `Item` may have multiple `ItemAliases`
  pointing to its underlying identity.
- **Task-Based UI & Command-Oriented API**:
  - **Intent-Driven Interaction over CRUD**: Present read-only contextual state
    (`Viewpoints`, `Properties`, `Outcomes`, `Queries`) alongside explicit domain
    `Action` controls rather than generic editable CRUD forms. Selecting an
    `Action` opens a focused task view driven by that `Action`'s `Schema`
    (collecting only task-specific parameters) and dispatches an
    intention-bearing command for a `StateMachine` `Transition`.
  - **Command-Oriented APIs & Fine-Grained Security**: Expose task/transition
    endpoints (e.g., `POST /api/items/{id}/actions/{actionName}/{transitionName}`)
    instead of monolithic entity `PUT` routes, keeping system-deducible metadata
    (timestamps, `Agent` audit traits, derived status) server-managed and
    aligning API routes directly with 4-segment `Permission` checks.
  - **CQRS & Distributed UX**: Treat `Actions` + `Events` as the write side and
    `Properties` / `Viewpoints` / `Queries` as the read side, supporting
    asynchronous execution (`202 Accepted`), optimistic concurrency version
    markers, optimistic UI rollback on validation failure, and read-model
    synchronization (e.g., WebSockets or status indicators).
- **Description Evolution & Runtime Migration**:
  - **Coexistence by Default (Non-Transitive `Describes`)**: Publishing a new
    version of a `Description`, `LifeCycle`, `Schema`, `Script`, or `Query`
    applies to new `Items` immediately, while existing in-flight `Items` can
    remain on older versions to preserve provenance and support gradual
    transition.
  - **Validated In-Flight `LifeCycle` Migration**: When migrating an active
    `Item` from one `Description` / `LifeCycle` version to another, correlate
    the description and enactment levels (evaluating the `Item`'s `Event`
    history, `Action` states, and any instance-level modifications) to validate
    that the migration is safe before applying it.
  - **`Schema`, `Outcome` & Read-Model Migration**: Historical `Outcomes` remain
    valid against their recorded `Schema` version. For breaking changes, use
    backward-compatible `Schema` evolution, upscalers/downscalers, or
    `Viewpoint`-targeted transformations, and rebuild denormalized read models
    (`Properties` / `Queries`) by replaying `Events`.

### 3.4 Bounded Contexts
Partition the codebase into four explicit Domain-Driven Design (DDD) Bounded
Contexts:
1. **Meta-Context**: L1-L3 descriptions, `Schemas`, `StateMachines`,
   `Scripts`, `Queries`, meta-objects, and reified relationships.
2. **Operational Context**: `LifeCycle` orchestration (`CompositeActions` and
   `Actions`), `Agents`, `Roles`, `Permissions`, `ItemAliases`, `Script`/`Query`
   execution, command-oriented APIs, and `Outcomes`.
3. **Provenance Context**: Immutable `Event` logs, `Viewpoints`, and lineage
   graphs.
4. **Infrastructure Context**: Core Kernel APIs, type-safe persistence (e.g.,
   jOOQ/SQL), reactive messaging/REST (e.g., Vert.x), and in-memory metadata
   lookup.

---

## 4. Operational Rules & Guardrails for Coding Agents

### Rule 1: Explicit Scope of Change
Isolate evolution along independent axes so changes never require rewriting the
whole system:
- **Relationship** -> Scope via **Collections**: Restructure domain links
  without modifying `Items`.
- **Domain Addressing** -> Scope via **ItemAliases**: Reorganize human- and
  DSL-facing path-like names (including multiple aliases per `Item`) without
  changing an `Item`'s immutable identity or `Collection` memberships.
- **Process** -> Scope via **LifeCycles (`CompositeActions`) & StateMachines**:
  Version `LifeCycles` and `Action` state machines independently; allow
  in-flight `Items` to finish on older versions or migrate safely when
  validated.
- **Data** -> Scope via **Outcomes + Schemas**: Version JSON Schemas (*or XSD in
  CRISTAL-iSE*) alongside the `LifeCycles` that produce them so historical JSON
  `Outcomes` (*or XML in CRISTAL-iSE*) remain valid.
- **Behavior & Computation** -> Scope via **Scripts & Queries**: Version
  `Scripts` and `Queries` (both stored as `Outcomes`) independently of the
  `LifeCycle` graph or `Item` structure, allowing business logic and database
  queries to evolve without modifying compiled application services.
- **Authorization** -> Scope via **Roles & Permissions**: Evolve declarative
  `Roles`, 4-segment `Permissions`
  (`<itemType>:<actionName>:<transitionName>:<itemId>`), and `Agent` role
  assignments without changing `LifeCycles`, `StateMachines`, or application
  code.

### Rule 2: Strict Write-Control, Authorization & State Transition Invariant
The state of an `Item` **must only change** as a direct consequence of an
authorized `Agent` executing a valid `Transition` on an `Action`'s
`StateMachine` within its `LifeCycle`:
$$f(S, A, T, \alpha) \rightarrow (S', E, O)$$
Where $S$ is current state, $A$ is the executed `Action`, $T$ is the
`StateMachine` `Transition`, $\alpha$ is the `Agent` (authorized via `Role` /
`Permission`), $S'$ is the target state, $E$ is the generated `Event`, and $O$
is the `Schema`-validated `Outcome`.
- **Never** mutate `Item` state directly from a client or script bypassing an
  `Action` and its `StateMachine`.
- **Never** skip `Role`/`Permission` evaluation for `Action` transitions.
- **Predefined Steps**: When `LifeCycle` scripts must modify an `Item`'s
  `Properties`, `Collections`, or `ItemAlias` entries, invoke hard-coded,
  well-defined **Predefined Steps** so their presence in the `Event` history
  remains reliably interpretable.
- **External Logic as Agents**: Encapsulate non-Item services or algorithms as
  external `Agents` bound by `Roles`/`Permissions` and strict `Outcome`
  `Schema` contracts.

### Rule 3: Append-Only History (Nothing Is Ever Deleted)
- Never overwrite or delete historical `Items`, `Descriptions`, `Schemas`,
  `Outcomes`, or `Events`.
- Publish changes as new versions and update `Viewpoints` to point to the
  active version.
- Every `Event` must record: `Event ID`, `Action Name`, `Previous State`,
  `Target State`, `Transition`, `Outcome Schema Name & Version`, `Agent Name`,
  `Agent Role`, and `Timestamp`.

### Rule 4: Provenance & Interoperability
- Ensure every execution trail can answer the **7 W's** (*What, When, Who, How,
  Where, Which, Why*).
- Align provenance exports with **Open Provenance Model (OPM)** and **W3C PROV
  (PROV-DM)** standards so external systems can consume and reason over audit
  trails.

### Rule 5: Task-Based UI & API Alignment
- **Never** expose generic CRUD `PUT`/`PATCH` endpoints or editable data-grid
  forms for domain `Items` that overwrite full state or require backend diffing
  to guess user intent. *(CRUD UIs remain practical only for simple
  administrative or reference datasets without complex lifecycle or audit
  requirements.)*
- **Preserve Ubiquitous Language**: Surface domain `Action` and `Transition`
  verbs directly in UI controls and command API routes.
- **Schema-Driven Task Forms**: Generate or validate task UI inputs directly
  from the `Action`'s `Schema` so front-end validation stays synchronized with
  runtime descriptions, and gate task visibility by the `Agent`'s `Roles` and
  `Permissions`.

### Rule 6: Safe, Non-Destructive Migration
- **Validate before migrating in-flight `Items`**: Verify compatibility at both
  the description and enactment levels before switching an active `Item` to a
  new `LifeCycle` or `Description` version.
- **Migrate append-only, never destructively**: Never overwrite historical
  `Outcomes`, `Events`, `Schemas`, or `Descriptions`; record migrations as new
  `Events` / `Outcome` versions and update `Viewpoints`.
- **Rebuild read projections from `Events`**: When read models change,
  regenerate them from the immutable `Event` log rather than patching
  historical records in place.

---

## 5. Pairing DDA with DSLs for Reliable Agentic Coding

When coding agents build or configure DDA systems, **pair a clean semantic
model with a constrained Domain-Specific Language (DSL)** (such as Groovy-based
`Item`/`LifeCycle` DSLs or typed internal DSLs):

1. **Why DSLs Make Agents Reliable**:
   - General-purpose languages offer too many valid ways to express the same
     intent. A small, constrained DSL strips away incidental boilerplate and
     narrows the agent's search space.
   - **The DSL is the enduring source of truth**, not the prompt. Generated
     DSL specifications remain human-readable, domain-aligned, and directly
     editable.
2. **Two-Phase Agent Workflow**:
   - **Phase 1 - Co-Design the Semantic Model & DSL**: Iteratively discover
     domain abstractions (`Items`, `Schemas`, `LifeCycles`, `CompositeActions`,
     `Actions`, `StateMachines`, `Scripts`, `Queries`, `Roles`, `Permissions`,
     `ItemAliases`) and seams with the user. Keep the semantic model separate
     from the DSL builder, and enforce grammar via progressive interfaces, type
     systems, or JSON Schemas so illegal states fail at compile/validation time.
   - **Phase 2 - Generate-and-Check Loop**: Translate natural-language intent
     into the constrained DSL, run it against a **deterministic validator**
     (compiler, type checker, **JSON Schema** validator (*note: CRISTAL-iSE uses
     XSD*) or Kernel DSL parser), and self-repair from domain-level error
     messages without human intervention.

---

## 6. Implementation Checklist & Anti-Patterns

### Step-by-Step Implementation Checklist
1. **Identify Essential Domain `Items` & `ItemAliases`**: Abstract business
   objects, processes, roles, and descriptions as `Items` with one or more
   domain-meaningful, path-like `ItemAliases` (e.g., `/users/kovax`,
   `/desc/Actions/DeliverOrder`).
2. **Separate Descriptions (L1) from Instances (L0)**: Store **JSON Schemas**
   (*CRISTAL-iSE uses XSD*), `StateMachines`, `LifeCycle` / `CompositeAction`
   graphs, `Scripts`, and `Queries` as versioned Description `Items`.
3. **Define `StateMachines` & `Schemas`**: Give every `Action` an explicit
   `StateMachine` (`States` + `Transitions`) and bind completion `Outcomes`
   (JSON; *CRISTAL-iSE uses XML*) to versioned `Schemas`.
4. **Configure `Roles` & 4-Segment `Permissions`**: Assign `Roles` to `Agents`
   and enforce `<itemType>:<actionName>:<transitionName>:<itemId>` rules
   (with `*`/regex support) on every `Transition`.
5. **Model Relationships Explicitly**: Use `Collections` and reified
   relationships (`Aggregation`, `Generalization`, `Describes`, `Dependency`)
   instead of hard-coded foreign keys or object pointers.
6. **Enforce LifeCycle Write Control**: Route all state mutations through
   `Permission`-checked `Action` `Transition` -> `Event` emission ->
   `Schema`-validated `Outcome` storage.
7. **Build Task-Based UIs & Command APIs**: Render read-only contextual views
   paired with `Permission`-gated `Action` controls, `Schema`-driven task
   forms, and command-oriented `Transition` endpoints.
8. **Expose a Validated DSL**: Provide a constrained DSL (backed by a parser,
   type system, or JSON Schema validator) for defining and evolving `Item`
   types, `LifeCycles`, `CompositeActions`, `Actions`, `StateMachines`,
   `Scripts`, `Queries`, `Roles`, and `Permissions` at runtime.
9. **Support Version Coexistence & Validated Migration**: Pin in-flight `Items`
   to their creation `Description` version or validate description-to-enactment
   compatibility before migrating, and rebuild read projections from `Events`.
10. **Verify Provenance**: Confirm that historical `Viewpoints` and `Events` can
    reconstruct any past state of both data and its governing description.

### Anti-Patterns to Avoid
- [AVOID] **Hard-coding LifeCycles, state machines, or schemas in compiled
  application code** (forces redeployment on requirement changes).
- [AVOID] **Code-generation drift** (generating static code from models and losing
  synchronization at runtime).
- [AVOID] **Direct state mutation** (bypassing `Actions`, `StateMachines`, and
  `Events`, breaking traceability).
- [AVOID] **Data-centric CRUD UIs/APIs for lifecycle `Items`** (exposing raw
  entity fields over generic `PUT` endpoints that obscure business intent and
  bypass `Action` `StateMachines`).
- [AVOID] **Unchecked authorization** (executing `Action` transitions without
  evaluating `Agent` `Roles` and 4-segment `Permissions`).
- [AVOID] **Destructive updates** (overwriting or deleting prior `Outcome`,
  `Schema`, or `Description` versions).
- [AVOID] **Big-bang or destructive in-place migrations** (forcing all in-flight
  `Items` onto a new `LifeCycle` without compatibility verification, or
  overwriting historical `Outcomes` and `Schemas`).
- [AVOID] **Unvalidated free-form configuration** (allowing agents to emit arbitrary
  code or unvalidated configs without a constrained DSL and deterministic
  validator).
