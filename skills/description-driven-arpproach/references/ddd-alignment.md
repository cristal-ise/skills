# Domain-Driven Design Alignment

## Item as Aggregate Root

In DDD terms, the `Item` is the Aggregate Root. This aligns with the uniformity
principle: descriptions, agents, and instances use the same internal model.

## Primitive Classifications

| Primitive | Role / Classification |
| --- | --- |
| **Item** | Aggregate Root |
| **ItemAlias** | Value Object |
| **LifeCycle** | Entity |
| **CompositeAction** | Entity |
| **Action** | Entity |
| **StateMachine** | Entity / Description |
| **Script** | Entity / Description |
| **Query** | Entity / Description |
| **Agent** | Actor / Entity Root |
| **Role** | Entity |
| **Permission** | Value Object |
| **Event** | Domain Event |
| **Outcome** | Value Object |
| **Schema** | Entity / Description |
| **Viewpoint** | Value Object |
| **Property** | Value Object |
| **Collection** | Aggregate |

## Bounded Contexts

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

## Ubiquitous Language

Surface domain `Action` and `Transition` verbs directly in UI controls and
command API routes.