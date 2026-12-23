# Skill map

Shared skills stay in the agent-skills repository. Paths are listed in `docs/AGENT_HARNESS.md`. This file records which ones this project uses, and which are copied locally.

| Skill | Used how | Copied locally | Why |
|---|---|---|---|
| agent-ready-repo | From the shared repository | No | The template already came from it |
| epic | From the shared repository | No | Nothing in it is project-specific |
| two-reader-writing | From the shared repository | No | Nothing in it is project-specific |
| ux-review | From the shared repository | No | Nothing in it is project-specific |
| review checklist | `docs/MAINTAINER-REVIEW.md` | Yes | The items belong to this project. agent-skills has no shared version yet |
| prodstead-spec (specification) | `.prodstead-spec/skills/<skill>/SKILL.md`, vendored from broadvale-public/prodstead-spec v0.2.0 (MIT) | Yes | A third-party skill, not from agent-skills. Vendored at a pinned version so every repository made from this template has it. See `.prodstead-spec/README.md` |
| Every other shared skill | From the shared repository when the task matches | No | Copy one only when it needs project-specific items, and add the row here with the reason |
