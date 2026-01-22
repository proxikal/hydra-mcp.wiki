# Architecture

> [!NOTE]
> Hydra is designed as a middleware supervisor. It sits between an AI Client (e.g., Claude Desktop) and a Child MCP Server to provide fault tolerance and session stability.

## System Overview

```mermaid
graph TD
    subgraph Client Space
        C[AI Client/Claude]
    end

    subgraph Hydra Supervisor
        T[Transport Layer]
        S[Sanitizer]
        P[Proxy/Router]
        SS[StateStore]
        SV[Supervisor]
        W[Watcher]
    end

    subgraph Server Space
        MS[Child MCP Server]
    end

    C <== stdio ==> T
    T --- S
    S --- P
    P <--> SS
    P <--> SV
    P <--> W
    SV <== stdio ==> MS
```

## Core Components

### 1. Proxy & Router
- **Responsibility:** The brain of Hydra. It manages the message flow, injects `hydra_*` tools, and maintains the internal state machine.
- **Key Files:** `internal/proxy/proxy.go`, `internal/proxy/router.go`
- **State Machine:** Manages transitions between `STOPPED`, `STARTING`, `RUNNING`, `RESTARTING`, and `FAILED`.

### 2. Supervisor
- **Responsibility:** Low-level process management. Handles spawning, SIGTERM/SIGKILL sequences, and crash-loop detection.
- **Key Files:** `internal/supervisor/supervisor.go`, `internal/supervisor/process.go`
- **Feature:** Implements "Tree Kill" to ensure orphaned child processes are cleaned up.

### 3. Sanitizer
- **Responsibility:** Prevents "STDIO Pollution". It separates valid JSON-RPC 2.0 messages from debug logs or stack traces printed by the child server.
- **Key Files:** `internal/sanitizer/sanitizer.go`, `internal/sanitizer/classifier.go`
- **Logic:** Chunks are classified as `ChunkJSONRPC` (forwarded) or `ChunkPollution` (converted to MCP log notifications or discarded).

### 4. Watcher & Debouncer
- **Responsibility:** Monitors the filesystem for changes and triggers "Optimistic Hot-Reloads".
- **Key Files:** `internal/watcher/fswatch.go`
- **Algorithm:** Uses a 500ms debounce with a batching window to handle rapid file writes (e.g., during `npm install` or `git checkout`).

## Data Flow (Hot-Reload)

The following diagram illustrates how Hydra maintains session persistence during a server restart.

```mermaid
sequenceDiagram
    participant C as AI Client
    participant H as Hydra
    participant S as Child Server

    Note over H: State: RUNNING
    H->>W: File Change Detected
    Note over H: State: RESTARTING
    H->>S: SIGTERM
    S-->>H: Process Exit
    H->>S: Spawn New Process
    S-->>H: Stdio Ready
    H->>S: Replay Initialize Params (from StateStore)
    S-->>H: Initialize Response
    H->>S: Resurrect Subscriptions
    H->>C: notifications/tools/list_changed
    Note over H: State: RUNNING
```

## Design Decisions
- **Why Go?** Low-overhead concurrency for handling multiple stdio streams and high-performance process management.
- **Why stdio?** Native compatibility with the MCP specification and effortless integration with Claude Desktop.
- **Trade-offs:** By acting as a proxy, Hydra adds a sub-millisecond latency overhead, which is negligible compared to the 10s of seconds saved during crash recovery.