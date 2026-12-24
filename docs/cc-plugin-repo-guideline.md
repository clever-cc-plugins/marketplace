# clever-cc-plugins Plugin Repository Guideline

This document defines the standard structure and conventions for all plugin repositories
in the clever-cc-plugins ecosystem. Every plugin repo — current and future — should follow this
layout so that the `clever-cc-plugins` umbrella marketplace can reference them consistently.
Plugin repos are not standalone marketplaces — installation always goes through `clever-cc-plugins`.

---

## Repository structure

```
repo-root/
├── .claude/
│   ├── settings.json             # Claude Code permissions, hooks, env vars
│   ├── guard-secret-files.sh     # PreToolUse hook: blocks reads/edits/writes of secret .env files
│   └── format-markdown.sh        # PostToolUse hook: formats .md files with prettier
├── .githooks/
│   └── pre-commit                # CLAUDE.md table sync, then secret scanning (gitleaks)
├── scripts/
│   └── sync-config-table.sh      # Keeps CLAUDE.md's Key Config Files table in sync on each commit
├── plugins/
│   └── <plugin-name>/
│       ├── .claude-plugin/
│       │   └── plugin.json       # Plugin manifest
│       └── skills/
│           └── <skill-name>/
│               └── SKILL.md      # Skill definition
├── .gitignore
├── CLAUDE.md                     # Project instructions for Claude Code
├── LICENSE
└── README.md
```

### Notes

- The repo is the **host** for the plugin directory referenced by the `clever-cc-plugins` catalog.
  It does not expose a standalone marketplace — users install via `clever-cc-plugins/marketplace`.
- If a repo contains more than one plugin, add each as a sibling under `plugins/`:
  `plugins/<plugin-a>/`, `plugins/<plugin-b>/`, etc. Add each to `marketplace/.claude-plugin/marketplace.json`.

---

## Key files

### `plugins/<plugin-name>/.claude-plugin/plugin.json`

The plugin manifest. Consumed by the `clever-cc-plugins` catalog when the plugin is installed.

```json
{
  "name": "<plugin-name>",
  "description": "<One-line description>",
  "author": {
    "name": "Michael van Laar"
  },
  "homepage": "https://github.com/clever-cc-plugins/<repo-name>",
  "repository": "https://github.com/clever-cc-plugins/<repo-name>",
  "license": "MIT"
}
```

### `plugins/<plugin-name>/skills/<skill-name>/SKILL.md`

The skill definition file. The frontmatter `description` field is what Claude Code
displays and uses to match the skill to user requests.

```markdown
---
name: <skill-name>
description: <When to trigger this skill — written from Claude's perspective>
---

<Skill content>
```

### `.claude/settings.json`

Standard baseline permissions. Extend as needed for the plugin's specific requirements.

```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "permissions": {
    "allow": [
      "Bash(git status *)",
      "Bash(git diff *)",
      "Bash(git log *)",
      "Bash(git show *)",
      "Bash(git branch *)",
      "Bash(git add *)",
      "Bash(git commit *)",
      "Bash(git switch *)",
      "Bash(chmod +x *)"
    ],
    "deny": [
      "Read(./.env)",
      "Read(./.env.local)",
      "Read(./.env.*.local)",
      "Read(./.env.development)",
      "Read(./.env.production)",
      "Read(./.env.staging)",
      "Read(./.env.test)",
      "Read(./secrets/**)",
      "Bash(rm -rf:*)",
      "Bash(curl:*)",
      "Bash(wget:*)"
    ]
  },
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Read|Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "bash \"$CLAUDE_PROJECT_DIR/.claude/guard-secret-files.sh\""
          }
        ]
      }
    ]
  },
  "env": {
    "CLAUDE_CODE_SUBAGENT_MODEL": "sonnet"
  }
}
```

The baseline deliberately has no `ask` rule for `git push`: `ask` is checked before `allow` and prompts even in `auto` and `bypassPermissions` mode, and a wildcard such as `Bash(git push*)` or `Bash(git -C * push*)` matches the whole command text, so it also prompts for harmless commands that merely mention `push`. Add one per repo only if a push confirmation is wanted. The `allow` list names git subcommands instead of using `Bash(git *)`, which would also approve pushes via aliases or `git send-pack`. Leave out `fetch` and `pull` for the same reason: `--upload-pack` makes them run any command. Commands outside the list follow the permission mode: a prompt in manual mode, a classifier review in `auto`, no check in `bypassPermissions`. These rules catch the usual invocations and aren't a security boundary: `git log --output=<file>` still matches the list and can overwrite a hook that `git commit` then runs.

