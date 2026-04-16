This document describes how command execution is structured inside LukosBot2.

## Role of the Command Layer

The command layer is the primary structured interaction layer for user-facing bot behavior. It is responsible for:

- defining command entry points
- parsing structured command input
- invoking feature logic in a normalized execution context
- producing outbound messages without depending on platform SDKs

The command layer does **not** own inbound transport, outbound transport, persistence, or scheduling. Those are provided
by other parts of the architecture.

## Main Components

### `IBotCommand`

`IBotCommand` is the feature-level command contract. Each command module contributes:

- a stable command name
- command metadata such as description and usage
- a Brigadier registration tree

This lets the project keep commands modular while still assembling them into one unified command space.

### `CommandProcessor`

`CommandProcessor` is the runtime entry for command handling. It is part of the processor pipeline and is responsible
for turning inbound message text into Brigadier execution.

Its architectural responsibilities are:

- extract command text from the normalized inbound message
- apply the configured prefix rule
- build a `CommandSource`
- dispatch execution through Brigadier
- collect outbound messages from the execution sink

### `CommandRegistry`

`CommandRegistry` provides a registry view over discovered command beans. It is a structural support component rather
than the executor itself. It gives the rest of the system a consistent way to enumerate or look up command modules.

## Command Processing Flow

At runtime, command execution follows this path:

```mermaid
flowchart LR
    IN[InboundMessage] --> TXT[Text extraction]
    TXT --> PREFIX[Prefix check]
    PREFIX --> SRC[Build CommandSource]
    SRC --> BR[Brigadier dispatcher]
    BR --> CMD[Command handlers]
    CMD --> OUT[List of OutboundMessage]
```

The command system is therefore a transformation pipeline from normalized inbound text to normalized outbound messages.

## Text Extraction and Prefixing

The command layer does not assume that text only comes from one exact field. It extracts a primary text view from the
normalized inbound model, then decides whether the content is a command by applying the configured prefix.

This keeps platform adapters simple: they only need to express inbound content faithfully. The decision of whether the
message is a command belongs to the command layer.

## Brigadier as the Structural Core

Brigadier provides the structural model for the command tree.

In architectural terms, Brigadier gives the system:

- a declarative command graph
- argument parsing
- execution routing
- structured error behavior

This is important because the project is no longer built around ad-hoc string splitting. Instead, command structure is
explicit and extensible.

## `CommandSource` as the Execution Context

Commands do not receive raw platform events. They run against `CommandSource`, which acts as the unified execution
context.

From the command layer's perspective, `CommandSource` provides:

- the current routing address
- access to sender, chat, metadata, and content
- reply and send operations
- access to extension data needed for permission or platform-aware features

This means command code remains independent from Telegram, Discord, and OneBot SDK details.

## Registration Model

Commands are discovered as Spring beans and register themselves into one shared Brigadier dispatcher. This gives the
architecture two advantages:

1. **command modules stay independent**
2. **execution remains centralized**

The command layer is therefore decentralized in definition but centralized in execution.

## Command Output Model

Commands do not push results directly to platform senders. They append normalized outbound messages to a shared sink.
The command processor returns those messages to the runtime, and the runtime forwards them through the sender hub.

That separation matters because it keeps command logic focused on **what should be sent**, not **how it should be sent
on each platform**.

## Error Handling as an Architectural Concern

Command syntax and runtime failures are handled at the command processing boundary, not in the transport layer. This
keeps command parsing concerns local to the command runtime and avoids platform adapters needing to understand command
semantics.

## Relationship to Other Runtime Layers

The command layer interacts with the rest of the architecture in a narrow and intentional way.

| Related layer      | Architectural relationship                                       |
|--------------------|------------------------------------------------------------------|
| Platform adapters  | provide normalized inbound messages; do not parse commands       |
| Message dispatcher | invokes the processor pipeline; does not execute commands itself |
| Pipeline processor | treats command execution as one processor among others           |
| Sender hub         | delivers command output after execution                          |
| Authorization      | consulted by command logic for management operations             |
| State              | used by commands that read or write scoped preferences           |
| Service layer      | separate from commands, but shares the same execution facade     |

## CLI and Command Concepts

The project also includes a CLI command subsystem. Although it is not the same dispatcher as the chat command path, it
follows the same architectural idea: structured commands are handled through a dedicated processor and context
abstraction rather than through direct imperative scripts.

This shows that command execution is treated as a first-class architectural pattern across multiple entry points.

## Summary

The command architecture is built around five ideas:

- commands are modular feature units
- Brigadier provides the shared command structure
- `CommandProcessor` is the single execution gateway for chat commands
- `CommandSource` is the execution facade
- commands emit normalized outbound messages instead of talking to platform SDKs

That design keeps command behavior portable across platforms and consistent within the overall runtime.
