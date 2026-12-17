# surelog plugin

Starts `surelog-mcp`, the MCP server shipped with [Surelog](https://github.com/chipsalliance/Surelog), over stdio. It compiles SystemVerilog, VHDL or mixed-language designs, keeps the elaborated UHDM design in memory, and answers questions about it: hierarchy, parameters, connections, declarations, drivers and loads, each with a source span. It can also preview and apply source edits, then recompile. The plugin adds the `surelog-design` skill, which tells Claude when and how to use these tools.

Setup: build Surelog, then put `build/bin` on `PATH`, or set `SURELOG_HOME` to the checkout, or `SURELOG_MCP` to the `surelog-mcp` binary. The launcher is `scripts/surelog-mcp-launch`. Reference: [docs/mcp.md](https://github.com/chipsalliance/Surelog/blob/master/docs/mcp.md).
