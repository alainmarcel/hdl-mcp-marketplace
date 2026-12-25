# hdl-mcp: Claude Code plugins for hardware designs

A [Claude Code plugin marketplace](https://code.claude.com/docs/en/plugins/create-marketplace.md) with three plugins. `surelog` and `uhdm2rtlil` each start a local stdio MCP server and add a skill that tells Claude when and how to use it; `surelog` also adds `surelog-internals`, for working on Surelog's own code. `uhdm` adds a skill only.

| plugin | server | what it gives |
|---|---|---|
| `surelog` | [`surelog-mcp`](https://github.com/chipsalliance/Surelog/blob/master/docs/mcp.md) | source view: hierarchy, parameters, connections, declarations, drivers/loads with source spans; preview/apply edits, recompile. Skill `surelog-internals`: Surelog's C++ pipeline, where to look for a symptom, debugging, the regression ([llms.txt](https://github.com/chipsalliance/Surelog/blob/master/llms.txt)) |
| `uhdm2rtlil` | [`yosys mcp_serve`](https://github.com/chipsalliance/uhdm2rtlil/blob/main/docs/mcp.md) | netlist view: cones, drivers/loads, clocks, resets, flops, memories; checkrtl lint/CDC/RDC; formal queries; simulation and waveforms |
| `uhdm` | none (skill only) | `uhdm-usage`: the UHDM C++ API: load/save .uhdm, navigate, cast, ExprEval, elaboration, the util tools, model changes ([class reference](https://github.com/chipsalliance/UHDM/blob/master/docs/class_hierarchy.md)) |

## Prerequisites

The plugins do not ship binaries; build the tools first.

- **surelog**: build [Surelog](https://github.com/chipsalliance/Surelog) (`surelog-mcp` is built by default, not on Windows). Then either put `build/bin` on `PATH`, or set `SURELOG_HOME` to the checkout, or `SURELOG_MCP` to the binary.
- **uhdm2rtlil**: build [uhdm2rtlil](https://github.com/chipsalliance/uhdm2rtlil) with `make` (gives `build/mcp.so` and `out/current/bin/yosys`). Set `UHDM2RTLIL_HOME` to the checkout (default `~/uhdm2rtlil`). Optional: `UHDM2RTLIL_MCP_OPTS="-allow-run -workdir /scratch"`.

Set these variables in the environment Claude Code starts from.

## Install

```bash
claude plugin marketplace add alainmarcel/hdl-mcp-marketplace
claude plugin install surelog@hdl-mcp
claude plugin install uhdm2rtlil@hdl-mcp
claude plugin install uhdm@hdl-mcp
```

Or from a local clone: `claude plugin marketplace add /path/to/hdl-mcp-marketplace`.
Update later with `claude plugin update surelog@hdl-mcp` (and `uhdm2rtlil@hdl-mcp`).

Tools appear as `mcp__plugin_surelog_surelog__<tool>` and `mcp__plugin_uhdm2rtlil_uhdm2rtlil__<tool>` (use these names in permission rules).

## Without the marketplace

```bash
claude mcp add --scope user surelog -- /path/to/Surelog/build/bin/surelog-mcp
claude mcp add --scope user uhdm2rtlil -- /path/to/uhdm2rtlil/out/current/bin/yosys -q -m /path/to/uhdm2rtlil/build/mcp.so -p mcp_serve
```

## License

Apache-2.0, like Surelog and uhdm2rtlil.
