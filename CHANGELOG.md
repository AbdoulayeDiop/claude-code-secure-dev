# Changelog

## v1.2.0 (2026-12-15)

- User baseline: `sandbox.autoAllowBashIfSandboxed` turned on. In auto mode, Bash commands that read outside the project no longer prompt. The sandbox still blocks the reads.
- README: new section "Tell Claude about the configuration", with a `CLAUDE.md` note for each settings file.
- Check that it works: an `ls ..` test, and the `.env.example` check with `cat`.

## v1.1.0 (2026-12-14)

- README: an overview diagram, each settings file shown in its section, and a description of each file in Contents.
- Real or critical secrets: a new option to keep them outside the project, with the workflow, next to the existing project rules.
- "To decide per team" becomes "To decide". Team and sharing guidance removed.
- `project-team-actions.example.json` renamed to `project-external-actions.example.json`. No setting changed.
- Known limits: prompt injection, including instructions saved to memory or project files.
- AI disclosure.

## v1.0.0 (2026-12-09)

First version, tested with Claude Code v2.1.337.

- User baseline: read/write block outside the working directories, home-folder credentials denied in both layers, sandbox required, bypass mode disabled, `ask` rules on destructive `rm` and git commands.
- Project rules for real or critical secrets.
- Project rules for read-only data.
- Example of team rules on actions on external systems.
