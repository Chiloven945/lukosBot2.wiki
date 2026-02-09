# Project Architecture

> [!WARNING]
> Since the project is still in its early stages, the architecture may change and be refactored at any time, and the
> content here may not reflect the current specific architecture in a timely manner.

LukosBot2 is a multi-platform chatbot based on Spring Boot: messages from platforms such as Telegram, Discord, and
OneBot (Shiro) are uniformly abstracted into `MessageIn` and handed over to `MessageDispatcher` for scheduling; the
scheduler first triggers the service (`ServiceManager`), then enters the processing pipeline (currently mainly
`CommandProcessor` + Brigadier command tree), and after producing `MessageOut`, it is routed to the corresponding
platform's sender via `MessageSenderHub`.

Here are some quick introductions and graphs that can help you understand the architecture clearly!

## Code Structure (By Package)

The core packages of the project can be understood as follows: "Configuration / Lifecycle / Platform Adaptation / Core
Scheduling / Commands / Services / Models / Tools":

- `config/`: Application configuration and switches (such as `AppProperties`, `ServiceConfigProp`, etc.). `prefix`
  defaults to `/`, and platform enabled switches are also located here.
- `lifecycle/`: Lifecycle hooks at startup.
    - `ConfigLifecycle`: Generates `./config/application.yml` on first startup, performs deep merge and normalization
      write-back using template order, and synchronizes the ws switches for OneBot/Shiro.
    - `platform/*Lifecycle`: Enables/disables each platform (Telegram/Discord/OneBot).
    - `PlatformGuard`: If none of the three platforms are enabled, startup will fail-fast.
- `platform/`: Platform adaptation layer (Receiver/Sender + SDK wrapper), with a unified interface `IReceiver/ISender`.
- `core/`: Core runtime
    - `MessageDispatcher`: Ingress scheduling, concurrency, and serial sending per chat.
    - `PipelineProcessor`: Processes the pipeline (currently STOP_ON_FIRST + CommandProcessor).
    - `MessageSenderHub`: Multi-platform sender routing and batch sending.
    - `Execs/StripedExecutor`: Virtual thread pool + sharded single-threaded lane (ordered sending per chat).
    - `core/command/*`: Command processing (Brigadier), `CommandRegistry`, `CommandSource`.
    - `core/service/*`: Service registration, state persistence, and scheduled operations.
- `commands/`: A bunch of `IBotCommand` implementations (/help, /service, /wiki, /translate...).
- `services/`: A bunch of `IBotService` implementations (TRIGGER/TIME_BASED). The interface definition and execution
  model are clearly defined in `IBotService`.
- `model/`: Models such as `Address/MessageIn/MessageOut`, service state doc/event, etc.

## Overall Component Architecture

Platform Receiver → `MessageDispatcher` (prefix filtering + procPool) → `ServiceManager` then
`PipelineProcessor/CommandProcessor` → `MessageSenderHub` → Senders for each platform; and it also shows that messages
are sent serially by chat (StripedExecutor lanes).

```mermaid
flowchart LR
%% ===== Platforms =====
    subgraph Platforms[Chat Platforms]
        TG[Telegram]
        DC[Discord]
        OB[OneBot / Shiro]
    end

    subgraph Inbound[Inbound Adapters]
        TG_R[TelegramReceiver]
        DC_R[DiscordReceiver]
        OB_B[ShiroBridge]
    end

    subgraph Core[Core Runtime]
        MD[MessageDispatcher]
        SM["ServiceManager<br>(TRIGGER)"]
        PP[PipelineProcessor]
        CP["CommandProcessor<br>(Brigadier)"]
        LANE["StripedExecutor lanes<br>(per chat serialization)"]
        HUB[MessageSenderHub]
    end

    subgraph Outbound[Outbound Adapters]
        TG_S[TelegramSender]
        DC_S[DiscordSender]
        OB_S[OneBotSender]
    end

    TG --> TG_R --> MD
    DC --> DC_R --> MD
    OB --> OB_B --> MD
    MD --> SM
    SM --> HUB
    MD --> PP --> CP
    CP --> LANE --> HUB
    HUB --> TG_S --> TG
    HUB --> DC_S --> DC
    HUB --> OB_S --> OB
```

## Startup Lifecycle

The key startup sequence is as follows:

1. **ConfigLifecycle** (phase = -1000)
    - If `./config/application.yml` does not exist: copy and generate it from `application-template.yml`
    - Then, deep merge user configurations according to template key order and write them back canonically
    - Synchronize the OneBot enabled and shiro.ws client/server enabled states

2. **PlatformGuard** (phase = -100)
    - If none of the platforms are enabled, throw an exception to prevent startup

3. **TelegramLifecycle / DiscordLifecycle / OneBotLifecycle** (phase = 0)
    - Each starts the Receiver and registers the Sender to `MessageSenderHub` based on `lukos.<platform>.enabled=true`
    - Telegram/Discord will `bind(md::receive)`; OneBot is fed messages directly by ShiroBridge. Dispatcher (does not
      use bind).

```mermaid
flowchart LR
    Boot[Spring Boot Startup] --> CL[ConfigLifecycle<br>phase=-1000<br>bootstrap ./config/application.yml]
    CL --> PG[PlatformGuard<br>phase=-100<br>fail fast if no platform enabled]
    PG --> TL[TelegramLifecycle<br>phase=0<br>bind md::receive + register sender]
    PG --> DL[DiscordLifecycle<br>phase=0<br>bind md::receive + register sender]
    PG --> OL["OneBotLifecycle<br>phase=0<br>register sender (inbound via ShiroBridge)"]
    TL --> Ready[Bot Ready]
    DL --> Ready
    OL --> Ready
```

