# NAG Configuration

Repository-specific configuration for NAG skills. `$configure-nag` initializes
this file and resolves its placeholders.

Angle-bracket values are placeholders, not executable commands. A skill that
depends on an unresolved placeholder is unconfigured until
`$configure-nag` resolves it. Setting `Enabled: no` requires a rationale.

## Repository Structure

- Design documentation: `docs/design/`
- Temporary artifacts: `tmp/`
- Review standards: `<review standards path, or absent>`
- Architecture decision record: `<ADR path, or absent>`

## Skill Configurations

### `$run-tests`
- Enabled: yes

| Tier | Command | Configured |
| --- | --- | --- |
| `fast` | `<repository fast-test command>` | no |
| `slow` | `<repository slow-test command>` | no |
| `very_slow` | `<repository very-slow-test command>` | no |

#### Test conventions

- Framework: `<test framework>`
- Integration-test infrastructure and allowed mocks: prefer real infrastructure;
- Exceptions: none

### `$test-dashboard`

- Enabled: `<yes | no | inapplicable | unavailable>`
- Rationale: `<required unless yes>`
- Output: `tmp/test-dashboard.html`
- Data output: `tmp/test-dashboard-data.json`
- Additional configuration: Python + pytest only; requires `pytest`,
  `coverage` or `pytest-cov`, and `radon` in the detected project environment.

### `$dead-code-cleanup`
- Enabled: `<yes | no | inapplicable | unavailable>`
- Rationale: `<required unless yes>`

### `$peer-review`
- Enabled: yes
- Standards Document Location: `<review standards path, or N/A>`
- Additional Instructions:
    - When no review standards path is configured, use the review standards
    embedded in the skill. Write only to the selected feature's matching
    `review-vN.md`.

### `$configure-nag`
- Enabled: yes
- Guidance:
    - Resolve all placeholders and explicitly record which language-dependent skills are applicable, disabled, inapplicable, or unavailable for the target repository.
