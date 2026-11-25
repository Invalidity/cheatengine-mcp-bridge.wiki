# Connecting a client

Every client needs the same two things: run `python` with the path to `MCP_Server/mcp_cheatengine.py`.

## Claude Code

Run once:

```bash
claude mcp add cheatengine -- python C:/path/to/MCP_Server/mcp_cheatengine.py
```

Or add it to your project's `.mcp.json`:

```json
{
  "mcpServers": {
    "cheatengine": {
      "command": "python",
      "args": ["C:/path/to/MCP_Server/mcp_cheatengine.py"],
      "env": { "CE_MCP_PROFILE": "analysis" }
    }
  }
}
```

The `env` line is optional. It limits what the agent may do; see [[Safety and settings|Safety-and-Settings]].

## Codex

Add to `~/.codex/config.toml`. Single quotes keep the backslashes literal.

```toml
[mcp_servers.cheatengine]
command = "python"
args = ['C:\path\to\cheatengine-mcp-bridge\MCP_Server\mcp_cheatengine.py']
```

## VS Code, Cursor and others

Use the same `command` and `args` in the client's MCP settings, then restart the client.

## Check it works

Ask the agent to call `ping`:

```json
{"success": true, "version": "12.0.0", "message": "CE MCP Bridge Active"}
```

`process_id: 0` only means nothing is attached yet. Then try *"What process is attached?"*

## Running the server on another machine (TCP relay)

If your client runs in WSL, a VM, a container or on another computer, it can't open the Windows named pipe. Run the
relay next to Cheat Engine:

1. Load the bridge in Cheat Engine as usual.
2. On Windows, start the relay:

   ```powershell
   python C:\path\to\cheatengine-mcp-bridge\MCP_Server\ce_tcp_relay.py --host 127.0.0.1 --port 9876
   ```

3. Where the MCP server runs, install `MCP_Server/requirements-tcp.txt` (no `pywin32`) and set:

   ```json
   "env": { "CE_MCP_TRANSPORT": "tcp", "CE_MCP_HOST": "127.0.0.1", "CE_MCP_PORT": "9876" }
   ```

> [!WARNING]
> The relay has no password. Anyone who can reach it can control Cheat Engine. Bind it only to a network you trust.
