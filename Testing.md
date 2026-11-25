# Testing

## Offline (no Cheat Engine needed)

```bash
python tests/run_all.py              # all 15 suites, about a minute
python tests/run_all.py --real       # also check PE and RTTI parsing on real Windows DLLs
python tests/run_all.py --mutation   # also check the tests catch deliberate bugs
```

- The Lua suites run the real bridge inside Cheat Engine's own Lua engine (`lua53-64.dll`) against a fake Cheat
  Engine. Without Cheat Engine installed, they're skipped.
- The Python suites run the client against a fake bridge on a real named pipe.
- GitHub Actions runs the Python suites on every push.

More detail: [`tests/README.md`](https://github.com/Invalidity/cheatengine-mcp-bridge/blob/main/tests/README.md).

## Live (needs Cheat Engine)

Close your AI client first: the bridge serves one client at a time.

| Command | What it does |
|---|---|
| `python tests/live_smoke.py` | Starts its own throwaway target, attaches, runs about 70 checks, then re-attaches what Cheat Engine had before. Touches nothing else |
| `python MCP_Server/test_mcp.py` | The original end-to-end suite. **Writes to the attached process**, so attach something you don't mind changing |

## Latest results

Cheat Engine 7.7, throwaway Python target, no game:

| Check | Result |
|---|---|
| Offline suites (SDK 2.3.0) | 15 of 15 pass |
| `live_smoke.py` | 74 of 74 pass |
| `test_mcp.py` | 67 pass, 0 fail, 5 skipped (no DBVM/DBK, 2 risky cases) |
| Real MCP client → server → bridge (protocol 2026-07-28) | 22 of 22 pass |

Not tested live: DBVM, the kernel driver (DBK) and Cheat Engine's own pointer scanner.
