# API Reference

## Injectable Tools (hydra_*)

Hydra injects these tools into the MCP session. They are available to the AI client.

### `hydra_restart`
> [!TIP]
> Use this tool when the server is misbehaving or needs a fresh start.

- **Description:** Manually restart the MCP server supervised by Hydra.
- **Arguments:**
  | Name | Type | Description | Required |
  | :--- | :--- | :--- | :--- |
  | `reason` | string | Optional reason for restart (logged for debugging) | No |
- **Returns:** Status object (`{ success: true, state: "RUNNING" }`)

### `hydra_status`
> [!TIP]
> Use this tool to debug why a server is crashing or not responding.

- **Description:** Get current status of Hydra supervisor and child server.
- **Arguments:** None
- **Returns:** Status object (PID, uptime, restarts, errors).

### `hydra_logs`
> [!TIP]
> Use this tool to see the last 50 lines of `stderr` from the child process.

- **Description:** Retrieve recent stderr logs from child server.
- **Arguments:**
  | Name | Type | Description | Required |
  | :--- | :--- | :--- | :--- |
  | `lines` | number | Number of lines (default: 50, max: 500) | No |
- **Returns:** Object containing list of log lines.

### `hydra_force_restart`
> [!WARNING]
> Only use this if the server is in a `FAILED` state (crash loop).

- **Description:** Force restart even if in FAILED state. Resets restart counter.
- **Arguments:**
  | Name | Type | Description | Required |
  | :--- | :--- | :--- | :--- |
  | `confirm` | boolean | Must be `true` | Yes |
- **Returns:** Status object.
