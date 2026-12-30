# Ansys DPF Goodman/Soderberg High-Cycle Fatigue Life Postprocessor

An Open Agent Skills (`agentskills.io`) compliant engineering automation skill for
**ANSYS CAE** workflows, compatible with **Google Antigravity**, **Claude Code**,
and **OpenAI Codex**.

## Problem Statement
Converting raw von Mises / principal stress tensors from FEA into Goodman mean-stress fatigue safety factors requires standardized postprocessing.

## Engineering Context
Applies signed von Mises alternating/mean decomposition, Marin endurance modifiers, and Miner's cumulative damage rule.

Key integrated APIs and concepts:
- `ansys.dpf.core`
- `stress_invariants`

## Architecture

```mermaid
flowchart LR
    U[Engineer / Coding Agent] -->|Prompt triggers SKILL.md| S[".agents/skills/ansys-dpf-fatigue-life-postprocessor/SKILL.md"]
    S -->|CLI + JSON/Args| P["scripts/compute_fatigue_safety.py"]
    P -->|--dry-run| M["Deterministic Python Physics / Mock Kernel"]
    P -->|live mode| E["Vendor API (ansys.dpf.core, stress_invariants)"]
    M --> O["Structured Artifacts (fatigue_safety.json)"]
    E --> O
    O --> T["pytest CI Verification"]
```

## Quick Install

### Google Antigravity
Copy `.agents/skills/ansys-dpf-fatigue-life-postprocessor` into your project `.agents/skills/` or global
`~/.gemini/antigravity/skills/` directory:
```bash
cp -r .agents/skills/ansys-dpf-fatigue-life-postprocessor ~/.gemini/antigravity/skills/ansys-dpf-fatigue-life-postprocessor
```

### Claude Code
Copy the skill folder into your repository's `.claude/skills/` or user
`~/.claude/skills/` directory:
```bash
mkdir -p .claude/skills && cp -r .agents/skills/ansys-dpf-fatigue-life-postprocessor .claude/skills/ansys-dpf-fatigue-life-postprocessor
```

### OpenAI Codex
Codex natively discovers `.agents/skills/<skill-name>/SKILL.md` at the repository
root or under `$CODEX_HOME/skills/`:
```bash
mkdir -p ~/.codex/skills && cp -r .agents/skills/ansys-dpf-fatigue-life-postprocessor ~/.codex/skills/ansys-dpf-fatigue-life-postprocessor
```

## Usage Example

```bash
python .agents/skills/ansys-dpf-fatigue-life-postprocessor/scripts/compute_fatigue_safety.py --input .agents/skills/ansys-dpf-fatigue-life-postprocessor/examples/sample-input.json --dry-run --output ./out
```

Run the license-free CI test suite:
```bash
pytest -v
```

## Repository Structure
- `.agents/skills/ansys-dpf-fatigue-life-postprocessor/SKILL.md` — Open Agent Skills specification and safety boundaries
- `.agents/skills/ansys-dpf-fatigue-life-postprocessor/scripts/compute_fatigue_safety.py` — Parameterized Python CLI with `--dry-run`
- `.agents/skills/ansys-dpf-fatigue-life-postprocessor/references/api-cheatsheet.md` — API & parameter reference table
- `.agents/skills/ansys-dpf-fatigue-life-postprocessor/examples/` — Sample inputs, outputs, and prompt walkthrough
- `tests/` — `pytest` unit test suite running without proprietary licenses
- `.github/workflows/ci.yml` — Automated linting, `SKILL.md` schema check, and `pytest` CI

## License
MIT License — see [LICENSE](LICENSE).
