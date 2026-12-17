# Contributor notes

- Leave `version` out of the Claude marketplace entries and out of
  `plugins/ship-issue/.claude-plugin/plugin.json`. Without one, Claude Code
  versions each plugin by its commit SHA, so `/plugin update` picks up every merge
  to `main`; a fixed version would hold installs at it until someone bumped it.
  The Codex and Antigravity `version` fields need no bump either:
  `update-skills.sh` upgrades the Codex snapshot and reinstalls the Antigravity
  plugins whatever their version says.
- Skill text quotes its scripts' flags, exit codes and output lines (`refused
  <reason>`, `opened <url>`, `conflict branch=...`). When a script's interface
  changes, change every SKILL.md and sibling `.md` that quotes it in the same
  commit, because the agent acts on the quoted text, not the script.
- Bundled scripts run with someone else's repository as the working directory,
  since a skill is installed once per machine. Resolve bundled files from the
  script's own directory, never from the cwd.
- `plugins/ship-issue-omp` is no longer in use. A change to `ship-issue` needs no
  matching change there.
- The repository root is also the Antigravity bundle plugin, so `agy plugin
  validate --strict` rejects a root `AGENTS.md` (Antigravity loads rules only
  from `rules/`). Keep contributor notes in this file.
- Before pushing, run the checks the README's Checks section lists; CI runs the
  same three.
