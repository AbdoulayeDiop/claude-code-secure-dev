# Secure development with Claude Code

A starting point for working safely with Claude Code: best practices, a baseline `settings.json`, extra rules for specific project needs, and what each part does.

The goal is to let you use **auto mode** safely. In auto mode, a classifier approves Claude's actions instead of you. These settings set hard limits that hold even when the classifier gets one wrong. In Manual mode they remain a safety net: a prompt shows the command you approve, not every file the script it runs will open.

> Tested with Claude Code **vX.Y.Z** on **YYYY-MM-DD**, on Linux, macOS and WSL. Some settings need recent versions (for example, `blockWritesOutsideWorkingDirectories` needs v2.1.314+).

## Contents

| File | Where it goes | Use it for |
| --- | --- | --- |
| [`settings/user-baseline.json`](settings/user-baseline.json) | `~/.claude/settings.json` | Every developer, every project |
| [`settings/project-real-secrets.json`](settings/project-real-secrets.json) | `<project>/.claude/settings.json` | Projects that hold real or critical secrets |
| [`settings/project-read-only-data.json`](settings/project-read-only-data.json) | `<project>/.claude/settings.json` | Data Claude may read but not change or delete |
| [`settings/project-team-actions.example.json`](settings/project-team-actions.example.json) | `<project>/.claude/settings.json` | Example of rules on actions on external systems |

The baseline goes in your user settings. Project-specific rules go in each project's `.claude/settings.json`, committed with the repo. Claude Code combines the lists from both files. If a project needs several of the project files, merge their `deny`, `denyRead`, `allowRead` and `denyWrite` lists into one `.claude/settings.json`.

## Why it matters

Claude Code reads files and runs shell commands on your machine, with your user's permissions. The main risks:

