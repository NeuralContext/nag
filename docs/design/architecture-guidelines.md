# Guidelines
This document outlines process and design guidelines, coding standards, and naming conventions. All peer reviews should verify these guidelines are followed.

## Design Guidelines
All new features, bug fixes, refactors, and enhancements MUST align with the design documents in the docs/design folder.

## Design and Implementation Priorities
1. Reliability
2. Accuracy
3. Performance
4. Maintainability
5. Extensibility

## Design and Implementation Guidelines:
1. Any change to plugin-delivered content (skills, scripts, agents, or manifests) MUST increment the `version` in both `plugins/nag/.codex-plugin/plugin.json` and `plugins/nag/.claude-plugin/plugin.json`, and the two versions MUST match. Installed plugins are cached by version, so an unchanged version does not reach existing users.
2. Every change to skills, scripts, agents, and assets MUST be reviewed closely for potentially malicious behavior, such as data exfiltration, credential or secret access, unexpected command execution, weakened permissions, or obfuscated code. These files run with the user's privileges in every repository that installs the plugin.
3. Any change that adds or modifies a network request in a skill, script, or agent MUST be reviewed and approved by a senior engineer.

## Project Structure
Shared content (skills, scripts, agents, guidance) exists once. Platform-specific files are limited to plugin manifests, marketplaces, and repository presets.

```text
nag/
├── AGENTS.md                 # symlink to the bootstrap asset; CLAUDE.md links here
├── README.md                 # installation and development process
├── .agents/
│   ├── NAG-AGENTS.md         # symlink to the portable defaults asset
│   ├── NAG-CONFIG.md         # this repository's NAG configuration
│   ├── plugins/              # Codex marketplace
│   └── specs/<feature-name>/ # versioned specs, reviews, change summary
├── .claude-plugin/           # Claude Code marketplace
├── .codex/, .claude/         # this repository's active agent presets
├── plugins/nag/
│   ├── .codex-plugin/        # Codex plugin manifest
│   ├── .claude-plugin/       # Claude Code plugin manifest
│   ├── agents/               # Claude Code agents (nag:implementer)
│   └── skills/<skill-name>/  # SKILL.md and scripts, shared by both platforms
│       └── configure-nag/assets/ # guidance, config template, and presets applied by $configure-nag
├── docs/design/              # high-level design documents
├── assets/                   # README images
└── tmp/                      # ignored generated artifacts
```

## Coding Style & Naming Conventions
For scripts, target Python >=3.8, with four-space indentation and PEP 8 spacing. Prefer descriptive module names (e.g., `assessment_manager.py`) and PascalCase for classes, snake_case for functions, aligning with existing modules. Maintain type hints and dataclass usage where present.

- Classes, functions, and class attributes should have concise doc strings that provide context / why / or how something should be used. These are optional for very small functions, classes, or attributes where the name is obviously sufficiently clear or where the docstring will obfuscate code, or be redundant with the name.

## Commit & Pull Request Guidelines
Favor short, imperative commit subjects (e.g., “Fix document level classifications”) with optional issue references like `#29`. Group related edits into a single commit to keep reviewable chunks. Pull requests should outline scope, list validation commands executed, and link design updates or tickets. Include screenshots or sample payloads when modifying API behavior, and ensure any new configuration keys are documented in `docs/` or package READMEs.
