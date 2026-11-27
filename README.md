# EDA Workflow Skills

Agent skills and reference notes for analog and mixed-signal IC design workflows.

Each skill is a folder under `skills/` with a `SKILL.md`: YAML front matter (`name`, `description`) followed by the guidance itself. Agents that support skills can load them directly; for other agents, the files are plain Markdown and can be read as references.

## Skills

| Skill | What it covers |
|---|---|
| [spectre-simulation](skills/spectre-simulation/SKILL.md) | Configuring, running and auditing Cadence Spectre simulations: engines and presets, netlist views, parasitics and model-vs-PEX double counting, model sections, tolerances, integration methods, convergence, and a post-run checklist |

## Scope

The notes are tool-level and process-independent. They contain no foundry PDK, design-rule or model data. PDK-specific details, such as section names and model switches, have to be checked against your own kit.
