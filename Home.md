# Hydra: The Self-Healing MCP Supervisor

> **"Cut off one head, two more shall take its place."**

Hydra is a fault-tolerant **Supervisor & Proxy** for Model Context Protocol (MCP) servers. It is built specifically for **AI-Assisted Development**, ensuring that crashes, syntax errors, and "noisy" logs never break the connection between the AI Agent and the development server.

## Quick Links
- **[[Setup-Guide]]**: Get up and running in 5 minutes.
- **[[Architecture]]**: Understand the state machine and proxy logic.
- **[[API-Reference]]**: Documentation for `hydra_*` tools and CLI commands.

## Key Features

### 🛡️ Session Persistence
The AI session survives server crashes and restarts. Hydra queues incoming requests while the server is rebooting and replays the initialization parameters automatically.

### 🧼 Stdio Sanitization
Hydra separates valid JSON-RPC traffic from "noise" (debug prints, stack traces). It converts pollution into MCP log notifications, preventing the AI client from losing the connection.

### ⚡ Optimistic Hot-Reload
Restarts your server instantly on file save with a specialized debouncing algorithm that batches rapid changes (like `git checkout` or `npm install`).

### 🛠️ Injectable Meta-Tools
Hydra injects its own tools (e.g., `hydra_status`, `hydra_restart`) directly into the child server's tool list, giving the AI agent full control over its own environment.