# Prompt Walkthrough: MCP Server for SOLIDWORKS Assembly Tree & Parameter Inspection

## Example User Prompt
> "Use `mcp-solidworks-cad-inspector` to validate baseline parameters in dry-run mode, inspect
> the margins, and summarize whether the design gate passes."

## Agent Execution Flow
1. Agent triggers `mcp-solidworks-cad-inspector` based on `SKILL.md` description match.
2. Agent executes:
   ```bash
   python .agents/skills/mcp-solidworks-cad-inspector/scripts/solidworks_mcp_server.py --input .agents/skills/mcp-solidworks-cad-inspector/examples/sample-input.json --dry-run --output ./out
   ```
3. Agent parses the JSON output (`examples/sample-output.json` schema) and
   presents key engineering metrics, safety margins, and any flagged violations.
