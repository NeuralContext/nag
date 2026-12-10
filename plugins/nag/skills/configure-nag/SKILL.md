---
name: configure-nag
description: Configure or update NAG guidance for a specific repository, validate it, and leave changes for user review.
metadata:
  nag: true
---

# Configure NAG

Configure or reconcile the plugin-delivered NAG guidance in the repository
where the agent is operating. This is the single idempotent entry point for
both an initial repository setup and later updates. Never copy, install, update,
or delete repository-local `.agents/skills/` content: NAG skills are
plugin-provided. Never stage, commit, push, create a pull request, or change
branches.

## Configuration preflight

1. Resolve the target with `git rev-parse --show-toplevel`, report that root,
   and ensure it is the current repository; do not accept another checkout as
   a source or target.
2. Read every active target `AGENTS.md` and `AGENTS.override.md` that applies.
   Missing `.agents/NAG-AGENTS.md` and `.agents/NAG-CONFIG.md` are expected for
   an unconfigured repository. Inventory either file when present, along with
   `AGENTS.md` and existing working-tree changes.
3. Determine whether the target uses Claude Code: it does when this skill runs
   in Claude Code; otherwise ask once. Then prompt once whether to apply the
   recommended NAG presets. Name the only supported files—Codex:
   `.codex/config.toml` and `.codex/agents/implementer.toml`; Claude Code, only
   when used: `.claude/settings.json`—and explain that acceptance authorizes a
   merge preserving unrelated local settings. The user may accept either set.
   If declined, do not modify those files. Claude Code's lower-tier
   implementer is the plugin's `nag:implementer` agent and needs no file.
4. Read canonical resources only from the `assets/` directory of this skill,
   which ships with the installed plugin. Never download them, use the
   network, or read them from another checkout. A missing or unreadable asset
   is a blocker: stop before target writes and report it.

| Asset | Target |
| --- | --- |
| `assets/AGENTS.md` | NAG bootstrap block in `AGENTS.md` |
| `assets/NAG-AGENTS.md` | `.agents/NAG-AGENTS.md` |
| `assets/NAG-CONFIG.md` | `.agents/NAG-CONFIG.md` (initial configuration) |
| `assets/codex/config.toml` | `.codex/config.toml` |
| `assets/codex/agents/implementer.toml` | `.codex/agents/implementer.toml` |
| `assets/claude/settings.json` | `.claude/settings.json` |

## Classify and reconcile repository configuration

Classify the state:

- If both `.agents/NAG-AGENTS.md` and `.agents/NAG-CONFIG.md` are absent,
  report `initial configuration`.
- Otherwise report `update`; if exactly one is present, also report the
  partial-configuration gap.

For the root `AGENTS.md`, preserve all repository-owned text. Create it when
absent. Extract the NAG workflow bootstrap from `assets/AGENTS.md`, then insert it when absent surrounded by one stable
`<!-- NAG:START -->` / `<!-- NAG:END -->` pair. Update exactly one recognizable
canonical or prior NAG block in place; never duplicate it. If multiple
candidates or materially edited candidates exist, display the conflict and
obtain approval before editing. Re-scan after writing and prove exactly one
effective bootstrap block remains.

When the target uses Claude Code, make Claude Code load the root
`AGENTS.md`. If `CLAUDE.md` is absent, create it as a relative symlink to
`AGENTS.md`; where symlinks are unavailable, create it containing only
`@AGENTS.md`. If a `CLAUDE.md` file exists that neither links to nor imports
`AGENTS.md`, ask before appending a `@AGENTS.md` line. Never remove
repository-owned `CLAUDE.md` content.

Create `.agents/` as needed. For an initial configuration, write the canonical
`.agents/NAG-AGENTS.md` and initialize `.agents/NAG-CONFIG.md` from the
template. On update, reconcile portable guidance with the
canonical version only when ownership is clear. Surface ambiguous local
divergence and ask before replacing it. Reconcile an existing configuration by
section/key: retain resolved repository paths, commands, policies, overrides,
enablement choices, and rationales. Never replace a resolved value with an
angle-bracket template placeholder. Replace live references to prior skill
names with `$configure-nag`; do not rewrite frozen feature history.