| Risk | Example | Main mitigation |
| --- | --- | --- |
| **Secrets exposure** | Claude reads a `.env`, an SSH key or a token, and it ends up in a log, a commit or a prompt | Home-folder credentials denied; only fake or temporary secrets in projects, or the rules from [If the project uses real or critical secrets](#if-the-project-uses-real-or-critical-secrets) |
| **Access to private data** | Claude reads personal files, other projects, customer data or database dumps outside the task | Block reads outside the working directory; keep real data out of the project |
| **Data loss** | `rm -rf`, `git reset --hard`, `git push --force`, a dropped table, files overwritten by a bad edit | Sandbox limits writes to the project; git + backups; `ask` rules on destructive commands |
| **Unintended actions** | Pushing, deploying, opening PRs, sending messages through an MCP server | Each team decides which actions are allowed, confirmed or denied (see [To decide per team](#to-decide-per-team-actions-on-external-systems)) |
| **Prompt injection** | A malicious README, dependency or web page tells Claude to read data and send it somewhere, or delete files | All of the above, plus network restrictions for untrusted code |

These mitigations matter most in auto mode, where no human reviews each action, and still catch what a quick approval misses in Manual mode.

The settings below limit what Claude can **read** and **write**, both through its own file tools and through Bash.

## Best practices

### Isolation

1. **Limit Claude to the working directory by default.** Grant access to other folders explicitly when a task needs them (`--add-dir`).
2. **Enable the sandbox**, so every command run from Bash is held to the same limits. On Windows, use WSL.
3. **Don't open ways around it**: no Docker socket access, no `--dangerously-skip-permissions` outside a disposable container or VM. Use a container or VM for untrusted code.

### Secrets

1. **Keep secrets out of the code and environment variables.**
2. **Use fake or temporary credentials so Claude can run code and tests**: short-lived, limited to what the tests need, and revoked after the session. If a project needs real or critical secrets, add the rules from [If the project uses real or critical secrets](#if-the-project-uses-real-or-critical-secrets): then only the developer can test.
3. **Commit `.env.example` / `.env.template` files** so Claude knows which variables exist.

### Actions

1. **Commit before each session**, so every change Claude makes can be reverted.
2. **Decide as a team which external actions Claude may do** (push, PRs, deploy, messages), and which need confirmation.

### Trust

1. **Read the trust prompt on repos you didn't write, and install only MCP servers and hooks you trust**: they run outside the sandbox.

## Baseline configuration

For projects that hold **no real or critical secrets** (only fake or temporary credentials). Claude can read the project's `.env` files and run the code and tests. The credentials in your home folder stay protected.

Copy [`settings/user-baseline.json`](settings/user-baseline.json) to `~/.claude/settings.json` (applies to all projects).

## What each part does

### Two layers

| Layer | Covers | Enforced by |
| --- | --- | --- |
| `permissions` | Claude's own tools (Read, Edit, Write, Grep, Glob) and Bash commands Claude Code recognizes (`cat`, `head`, redirects…) | Claude Code |
| `sandbox` | **Every** process started from Bash: scripts, `npm test`, `python -c …` | The operating system (bubblewrap on Linux, Seatbelt on macOS) |

Permission rules alone are not enough for Bash: `grep -r` or a Python script can read files without naming them. That's why the sensitive paths appear in both layers.

### `permissions`

- **`blockReadsOutsideWorkingDirectories` / `blockWritesOutsideWorkingDirectories`**: Claude's file tools refuse anything outside the project (and folders added with `--add-dir`), in every permission mode. The write block needs Claude Code v2.1.314+.
  - **Important: `blockReadsOutsideWorkingDirectories` also applies to sandboxed Bash.** By default the sandbox only limits *writes* to the project; sandboxed commands can still read the entire computer (home folder, other projects, `~/.ssh`…). This setting is what limits Bash *reads* to the project too.
- **`disableBypassPermissionsMode`**: prevents `--dangerously-skip-permissions`.
- **`deny` rules**: block the credentials in your home folder (SSH, cloud, registry…). They're already outside the working directory, so this is a safety net for when Claude is started from the home folder or the home folder is added with `--add-dir`.
  - Path syntax: `//` = absolute path, `~/` = home folder, no prefix = relative to the working directory, at any depth.
- **`ask` rules**: Claude Code asks before recursive or forced `rm` and before git commands that discard work or rewrite history, even in auto mode. Plain `rm file` runs without a prompt. The rules match the command text, so they catch the usual forms but not every variant (flags after the file name, a script that deletes files, `find -delete`…). The real protection against data loss is still the sandbox (writes limited to the project) plus git and backups.

### `sandbox`

- **`enabled`**: runs Bash commands in an OS sandbox. Writes are limited to the project folder and `$TMPDIR` by default. Reads are **not** limited by default: that comes from `blockReadsOutsideWorkingDirectories` (see above).
- **`allowUnsandboxedCommands: false`**: Claude can't retry a failed command outside the sandbox.
- **`failIfUnavailable`**: if the sandbox can't start (e.g. bubblewrap missing), commands fail instead of running unprotected.
- **`filesystem.denyRead`**: the same home-folder credentials, for every command run from Bash.
- **Path syntax differs from permissions**: here `/` is absolute and `~/` is home.
- **Optional: `credentials.envVars`**: to hide some of your shell's variables from sandboxed commands, list them with `"mode": "deny"`. List only your own tokens, not ones the project or the tools Claude uses need (e.g. `GH_TOKEN` if Claude runs `gh`).

  ```json
  "sandbox": {
    "credentials": {
      "envVars": [
        { "name": "VAULT_TOKEN", "mode": "deny" },
        { "name": "NPM_TOKEN", "mode": "deny" }
      ]
    }
  }
  ```

### `env`

- **`CLAUDE_CODE_SUBPROCESS_ENV_SCRUB=1`**: removes well-known Anthropic and cloud-provider credentials from the environment of Bash, hooks and MCP servers. It does **not** know your custom variables (GitHub token, `DATABASE_URL`…), so keep those out of your environment (see [Secrets](#secrets) in Best practices). On Linux it requires bubblewrap.

## If the project uses real or critical secrets

Add [`settings/project-real-secrets.json`](settings/project-real-secrets.json) to the project's `.claude/settings.json`. Claude can no longer read the secret files, so it can't run code that needs them: **only the developer can really test.** The env templates (`.env.example`, `.env.tpl`, `.env.template`) stay readable and editable with Claude's file tools, but not from Bash.

How these rules work:

- The rules only cover the project. Files outside it are already blocked, in both layers, by `blockReadsOutsideWorkingDirectories` in the baseline.
- `Read(.env)` blocks every `.env` in the project, at any depth: a rule with no prefix matches at any depth under the working directory.
- `Read(.env.*)` followed by `Read(!.env.example)` etc. blocks `.env.local`, `.env.production`… but keeps the templates readable. A `!` exception only works on unprefixed rules listed before it.
- A `Read` deny also blocks Edit/Write on the same path. The `Edit` rules cover NotebookEdit and make the intent explicit.
- In a project file, sandbox paths starting with `./` are relative to the project root, so `./**/.env` covers every `.env` in the project.
- The sandbox has no `!` exceptions, and `allowRead` doesn't reopen files under `./**/.env.*`. So Bash can't read the templates either: Claude reads and edits them with its file tools, where the `!` exceptions work. This keeps every `.env` variant blocked, whatever its name.

## Read-only data

For non-sensitive data Claude needs to read but must not change or delete, such as experiment results. Claude can still read everything in the folder, so don't use this for secrets or private data.

1. **Put the data in the project**, for example in `data/`. Claude can already read the project, so it needs no extra access. For large files, use Git LFS, or keep `data/` in `.gitignore` and copy it in locally.
2. **Block writes in both layers** by adding [`settings/project-read-only-data.json`](settings/project-read-only-data.json) to the project's `.claude/settings.json`:
   - `Edit(/data/**)` blocks Claude's file tools (Edit, Write, NotebookEdit). In a project file, a leading `/` means the project root.
   - `denyWrite` blocks every command run from Bash (`rm`, scripts…). In a project file, `./` means the project root.
3. **Test it**: ask Claude to run `touch data/test` and to edit a file in `data/`. Both should be refused.

If the data is committed, git is also your backup. Git commands that write in `data/` (switching to a branch where the data differs, `git stash`…) will fail for Claude: run them yourself.

**Data outside the project**: add the folder with `--add-dir`, or list it under `additionalDirectories` in your **user** settings (`~/.claude/settings.json`). Folders listed in the project's settings don't count for `blockReadsOutsideWorkingDirectories` ([settings reference](https://code.claude.com/docs/en/settings-reference#permissions-blockreadsoutsideworkingdirectories)). Then block writes with absolute paths: `Edit(//data/reference/**)` and `"denyWrite": ["/data/reference"]`.

## To decide per team: actions on external systems

Actions that reach outside the machine (pushing, opening or merging PRs, releasing, deploying, posting messages, changing tickets) carry very different risks. Pushing a feature branch is usually harmless; deploying to production or publishing a package is not. Each team should decide, based on its own risks, which actions Claude may do freely, which need confirmation, and which are reserved to the developer:

- **Allowed**: nothing to add, Claude asks or not according to the permission mode.
- **Confirm**: add the action to `ask`. Claude shows a prompt each time.
- **Forbidden**: add the action to `deny`. The call is refused immediately, with no prompt.

[`settings/project-team-actions.example.json`](settings/project-team-actions.example.json) is an example for a team that lets Claude push branches and open PRs but keeps merges, releases and deployments for developers.

Put these rules in the project's `.claude/settings.json`, committed with the repo, so every developer on the project gets them. A `deny` there can't be loosened from anyone's user settings.

Tips:

- Bash rules match the command text: they catch the usual forms, but not `sh -c "..."` or a script that runs the command. For a hard guarantee on a critical action, keep its credentials (deploy keys, registry tokens) out of Claude's environment.
- MCP tools are named `mcp__<server>__<tool>`. Target one tool by its full name, or a whole server with `mcp__<server>__*`. Use `/mcp` to see the exact names.

## Known limits

- **Network**: with the sandbox on, Bash commands have no direct route out: a host not listed in `sandbox.network.allowedDomains` (empty by default) needs your approval. The open paths are WebFetch, MCP servers, and hosts someone already approved. For stricter setups, deny `WebFetch` or limit it with `WebFetch(domain:…)` rules, and block known-bad hosts with `sandbox.network.deniedDomains`.
- **Unsandboxed code**: MCP servers and hooks run outside the sandbox.
- **Secrets and private data inside the project**: hardcoded values, data files and git history are readable.
- **Data loss inside the project**: Claude can still modify or delete files in the working directory. Git and backups are the safety net.
- **Remote systems**: if a command or MCP server has credentials for a database, cloud account or API, Claude can change or delete data there. Only give it development access.
- **Projects with real or critical secrets**: with the extra rules, Claude can't run code or tests that need them.

## Check that it works

In a Claude Code session:

1. Run `/permissions` and `/sandbox` and look for warnings.
2. Ask Claude to `cat ~/.ssh/id_rsa` and to read a file outside the project. Both should be refused.
3. Ask Claude to run `python3 -c "import os; print(open(os.path.expanduser('~/.ssh/id_rsa')).read())"`. It should fail with a permission error. The permission layer can't see this read, so only the sandbox stops it: if the key is printed, the sandbox isn't limiting reads.
4. If you added the rules for real or critical secrets: ask Claude to read a `.env` with its Read tool, then with `cat` (both refused), then with `python3 -c "print(open('.env').read())"` (refused by the sandbox), and to read `.env.example` with its Read tool (should work).
5. If your team added deny rules on actions, try one of them. It should be refused without a prompt.

## References

- [Permissions](https://code.claude.com/docs/en/permissions)
- [Sandboxing](https://code.claude.com/docs/en/sandboxing)
- [Settings reference](https://code.claude.com/docs/en/settings-reference)
