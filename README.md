# Secure development with Claude Code

This repo helps you work safely with Claude Code. It contains:

- best practices,
- a baseline `settings.json`,
- extra rules for specific project needs,
- an explanation of what each part does.

The goal is to let you use **auto mode** safely. In auto mode, a classifier approves Claude's actions instead of you ([docs](https://code.claude.com/docs/en/permission-modes)). The classifier can make mistakes. It also does not know which data on your computer is sensitive or private, or which data Claude should be able to access. These settings set hard limits that still apply in both cases.

The settings also help in Manual mode. When you approve a command, you see the command. You do not see every file that the command's script will open. These settings protect those files too.

> Community guide, not affiliated with Anthropic. Written with AI assistance (see [AI disclosure](#ai-disclosure)).
>
> Tested with Claude Code **v2.1.337** on **2026-12-09**, on WSL2. Some settings need a recent version. For example, `blockWritesOutsideWorkingDirectories` needs v2.1.314 or later ([docs](https://code.claude.com/docs/en/settings-reference#permissions-blockwritesoutsideworkingdirectories)).

## Contents

| File | Description |
| --- | --- |
| [`settings/user-baseline.json`](settings/user-baseline.json) | Base settings that limit Claude's reads and writes to the working directory. |
| [`settings/project-real-secrets.json`](settings/project-real-secrets.json) | Additional settings that block access to secret files, except the `.env` templates. |
| [`settings/project-read-only-data.json`](settings/project-read-only-data.json) | Additional settings that make the `data/` folder read-only. |
| [`settings/project-external-actions.example.json`](settings/project-external-actions.example.json) | Example of additional settings that forbid merging, releasing, publishing and deploying. |

## Why it matters

Claude Code reads files and runs shell commands on your machine. It has the same permissions as your user account. These are the main risks:

| Risk | Example | Main protection |
| --- | --- | --- |
| **Secrets exposure** | Claude reads a `.env` file, an SSH key or a token. The secret then appears in a log, a commit or a prompt. | The [baseline settings](#baseline-configuration) below deny access to credentials in your home folder. Projects use only fake or temporary secrets. Real secrets stay outside the project, or are blocked with the rules from [If the project uses real or critical secrets](#if-the-project-uses-real-or-critical-secrets). |
| **Access to private data** | Claude reads personal files, other projects, customer data or database dumps that the task does not need. | Enable the sandbox and block reads outside the working directory, for Claude's tools and for Bash commands. Keep real data out of the project. |
| **Data loss** | `rm -rf`, `git reset --hard`, `git push --force`, a dropped table, or files overwritten by a bad edit. | The sandbox limits writes to the project. Use git and backups. Add `ask` rules for destructive commands. |
| **Unintended actions** | Claude pushes code, deploys, opens PRs or sends messages through an MCP server. | You decide which actions are allowed, which need confirmation and which are denied. See [To decide](#to-decide-actions-on-external-systems). |
| **Prompt injection** | A malicious README, dependency or web page tells Claude to read data and send it somewhere, or to delete files. | All of the above. For untrusted code, also restrict the network. |

These protections matter most in auto mode, because no person reviews each action. In Manual mode, they also catch problems that a quick approval can miss.

The settings below limit what Claude can **read** and **write**. They apply to Claude's own file tools and to Bash.

![Diagram. Without the settings, Claude Code can read ~/.ssh, ~/.aws and other projects, read .env, delete data/, and push, deploy or publish as the classifier decides. With the settings, permissions and the sandbox limit it to the workspace: the home folder and .env are blocked, data/ is read-only, and git push --force, deployment and publishing need confirmation.](images/overview-en.png)

## Best practices

### Isolation

1. **By default, limit Claude to the working directory.** When a task needs another folder, give access to that folder with `--add-dir` ([docs](https://code.claude.com/docs/en/permissions#working-directories)).
2. **Turn on the sandbox.** Then every command that runs from Bash has the same limits. On Windows, use WSL2. WSL1 does not work ([docs](https://code.claude.com/docs/en/sandboxing)).
3. **Do not create ways around these limits.** Do not give Claude access to the Docker socket. Do not use `--dangerously-skip-permissions`, except inside a disposable container or VM ([docs](https://code.claude.com/docs/en/permission-modes)). Run untrusted code in a container or VM.

### Secrets

1. **Use fake or temporary credentials so that Claude can run code and tests.** They should be short-lived and limited to what the tests need. Revoke them after the session. If a project needs real or critical secrets, keep them outside the project or add the rules from [If the project uses real or critical secrets](#if-the-project-uses-real-or-critical-secrets). Then only the developer can run the tests that need them.
2. **Commit `.env.example` or `.env.template` files.** Then Claude knows which variables exist.

### Actions

1. **Commit before each session.** Then you can revert every change that Claude makes.
2. **Decide which external actions Claude may do** (push, PRs, deploy, messages). Also decide which of these actions need confirmation.

### Trust

1. **Read the trust prompt on repos that you did not write. Install only MCP servers and hooks that you trust.** MCP servers and hooks run outside the sandbox ([docs](https://code.claude.com/docs/en/sandboxing#what-runs-outside-the-sandbox)).

## Baseline configuration

Use this configuration for every project. It limits Claude's reads and writes to the project, for its file tools and for Bash.

Copy [`settings/user-baseline.json`](settings/user-baseline.json) to `~/.claude/settings.json`. It then applies to all your projects.

```json
{
  "env": {
    "CLAUDE_CODE_SUBPROCESS_ENV_SCRUB": "1"
  },
  "permissions": {
    "blockReadsOutsideWorkingDirectories": true,
    "blockWritesOutsideWorkingDirectories": true,
    "disableBypassPermissionsMode": "disable",
    "deny": [
      "Read(~/.ssh/**)",
      "Read(~/.aws/**)",
      "Read(~/.gnupg/**)",
      "Read(~/.config/gcloud/**)",
      "Read(~/.kube/**)",
      "Read(~/.docker/config.json)",
      "Read(~/.netrc)",
      "Read(~/.npmrc)"
    ],
    "ask": [
      "Bash(rm -r*)",
      "Bash(rm -R*)",
      "Bash(rm -f*)",
      "Bash(rm --recursive*)",
      "Bash(rm --force*)",
      "Bash(git reset --hard *)",
      "Bash(git clean *)",
      "Bash(git push --force*)",
      "Bash(git push -f*)",
      "Bash(git push * --force*)",
      "Bash(git push * -f*)",
      "Bash(git checkout -- *)",
      "Bash(git branch -D *)"
    ]
  },
  "sandbox": {
    "enabled": true,
    "autoAllowBashIfSandboxed": true,
    "allowUnsandboxedCommands": false,
    "failIfUnavailable": true,
    "filesystem": {
      "denyRead": [
        "~/.ssh", "~/.aws", "~/.gnupg", "~/.config/gcloud",
        "~/.kube", "~/.docker/config.json", "~/.netrc", "~/.npmrc"
      ]
    }
  }
}
```

The project rules in the sections below go in the project's `.claude/settings.json`. Claude Code combines the lists from the user file and the project file ([docs](https://code.claude.com/docs/en/settings#lists-merge-instead-of-overriding)). Some projects need more than one of the project files. In that case, merge their `deny`, `denyRead` and `denyWrite` lists into one `.claude/settings.json`.

## What each part does

### Two layers

| Layer | What it covers | What enforces it |
| --- | --- | --- |
| `permissions` | Claude's own tools (Read, Edit, Write, Grep, Glob), and the Bash commands that Claude Code recognizes (`cat`, `head`, redirects…) | Claude Code |
| `sandbox` | **Every** process that starts from Bash: scripts, `npm test`, `python -c …` | The operating system (bubblewrap on Linux and WSL2, Seatbelt on macOS) |

([docs](https://code.claude.com/docs/en/sandboxing#permission-rules))

Permission rules alone are not enough for Bash. For example, `grep -r` or a Python script can read files without naming them ([docs](https://code.claude.com/docs/en/permissions#read-and-edit)). This is why the sensitive paths appear in both layers.

### `permissions`

- **`blockReadsOutsideWorkingDirectories` / `blockWritesOutsideWorkingDirectories`**: Claude's file tools refuse any path outside the project and outside folders added with `--add-dir`. This works in every permission mode. The read block needs Claude Code v2.1.257 or later, and the write block needs v2.1.314 or later ([docs](https://code.claude.com/docs/en/permissions#block-file-tool-reads-and-writes-outside-the-working-directories)).

> [!IMPORTANT]
> **`blockReadsOutsideWorkingDirectories` also applies to sandboxed Bash.** By default, the sandbox limits only *writes* to the project. Sandboxed commands can still read the whole computer: your home folder, other projects, `~/.ssh`… This setting also limits Bash *reads* to the project ([docs](https://code.claude.com/docs/en/settings-reference#sandboxed-commands-under-the-block)).

- **`disableBypassPermissionsMode`**: blocks `--dangerously-skip-permissions` ([docs](https://code.claude.com/docs/en/settings-reference#permissions-disablebypasspermissionsmode)).
- **`deny` rules**: block the credentials in your home folder (SSH, cloud, package registries…). These files are already outside the working directory. The rules are an extra protection for two cases: you start Claude from your home folder, or you add your home folder with `--add-dir`.
  - Path syntax: `//` means an absolute path. `~/` means your home folder. A path with no prefix is relative to the working directory and matches at any depth ([docs](https://code.claude.com/docs/en/permissions#how-path-patterns-match)).
- **`ask` rules**: Claude Code asks you before a recursive or forced `rm`. It also asks before git commands that discard work or rewrite history. It asks even in auto mode ([docs](https://code.claude.com/docs/en/permissions#compound-commands)).
  - Plain `rm file` does not trigger this rule. Whether it prompts then depends on your permission mode: Manual mode still asks.
  - These rules match the command text. They catch the usual forms of a command, but not every variant. For example, they miss flags placed after the file name, a script that deletes files, or `find -delete` ([docs](https://code.claude.com/docs/en/permissions#bash)).
  - The main protection against data loss is still the sandbox (it limits writes to the project), plus git and backups.

### `sandbox`

- **`enabled`**: runs Bash commands in an operating-system sandbox. By default, commands can write only to the project folder and to `$TMPDIR`. Reads are **not** limited by default. The read limit comes from `blockReadsOutsideWorkingDirectories` (see above) ([docs](https://code.claude.com/docs/en/sandboxing#filesystem-isolation)).
- **`autoAllowBashIfSandboxed`**: without it, a Bash command that names a path outside the project, such as `ls ..` or `find /`, prompts you even in auto mode, although the sandbox would block the read anyway. With it, auto mode sends these commands to the classifier instead of prompting you. The sandbox limits still apply: reads, writes and network ([docs](https://code.claude.com/docs/en/permission-modes#actions-no-mode-auto-approves)).
  - It works only in your user settings, not in a project's settings.
  - `ask` rules still prompt.
  - In Manual mode, it also approves most sandboxed commands, including edits and deletions inside the project ([docs](https://code.claude.com/docs/en/sandbox-setup#sandbox-modes)). Remove it if you want to review each command in Manual mode.
- **`allowUnsandboxedCommands: false`**: when a command fails in the sandbox, Claude cannot run it again outside the sandbox ([docs](https://code.claude.com/docs/en/settings-reference#sandbox-allowunsandboxedcommands)).
- **`failIfUnavailable`**: if the sandbox cannot start (for example, bubblewrap is missing), Claude Code exits at startup. Commands never run without protection ([docs](https://code.claude.com/docs/en/settings-reference#sandbox-failifunavailable)).
- **`filesystem.denyRead`**: blocks the same home-folder credentials for every command that runs from Bash ([docs](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem-denyread)).
- **The path syntax is different from `permissions`**: here, `/` means an absolute path and `~/` means your home folder ([docs](https://code.claude.com/docs/en/settings-reference#sandbox-path-prefixes)).
- **Optional: `credentials.envVars`**: use it to hide some of your shell variables from sandboxed commands. List each variable with `"mode": "deny"` ([docs](https://code.claude.com/docs/en/settings-reference#sandbox-credentials-envvars)). List only your own tokens. Do not list tokens that the project or Claude's tools need. For example, do not list `GH_TOKEN` if Claude runs `gh`.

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

- **`CLAUDE_CODE_SUBPROCESS_ENV_SCRUB=1`**: removes credentials from the environment of the processes Claude Code starts: Bash commands, hooks and stdio MCP servers. Claude Code itself keeps them for its own API calls ([docs](https://code.claude.com/docs/en/env-vars#what-the-subprocess-environment-scrub-removes)).
  - It recognizes a credential by its variable name or by the shape of its value. For example, it removes a `DATABASE_URL` that contains a password.
  - It keeps GitHub tokens (`GITHUB_TOKEN`, `GH_TOKEN`) and proxy settings, so `gh` keeps working.
  - It keeps a secret whose name and value do not look like a credential. So use it as one layer, together with the other rules in this guide. To hide one of your own variables from sandboxed commands, use `credentials.envVars` (see `sandbox` above).

> [!NOTE]
> Inside the project, Claude can read everything, including `.env` files, and run the code and tests. So the project must hold **no real or critical secrets**, only fake or temporary credentials. If you use real secrets, keep them outside the project or add the rules from [If the project uses real or critical secrets](#if-the-project-uses-real-or-critical-secrets).

## If the project uses real or critical secrets

You have two options. Keeping the secrets outside the project is the simplest: it needs no extra settings.

### Option 1: keep the secrets outside the project

The baseline blocks every file outside the project, for Claude's file tools and for Bash (`blockReadsOutsideWorkingDirectories`, see above). A secret stored anywhere else is out of Claude's reach.

Put the secrets outside every project. For example, use `~/.config/my-project/.env` (mode `600`), or a secret manager (1Password `op run`, Vault, Doppler, `pass`…).

To run the app yourself, load the secrets in your own terminal:

```bash
set -a; . ~/.config/my-project/.env; set +a
npm start
```

Or point the app at the file. For example, use `load_dotenv(os.environ["MY_PROJECT_ENV_FILE"])` in Python, or `env_file: ${HOME}/.config/my-project/.env` in Docker Compose.

What changes in your workflow:

- **Some tools read `.env` from the project root automatically** (dotenv defaults, Vite, Next.js, Docker Compose…). They now find nothing there. Most of them use a variable that is already set in the environment first. So loading the secrets in your terminal works. Check this for your stack.
- **Start Claude Code from a clean terminal**, not from the terminal where you loaded the secrets. Bash commands inherit your shell's variables, and `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` removes only those that look like credentials (see [`env`](#env)).

### Option 2: block the secrets in the project

Add [`settings/project-real-secrets.json`](settings/project-real-secrets.json) to the project's `.claude/settings.json`.

```json
{
  "permissions": {
    "deny": [
      "Read(.env)",
      "Read(.env.*)",
      "Read(!.env.example)",
      "Read(!.env.tpl)",
      "Read(!.env.template)",
      "Edit(.env)",
      "Edit(.env.*)",
      "Edit(!.env.example)",
      "Edit(!.env.tpl)",
      "Edit(!.env.template)",
      "Read(secrets/**)",
      "Edit(secrets/**)",
      "Read(*.pem)",
      "Read(*.key)"
    ]
  },
  "sandbox": {
    "filesystem": {
      "denyRead": [
        "./**/.env", "./**/.env.*",
        "./**/secrets",
        "./**/*.pem", "./**/*.key"
      ]
    }
  }
}
```

With these rules, Claude cannot read the secret files. So it cannot run code that needs them: **only the developer can really test.**

The env templates (`.env.example`, `.env.tpl`, `.env.template`) stay readable and editable with Claude's file tools. Bash cannot read them.

How these rules work:

- The rules cover only the project. The baseline setting `blockReadsOutsideWorkingDirectories` already blocks files outside the project, in both layers.
- `Read(.env)` blocks every `.env` file in the project, at any depth. A rule with no prefix matches at any depth under the working directory ([docs](https://code.claude.com/docs/en/permissions#how-deep-a-pattern-matches)).
- `Read(.env.*)` blocks `.env.local`, `.env.production`, and so on. The rules that follow it, such as `Read(!.env.example)`, keep the templates readable. A `!` exception works only on rules with no prefix that come before it in the list ([docs](https://code.claude.com/docs/en/permissions#read-and-edit)).
- A `Read` deny rule also blocks Edit and Write on the same path. The `Edit` rules cover NotebookEdit, and they make the intent clear ([docs](https://code.claude.com/docs/en/permissions#what-read-and-edit-rules-cover)).
- In a project file, sandbox paths that start with `./` are relative to the project root. So `./**/.env` covers every `.env` file in the project ([docs](https://code.claude.com/docs/en/settings-reference#sandbox-path-prefixes)).
- The sandbox has no `!` exceptions. Also, `allowRead` does not reopen files under `./**/.env.*` ([docs](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem-allowread), tested). So Bash cannot read the templates either. Claude reads and edits them with its file tools, where the `!` exceptions work. As a result, every `.env` variant stays blocked, whatever its name.

## Read-only data

Use this for non-sensitive data that Claude needs to read but must not change or delete, such as experiment results. Claude can still read everything in the folder. So do not use this for secrets or private data.

1. **Put the data in the project**, for example in `data/`. Claude can already read the project, so it needs no extra access. For large files, use Git LFS. Or add `data/` to `.gitignore` and copy the data in locally.
2. **Block writes in both layers.** Add [`settings/project-read-only-data.json`](settings/project-read-only-data.json) to the project's `.claude/settings.json`:

   ```json
   {
     "permissions": {
       "deny": ["Edit(/data/**)"]
     },
     "sandbox": {
       "filesystem": {
         "denyWrite": ["./data"]
       }
     }
   }
   ```

   - `Edit(/data/**)` blocks Claude's file tools (Edit, Write, NotebookEdit). In a project file, a leading `/` means the project root ([docs](https://code.claude.com/docs/en/permissions#where-a-pattern-anchors)).
   - `denyWrite` blocks every command that runs from Bash (`rm`, scripts…). In a project file, `./` means the project root ([docs](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem-denywrite)).
3. **Test it.** Ask Claude to run `touch data/test`. Then ask it to edit a file in `data/`. Claude should be refused both times.

If the data is committed, git is also your backup. Some git commands write in `data/`, for example switching to a branch where the data is different, or `git stash`. These commands will fail for Claude. Run them yourself.

**Data outside the project**: add the folder with `--add-dir`. Or list it under `additionalDirectories` in your **user** settings (`~/.claude/settings.json`). Folders listed in the project's settings do not count for `blockReadsOutsideWorkingDirectories` ([docs](https://code.claude.com/docs/en/settings-reference#permissions-blockreadsoutsideworkingdirectories)). Then block writes with absolute paths: `Edit(//data/reference/**)` and `"denyWrite": ["/data/reference"]`. `denyWrite` also blocks paths inside a folder that is otherwise writable ([docs](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem-denywrite), tested with `--add-dir`).

## To decide: actions on external systems

Some actions reach outside the machine: pushing, opening or merging PRs, releasing, deploying, posting messages, changing tickets. Their risks are very different. Pushing a feature branch is usually harmless. Deploying to production or publishing a package is not.

Decide, based on your own risks, which actions Claude may do. For each action, choose one of these options:

- **Allowed**: add nothing. Claude asks or does not ask, depending on the permission mode.
- **Confirm**: add the action to `ask`. Claude Code shows a prompt each time ([docs](https://code.claude.com/docs/en/permission-modes#actions-no-mode-auto-approves)).
- **Forbidden**: add the action to `deny`. Claude Code refuses the call at once, without a prompt.

[`settings/project-external-actions.example.json`](settings/project-external-actions.example.json) is an example. It lets Claude push branches and open PRs. Only you merge, release and deploy.

```json
{
  "permissions": {
    "deny": [
      "Bash(gh pr merge *)",
      "Bash(gh release *)",
      "Bash(npm publish *)",
      "Bash(kubectl apply *)",
      "Bash(terraform apply *)",
      "mcp__github__merge_pull_request"
    ]
  }
}
```

Put these rules in the project's `.claude/settings.json`.

Tips:

- Bash rules match the command text. They catch the usual forms of a command. They do not catch `sh -c "..."` or a script that runs the command ([docs](https://code.claude.com/docs/en/permissions#bash)). For a strong guarantee on a critical action, keep its credentials (deploy keys, registry tokens) out of Claude's environment.
- MCP tools are named `mcp__<server>__<tool>`. To target one tool, use its full name. To target a whole server, use `mcp__<server>__*` ([docs](https://code.claude.com/docs/en/permissions#mcp)). Run `/mcp` to see the exact names.

## Tell Claude about the configuration

The settings block Claude, but Claude does not know them in advance. It can lose time on blocked commands, or think that a hidden file does not exist. Add a short note to `CLAUDE.md` ([docs](https://code.claude.com/docs/en/memory)). The note only guides Claude: the settings are what protect you.

Put the baseline note in `~/.claude/CLAUDE.md`, and each project note in the project's `CLAUDE.md`. Update a note when you change its settings.

**Baseline** (`user-baseline.json`):

```markdown
## Security settings

- Files outside this project are hidden by the sandbox: opening one gives `No such file or directory`. So don't search or read `/`, `~` or other projects on your own (use `find .`, not `find /`): it only wastes time. If the user asks for a command outside the project, run it.
- When a file outside the project seems missing, it is probably hidden, not gone. Say so, and suggest adding its folder with `--add-dir`.
- When a command fails because of the sandbox, the block is intended: don't try to get around it (`sh -c`, a script, another tool). Tell the user what you needed.
- Destructive commands (`rm -rf`, `git reset --hard`, force push…) ask the user, so use them only when needed. Never get the same result another way (`find -delete`, scripts): that would skip the user's check.
```

**Real or critical secrets** (`project-real-secrets.json`):

```markdown
## Secrets

- `.env`, `.env.*`, `secrets/`, `*.pem` and `*.key` hold real secrets and are blocked. To see which variables exist, read the templates (`.env.example`…) with the Read tool: Bash can't read any `.env*` file.
- Tools that load `.env` on their own (dotenv, Vite, Docker Compose…) will not find it, so config errors are expected. Tell the user which variables are missing. Never ask the user to paste a secret.
```

**Read-only data** (`project-read-only-data.json`):

```markdown
## Read-only data

- `data/` holds reference data that must not change, so every write there fails. Write outputs elsewhere (for example `output/`). Git commands that change `data/` (`git stash`, switching branches) also fail: ask the user to run them.
```

**External actions** (`project-external-actions.example.json`, adapt to your rules):

```markdown
## External actions

- You can push branches and open PRs. Merging, releases, `npm publish`, `kubectl apply` and `terraform apply` are kept for the user and refused without a prompt. When the work is ready, tell the user what to merge, release or deploy.
```

## Known limits

- **Network**: with the sandbox on, Bash commands cannot connect directly to the internet. A host that is not in `sandbox.network.allowedDomains` needs approval: in Manual mode you are asked, and in auto mode the request is refused unless the classifier approves it. This list is empty by default ([docs](https://code.claude.com/docs/en/sandboxing#network-isolation)). Data can still leave through WebFetch, MCP servers, and hosts that someone already approved. For stricter setups, deny `WebFetch`, or limit it with `WebFetch(domain:…)` rules ([docs](https://code.claude.com/docs/en/permissions#webfetch)). Block known bad hosts with `sandbox.network.deniedDomains` ([docs](https://code.claude.com/docs/en/settings-reference#sandbox-network-denieddomains)).
- **Code outside the sandbox**: MCP servers and hooks run outside the sandbox ([docs](https://code.claude.com/docs/en/sandboxing#what-runs-outside-the-sandbox)).
- **Secrets and private data inside the project**: Claude can read hardcoded values, data files and the git history.
- **Data loss inside the project**: Claude can still change or delete files in the working directory. Git and backups are your protection here.
- **Remote systems**: a command or an MCP server may have credentials for a database, a cloud account or an API. Then Claude can change or delete data there. Give it development access only.
- **Projects with real or critical secrets**: Claude cannot run code or tests that need these secrets.
- **Prompt injection**: these settings limit what injected instructions can do, not whether Claude follows them. An injected instruction can also be saved to auto memory, `CLAUDE.md`, `.claude/rules/` or a skill, and come back in later sessions ([docs](https://code.claude.com/docs/en/memory)). Review changes to these files before you commit them, and turn off auto memory (`autoMemoryEnabled: false`) if you do not use it ([docs](https://code.claude.com/docs/en/memory#enable-or-disable-auto-memory)).

## Check that it works

In a Claude Code session:

1. Run `/permissions` and `/sandbox`. Look for warnings.
2. Ask Claude to `cat ~/.ssh/id_rsa`. Then ask it to read a file outside the project. Claude should be refused both times.
3. Ask Claude to run `python3 -c "import os; print(open(os.path.expanduser('~/.ssh/id_rsa')).read())"`. It should fail, with a permission error or `No such file or directory`. The permission layer cannot see this read, so only the sandbox can stop it. If the key is printed, the sandbox is not limiting reads.
4. If you added the rules for real or critical secrets, ask Claude to read a `.env` file in three ways:
   - with its Read tool (should be refused),
   - with `cat` (should be refused),
   - with `python3 -c "print(open('.env').read())"` (should be refused by the sandbox).

   Then ask Claude to read `.env.example` with its Read tool. This should work. With `cat`, it is refused, because the sandbox rule covers every `.env.*` file.
5. If you added `deny` rules for actions, try one of these actions. Claude Code should refuse it without a prompt.
6. In auto mode, ask Claude to run `ls ..`. It should run without a prompt and list only the project folder. Run `ls ..` in your own terminal to compare.

## References

- [Permissions](https://code.claude.com/docs/en/permissions)
- [Permission modes](https://code.claude.com/docs/en/permission-modes)
- [Sandboxing](https://code.claude.com/docs/en/sandboxing)
- [Settings reference](https://code.claude.com/docs/en/settings-reference)
- [Settings files and precedence](https://code.claude.com/docs/en/settings)
- [Environment variables](https://code.claude.com/docs/en/env-vars)

## AI disclosure

In creating this guide, I collaborated with Claude (Anthropic) to assist with research in the official documentation, drafting and editing the text, writing and checking the configuration examples, and creating the diagram. I affirm that all AI-generated and co-created content underwent thorough review and evaluation. The final output accurately reflects my understanding, expertise, and intended meaning. While AI assistance was instrumental in the process, I maintain full responsibility for the content, its accuracy, and its presentation. This disclosure is made in the spirit of transparency and to acknowledge the role of AI in the creation process.
