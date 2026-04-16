This document describes the service subsystem in LukosBot2.

## Role of Services

Services represent persistent bot capabilities that are associated with a chat context rather than with a single command
invocation.

Architecturally, services are the place for features that are:

- continuously available in a chat
- configurable per chat
- triggered by incoming messages, time, or system events
- managed as runtime modules rather than one-off command handlers

This makes the service layer complementary to the command layer.

## Service Model

The service subsystem is organized around three main concepts:

- a **service contract**
- a **service manager**
- a **service state model**

### `IBotService`

`IBotService` is the service contract. A service defines:

- a stable name
- a description
- a service type
- default configuration values
- event or tick behavior

The contract separates the existence of a service from how it is scheduled or persisted.

### `ServiceType`

The architecture distinguishes between two service modes:

- **TRIGGER**
- **TIME_BASED**

This is the key classification of service behavior.

#### Trigger services

Trigger services react to inbound events, especially inbound messages. They participate in message-time behavior and are
evaluated when the runtime receives chat traffic.

#### Time-based services

Time-based services are scheduled per chat. They represent periodic behavior that should continue independently of
immediate user input.

## `ServiceManager` as the Orchestrator

`ServiceManager` is the orchestration component for services. It does not define service behavior itself. Instead, it is
responsible for:

- loading and maintaining service state
- ensuring service defaults exist
- resolving per-chat service state
- invoking enabled trigger services
- scheduling enabled time-based services
- persisting configuration changes

It is the runtime boundary between service feature code and the rest of the system.

## Architectural Service Flow

```mermaid
flowchart LR
    IN[InboundMessage] --> SM[ServiceManager]
    SM --> EVT[Trigger service execution]
    SM --> SCH[Per-chat scheduling]
    EVT --> SRC[CommandSource]
    SCH --> SRC
    SRC --> OUT[OutboundMessage]
```

This shows an important design choice: services use the same normalized execution context and outbound model as
commands.

## Shared Execution Surface

Services do not own a separate platform-aware reply API. They use `CommandSource` as their execution surface.

That means services and commands share the same abstractions for:

- replying to the current chat
- sending to other chats
- reading contextual metadata
- staying independent from platform SDKs

Architecturally, this is important because it keeps the feature model consistent across interactive and background
behavior.

## Service State

Each service has a `ServiceState`, which combines:

- whether the service is enabled
- a configuration map

This is the runtime state model used by the service manager to decide whether and how a service should run in a given
chat context.

The architectural point is that services are managed as **stateful runtime capabilities**, not just as static code
modules.

## Scope of Service Configuration

The service subsystem uses a two-level configuration structure:

- **global default state**
- **chat-local state**

This allows the architecture to separate default policy from chat-specific behavior.

Global defaults define the baseline shape of a service, while chat-local state determines the effective behavior in each
chat context.

## Scheduling Model

Time-based services are scheduled per chat, not globally as one service instance for the whole application. This means
the scheduler treats service behavior as part of chat state.

That design aligns with the rest of the architecture, where chat identity is a first-class scope in routing, state, and
authorization.

## Relationship to Commands

Commands and services serve different architectural roles.

| Layer    | Primary role                                                            |
|----------|-------------------------------------------------------------------------|
| Commands | structured request/response interactions initiated explicitly by a user |
| Services | ongoing or trigger-driven capabilities associated with a chat context   |

The `/service` command is therefore not part of service execution itself. It is a management interface over the service
subsystem.

## Relationship to State

The service system is tightly related to the generic state layer, but it remains a distinct subsystem.

- the **state layer** provides scoped persistence primitives
- the **service layer** applies those primitives to the lifecycle and execution of chat capabilities

This separation is important because not all state is service state, and not all services should have to understand
storage internals.

## Relationship to Authorization

Service management operations are authorization-aware. The architecture distinguishes between:

- chat-scoped service management
- global default service management

This allows the service subsystem to fit naturally into the broader permission model without embedding permission rules
inside each service implementation.

## Design Summary

The service architecture is built around these ideas:

- services are long-lived chat capabilities
- services are classified as trigger-driven or time-based
- `ServiceManager` orchestrates invocation, scheduling, and state
- service behavior runs on the same execution facade as commands
- service configuration is structured around global defaults and chat-local state

That makes the service layer the main place for persistent bot behavior that goes beyond one-shot command handling.
