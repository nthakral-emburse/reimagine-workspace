# reimagine-workspace

Coordination workspace for the enterprise-web reimagine project. It holds no
application code. See README.md for setup (mani) and the skill workflow.
Cloned repos live under `repos/` (git-ignored). If it is missing, run `mani sync`.

Project rules are in `.claude/rules/`: architecture and classic-read-only always
load, and design-principles loads when you work on TypeScript under `repos/reimagine/`.

## Claude Code setup

- Read classic code through the `classic-reader` subagent, never in the main conversation.
- Skills: `/scope`, `/refine`, `/contract`, `/propose`, `/triage` (bugs), `/pr-review`. `.claude/skills/` links to `.cursor/skills/`.
- `.cursor/` is the source of truth. Claude Code cannot load `.mdc` files, so these are
  copies that must be kept in sync by hand:
  - `.claude/rules/architecture.md` and `.claude/rules/classic-read-only.md`: identical to the `.mdc`
  - `.claude/rules/design-principles.md`: same body, `paths:` instead of `globs:`
  - `.claude/agents/classic-reader.md`: same body, `tools:` instead of `readonly:`
- `.claude/settings.json` denies edits under `repos/classic/` and runs
  `tools/hooks/deny_classic_writes.py --claude` before every edit and shell command.
