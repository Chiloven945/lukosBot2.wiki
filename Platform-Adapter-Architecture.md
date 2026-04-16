This document describes how LukosBot2 integrates with its supported platforms.

## Role of the Platform Layer

The platform layer isolates all platform-specific concerns from the rest of the application. Its job is to translate
between:

- **native platform events and APIs**
- **the application's normalized message model**

This is why the rest of the system can remain platform-neutral even though the supported platforms are quite different.

## Shared Adapter Structure

All chat platforms follow the same architectural pattern:

1. receive native events
2. normalize them into `InboundMessage`
3. hand them to the core runtime
4. receive `OutboundMessage` from the sender hub
5. translate them into native API calls

The shared abstractions are:

- `IReceiver`
- `ISender`
- `ChatPlatform`
- normalized message models

## Adapter View

```mermaid
flowchart LR
    subgraph Native[Native Platform APIs]
        EVT[Events]
        API[Send APIs]
    end

    subgraph Adapter[Adapter Layer]
        R[IReceiver / bridge]
        S[ISender]
        MAP[Model translation]
    end

    subgraph Core[Core Runtime]
        IN[InboundMessage]
        OUT[OutboundMessage]
    end

    EVT --> R --> MAP --> IN
    OUT --> MAP --> S --> API
```

The platform layer is therefore an anti-corruption layer around external SDKs.

## Telegram

### Architectural role

Telegram is integrated through a receiver/sender pair around the Telegram bot library.

### Inbound shape

The Telegram adapter converts updates into the normalized inbound model, including:

- sender identity
- chat identity
- basic metadata
- text, image, and file parts

Telegram group/private distinction is mapped into the normalized `Address`.

### Outbound role

The Telegram sender is responsible for realizing normalized outbound parts as Telegram API calls.

### Adapter characteristics

Telegram is the most direct mapping among the current platforms because its bot model aligns closely with chat/message
based interaction.

## Discord

### Architectural role

Discord is integrated through JDA-based adapter components.

### Inbound shape

The Discord adapter normalizes both:

- regular messages
- slash command interactions

into the same inbound message model.

This is an important architectural choice: Discord-specific interaction styles are collapsed into one internal protocol
before entering the core runtime.

### Extension metadata

Discord also contributes adapter-specific context such as guild or channel permission hints through extension metadata.
This keeps useful native context available without leaking JDA types into the command layer.

### Outbound role

The Discord sender translates normalized outbound messages back into JDA send operations.

### Adapter characteristics

Discord differs from Telegram and OneBot because it includes both message-based and structured interaction APIs. The
adapter absorbs that complexity so the core runtime does not need a Discord-specific execution path.

## OneBot / Shiro

### Architectural role

OneBot is integrated through the Shiro ecosystem.

### Inbound shape

The OneBot adapter receives private and group messages and converts them into the normalized inbound model. It also maps
CQ-style payloads into internal message parts.

### Bridge structure

Inbound handling is bridged directly into the dispatcher through `ShiroBridge`. This gives the architecture a clean
point where OneBot-specific event shapes are translated into the normalized runtime protocol.

### Outbound role

The OneBot sender converts normalized outbound messages into OneBot-compatible send operations.

### Adapter characteristics

OneBot differs from Telegram and Discord because message content may arrive in CQ-like encoded form. The adapter layer
is where that representation is interpreted and turned into structured message parts.

## CLI Entry

The local CLI is not a chat platform, but architecturally it behaves like another structured entry channel. It has its
own processor and context model and follows the same general design idea:

- normalize input for the execution layer
- keep entry-specific concerns outside the feature logic

This reinforces the architectural pattern that entry mechanisms are adapters around shared runtime concepts.

## Platform Differences and Shared Core

The platforms are not forced into identical behavior. Instead, the architecture distinguishes between:

- **shared runtime protocol**
- **platform-specific edge behavior**

This is why the adapter layer can preserve differences such as:

- slash interactions on Discord
- CQ payloads on OneBot
- Telegram-specific update structures

while still presenting a consistent model to the core runtime.

## Why the Adapter Layer Matters

Without the adapter layer, every command and service would need to understand three different platform SDKs and data
models. The platform layer prevents that by keeping all platform translation at the edges.

This provides the following architectural benefits:

- the core runtime remains platform-neutral
- commands and services remain portable
- new platform support can be added by implementing translation boundaries instead of rewriting feature logic
- platform-specific details stay contained near the SDKs that own them

## Design Summary

The platform architecture is based on these ideas:

- each platform is integrated through explicit receiver and sender roles
- platform-native events are normalized before entering the core runtime
- normalized outbound messages are translated back into native APIs at the edge
- platform-specific detail is preserved through adapter-local logic and extension metadata
- the core runtime depends on the platform layer only through shared abstractions

That structure is what allows LukosBot2 to behave as one application across multiple chat ecosystems.
