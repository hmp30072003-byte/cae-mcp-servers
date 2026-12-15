# ANSYS Mechanical / Fluent Mesh Quality Gate & Skewness Auditor

An Open Agent Skills (`agentskills.io`) compliant engineering automation skill for
**ANSYS CAE** workflows, compatible with **Google Antigravity**, **Claude Code**,
and **OpenAI Codex**.

## Problem Statement
Launching multi-hour FEA/CFD solves on meshes with high skewness or inverted Jacobian elements wastes HPC queue time.

## Engineering Context
Evaluates element orthogonal quality, skewness, aspect ratio, and Jacobian ratio distributions against solver-specific pass/fail thresholds.

Key integrated APIs and concepts:
- `ansys.meshing.prime`
- `ansys.dpf.core`
- `pyaedt`

## Architecture

```mermaid
flowchart LR
    U[Engineer / Coding Agent] -->|Prompt triggers SKILL.md| S[".agents/skills/ansys-mesh-quality-auditor/SKILL.md"]
    S -->|CLI + JSON/Args| P["scripts/audit_mesh_quality.py"]
    P -->|--dry-run| M["Deterministic Python Physics / Mock Kernel"]
    P -->|live mode| E["Vendor API (ansys.meshing.prime, ansys.dpf.core)"]
    M --> O["Structured Artifacts (mesh_quality_gate.json)"]
    E --> O
    O --> T["pytest CI Verification"]
```

## Quick Install

### Google Antigravity
Copy `.agents/skills/ansys-mesh-quality-auditor` into your project `.agents/skills/` or global
`~/.gemini/antigravity/skills/` directory:
```bash
cp -r .agents/skills/ansys-mesh-quality-auditor ~/.gemini/antigravity/skills/ansys-mesh-quality-auditor
```

### Claude Code
Copy the skill folder into your repository's `.claude/skills/` or user
`~/.claude/skills/` directory:
```bash
mkdir -p .claude/skills && cp -r .agents/skills/ansys-mesh-quality-auditor .claude/skills/ansys-mesh-quality-auditor
```

### OpenAI Codex
Codex natively discovers `.agents/skills/<skill-name>/SKILL.md` at the repository
root or under `$CODEX_HOME/skills/`:
```bash
mkdir -p ~/.codex/skills && cp -r .agents/skills/ansys-mesh-quality-auditor ~/.codex/skills/ansys-mesh-quality-auditor
```

## Usage Example

```bash
python .agents/skills/ansys-mesh-quality-auditor/scripts/audit_mesh_quality.py --input .agents/skills/ansys-mesh-quality-auditor/examples/sample-input.json --dry-run --output ./out
```

Run the license-free CI test suite:
```bash
pytest -v
```

## Repository Structure
- `.agents/skills/ansys-mesh-quality-auditor/SKILL.md` — Open Agent Skills specification and safety boundaries
- `.agents/skills/ansys-mesh-quality-auditor/scripts/audit_mesh_quality.py` — Parameterized Python CLI with `--dry-run`
- `.agents/skills/ansys-mesh-quality-auditor/references/api-cheatsheet.md` — API & parameter reference table
- `.agents/skills/ansys-mesh-quality-auditor/examples/` — Sample inputs, outputs, and prompt walkthrough
- `tests/` — `pytest` unit test suite running without proprietary licenses
- `.github/workflows/ci.yml` — Automated linting, `SKILL.md` schema check, and `pytest` CI

## License
MIT License — see [LICENSE](LICENSE).