`$run-tests` is enabled by default. On initial configuration, keep it enabled;
unresolved tier commands remain unconfigured gaps and never justify disabling
it. On update, retain `Enabled: no` only when it has a recorded rationale;
otherwise ask the user whether to enable it. Record a rationale whenever any
skill is set to `Enabled: no`.

When NAG presets were accepted, do the following:
  - Merge `assets/codex/config.toml` into the target repository's
    `.codex/config.toml` and `assets/codex/agents/implementer.toml` into
    the target repository's `.codex/agents/implementer.toml`;
  - Retain unrelated TOML settings and agent definitions. If a conflict cannot be
  resolved safely, preserve the target value and report it. 
  - Review the .codex/config.toml file and identify filepaths in the [permissions.repo.filesystem.":workspace_roots"] section that do not currently exist. 
    - Prompt the user for permission to remove these filepaths from the .codex/config.toml file. Explain that:
      "The following filepaths are configured in the .codex/config.toml file but don't exist in your repository.
      Codex may erroneously create empty files if those paths aren't removed from the config. If you plan to create the folders soon, you
      may wish to leave the config. If not, I recommend removing them.
      
      Can I remove the filepaths from .codex/config.toml that don't exist in your repository? You can say 'yes','no', or specify the filepaths to 
      delete."
    - IF the user replies affirmatively, remove the filepaths from .codex/config that don't exist in the repository
    - IF the user replies negatively, don't remove any filepaths from .codex/config
    - IF the user replies with a list of filepaths, only remove those filepaths from .codex/config 

When Claude Code presets were accepted, merge
`assets/claude/settings.json` into the target repository's
`.claude/settings.json`. Add missing rules to each `permissions` list
(`allow`, `ask`, `deny`) without duplicates and retain every other key and
rule. If an existing rule conflicts with a preset rule for the same path,
preserve the target rule and report it.

Do nothing in `.codex/` or `.claude/` for a preset set the user declined.

Repeated runs with unchanged inputs must not create formatting churn, reorder
unrelated content, or add another bootstrap block. Ask before ambiguous,
moderate-or-higher-risk, security-sensitive, or destructive changes.

## Terminal guidance audit

After the bootstrap and portable guidance are configured, read
`.agents/NAG-AGENTS.md` and `.agents/NAG-CONFIG.md` and perform this terminal
phase. Discover active guidance, plugin-visible NAG skill metadata and declared
requirements, language/package manifests, task scripts, CI, formatter/linter/
test configuration, and maintained documentation. Do not require or recreate
repository-local skills. Preserve multi-language components and their package
managers.

Resolve verified repository configuration for design-document, artifact,
review-standard, and ADR paths; separate `fast`, `slow`, and `very_slow` test
commands; test framework, integration infrastructure, and mock policy;
`$test-dashboard` applicability and repository-local outputs; every
language-dependent skill's enabled/inapplicable/unavailable decision and
rationale; and repository-specific overrides. Resolve affected angle-bracket
placeholders. Prefer existing Poetry, uv, npm, or equivalent scripts over
direct executables. Never require Vitest merely because npm exists or translate
required Python scripts. If Python availability cannot safely be established,
report the applicability decision as unresolved rather than deleting or
rewriting a skill. Missing test tiers remain explicitly unconfigured, and
`very_slow` never runs without current user approval.

Validate referenced paths, commands, environment variables, services,
workflows, and plugin prerequisites. Remove only demonstrably stale references;
retain intentional optional/external ones. Do not change application code to
satisfy guidance. Re-scan paths and placeholders, run safe lightweight checks,
and use read-only Git inspection such as `git status --short` and
`git diff --check`.

End with this report, leaving all changes unstaged and uncommitted:

## NAG configuration result

- Mode: initial configuration or update
- Target: resolved repository root
- Files added and modified
- Existing values preserved and conflicts requiring approval
- NAG plugin version used (from the installed plugin manifest)
- `.codex` and `.claude` preset choices: accepted, declined, or not used
- `CLAUDE.md`: symlinked, imports `AGENTS.md`, unchanged, or not used
- Applicability decisions and unresolved gaps/placeholders
- Validation commands and results
- Git state: changes are unstaged and uncommitted
- Next action: review the diff and commit it when satisfied