Note: `Read(./.env.*)` (a broad glob) also matches `.env.example`/`.env.sample`/etc. and blocks
Claude from reading legitimate template files. Use the enumerated list above instead — it covers
real secret-bearing variants without catching examples.

### `.claude/guard-secret-files.sh`

Defense-in-depth PreToolUse hook: `permissions.deny` only covers the enumerated `.env` names above,
so this hook catches any other `.env.*` variant (e.g. `.env.foo`) across Read, Edit, and Write.
It must exit with code **2** to actually block the call — any other non-zero exit code is treated
as a non-fatal hook error and the tool call proceeds anyway.
The hook fails closed: without `jq` it can't read the file path, so it blocks the call instead of letting it through. `jq` is therefore a prerequisite for working in these repos.

```bash
#!/usr/bin/env bash
# PreToolUse: blocks reads/edits/writes of secret .env files; allows .env.example and similar templates.
command -v jq >/dev/null 2>&1 || { echo "Blocked: jq is required to check file paths" >&2; exit 2; }
input=$(cat)
f=$(echo "$input" | jq -r '.tool_input.file_path // .tool_input.path // ""' 2>/dev/null)
b=$(basename "$f")
case "$b" in
  *.example|*.sample|*.template|*.dist|example.env|sample.env) exit 0 ;;
esac
case "$b" in
  .env|.env.*)
    echo "Blocked: $b matches secret env-file pattern" >&2
    exit 2
    ;;
esac
exit 0
```

### `.githooks/pre-commit`

