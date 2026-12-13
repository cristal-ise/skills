---
name: description-driven-design
description: >-
  Architect, implement, and refactor evolvable, runtime-reconfigurable, and
  fully traceable software systems using Description-Driven Design (DDS).
  Use when building or evolving systems whose requirements, lifecycles,
  schemas, or audit trails must change at runtime without redeployment or
  recompilation.
---

# Description-Driven Design (DDS)

Description-Driven Design (also referred to as Description-Driven Systems,
**DDS**, or the Description-Driven Approach, **DDA**) is an architectural style
for **evolvable systems** that must adapt to changing requirements over long
lifespans without downtime, recompilation, or redeployment. Instead of
hard-coding domain models, business processes, and relationships into static
application code, the system stores **versionable, runtime-modifiable
descriptions** (model-as-data) alongside—and managed separately from—their
runtime instances.

---

## 1. Core Architectural Foundations

### 1.1 DDS vs. Traditional Model-Driven Engineering (MDE)
- **MDE** typically treats models as static design-time blueprints for code
  generation, risking misalignment between the model and running code.
- **DDS** treats descriptions as **living first-class objects** in the same
  runtime environment as the data they describe. Applications run directly on
  top of the descriptions, enabling **deferred commitment** (changing a type's
  design even after instances exist and are actively executing lifecycles).

### 1.2 Two-Dimensional Abstraction Model
Every DDS combines two orthogonal abstractions:
1. **Vertical (Model Abstraction — `is-an-instance-of`)**:
   - **L0 — Instance Layer**: Domain objects and operational data instances
     (e.g., a physical part, order, or patient record).
   - **L1 — Model Layer**: Descriptions that define the structure, schema, and
     lifecycle of L0 instances.
   - **L2 — Meta-Model Layer**: The modeling formalism defining what a
     Description, LifeCycle, Action, or Schema is.
   - **L3 — Meta-Meta-Model Layer**: The root self-hosting modeling level
     supporting interoperability and extensibility of the meta-model itself.
2. **Horizontal (Descriptive Abstraction — `is-described-by`)**:
   - Separates **Base-Level** (`Data` / `Instance`) from **Meta-Level**
     (`Meta-Data` / `Description`) at each vertical layer.
   - Captures **mesodata** (information emerging during design and system use)
     and allows descriptions and instances to **evolve independently and
     asynchronously**, so multiple versions of a model or lifecycle can coexist
     in production simultaneously.

In practice, most day-to-day modeling and data work happens at L0 and L1;
L2 and L3 are the self-describing levels you rarely edit directly.

---

## 2. Four Pillars & Pattern Reification

A Description-Driven System rests on four architectural pillars:
1. **Multi-layered meta-modeling** (L0–L3).
2. **Reflective meta-level architecture**: Implicit system aspects are
   **reified** (promoted to explicit, causally connected first-class
   meta-objects). Manipulating a meta-object immediately affects system
   behavior.
3. **Explicitly reified semantic relationships**: Associations are promoted to
   first-class objects with their own state and propagation rules, removing
   dependency boilerplate from application code:
   - **Aggregation** *(Structural — Tree Pattern)*: Part-whole hierarchies;
     propagates operations (copy, delete, move) from parent to child by default.
   - **Generalization** *(Structural — Tree Pattern)*: Superclass-subclass
     inheritance; propagates attributes, methods, and optionally versioning.
   - **Describes** *(Behavioral — Type Object Pattern)*: Links base-level
     objects/models to meta-level descriptions. **Non-transitive by default**—the
     domain explicitly governs whether versioning a description versions its
     existing instances.
   - **Dependency** *(Behavioral — Publisher-Subscriber & Mediator Patterns)*:
     Localizes change notification, inter-object communication, and consistency
     control to the relationship object itself.
