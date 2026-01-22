# Setup Guide

> [!NOTE]
> Hydra is a Go-based binary. It is designed to be installed once and used to wrap any MCP server.

## Prerequisites
- **Go:** 1.25 or higher
- **Operating System:** Linux, macOS, or Windows (WSL recommended)

## Installation

### 1. Build from Source
```bash
git clone https://github.com/proxikal/hydra-mcp.git
cd hydra-mcp
make build
```
The binary will be available at `./bin/hydra`.

### 2. Global Install
To use Hydra from anywhere, move the binary to your path:
```bash
mv bin/hydra /usr/local/bin/
```

## Configuration

Hydra can be configured via flags or environment variables.

### Example: Wrapping a Python MCP Server
To supervise a server with hot-reload enabled:

```bash
hydra run \
  --command "python server.py" \
  --watch "." \
  --env "DEBUG=1"
```

## Claude Desktop Integration

To use Hydra with Claude Desktop, update your `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "my-server": {
      "command": "hydra",
      "args": [
        "run",
        "--command", "node server.js",
        "--watch", "src/",
        "--name", "my-server"
      ]
    }
  }
}
```

## Troubleshooting

| Issue | Solution |
| :--- | :--- |
| `hydra: command not found` | Ensure `/usr/local/bin` (or your build path) is in your `$PATH`. |
| Server stuck in `FAILED` | Use `hydra recover` or call `hydra_force_restart` tool via Claude. |
| Logs are missing | Check `hydra_logs` to see the child server's `stderr` output. |