# Architecture

> [!NOTE]
> This document describes the high-level design of Hydra.

## System Overview

```mermaid
graph TD
    AI[AI Client] -->|Stdio| Hydra
    Hydra -->|Stdio| Child[MCP Server]
    
    subgraph Hydra Internals
        Transport[Transport Layer]
        Sanitizer[Sanitizer]
        Proxy[Proxy / Orchestrator]
        Supervisor[Supervisor]
        StateStore[State Store]
        Watcher[File Watcher]
    end
    
    Transport --> Sanitizer
    Sanitizer --> Proxy
    Proxy --> Supervisor
    Supervisor --> Child
    Proxy --> StateStore
    Proxy --> Watcher
```

## Core Components

### 1. Transport & Sanitizer
- **Responsibility:** Protocol detection (LSP vs NDJSON) and preventing stdout pollution.
- **Key Files:** `internal/transport`, `internal/sanitizer`
- **Logic:** Sanitizer inspects every chunk. If it's valid JSON-RPC, it passes. If it's "pollution" (console logs), it's captured or discarded.

### 2. Supervisor
- **Responsibility:** Process lifecycle management.
- **Key Files:** `internal/supervisor`
- **Features:** Tree kill (handling zombie processes), Crash loop detection.

### 3. Proxy & StateStore
- **Responsibility:** The brain of Hydra. Maintains state across restarts.
- **Key Files:** `internal/proxy`, `internal/statestore`
- **Capabilities:**
    - **Optimistic Hot-Reload:** Queues requests while restarting.
    - **Context Resurrection:** Replays `initialize` and subscriptions.

## State Machine

```mermaid
stateDiagram-v2
    [*] --> STOPPED
    STOPPED --> STARTING: hydra run
    STARTING --> RUNNING: init response
    RUNNING --> RESTARTING: File Change / Crash
    RESTARTING --> RUNNING: Success
    RESTARTING --> FAILED: Crash Loop
    FAILED --> STOPPED: hydra recover
```

### States
- **STOPPED:** No child process.
- **STARTING:** Child spawned, waiting for initialization.
- **RUNNING:** Healthy.
- **RESTARTING:** Transient state during hot-reload. Requests are queued.
- **FAILED:** Detected crash loop (e.g., Syntax Error). Requires manual intervention (or `hydra_force_restart`).
