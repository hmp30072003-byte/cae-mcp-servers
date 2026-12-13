# MCP Server for SOLIDWORKS Assembly Tree & Parameter Inspection

An Open Agent Skills (`agentskills.io`) compliant engineering automation skill for
**CROSS IDE AGENTS** workflows, compatible with **Google Antigravity**, **Claude Code**,
and **OpenAI Codex**.

## Problem Statement
CAD automation agents break assemblies when writing macros blind without inspecting feature names, dimensions, and mate states first.

## Engineering Context
Exposes read-only MCP resources/tools for component trees, dimension names, and custom properties with COM/mock backends.

Key integrated APIs and concepts:
- `mcp.server`
- `win32com.client`
- `SldWorks.Application`

## Architecture

```mermaid
flowchart LR
    U[Engineer / Coding Agent] -->|Prompt triggers SKILL.md| S[".agents/skills/mcp-solidworks-cad-inspector/SKILL.md"]
    S -->|CLI + JSON/Args| P["scripts/solidworks_mcp_server.py"]
    P -->|--dry-run| M["Deterministic Python Physics / Mock Kernel"]
    P -->|live mode| E["Vendor API (mcp.server, win32com.client)"]
    M --> O["Structured Artifacts (sw_mcp_schema.json)"]
    E --> O
    O --> T["pytest CI Verification"]
```

## Quick Install

### Google Antigravity
Copy `.agents/skills/mcp-solidworks-cad-inspector` into your project `.agents/skills/` or global
`~/.gemini/antigravity/skills/` directory:
```bash
cp -r .agents/skills/mcp-solidworks-cad-inspector ~/.gemini/antigravity/skills/mcp-solidworks-cad-inspector
```

### Claude Code
Copy the skill folder into your repository's `.claude/skills/` or user
`~/.claude/skills/` directory:
```bash
mkdir -p .claude/skills && cp -r .agents/skills/mcp-solidworks-cad-inspector .claude/skills/mcp-solidworks-cad-inspector
```

### OpenAI Codex
Codex natively discovers `.agents/skills/<skill-name>/SKILL.md` at the repository
root or under `$CODEX_HOME/skills/`:
```bash
mkdir -p ~/.codex/skills && cp -r .agents/skills/mcp-solidworks-cad-inspector ~/.codex/skills/mcp-solidworks-cad-inspector
```

## Usage Example

```bash
python .agents/skills/mcp-solidworks-cad-inspector/scripts/solidworks_mcp_server.py --input .agents/skills/mcp-solidworks-cad-inspector/examples/sample-input.json --dry-run --output ./out
```

Run the license-free CI test suite:
```bash
pytest -v
```

## Repository Structure
- `.agents/skills/mcp-solidworks-cad-inspector/SKILL.md` — Open Agent Skills specification and safety boundaries
- `.agents/skills/mcp-solidworks-cad-inspector/scripts/solidworks_mcp_server.py` — Parameterized Python CLI with `--dry-run`
- `.agents/skills/mcp-solidworks-cad-inspector/references/api-cheatsheet.md` — API & parameter reference table
- `.agents/skills/mcp-solidworks-cad-inspector/examples/` — Sample inputs, outputs, and prompt walkthrough
- `tests/` — `pytest` unit test suite running without proprietary licenses
- `.github/workflows/ci.yml` — Automated linting, `SKILL.md` schema check, and `pytest` CI

## License
MIT License — see [LICENSE](LICENSE).
