# AI Edge Gallery Skill

Public hosting for Google AI Edge Gallery Agent Skills.

## GitHub Operator

The `github-operator` skill lets Google AI Edge Gallery read and update repository files through the GitHub Contents API.

Skill URL:

`https://r8bvwq54b4-droid.github.io/AI-Edge-Gallery-Skill/edge-gallery/skills/github-operator/SKILL.md`

The JavaScript implementation is hosted at:

`https://r8bvwq54b4-droid.github.io/AI-Edge-Gallery-Skill/edge-gallery/skills/github-operator/scripts/index.html`

### Guardrails

Writes are allowlisted in the skill itself: one repository, `tasks/` `notes/` `docs/` paths only, `main` and `skill/*` branches only, and `.github/` / `.git/` always denied. Every write is two-step — a dry run returns the current file SHA, and the confirmed write must present that exact SHA, so a file changed in between is refused rather than overwritten. Reads of directories return an error listing entries (use `list_dir`). The token is supplied through Edge Gallery's secret mechanism, scoped to a single repository with Contents read/write only, and is never returned in output.

Status: verified by mocked tests (24/24). Real-token on-device verification is in progress.

## Security

The GitHub token is supplied to the Edge Gallery skill through its secret mechanism and is never returned by the skill.

Use a fine-grained GitHub token with the minimum required repository Contents permissions.
