# Installation

You need **Windows**, **Cheat Engine 7.x** and **Python 3.10+**.

## 1. Get the code and install

```bash
git clone https://github.com/Invalidity/cheatengine-mcp-bridge.git
cd cheatengine-mcp-bridge
pip install -r MCP_Server/requirements.txt
```

This installs the MCP Python SDK 2.x and `pywin32`.

> [!TIP]
> If something else on your machine still needs the older MCP SDK 1.x, install into a virtual environment:
> `python -m venv .venv` then `.venv\Scripts\pip install -r MCP_Server/requirements.txt`.
> Point your client at `.venv\Scripts\python.exe`.

## 2. Turn off one Cheat Engine setting

Open **Settings → Extra** and turn off **"Query memory region routines"**. With it on, scanning protected pages can
crash Windows with `CLOCK_WATCHDOG_TIMEOUT`.

## 3. Load the bridge in Cheat Engine

Choose **File → Execute Script**, open `MCP_Server/ce_mcp_bridge.lua`, and click **Execute**.

No Execute Script item? Open **Table → Show Cheat Table Lua Script** and run:

```lua
dofile([[C:\path\to\cheatengine-mcp-bridge\MCP_Server\ce_mcp_bridge.lua]])
```

You should see: `[MCP v12.0.0] MCP Server Listening on: CE_MCP_Bridge_v99`

Loading it again is safe: the old copy stops and cleans up its breakpoints first.

## 4. Optional: load it every time Cheat Engine starts

Save the `dofile(...)` line above as a `.lua` file in Cheat Engine's `autorun` folder, usually
`C:\Program Files\Cheat Engine\autorun\`. Writing there needs admin rights.

## Next

[[Connect your AI client|Connecting-a-Client]].
