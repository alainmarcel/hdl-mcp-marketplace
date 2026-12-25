# uhdm plugin

Adds the `uhdm-usage` skill, which teaches Claude how to use [UHDM](https://github.com/chipsalliance/UHDM) from C++. It covers:
- loading and saving `.uhdm` files, including the `surelog.uhdm` that Surelog writes;
- navigating the folded and elaborated trees, through the C++ accessors, the VPI and the listeners;
- casting (`any_cast`, `UhdmType()`);
- constant folding with `ExprEval`, elaboration and cloning;
- the `uhdm-dump` / `uhdm-hier` / `uhdm-cmp` / `uhdm-lint` / `uhdm-source-emit` tools;
- regenerating the code and docs after a model change.

UHDM has no MCP server, so this plugin has no `.mcp.json`; it ships only the skill. The skill points to the UHDM class reference: [docs/class_hierarchy.md](https://github.com/chipsalliance/UHDM/blob/master/docs/class_hierarchy.md) and its [JSON](https://github.com/chipsalliance/UHDM/blob/master/docs/class_hierarchy.json). Those files list every class with its ancestors, whether it is abstract, and all its members. The relative paths in the skill (`docs/`, `build/`, `model/`) are relative to a UHDM checkout.

The same skill is in the UHDM repository at `.claude/skills/uhdm-usage/SKILL.md`.

Install: `/plugin install uhdm --marketplace alainmarcel/hdl-mcp-marketplace`, or `claude plugin install uhdm@hdl-mcp` once the marketplace is added.
