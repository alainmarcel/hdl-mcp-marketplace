---
name: surelog-design
description: Use when the user asks about the source of a SystemVerilog, VHDL or mixed-language design (hierarchy, an instance's parameters or connections, where something is declared, who drives or reads a signal, what is at a file position) or wants a precise source edit and recompile. Uses the surelog MCP server.
---

# Working with a design through surelog-mcp

1. `load_design` with the same arguments you would give `surelog` (files, `-I`, `-D`, `-top`, `+libext+`, `-f file.f`) and `cwd`. Each compile makes a new revision (`r1`, `r2`, ...).
2. Navigate with `list_tops`, `hierarchy`, `instance`, `find`, `declaration`, `references` / `drivers` / `loads`, `object_at`. Paths drop the library: `top.u_fast.d`; generate scopes are path parts (`top.g[1].u`).
3. Every answer carries a span (file + byte range). Quote it with `source` rather than guessing.
4. Check `diagnostics` after a load before trusting the elaborated view.
5. To change the design: `preview_edit`, show the diff to the user, then `apply_edit` and `recompile`. Pass `revision` so a stale span is refused instead of applied to newer text.

For netlist questions (cones, flops, clocks and resets, lint, formal, simulation), use the uhdm2rtlil plugin's server instead.
Full reference: https://github.com/chipsalliance/Surelog/blob/master/docs/mcp.md
