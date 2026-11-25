# Cheat Engine MCP Bridge wiki

Connect an AI agent (Claude, Codex, Cursor, Copilot and others) to Cheat Engine. The agent can read and write
memory, scan, disassemble, follow pointers and set breakpoints, all through plain-language requests.

## Start here

| Page | What's in it |
|---|---|
| [[Installation]] | Install the server and load the bridge in Cheat Engine |
| [Connecting a client](https://github.com/Invalidity/cheatengine-mcp-bridge/wiki/Connecting-a-Client) | Claude Code, Codex, VS Code, Cursor, and the TCP relay |
| [[Tools]] | What the 211 tools do, grouped by task |
| [Safety and settings](https://github.com/Invalidity/cheatengine-mcp-bridge/wiki/Safety-and-Settings) | Profiles that limit what the agent may do, and every setting |
| [[Troubleshooting]] | Fixes for the common problems |
| [[Testing]] | Offline and live test suites |

## Game engine notes

What we learned using the bridge on real games, written so you can reuse it:

- [[Unity: Mono and IL2CPP|Unity-Mono-and-IL2CPP]]
- [[Godot 4|Godot-4]]

## About this fork

- [[What's new in this fork|Fork-Changes]]: the changes from the original project and how well they're tested.

> [!CAUTION]
> Before scanning anything, open Cheat Engine's **Settings → Extra** and turn off **"Query memory region routines"**.
> With it on, scanning protected pages can crash Windows.