4. **Unification via the Reified Graph Pattern**: Structural compositions and
   behavioral dependencies—both within a layer (base-level graph, meta-level
   graph) and between layers (`Describes` graph)—are represented uniformly as
   a **Graph** of **Nodes** and **Relationships**.

---

## 3. Canonical Domain Model (Domain-Driven Design alignment)

### 3.1 Uniformity Principle: Everything Is an `Item`
Unlike systems that implement meta-models in a completely separate mechanism
from their instances, a canonical DDS implements **both Descriptions (L1) and
Instances (L0) using the exact same internal model**: the **`Item`** (Aggregate
Root).
- An **Item Description** is itself an `Item` whose lifecycle manages the
  description's data and includes an instantiation action that creates new
  L0 `Items`.
- Because descriptions and instances share one representation, they share the
  same versioning, persistence, querying, and replication mechanisms.

### 3.2 `Item` Internal Structure & Domain Primitives

| Primitive | Role / Classification | Responsibility |
| --- | --- | --- |
| **Item** | Aggregate Root | Primary unit of abstraction (data, process, role, or description). Enforces lifecycle invariants. |
| **LifeCycle** | Entity | Directed graph of `Actions` enforcing valid execution order from creation to completion. |
| **Action** | Entity | Atomic execution step specifying required parameters, data schema, and responsible `Agent`. |
| **Agent** | Entity | Human user or external computational process (via API) that executes `Actions`. |
| **Event** | Domain Event | Immutable record of every `Action` state transition; forms the provenance audit trail. |
| **Outcome** | Value Object | Structured document (e.g., XML) produced by a completion `Event`, validated against a Schema (e.g., XML Schema / XSD). |
| **Viewpoint** | Value Object | Pointer to a specific version of an `Item`'s `Outcome` (e.g., `latest` or a pinned description version). |
| **Property** | Value Object | Name/value pair typing and labeling an `Item`, denormalized for fast querying. |
| **Collection** | Aggregate | Structural grouping linking `Items` together via typed slots. |

> Note: some systems (e.g., CRISTAL-iSE) call the LifeCycle `Workflow` and the Action `Activity`.

### 3.3 Bounded Contexts
Partition the codebase into four explicit Bounded Contexts:
1. **Meta-Context**: L1–L3 descriptions, meta-objects, and reified relationships.
2. **Operational Context**: LifeCycle orchestration, Action execution, Agents,
   and Outcomes.
3. **Provenance Context**: Immutable Event logs, Viewpoints, and lineage
   graphs.
4. **Infrastructure Context**: Core kernel APIs, type-safe persistence (e.g.,
   SQL via an ORM), messaging/REST, and fast metadata lookup.

---

## 4. Operational Rules & Guardrails for Coding Agents

### Rule 1: Explicit Scope of Change
Isolate evolution along three independent axes so changes never require
rewriting the whole system:
- **Relationship** → Scope via **Collections**: Restructure domain links
  without modifying `Items`.
- **Process** → Scope via **LifeCycles**: Version lifecycles
  independently; allow in-flight `Items` to finish on older versions or migrate
  safely when validated.
- **Data** → Scope via **Outcomes + Schemas**: Version data schemas alongside
  the lifecycles that produce them so historical `Outcomes` remain valid.
- **Agent/Role** → Scope via **role descriptions and agent assignments**: actors
  and permissions evolve independently of process and data.