## Message Flow

### Unified Message Model

The platform converts messages into the following format:

- `Address(platform, chatId, group)`
- `MessageIn(Address, userId, text)`

and then hands them over to `MessageDispatcher.receive(in)`.

### The Core Logic of the Dispatcher

`MessageDispatcher.receive` does several key things:

1) **Prefix Filtering**: If `prefix` is configured, message text must start with `startsWith(prefix)` before processing
   continues (the default prefix is `/`).
2) **Virtual Thread Pool Execution**: Submits processing to `procPool` (virtual thread executor).
3) **Service First, Pipeline Later**: First, `ServiceManager.onMessage(in)` (triggers the TRIGGER service), then
   `pipeline.handle(in)` runs.
4) **Serial Sending by Chat**: By default, `serializePerChat=true`, messages are entered into `StripedExecutor lanes`
   using `chatId` as the key, and finally sent in order using `MessageSenderHub.sendBatch(outs, ordered=true)`.

## Sequence for Single Message Processing

The Dispatcher first performs a prefix filter, then triggers the ServiceManager, then runs the pipeline, and finally
sends the data back to the platform via the sender hub.

```mermaid
sequenceDiagram
    participant U as User
    participant P as Platform (TG/DC/OB)
    participant R as Receiver / ShiroBridge
    participant MD as MessageDispatcher
    participant SM as ServiceManager
    participant PP as PipelineProcessor
    participant CP as CommandProcessor
    participant BR as Brigadier CommandDispatcher
    participant HUB as MessageSenderHub
    participant S as Platform Sender
    U ->> P: send message (e.g. "/help")
    P ->> R: platform event (update / msg / slash)
    R ->> MD: receive(MessageIn)
    MD ->> MD: prefix filter (startsWith(prefix))
    MD -->> SM: onMessage(in) (TRIGGER services)
    MD -->> PP: handle(in)
    PP -->> CP: handle(in)
    CP -->> BR: execute(cmdLine)
    BR -->> CP: outputs via CommandSource(sink)
    CP -->> MD: List<MessageOut>
    MD ->> HUB: lanes.submit(chatId) -> sendBatch(ordered=true)
    HUB ->> S: send(MessageOut)
    S ->> P: API call
    P -->> U: response shown
```

## ServiceManager: State, Persistence, and Scheduling

The core of the service system is: **"Independent configuration/switching per chat + two driver modes (
TRIGGER/TIME_BASED)"**.

- `IBotService` defines two types of callbacks:
    - `TIME_BASED`: Calls `onTick(ctx, config)` (periodic task)
    - `TRIGGER`: Calls `onMessage/onEvent` (message triggered)
- `ServiceManager`:
    - Persist state to `./config/service.yml` (`YamlServiceStateStore`)
    - ChatKey format: `<PLATFORM>:<g|p>:<chatId>` (e.g., `TELEGRAM:g:123`)
    - TRIGGER: `MessageDispatcher` calls `services.onMessage(in)` upon receiving a message, triggering only enabled
      TRIGGER services.
    - TIME_BASED: Schedules enabled TIME_BASED services using `scheduleAtFixedRate` based on `intervalMs` (default 60s).
- Service permissions: `lukos.services.allow` (default is allowed).
- The `/service` command is used to enable/disable services and read/write service configurations in the **current chat
  **.

```mermaid
flowchart LR
    Store[(YamlServiceStateStore<br>./config/service.yml)] --> SM["ServiceManager.init()<br>load defaults + chats"]
    SM --> Ensure["ensureDefaultsEverywhere()"]
    Ensure --> Resched["rescheduleAllChats()"]
    Resched --> Sched[ScheduledExecutorService]
    Sched --> Tick["onTick()<br>TIME_BASED services"]
    Msg[Incoming MessageIn] --> SM
    SM --> Trigger["onMessage()<br>TRIGGER services"]
    Trigger --> Ctx[ServiceContext.reply/send]
    Ctx --> HUB[MessageSenderHub]
    Cmd[/service command/] --> SM
    SM --> Persist["persist() -> save service.yml"]
    Persist --> Store
    SM --> Refresh["refreshSchedule()"]
    Refresh --> Sched
```

## Command System: Registration and Execution

The command chain is as follows:

- Spring scans all `IBotCommand` beans → `CommandRegistry` collects them.
- `CommandProcessor` registers all commands into the Brigadier command tree during the `@PostConstruct` phase using
  `registry.registerAll(dispatcher)`.
- When processing messages: check the prefix → remove the prefix to get the command line →
  `dispatcher.execute(cmdline, new CommandSource(in, sink))`.
- Commands write their output to the sink using `CommandSource.reply(...)` / `replyImageUrl(...)` /
  `replyFileBytes(...)`, ultimately becoming a `List<MessageOut>` returned to the Dispatcher.

```mermaid
flowchart LR
    Spring[Spring Context] --> Scan[Scan IBotCommand beans]
    Scan --> Reg[CommandRegistry]
    Reg --> Init["CommandProcessor @PostConstruct<br>registerAll()"]
    Init --> Tree[Brigadier Command Tree]
    In[MessageIn] --> CP["CommandProcessor.handle()"]
    CP -->|prefix ok| Tree
    Tree --> Src["CommandSource<br>(reply helpers)"]
    Src --> Outs[List<MessageOut>]
    Outs --> MD[MessageDispatcher] --> HUB[MessageSenderHub]
```

**Now you should have a basic understanding of the project!**
