# uhdm2rtlil plugin

Starts the `mcp_serve` MCP server of [uhdm2rtlil](https://github.com/chipsalliance/uhdm2rtlil) inside Yosys, over stdio. It reads SystemVerilog, VHDL or mixed-language designs through Surelog and `read_uhdm`, runs the `checkrtl` checker (lint, CDC, RDC), and answers netlist questions: modules, ports, instances, cones, drivers and loads, clocks, resets, flip-flops, memories, small formal queries, simulation and waveforms. The plugin adds the `uhdm2rtlil-netlist` skill.

Setup: build uhdm2rtlil with `make` and set `UHDM2RTLIL_HOME` to the checkout (default `~/uhdm2rtlil`); the launcher `scripts/uhdm2rtlil-mcp-launch` uses `out/current/bin/yosys` (else `yosys` on `PATH`) and `build/mcp.so`. Extra server options go in `UHDM2RTLIL_MCP_OPTS`, e.g. `-allow-run`. Reference: [docs/mcp.md](https://github.com/chipsalliance/uhdm2rtlil/blob/main/docs/mcp.md).
