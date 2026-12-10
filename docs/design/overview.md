# NAG Design Overview

NAG (Neural Context Agent Gating) provides a reusable, agent-based software
development workflow that keeps developers in control of scope and important
decisions. Its goal is to produce correct, maintainable, self-documenting code
through explicit specifications, delegated implementation, deterministic
validation, and independent review.

## Important Design Principles:
1. Code is the primary source of documentation.
2. Deterministic checks and metrics provide guardrails for all agent-based development.
3. Orchestrate iterative development between higher-tier architect/orchestrator models and lower-tier implementation models with deterministic gates between iterations.
4. Use high-level visualizations for developer review.

## Reusability

NAG separates plugin-supplied portable workflow guidance from repository-owned
configuration. Shared defaults and safety invariants remain consistent across
projects, while each repository supplies its own commands, paths,
infrastructure policies, and skill applicability. `$configure-nag` is the
repository configuration and reconciliation entry point; it initializes
canonical guidance and configuration from assets bundled with the installed
plugin. Versioned specifications and reviews make iteration traceable, and
concise visualizations help developers understand the resulting code and test
evidence without making generated artifacts authoritative.
- README.md and $configure-nag help configure NAG for a repository
- $create-spec and $architect-and-orchestrate help you design, implement, test, and review.

## Agent platforms

NAG supports Codex and Claude Code from one plugin so that skills, scripts,
and guidance are never forked per platform. Only the thin, platform-specific
manifests differ (`.codex-plugin/` and `.claude-plugin/`, plus one marketplace
file each), because their formats are incompatible. Claude Code reads
`CLAUDE.md` rather than `AGENTS.md`, so `CLAUDE.md` is a symlink to
`AGENTS.md` and both agents follow the same bootstrap.

Each platform needs a lower-tier implementer and repository permission presets.
Claude Code plugins can ship agents, so its implementer lives in the plugin
(`nag:implementer`) and needs no per-repository file. Permissions cannot come
from a plugin, so `$configure-nag` merges `.claude/settings.json` like the
`.codex/` presets.

## Bundled assets

`$configure-nag` reads guidance, the configuration template, and presets from
its own `assets/` directory rather than downloading them. Users already trust
the plugin version they install, so a separate verified download added
release overhead without adding a trust boundary. Bundling
keeps assets in step with the skill version and removes network access from
configuration. This repository's own copies of shared guidance are symlinks to
those assets so each file exists once; files that differ for this repository,
such as `.agents/NAG-CONFIG.md` and the active presets, remain separate.

## Guidance and configuration

```mermaid
flowchart TD
    R[README.md<br/>Installation and process description]
    A[AGENTS.md<br/>Repository bootstrap and precedence]
    A --- N[.agents/NAG-AGENTS.md<br/>Portable defaults and invariants]
    A --- C[.agents/NAG-CONFIG.md<br/>Repository paths, commands, and overrides]
    C ---|Overrides shared defaults| N
```

Architecture and review guidance can be found in the [Architecture Guidelines](./architecture-guidelines.md)

## Skill orchestration

```mermaid
flowchart LR
    U[User<br/>Scope, decisions, and approval] <--> A[architect-and-orchestrate<br/>Coordinates the workflow]
    A <--> S[SIR skills<br/>Specify, validate, and review]
    A <--> I[Implementation agents<br/>Implement and fix]
    S <--> I
    A --> V[Visualization skills<br/>Explain code and test results]
    V --> U
```
