---
name: mcp-solidworks-cad-inspector
description: "MCP Server for SOLIDWORKS Assembly Tree & Parameter Inspection. Use when the user asks to automate mcp server for solidworks assembly tree & parameter inspection, run cross ide agents workflows (mcp.server, win32com.client, SldWorks.Application), or generate validated engineering outputs (sw_mcp_schema.json)."
license: MIT
compatibility: "Antigravity, Claude Code, OpenAI Codex (Python 3.10+)"
metadata:
  track: cross_ide_agents
  author: hmp30072003-byte
  version: "1.0.0"
---

# MCP Server for SOLIDWORKS Assembly Tree & Parameter Inspection

## Purpose
CAD automation agents break assemblies when writing macros blind without inspecting feature names, dimensions, and mate states first.

## Engineering Context
Exposes read-only MCP resources/tools for component trees, dimension names, and custom properties with COM/mock backends.

## Step-by-Step Usage Instructions
1. **Inspect inputs and references**: Read `references/api-cheatsheet.md` and
   `examples/sample-input.json` before invoking the script.
2. **Validate in dry-run / mock mode first**: Run `solidworks_mcp_server.py` with `--dry-run`
   to verify parameter bounds, schema compliance, and expected output files without
   consuming floating CAE/MATLAB licenses.
3. **Execute live backend (when licensed tool is available)**: Omit `--dry-run` only
   after confirming an active host license and backing up target project files.
4. **Audit outputs**: Inspect generated JSON/CSV artifacts and report pass/fail margins.

## CLI Argument Specifications
Script path: `scripts/solidworks_mcp_server.py`

| Flag | Description |
| --- | --- |
| `--doc-manifest` | CLI parameter for `solidworks_mcp_server.py` |
| `--mock` | CLI parameter for `solidworks_mcp_server.py` |
| `--dry-run` | CLI parameter for `solidworks_mcp_server.py` |
| `--self-test` | CLI parameter for `solidworks_mcp_server.py` |

Example invocation:
```bash
python .agents/skills/mcp-solidworks-cad-inspector/scripts/solidworks_mcp_server.py --input .agents/skills/mcp-solidworks-cad-inspector/examples/sample-input.json --dry-run --output ./out
```

## Expected Outputs
- `sw_mcp_schema.json`

## Safety Boundaries
- Always start with `--dry-run` when validating untrusted inputs or running in CI.
- Never overwrite source CAD/FEA/Simulink model files in place; write artifacts to a
  dedicated `--output` directory.
- Reject non-physical parameters (negative loads, zero denominators, inverted
  temperature bounds) before invoking external engine APIs.
- Never embed proprietary license keys, server hostnames, or credentials in outputs.
