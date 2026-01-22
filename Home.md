# Hydra: The Self-Healing MCP Supervisor

> **"Cut off one head, two more shall take its place."**

Hydra is a fault-tolerant **Supervisor & Proxy** for Model Context Protocol (MCP) servers. It is built specifically for **AI-Assisted Development**, ensuring that crashes, syntax errors, and "noisy" logs never break the connection between the AI Agent and the development server.

## Quick Links
- **[[Setup-Guide]]**: Get up and running in 5 minutes.
- **[[Architecture]]**: Understand how Hydra works under the hood.
- **[[API-Reference]]**: Documentation for `hydra_*` tools.

## Key Features
- **Session Persistence:** AI session survives server crashes.
- **Stdio Sanitization:** Filters `stdout` to prevent JSON-RPC corruption.
- **Optimistic Hot-Reload:** Restarts server instantly on file save.
- **Context Resurrection:** Replays state after restart.
