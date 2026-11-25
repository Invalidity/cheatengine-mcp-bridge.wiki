# Safety and settings

The bridge can write memory, run code and inject DLLs. Give the agent only what the job needs.

## Profiles

Set `CE_MCP_PROFILE` in your client's MCP config:

| Profile | Allows |
|---|---|
| `readonly` | Look only: reads, scans, disassembly, analysis |
| `analysis` | Also breakpoints, symbols, structures, attaching to processes |
| `patch` | Also writing memory and registers, page protection, allocating memory |
| `full` (default) | Everything, including running code, injection, files and simulated input |

```json
"env": { "CE_MCP_PROFILE": "analysis" }
```

- The profile is checked on **every** call, including commands inside `batch_commands` and `start_job`.
- A misspelled profile falls back to `readonly`, never `full`.
- `policy_info` shows what the current profile hides.

## Things that keep you safe by default

- **No automatic retries.** If a call fails partway, the server says its outcome is unknown instead of sending it
  again, so a write can't happen twice.
- **One call at a time** on the pipe, so replies never get mixed up.
- **Shell tools are off** until you set `CE_MCP_ALLOW_SHELL=1`.
- **Local only.** The named pipe accepts connections from the same computer. The TCP relay is the exception and has
  no password.

## All settings

| Variable | Default | What it does |
|---|---|---|
| `CE_MCP_PROFILE` | `full` | Which tools are allowed |
| `CE_MCP_ALLOW` | — | Extra tools to allow, comma-separated |
| `CE_MCP_DENY` | — | Tools to block, comma-separated. Wins over `CE_MCP_ALLOW` |
| `CE_MCP_TOOLSET` | all | Show fewer tools to save context: `minimal`, `reverse`, or a list of groups |
| `CE_MCP_TIMEOUT` | `30` | Seconds before a call gives up. `0` turns it off. Keep it below your client's limit |
| `CE_MCP_CONNECT_WAIT` | `2` | Seconds to wait for the pipe while Cheat Engine is busy or reloading |
| `CE_MCP_ALLOW_SHELL` | — | `1` turns on `run_command` and `shell_execute` |
| `CE_MCP_TRANSPORT` | `pipe` | `tcp` to use the TCP relay |
| `CE_MCP_HOST`, `CE_MCP_PORT` | `127.0.0.1`, `9876` | Where the relay listens |
