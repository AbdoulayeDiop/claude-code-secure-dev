# Changelog

## v1.0.0 (2026-12-09)

First version, tested with Claude Code v2.1.337.

- User baseline: read/write block outside the working directories, home-folder credentials denied in both layers, sandbox required, bypass mode disabled, `ask` rules on destructive `rm` and git commands.
- Project rules for real or critical secrets.
- Project rules for read-only data.
- Example of team rules on actions on external systems.
