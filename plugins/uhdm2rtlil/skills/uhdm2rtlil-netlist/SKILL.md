---
name: uhdm2rtlil-netlist
description: Use when the user asks about the synthesized netlist of a SystemVerilog, VHDL or mixed-language design (drivers and loads, fan-in cones, undriven or multiply driven nets, clocks, resets, flip-flops, memories), wants the checkrtl checker (lint, CDC, RDC) run, a small formal query, or a simulation and its waveform. Uses the uhdm2rtlil MCP server (yosys mcp_serve).
---

# Working with a design through mcp_serve

1. Read the design (Surelog + `read_uhdm`) with the server's load tool, giving the files, include dirs, defines and top. Each load makes a new revision.
2. Query modules, ports, the instance tree, selections and cones, drivers/loads, clocks, resets, flops and memories.
3. Run `checkrtl` for design-rule, CDC and RDC findings; give an SDC for multi-clock designs, and a waiver file if the user has one. Report findings with their `src` (`file:line.col`).
4. Use the formal and simulation tools for small, bounded questions; waveform tools read VCD.
5. The `run` tool (any yosys command) is off unless the server was started with `-allow-run` (set `UHDM2RTLIL_MCP_OPTS="-allow-run"`).

For source navigation and editing, use the surelog plugin's server: every netlist object's `src` maps back to the source.
Full reference: https://github.com/chipsalliance/uhdm2rtlil/blob/main/docs/mcp.md
