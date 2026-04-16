> [!WARNING]
> Since the project is still in an early stage, the architecture may evolve over time. This document describes the
> current structure of the codebase and runtime model.

LukosBot2 is a Spring Boot based multi-platform chatbot. Its architecture is organized around a small set of stable core
abstractions:

- **platform adapters** convert platform-native events into a unified inbound model and translate outbound messages back
  into platform APIs
- **a core runtime** receives inbound messages, runs services and processors, and dispatches outbound messages
- **a command layer** provides Brigadier-based command execution
- **a service layer** provides chat-scoped feature modules that can be trigger-driven or time-based
- **a state layer** provides scoped persistence for global, user, and chat data
- **an authorization layer** provides bot-wide and chat-scoped management checks

The project uses the same runtime ideas across Telegram, Discord, OneBot, and the local CLI, which keeps the application
model consistent even when platform details differ.

## Architectural View

```mermaid
flowchart LR
    subgraph Platforms[Platforms]
        TG[Telegram]
        DC[Discord]
        OB[OneBot / Shiro]
        CLI[CLI]
    end

    subgraph Adapters[Platform and Entry Adapters]
        RCV[Receivers / Bridges]
        SND[Senders]
        CLICMD[CLI Command Processor]
    end

    subgraph Core[Core Runtime]
        MD[MessageDispatcher]
        SM[ServiceManager]
        PP[PipelineProcessor]
        CP[CommandProcessor]
        HUB[MessageSenderHub]
    end

    subgraph Shared[Shared Runtime Facilities]
        AUTH[Authorization]
        STATE[State System]
        REG[Registries]
    end

    TG --> RCV
    DC --> RCV
    OB --> RCV
    CLI --> CLICMD
    RCV --> MD
    MD --> SM
    MD --> PP
    PP --> CP
    SM --> HUB
    CP --> HUB
    HUB --> SND
    CP --- AUTH
    SM --- STATE
    CP --- STATE
    CP --- REG
    SM --- REG
    CLICMD --- REG
    SND --> TG
    SND --> DC
    SND --> OB
```

## Main Architectural Responsibilities

### Platform adapters

The platform layer is responsible for isolation from SDK-specific concerns. It converts inbound platform events into a
normalized internal message model and converts outbound internal messages back into native API calls. This keeps the
rest of the system independent from Telegram, Discord, and OneBot APIs.

### Core runtime

The core runtime coordinates message execution. It does not implement platform logic itself. Instead, it treats all
inbound traffic through the same pipeline:

1. receive an inbound message
2. run services
3. run processors
4. send outbound messages through the sender hub

The runtime is intentionally small and compositional: each major responsibility is handled by a dedicated component.

### Command layer

The command layer provides structured command execution with Brigadier. It is the main request/response style entry for
user-facing features. Commands operate on a unified execution source rather than on raw platform objects.

### Service layer

The service layer hosts background or event-driven features. It is built around chat-scoped state and service-specific
configuration rather than one-off command execution. This gives the project a place for features that behave like
long-lived bot capabilities.

### State layer

The state layer provides reusable scoped persistence. Instead of every feature inventing its own storage rules, state is
modeled in terms of:

- **GLOBAL**
- **USER**
- **CHAT**

This scope model is used directly by preferences and indirectly by other subsystems such as service configuration.

### Authorization

Authorization is modeled separately from command parsing and platform adapters. The system distinguishes between:

- **bot-wide administration**
- **chat-scoped administration**

This keeps permission checks explicit and reusable across commands and management workflows.

## Codebase Organization

The current package structure reflects these architectural boundaries.

| Package     | Responsibility                                                       |
|-------------|----------------------------------------------------------------------|
| `config`    | application configuration and feature switches                       |
| `lifecycle` | startup, shutdown, and runtime lifecycle management                  |
| `platform`  | platform receivers, senders, and adapter-specific integration        |
| `core`      | runtime orchestration, command execution, services, state, auth, CLI |
| `commands`  | user-facing command modules                                          |
| `services`  | service contracts and concrete service implementations               |
| `model`     | normalized domain models for messages, services, and media           |
| `util`      | infrastructure and helper utilities                                  |

## Runtime Style

The runtime follows three important principles.

### 1. Normalize early

Platform-specific events are translated into internal models before they reach the core runtime. This keeps the core
logic platform-agnostic.

### 2. Execute concurrently, send in order

Inbound processing is concurrent, but outbound sending is ordered per chat. This provides good throughput without losing
per-chat output consistency.

### 3. Separate orchestration from feature logic

The runtime coordinates execution, while commands and services implement feature behavior. Registries, authorization,
and state management are shared services rather than embedded inside each feature.

## Lifecycle Shape

At startup, the application:

1. prepares configuration
2. validates that at least one platform is enabled
3. starts enabled platform adapters
4. optionally starts the CLI entry
5. initializes service scheduling and shared registries

This means the application is assembled as a set of cooperating components rather than as one large monolithic bot loop.

## Design Summary

LukosBot2 can be read as a layered architecture with a shared internal protocol:

- platform adapters define how messages enter and leave the process
- the core runtime defines how messages are scheduled and routed
- commands define request/response interactions
- services define ongoing bot capabilities
- state defines persistent scoped data
- authorization defines management boundaries

That combination is what gives the project its multi-platform structure.