### Rule 2: Strict Write-Control & State Transition Invariant
The state of an `Item` **must only change** as a direct consequence of executing
an `Action` in its `LifeCycle`:
$$f(S, A, \alpha) \rightarrow (S', E, O)$$
Where $S$ is current state, $A$ is the executed Action, $\alpha$ is the Agent,
$S'$ is the target state, $E$ is the generated Event, and $O$ is the Outcome.
- **Never** mutate `Item` state directly from a client or script bypassing an
  `Action`.
- **Predefined Steps**: When lifecycle scripts must modify an `Item`'s
  `Properties`, `Collections`, or directory entries, invoke hard-coded,
  well-defined **Predefined Steps** so their presence in the Event history
  remains reliably interpretable.
- **External Logic as Agents**: Encapsulate non-Item services or algorithms as
  external `Agents` bound by strict Outcome schema contracts.

### Rule 3: Append-Only History (Nothing Is Ever Deleted)
- Never overwrite or delete historical `Items`, `Descriptions`, `Outcomes`, or
  `Events`.
- Publish changes as new versions and update `Viewpoints` to point to the
  active version.
- Every `Event` must record: `Event ID`, `Action Description ID & Version`,
  `Transition`, `Outcome Schema ID & Version`, `Agent ID`, and `Timestamp`.

### Rule 4: Provenance & Interoperability
- Ensure every execution trail can answer the **7 W's** (*What, When, Who, How,
  Where, Which, Why*).
- Align provenance exports with **Open Provenance Model (OPM)** and **W3C PROV
  (PROV-DM)** standards so external systems can consume and reason over audit
  trails.

---

## 5. Pairing DDS with DSLs for Reliable Agentic Coding

When coding agents build or configure Description-Driven Systems, **pair a
clean semantic model with a constrained Domain-Specific Language (DSL)** (such
as Groovy-based item/lifecycle DSLs or typed internal DSLs):

1. **Why DSLs Make Agents Reliable**:
   - General-purpose languages offer too many valid ways to express the same
     intent. A small, constrained DSL strips away incidental boilerplate and
     narrows the agent's search space.
   - **The DSL is the enduring source of truth**, not the prompt. Generated
     DSL specifications remain human-readable, domain-aligned, and directly
     editable.
2. **Two-Phase Agent Process**:
   - **Phase 1 — Co-Design the Semantic Model & DSL**: Iteratively discover
     domain abstractions and seams with the user. Keep the semantic model
     separate from the DSL builder, and enforce grammar via progressive
     interfaces, type systems, or schemas so illegal states fail at
     compile/validation time.
   - **Phase 2 — Generate-and-Check Loop**: Translate natural-language intent
     into the constrained DSL, run it against a **deterministic validator**
     (compiler, type checker, XSD/JSON Schema validator, or DSL parser),
     and self-repair from domain-level error messages without human
     intervention.

---

## 6. Implementation Checklist & Anti-Patterns

### Step-by-Step Implementation Checklist
1. **Identify Essential Domain `Items`**: Abstract business objects, processes,
   roles, and descriptions as `Items` with explicit lifecycles.
2. **Separate Descriptions (L1) from Instances (L0)**: Store schemas, lifecycle
   graphs, and scripts as versioned Description `Items`.
3. **Model Relationships Explicitly**: Use `Collections` and reified
   relationships (`Aggregation`, `Generalization`, `Describes`, `Dependency`)
   instead of hard-coded foreign keys or object pointers.
4. **Enforce Lifecycle Write Control**: Route all state mutations through
   `Action` execution → `Event` emission → schema-validated `Outcome`
   storage.
5. **Expose a Validated DSL**: Provide a constrained DSL (backed by a parser,
   type system, or schema validator) for defining and evolving `Item` types and
   `LifeCycles` at runtime.
6. **Verify Provenance**: Confirm that historical `Viewpoints` and `Events` can
   reconstruct any past state of both data and its governing description.

### Anti-Patterns to Avoid
- **Hard-coding lifecycles or schemas in compiled application code** (forces
  redeployment on requirement changes).
- **Code-generation drift** (generating static code from models and losing
  synchronization at runtime).
- **Direct state mutation** (bypassing `Actions` and `Events`, breaking
  traceability).
- **Destructive updates** (overwriting or deleting prior `Outcome` or
  `Description` versions).
- **Unvalidated free-form configuration** (allowing agents to emit arbitrary
  code or unvalidated configs without a constrained DSL and deterministic
  validator).
