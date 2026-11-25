# What's new in this fork

Compared with [miscusi-peek/cheatengine-mcp-bridge](https://github.com/miscusi-peek/cheatengine-mcp-bridge) at
commit [`6bd7ce9`](https://github.com/miscusi-peek/cheatengine-mcp-bridge/commit/6bd7ce90479250a9b4b75e7944df9c105ecb2572)
(August 14, 2026).

## Up to date with MCP

- Runs on the **MCP Python SDK 2.x**. The original still needs 1.x.
- The Windows line-ending fix uses the SDK's normal options instead of patching it.
- **Tool labels:** every tool says whether it's read-only (119), adds things (31) or is destructive (61).
- **Built-in instructions** tell the agent the rules when it connects.
- **Docs in the server:** `cheatengine://docs/command-reference` and `cheatengine://docs/guide`.

## Upstream pull requests included

| PR | Author | What it adds |
|---|---|---|
| [#65](https://github.com/miscusi-peek/cheatengine-mcp-bridge/pull/65), [#67](https://github.com/miscusi-peek/cheatengine-mcp-bridge/pull/67) | [@fhjordskhkjel](https://github.com/fhjordskhkjel) | Background jobs, PE and cross-reference analysis, structure recovery, breakpoint control, pointer path comparison, safety profiles, offline tests, connection fixes |
| [#71](https://github.com/miscusi-peek/cheatengine-mcp-bridge/pull/71), part of [#66](https://github.com/miscusi-peek/cheatengine-mcp-bridge/pull/66) | [@397227196zyh-ops](https://github.com/397227196zyh-ops) | Clearer test docs, a helpful message for error 231, breakpoint hit `count`, a clear `INVALID_ADDRESS` error |

## Fixes

- **No automatic retries**, so a write or code injection can never run twice by accident.
- One call at a time on the pipe.
- Window handles accept `0x1234`, `1234` (hex) or plain numbers ([#69](https://github.com/miscusi-peek/cheatengine-mcp-bridge/issues/69)).
- Decimal floats and doubles are written correctly ([#41](https://github.com/miscusi-peek/cheatengine-mcp-bridge/issues/41)).
- Auto Assembler scripts can be added to the cheat table, off by default ([#53](https://github.com/miscusi-peek/cheatengine-mcp-bridge/issues/53)).
- The live test suite no longer crashes on Windows when its output is redirected, and three outdated test cases were
  corrected.
- Offline tests for each fix, run by GitHub Actions.

## Not included yet

| Item | Why |
|---|---|
| [#68](https://github.com/miscusi-peek/cheatengine-mcp-bridge/pull/68) patch undo | Can mistake a new process for the old one when restoring; needs a safer identity check |
| [#70](https://github.com/miscusi-peek/cheatengine-mcp-bridge/pull/70) SDK 2.x | Replaced by this fork's own migration |
| [#63](https://github.com/miscusi-peek/cheatengine-mcp-bridge/issues/63) disconnects in long scans for `0` | Use `start_job`; a long live scan for `0` isn't tested yet |

Test results: see [[Testing]].
