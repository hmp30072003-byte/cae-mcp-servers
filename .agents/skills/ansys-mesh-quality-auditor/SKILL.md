---
name: ansys-mesh-quality-auditor
description: "ANSYS Mechanical / Fluent Mesh Quality Gate & Skewness Auditor. Use when the user asks to automate ansys mechanical / fluent mesh quality gate & skewness auditor, run ansys cae workflows (ansys.meshing.prime, ansys.dpf.core, pyaedt), or generate validated engineering outputs (mesh_quality_gate.json)."
license: MIT
compatibility: "Antigravity, Claude Code, OpenAI Codex (Python 3.10+)"
metadata:
  track: ansys_cae
  author: hmp30072003-byte
  version: "1.0.0"
---

# ANSYS Mechanical / Fluent Mesh Quality Gate & Skewness Auditor

## Purpose
Launching multi-hour FEA/CFD solves on meshes with high skewness or inverted Jacobian elements wastes HPC queue time.

## Engineering Context
Evaluates element orthogonal quality, skewness, aspect ratio, and Jacobian ratio distributions against solver-specific pass/fail thresholds.

## Step-by-Step Usage Instructions
1. **Inspect inputs and references**: Read `references/api-cheatsheet.md` and
   `examples/sample-input.json` before invoking the script.
2. **Validate in dry-run / mock mode first**: Run `audit_mesh_quality.py` with `--dry-run`
   to verify parameter bounds, schema compliance, and expected output files without
   consuming floating CAE/MATLAB licenses.
3. **Execute live backend (when licensed tool is available)**: Omit `--dry-run` only
   after confirming an active host license and backing up target project files.
4. **Audit outputs**: Inspect generated JSON/CSV artifacts and report pass/fail margins.

## CLI Argument Specifications
Script path: `scripts/audit_mesh_quality.py`

| Flag | Description |
| --- | --- |
| `--mesh-stats` | CLI parameter for `audit_mesh_quality.py` |
| `--solver` | CLI parameter for `audit_mesh_quality.py` |
| `--dry-run` | CLI parameter for `audit_mesh_quality.py` |
| `--output` | CLI parameter for `audit_mesh_quality.py` |

Example invocation:
```bash
python .agents/skills/ansys-mesh-quality-auditor/scripts/audit_mesh_quality.py --input .agents/skills/ansys-mesh-quality-auditor/examples/sample-input.json --dry-run --output ./out
```

## Expected Outputs
- `mesh_quality_gate.json`

## Safety Boundaries
- Always start with `--dry-run` when validating untrusted inputs or running in CI.
- Never overwrite source CAD/FEA/Simulink model files in place; write artifacts to a
  dedicated `--output` directory.
- Reject non-physical parameters (negative loads, zero denominators, inverted
  temperature bounds) before invoking external engine APIs.
- Never embed proprietary license keys, server hostnames, or credentials in outputs.
