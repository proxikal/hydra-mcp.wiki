# Setup Guide

## Prerequisites
- **Go:** v1.23+
- **Make**

## Installation

### 1. Clone the Repository
```bash
git clone https://github.com/proxikal/hydra-mcp.git
cd hydra-mcp
```

### 2. Build
```bash
make build
```
This will produce the `hydra` binary in `bin/hydra`.

## Usage

### 1. Global Configuration
Hydra uses a simple JSON config.

```json
// hydra.json
{
  "$schema": "https://hydra.mcp.dev/schema.json",
  "command": "python",
  "args": ["server.py"],
  "env_file": ".env",
  "watch": {
    "paths": ["./src"],
    "ignore_files": [".gitignore"]
  }
}
```

### 2. Run
```bash
./bin/hydra run
```

## Troubleshooting
| Issue | Solution |
| :--- | :--- |
| `Namespace collision` | Disable conflicting tools in `hydra.json` or rename them in your server. |
| `Crash loop` | Use `hydra_status` tool to check logs and errors. |
