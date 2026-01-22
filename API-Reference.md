# API Reference

> [!NOTE]
> Hydra injects specialized meta-tools into the MCP server's tool list. These tools allow the AI Client to inspect and control the supervisor directly.

## Injectable Tools

All Hydra tools are prefixed with `hydra_` to avoid naming collisions with the child server's tools.

### `hydra_status`
> [!TIP]
> Use this tool to verify if the server is healthy or to debug why a restart occurred.

- **Description:** Returns a snapshot of the current supervisor and child process state.
- **Arguments:** None.
- **Returns:** An object containing:
  - `state`: Current state (`STOPPED`, `RUNNING`, `RESTARTING`, `FAILED`).
  - `pid`: OS Process ID of the child server.
  - `uptime`: Human-readable uptime (e.g., `2m 45s`).
  - `restarts`: Number of restarts in the current window.
  - `queue_size`: Number of requests currently queued during a restart.
  - `last_error`: The last error message that caused a failure (if any).

### `hydra_restart`
- **Description:** Manually triggers a graceful restart of the child server.
- **Arguments:**
  | Name | Type | Description | Required |
  | :--- | :--- | :--- | :--- |
  | `reason` | string | Optional text explaining why the restart was triggered. | No |
- **Returns:** Success confirmation message.

### `hydra_logs`
> [!IMPORTANT]
> This tool only retrieves logs captured from the child's `stderr`. Valid JSON-RPC traffic on `stdout` is not included.

- **Description:** Retrieves the most recent log lines from the child process.
- **Arguments:**
  | Name | Type | Description | Required |
  | :--- | :--- | :--- | :--- |
  | `lines` | number | Number of recent log lines to retrieve (Max: 500). | No |
- **Returns:** An array of log entries with timestamps.

### `hydra_force_restart`
- **Description:** Forces a restart of the child server, even if it is currently in the `FAILED` state (e.g., due to a crash loop).
- **Arguments:**
  | Name | Type | Description | Required |
  | :--- | :--- | :--- | :--- |
  | `confirm` | boolean | Must be set to `true` to acknowledge the force operation. | Yes |
- **Returns:** Success confirmation message.

## CLI API

Hydra provides a comprehensive CLI for local management and debugging.

### `hydra run`
- **Purpose:** Starts the supervisor and child server.
- **File Path:** `internal/cli/run.go`

### `hydra status`
- **Purpose:** Displays the real-time status of a running Hydra instance.
- **File Path:** `internal/cli/status.go`

### `hydra logs`
- **Purpose:** Streams logs from the supervisor or child server.
- **File Path:** `internal/cli/logs.go`

### `hydra recover`
- **Purpose:** Resets a server from the `FAILED` state to `STOPPED`.
- **File Path:** `internal/cli/recover.go`