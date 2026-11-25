# Tools

There are **211 tools**. This page groups them by task. For every parameter and result, see the
[command reference](https://github.com/Invalidity/cheatengine-mcp-bridge/blob/main/AI_Context/MCP_Bridge_Command_Reference.md).
Agents can also read it from the server as `cheatengine://docs/command-reference`.

Each tool is labeled for your client as **read-only**, **adds things** or **destructive**, so a client can approve reads
on its own and ask you before writes.

## By task

| Task | Tools |
|---|---|
| Check the connection | `ping`, `bridge_status`, `policy_info` |
| Pick a process | `get_process_list`, `open_process`, `get_process_info`, `enum_modules` |
| Read memory | `read_memory`, `read_integer`, `read_string`, `read_struct`, `read_pointer_chain` |
| Write memory | `write_integer`, `write_memory`, `write_string` |
| Find a value | `scan_all`, `next_scan`, `get_scan_results` |
| Find bytes or text | `aob_scan`, `aob_scan_module_unique`, `search_string` |
| Make a signature | `generate_signature` |
| Long searches | `start_job`, `wait_for_job`, `get_job_result`, `cancel_job`, `list_jobs` |
| Read code | `disassemble`, `get_instruction_info`, `find_function_boundaries`, `analyze_function` |
| Who uses this? | `find_xrefs`, `find_references`, `find_call_references`, `find_string_refs` |
| Program files (PE) | `pe_info`, `pe_imports`, `pe_exports`, `va_to_rva`, `rva_to_va` |
| C++ objects | `get_rtti_classname`, `rtti_scan_module`, `recover_struct`, `dissect_structure` |
| Pointers | `find_pointer_path`, `compare_pointer_paths`, `validate_pointer_chains` |
| Before and after | `snapshot_region`, `diff_snapshots` |
| Breakpoints | `set_breakpoint`, `set_data_breakpoint`, `get_breakpoint_hits`, `remove_breakpoint`, `clear_all_breakpoints` |
| Paused threads | `get_halted_state`, `debug_continue` |
| DBVM tracing | `start_dbvm_watch`, `poll_dbvm_watch`, `stop_dbvm_watch` |
| Assembly and code | `auto_assemble`, `assemble_instruction`, `execute_code`, `evaluate_lua` |
| Cheat tables | `load_table`, `save_table`, `get_address_list`, `create_memory_record` |
| Windows and input | `find_window`, `send_window_message`, `get_pixel`, `do_key_press` |
| Kernel (DBK) | `dbk_get_cr3`, `get_physical_address`, `read_process_memory_cr3` |
| Several at once | `batch_commands` |

## Tips

- **Long scans: use jobs.** `start_job` returns at once; `wait_for_job` and `get_job_result` collect the answer. A
  blocking call can time out while Cheat Engine is still working.
- **Pointers that survive restarts.** Run `find_pointer_path` with `save_as`, restart the game, find the value again,
  then `compare_pointer_paths`. Only chains that still land on it are kept. Repeat two or three times.
- **Hardware breakpoints** use the CPU's four debug registers, so at most four are active. They don't change the
  game's code.
- **Break mode** stops the thread. Continue it with `debug_continue`, or the watchdog resumes it after the timeout.
- **Clean up** breakpoints and DBVM watches when you're done.

## Example

```
You: "Scan for gold: 15000"            → 47 results
You: "Gold is now 15100"               → 3 results
You: "What writes to the first one?"   → data breakpoint, writer found
You: "Disassemble that function"       → the AddGold logic
```
