# Troubleshooting

### The agent can't connect

Check in order:

1. Cheat Engine shows `MCP Server Listening on: CE_MCP_Bridge_v99`.
2. You restarted the client after changing its config.
3. The path to `mcp_cheatengine.py` is right.
4. You installed `MCP_Server/requirements.txt` into the same Python the client starts.
5. `ping` returns `success: true`.

### Error 231: "All pipe instances are busy"

The bridge serves **one client at a time**. Another MCP client or a test script is connected. Close it and try again;
waiting won't help while it stays connected.

### "A call failed and its outcome is unknown"

The command may have run anyway. The server never retries, so nothing ran twice. Check the target first (read the
memory, `list_breakpoints`, `list_jobs`), then decide whether to repeat it.

### `No module named 'mcp.server.mcpserver'`

The server needs MCP SDK 2.x but found 1.x. Install `MCP_Server/requirements.txt` into the Python your client starts.

### `No module named 'mcp.server.fastmcp'`

An old copy of the server (from the original project) is running with SDK 2.x. Point your client at this fork's
`mcp_cheatengine.py`.

### Cheat Engine says "too many local variables"

Load the bridge with `dofile(...)` instead of pasting the whole script into a table script.

### A scan times out

Use `start_job` with the same scan, then `wait_for_job`. Raise `CE_MCP_TIMEOUT` only if you must, and keep it below
your client's own tool timeout.

### Windows crashed during a scan

Turn off **Settings → Extra → "Query memory region routines"** in Cheat Engine.

### Cheat Engine still shows a closed game as attached

Cheat Engine keeps a closed process open. After the game restarts, attach again with `open_process`, and find your
addresses again: they change on every launch.
