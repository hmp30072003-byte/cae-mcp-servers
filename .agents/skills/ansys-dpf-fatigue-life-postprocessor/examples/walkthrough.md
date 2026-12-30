# Prompt Walkthrough: Ansys DPF Goodman/Soderberg High-Cycle Fatigue Life Postprocessor

## Example User Prompt
> "Use `ansys-dpf-fatigue-life-postprocessor` to validate baseline parameters in dry-run mode, inspect
> the margins, and summarize whether the design gate passes."

## Agent Execution Flow
1. Agent triggers `ansys-dpf-fatigue-life-postprocessor` based on `SKILL.md` description match.
2. Agent executes:
   ```bash
   python .agents/skills/ansys-dpf-fatigue-life-postprocessor/scripts/compute_fatigue_safety.py --input .agents/skills/ansys-dpf-fatigue-life-postprocessor/examples/sample-input.json --dry-run --output ./out
   ```
3. Agent parses the JSON output (`examples/sample-output.json` schema) and
   presents key engineering metrics, safety margins, and any flagged violations.
