This document describes the generic state subsystem in LukosBot2.

## Role of the State Layer

The state layer provides reusable scoped persistence for runtime features. It exists so that preferences, management
metadata, and other persistent values can be modeled consistently instead of each subsystem inventing its own storage
rules.

Architecturally, the state layer answers three questions:

1. **what kind of value is being stored**
2. **at what scope it applies**
3. **how the effective value is resolved**

## Scope Model

State is modeled around three scopes:

- **GLOBAL**
- **USER**
- **CHAT**

This scope model is central to the architecture. It allows the same persistence subsystem to support different kinds of
behavior:

- global defaults
- personal settings
- chat-local settings

## Scope Objects

The state layer uses dedicated scope types rather than free-form strings in feature code. This gives the rest of the
application a stable way to reason about persistence boundaries.

`Scope` and `ScopeType` therefore act as the architectural vocabulary for persistence scope.

## Definitions and Values

The state architecture separates **state definition** from **state value**.

### `IStateDefinition<T>`

A state definition describes the shape and behavior of one logical state key:

- stable name
- namespace
- value type
- allowed scopes
- preferred write scope
- resolution order
- parse and format rules
- validation rules
- optional TTL

Architecturally, this means the state layer is not just a key-value store. It is a typed and scoped state system.

### Values

Concrete values are persisted independently of the definition code. The runtime uses the definition to interpret the
stored data.

This separation allows the architecture to keep persistence generic while still supporting typed feature-level states.

## Resolution Model

One of the most important architectural properties of the state layer is that values are **resolved across scopes**.

A definition can declare a resolution order such as:

- chat first
- user first
- global first

The runtime then derives an effective value from stored values and a fallback default.

This is what makes the state layer suitable for preference-like behavior rather than only for raw storage.

## Main Components

### `StateRegistry`

`StateRegistry` is the registry of available state definitions. It provides the discovery boundary between
feature-defined states and runtime state handling.

### `StateService`

`StateService` is the operational API of the subsystem. It is responsible for:

- resolving effective values
- reading explicit values at a specific scope
- writing values at a specific scope
- clearing values at a specific scope

### `IStateStore`

`IStateStore` is the persistence abstraction. It hides the storage backend behind a state-oriented interface.

### `JdbcStateStore`

`JdbcStateStore` is the current concrete store. Architecturally, it is just the backend implementation of the state
persistence boundary.

## Architectural State Flow

```mermaid
flowchart LR
    DEF[IStateDefinition] --> REG[StateRegistry]
    REG --> SRV[StateService]
    SCOPE[Scope / ScopeType] --> SRV
    SRV --> STORE[IStateStore]
    STORE --> DB[(Persistent storage)]
```

The important architectural point is that the rest of the application talks to `StateService`, not directly to the
database.

## Relationship to Commands

The `/pref` command is the user-facing management interface for the generic state layer. It is not the state system
itself.

Architecturally:

- the **state layer** defines storage and resolution semantics
- the **command layer** exposes those semantics as a user interaction model

That separation allows other subsystems to use state without being coupled to one command.

## Relationship to Services

The generic state model and the service subsystem are related but distinct.

- generic state is the reusable persistence foundation
- service state is a specialized application of scoped persistence for service configuration and enablement

This distinction keeps the architecture flexible.

## Relationship to Authorization

State writes are not purely a storage concern. Because state is scope-based, write authority depends on scope:

- user-scoped writes
- chat-scoped writes
- global writes

That makes authorization a natural companion to state management without moving permission logic into the store itself.

## Current Architectural Position

The state subsystem already defines the generic framework for scoped persistent values. Its architectural role is stable
even if the set of concrete state definitions grows over time.

This means the state architecture should be understood primarily as an enabling layer for:

- preferences
- management metadata
- scoped defaults
- future feature-specific persistent settings

## Design Summary

The state architecture is built on these ideas:

- persistence is scope-aware
- state keys are typed and defined explicitly
- effective values are resolved across scopes
- runtime code uses a state service, not direct database access
- feature code contributes definitions, not storage mechanics

That makes the state layer a reusable persistence foundation for the rest of the application.
