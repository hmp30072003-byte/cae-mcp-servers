# Prompt Walkthrough: ANSYS Mechanical / Fluent Mesh Quality Gate & Skewness Auditor

## Example User Prompt
> "Use `ansys-mesh-quality-auditor` to validate baseline parameters in dry-run mode, inspect
> the margins, and summarize whether the design gate passes."

## Agent Execution Flow
1. Agent triggers `ansys-mesh-quality-auditor` based on `SKILL.md` description match.
2. Agent executes:
   ```bash
   python .agents/skills/ansys-mesh-quality-auditor/scripts/audit_mesh_quality.py --input .agents/skills/ansys-mesh-quality-auditor/examples/sample-input.json --dry-run --output ./out
   ```
3. Agent parses the JSON output (`examples/sample-output.json` schema) and
   presents key engineering metrics, safety margins, and any flagged violations.
