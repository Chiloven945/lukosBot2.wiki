This document describes three closely related concepts:

1. how messages move through the runtime
2. how messages are represented inside the application
3. which abstraction acts as the facade between command processing and platform integration

## Message Flow

A platform event does not go directly into command execution. It passes through a normalized runtime path.

```mermaid
sequenceDiagram
    participant P as Platform
    participant A as Adapter
    participant MD as MessageDispatcher
    participant SM as ServiceManager
    participant PP as PipelineProcessor
    participant CP as CommandProcessor
    participant HUB as MessageSenderHub
    participant S as Sender
    P ->> A: native event
    A ->> MD: InboundMessage
    MD ->> SM: service handling
    MD ->> PP: processor pipeline
    PP ->> CP: command handling
    SM -->> HUB: service output
    CP -->> HUB: command output
    HUB ->> S: ordered outbound delivery
    S ->> P: native API call
```

This flow has two important properties:

- **all inbound traffic enters through the same internal message model**
- **all outbound traffic leaves through the same sender hub**

The result is a stable runtime protocol between the adapters and the rest of the application.

## Normalized Message Model

The project models inbound and outbound traffic explicitly instead of relying on raw SDK objects.

### Address

`Address` identifies a destination or source chat in normalized form:

- platform
- chat id
- whether the context is group-like

It acts as the minimal routing identity used across commands, services, and senders.

### InboundMessage

`InboundMessage` is the normalized representation of incoming traffic. It combines:

- `Address`
- sender information
- chat information
- message metadata
- content parts
- extension metadata

The core runtime uses this type as the canonical input for processing. Platform adapters are free to collect richer
native data, but they expose it only through this internal model.

### OutboundMessage

`OutboundMessage` is the normalized representation of outgoing traffic. It contains:

- target `Address`
- a list of outbound content parts
- delivery hints

This makes the sender hub independent from any single command or service. A feature only needs to produce outbound
messages; the platform sender decides how to realize them on the native platform.

## Message Parts

The message model is part-based rather than plain-text-only.

### Inbound parts

Inbound content is represented through `InPart` variants such as:

- text
- image
- file

### Outbound parts

Outbound content is represented through `OutPart` variants such as:

- text
- image
- file

This design gives the platform adapters a clean place to translate media-rich content without leaking SDK details into
the command or service layers.

## The Facade Between Command Processing and Platform Integration

The key facade between the command processing layer and the platform integration layer is **`CommandSource`**.

`CommandSource` sits at the boundary between:

- the **command and service execution world**
- the **message and platform routing world**

It is not a platform SDK object. It is a unified execution context that exposes only the information that the command
and service layers need.

### Why `CommandSource` is the facade

Without a facade, commands would need to know how Telegram messages differ from Discord events or OneBot payloads. That
would couple feature logic directly to platform adapters.

`CommandSource` avoids that by providing a stable, platform-neutral surface:

- current address
- current sender and chat
- inbound metadata and parts
- access to adapter-provided extension data
- reply and send helpers

This means command logic does not talk to Telegram, Discord, or OneBot APIs directly. It talks to `CommandSource`.

### Architectural role of the facade

The facade has three jobs:

1. **hide adapter details**  
   Platform adapters may attach additional hints or metadata, but the execution layer sees them through one interface.

2. **standardize reply behavior**  
   Commands and services produce outbound messages through a shared sink instead of through per-platform sender code.

3. **support both live and synthetic contexts**  
   The same execution abstraction can represent a real inbound message or a synthetic execution context, such as a
   scheduled service tick.

## Layer Boundaries Around the Facade

```mermaid
flowchart LR
    subgraph PlatformSide[Platform-facing side]
        IM[InboundMessage]
        OM[OutboundMessage]
        EXT[Adapter-specific ext data]
        SEND[Platform Senders]
    end

    subgraph Facade[Execution Facade]
        SRC[CommandSource]
    end

    subgraph FeatureSide[Feature-facing side]
        CMD[Commands]
        SVC[Services]
        AUTH[Authorization]
    end

    IM --> SRC
    EXT --> SRC
    SRC --> OM
    SRC --> CMD
    SRC --> SVC
    SRC --> AUTH
    OM --> SEND
```

The command and service layers therefore depend on a facade and on normalized message models, not on platform SDKs.

## Adapter Extensions and the Facade

The architecture still allows platform-specific information to survive normalization through the `ext` map in
`InboundMessage`, which is accessible through `CommandSource`.

This is important because some features require contextual hints that are not universal across platforms, such as:

- slash-command markers
- platform permission hints
- group role hints
- raw message payload references

The facade does not eliminate platform-specific data; it contains it behind a common access point.

## Why the Message Model Matters

The normalized model is what makes the rest of the architecture possible:

- `MessageDispatcher` can treat all platforms uniformly
- `PipelineProcessor` can remain platform-neutral
- `CommandProcessor` can extract text without knowing the original platform
- `ServiceManager` can trigger services for any platform
- `MessageSenderHub` can route all outbound content through one interface

In other words, the message model is not just a DTO layer. It is the internal protocol of the application.

## Summary

The architecture around message flow is built on three ideas:

- adapters convert native events into a shared message protocol
- the runtime processes only normalized messages
- `CommandSource` provides the execution facade between normalized platform data and feature logic

That combination keeps the command and service layers decoupled from platform-specific APIs while still allowing
platform-specific details to be carried where they are needed.