Keeps the config table in sync, then blocks the commit if it contains secrets. The scan runs last,
because every step before it may stage changes that would otherwise go in unscanned. Requires
[gitleaks](https://github.com/gitleaks/gitleaks).

```bash
#!/usr/bin/env bash
# Keep CLAUDE.md config file table in sync
bash scripts/sync-config-table.sh || exit 1

# Secret scanning, last on purpose: the steps above stage changes of their own.
# Requires gitleaks: brew install gitleaks  |  https://github.com/gitleaks/gitleaks
if command -v gitleaks &> /dev/null; then
  gitleaks git --pre-commit --staged || exit 1
else
  echo "Warning: gitleaks not installed — secret scanning skipped."
  echo "Install: brew install gitleaks (macOS) or https://github.com/gitleaks/gitleaks"
fi
```

Activate it once after cloning: `chmod +x .githooks/pre-commit && git config core.hooksPath .githooks`

### `scripts/sync-config-table.sh`

Keeps the CLAUDE.md "Key Config Files" table in sync with the filesystem: adds rows for new
config files, removes rows for deleted ones, and preserves hand-written descriptions for existing
rows. Invoked automatically by `.githooks/pre-commit`. Copy the version from an existing repo
(e.g. `cc-chime/scripts/sync-config-table.sh`) and adjust the scanned directories if this repo's
layout differs (e.g. add a `.claude/context/` or `docs/` section).

### `.gitignore`

```
.claude/settings.local.json
.claude/local.md

# Headroom — machine-local session cache and learnings
.headroom/

# MCP tool-local caches
.codegraph/
.serena/
.tokensave/
```

### `CLAUDE.md`

Project-level instructions for Claude Code. Keep it concise. Minimal recommended content:

```markdown
# <repo-name>

<One-line description of what this plugin does.>

## Key Config Files

| File                                                 | Purpose                                                            |
| ---------------------------------------------------- | ------------------------------------------------------------------ |
| `CLAUDE.md`                                          | Project instructions, loaded every message                         |
| `.claude/settings.json`                              | Permissions, hooks, environment variables                          |
| `.claude/guard-secret-files.sh`                      | PreToolUse hook: blocks reads/edits/writes of secret .env files    |
| `.claude/format-markdown.sh`                         | PostToolUse hook: formats Markdown files with prettier after edits |
| `.githooks/pre-commit`                               | CLAUDE.md table sync, then secret scanning (gitleaks)              |
| `scripts/sync-config-table.sh`                       | Keeps Key Config Files table in sync on each commit                |
| `plugins/<plugin-name>/.claude-plugin/plugin.json`   | Plugin manifest                                                    |
| `plugins/<plugin-name>/skills/<skill-name>/SKILL.md` | Skill definition                                                   |

## Don't

- Don't commit secrets or credentials to git
- Don't use `--force` flags — fix the underlying issue instead

## Learnings

When the user corrects a mistake or points out a recurring issue, append a one-line
summary to `.claude/learnings.md`. Don't modify `CLAUDE.md` directly.
```

---

## How the `clever-cc-plugins` catalog references this repo

The marketplace repo's `marketplace.json` references the plugin via `git-subdir`, pointing to
the `plugins/<plugin-name>/` subdirectory:

```json
{
  "name": "<plugin-name>",
  "source": {
    "source": "git-subdir",
    "url": "https://github.com/clever-cc-plugins/<repo-name>.git",
    "path": "plugins/<plugin-name>"
  },
  "description": "<One-line description>"
}
```

This means no files need to move when a new plugin repo is added to the catalog —
just add an entry to the marketplace repo's `marketplace.json`.

---

## Naming conventions

| Thing                       | Convention              | Example                   |
| --------------------------- | ----------------------- | ------------------------- |
| Repository name             | `cc-<topic>`            | `cc-config`, `cc-content` |
| Plugin name (in manifests)  | same as repo name       | `cc-config`               |
| Skill directory name        | kebab-case, descriptive | `bootstrapping-config`    |
| Skill `name` in frontmatter | same as directory name  | `bootstrapping-config`    |

---

## Conventions used inside skills

### Skill invocation syntax

Skills are invoked **namespaced with the plugin name**: `/cc-config:bootstrapping-config`,
not the bare `/bootstrapping-config`. Claude Code's autocomplete behavior and Anthropic's
own recommendations have changed to favor the namespaced form — document invocation
examples in READMEs and SKILL.md files accordingly.

### Observation-log bracket tags

When a skill logs a learning or correction (e.g. to `.claude/learnings.md` or a
session-wrap summary), tag each entry with its plugin and skill name in brackets:

```
[<plugin-name>:<skill-name>] <concise observation> (<stated|corrected|inferred>) — <YYYY-MM-DD>
```

Example: `[cc-content:content-onboarding] client uses "Mittelstand" as key
identity term; avoid "SME" (stated) — 2026-05-15`. This tag is a log identifier, not a
slash-command — it always keeps the `plugin:skill` colon form, unlike invocation
syntax above.

Every plugin with skills ships `plugins/<name>/skills/_shared/learnings-protocol.md`, byte-identical across plugins; skills reference it instead of restating learnings rules. To change it, edit one copy and copy it to every plugin repo in the same change set; `scripts/check-doc-sync.py` reports drift and the first differing line. In remote mode it reads each plugin repo's default branch, so it stays red until every plugin repo has merged the change: merge the plugin PRs first.

---

## Checklist for a new plugin repo

- [ ] Create repo as `clever-cc-plugins/cc-<topic>` on GitHub
- [ ] Add standard directory structure (see above)
- [ ] Fill in `plugins/<plugin-name>/.claude-plugin/plugin.json`
- [ ] Add skills under `plugins/<plugin-name>/skills/<skill-name>/SKILL.md`
- [ ] Add `.claude/settings.json` with baseline permissions and the PreToolUse guard hook
- [ ] Add `.claude/guard-secret-files.sh` and `.claude/format-markdown.sh`
- [ ] Add `scripts/sync-config-table.sh` and wire it into `.githooks/pre-commit`
- [ ] Add `.githooks/pre-commit` and activate: `chmod +x .githooks/pre-commit && git config core.hooksPath .githooks`
- [ ] Add `.gitignore`, `CLAUDE.md`, `LICENSE`, `README.md`
- [ ] Leave the plugin out of the catalog and without a `vX.Y.Z` tag until its first version is usable; the release workflow does nothing before the first tag

With the first release:

- [ ] Add entry to the marketplace repo's `.claude-plugin/marketplace.json`, and update the marketplace README (count, install line, table row, footer)
- [ ] Add the icon and the plugin to the org profile repo `.github` (`assets/plugin-icons/`, `profile/README.md`)
- [ ] Add a footer link to the README of every other plugin
- [ ] Push the tag `v0.1.0`, then run `scripts/check-doc-sync.py`; it also reports a released plugin that is missing from the catalog
