---
name: ansys-dpf-fatigue-life-postprocessor
description: "Ansys DPF Goodman/Soderberg High-Cycle Fatigue Life Postprocessor. Use when the user asks to automate ansys dpf goodman/soderberg high-cycle fatigue life postprocessor, run ansys cae workflows (ansys.dpf.core, stress_invariants), or generate validated engineering outputs (fatigue_safety.json)."
license: MIT
compatibility: "Antigravity, Claude Code, OpenAI Codex (Python 3.10+)"
metadata:
  track: ansys_cae
  author: hmp30072003-byte
  version: "1.0.0"
---

# Ansys DPF Goodman/Soderberg High-Cycle Fatigue Life Postprocessor

## Purpose
Converting raw von Mises / principal stress tensors from FEA into Goodman mean-stress fatigue safety factors requires standardized postprocessing.

## Engineering Context
Applies signed von Mises alternating/mean decomposition, Marin endurance modifiers, and Miner's cumulative damage rule.

## Step-by-Step Usage Instructions
1. **Inspect inputs and references**: Read `references/api-cheatsheet.md` and
   `examples/sample-input.json` before invoking the script.
2. **Validate in dry-run / mock mode first**: Run `compute_fatigue_safety.py` with `--dry-run`
   to verify parameter bounds, schema compliance, and expected output files without
   consuming floating CAE/MATLAB licenses.
3. **Execute live backend (when licensed tool is available)**: Omit `--dry-run` only
   after confirming an active host license and backing up target project files.
4. **Audit outputs**: Inspect generated JSON/CSV artifacts and report pass/fail margins.

## CLI Argument Specifications
Script path: `scripts/compute_fatigue_safety.py`

| Flag | Description |
| --- | --- |
| `--stress-json` | CLI parameter for `compute_fatigue_safety.py` |
| `--uts-mpa` | CLI parameter for `compute_fatigue_safety.py` |
| `--se-mpa` | CLI parameter for `compute_fatigue_safety.py` |
| `--dry-run` | CLI parameter for `compute_fatigue_safety.py` |
| `--output` | CLI parameter for `compute_fatigue_safety.py` |

Example invocation:
```bash
python .agents/skills/ansys-dpf-fatigue-life-postprocessor/scripts/compute_fatigue_safety.py --input .agents/skills/ansys-dpf-fatigue-life-postprocessor/examples/sample-input.json --dry-run --output ./out
```

## Expected Outputs
- `fatigue_safety.json`

## Safety Boundaries
- Always start with `--dry-run` when validating untrusted inputs or running in CI.
- Never overwrite source CAD/FEA/Simulink model files in place; write artifacts to a
  dedicated `--output` directory.
- Reject non-physical parameters (negative loads, zero denominators, inverted
  temperature bounds) before invoking external engine APIs.
- Never embed proprietary license keys, server hostnames, or credentials in outputs.
