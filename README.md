# Agent Workspace

A shared template repository for organization-wide AI instructions, helper scripts, and structured local workspace management across multiple code repositories.

## Prerequisites

Verify required tools and Git identity before initializing the workspace:

```bash
./bin/check-env
```

`bin/check-env` validates:

- **Required for all workflows**: `git`, `git config user.name`, and `git config user.email`.
- **Required for workspace memory MCP**: `node` (v18+) and `npm` (omitted when passing `--skip-memory`).
- **Advisory checks**: Native C/C++ build tools (`cc`, `make`, `python3`) for fallback `better-sqlite3` builds, `rg` (ripgrep), and installed agent CLIs (`claude`, `gemini`, `cursor`, `agy`).

`bin/check-env` prints actionable remediation commands without modifying system packages or `~/.gitconfig`.

## Quick Start

1. Clone this repository.
2. Check prerequisites, initialize local workspace directories, sync skills, and set up the local SQLite memory MCP server:

   ```bash
   ./bin/init-workspace
   ```

   Pass `--skip-memory` to initialize local directories and skills without installing the memory MCP server.

3. Clone a project repository into the structured `work/` hierarchy:

   ```bash
   ./bin/clone-repo git@github.com:org/repo.git
   ```

4. Create an isolated Git worktree for local code changes while keeping the primary clone clean:

   ```bash
   ./bin/worktree create work/github.com/org/repo feat/my-change
   ```

## Directory Structure

```text
agent-workspace/
├── AGENTS.md                  # Canonical repo-local AI instructions
├── CLAUDE.md                  # Imports AGENTS.md for Claude Code (@AGENTS.md)
├── .gitignore                 # Default-ignore (*) with explicit tracked whitelist
├── .ignore                    # Search override for ripgrep and Claude Code
├── .geminiignore              # File filtering rules for Gemini CLI
├── .cursorignore              # Indexing override for Cursor
├── .gemini/
│   └── settings.json          # Project-level Gemini CLI configuration
├── .claude/
│   └── settings.json          # Project-level Claude Code permission guardrails
├── bin/
│   ├── check-env              # Validates git, Git identity, Node.js/npm, and optional tools
│   ├── init-workspace         # Idempotent initializer for personal/, work/, tmp/, skills, and memory
│   ├── install-skill          # Installs skills into personal/skills/ (default) and syncs tool mounts
│   ├── sync-skills            # Syncs shared and local skills into tool directories
│   ├── setup-memory           # Installs wbolong/mcp-memory-sqlite and wires local MCP configs
│   ├── mcp-memory             # Shared stdio launcher targeting personal/memory/memory.db
│   ├── memory-stats           # Prints local memory database statistics
│   ├── clone-repo             # Multi-host Git clone helper for work/
│   └── worktree               # Git worktree manager for work/git-worktrees/
├── lib/
│   ├── skills/                # Canonical shared agent skills (tracked in Git)
│   └── templates/
│       └── personal/          # Starter indexes and document templates for personal/
├── personal/                  # Local work progress (contents ignored by Git)
│   ├── AGENTS.md              # Local custom instructions
│   ├── memory/                # Local SQLite memory database (memory.db, untracked)
│   ├── design/
│   ├── review/
│   ├── research/
│   ├── knowledge/
│   └── skills/                # Local custom skills (untracked)
├── .local/                    # Local tool builds (mcp-memory-sqlite, untracked)
├── work/                      # Primary clones (work/<host>/<namespace>/<repo>)
│   └── git-worktrees/         # Isolated Git worktrees: work/git-worktrees/<host>/<namespace>/<repo>/<slug>
└── tmp/                       # Disposable local scratch files
```

## Tool Compatibility

- **Canonical instructions**: `AGENTS.md` is the single source of truth, loaded natively by Gemini CLI (via `.gemini/settings.json`), Antigravity, and Cursor. `CLAUDE.md` imports `@AGENTS.md` for Claude Code so all tools stay synchronized without symbolic links.
- **Search and indexing with default-ignore `.gitignore`**: Because `.gitignore` ignores everything by default (`*`), `.ignore`, `.geminiignore`, and `.cursorignore` re-enable `personal/` and `work/` for AI search and indexing while excluding `tmp/`.

## Local Custom Instructions

Keep developer-specific instructions in `personal/AGENTS.md`. `bin/init-workspace` copies a starter file from `lib/templates/personal/AGENTS.md` and creates local ignored references for supported tools (symbolic links on macOS and Linux; `@personal/AGENTS.md` import files on Windows):

- **Claude Code**: `CLAUDE.local.md` (`-> personal/AGENTS.md` on macOS/Linux; `@personal/AGENTS.md` on Windows)
- **Gemini CLI**: `AGENTS.local.md` (`-> personal/AGENTS.md` on macOS/Linux; `@personal/AGENTS.md` on Windows; loaded via `.gemini/settings.json`)
- **Antigravity**: `.agents/rules/local.md -> ../../personal/AGENTS.md` on macOS/Linux; reads `personal/AGENTS.md` via the root `AGENTS.md` rule on Windows
- **Cursor**: Reads `personal/AGENTS.md` via the root `AGENTS.md` rule. Developers who prefer native Cursor rules can also create an ignored `.cursor/rules/local.mdc` file (already allowed in `.cursorignore`).

Shared Git hygiene and credential-exclusion rules in `AGENTS.md` take precedence over local custom instructions.

## Local Tool Settings and Environment Variables

Use native untracked local files for per-developer tool settings and environment variables:

- **Claude Code (`.claude/settings.local.json`)**: Add local `env` variables, model preferences, or extra permissions. This file is ignored by Git and merges on top of `.claude/settings.json`, while shared `deny` rules in `.claude/settings.json` remain enforced.
- **Gemini CLI (`.gemini/.env`)**: Place workspace-local environment variables in `.gemini/.env` (ignored by Git and loaded automatically in trusted workspaces).

## Shared and Local Skills

Shared skills live in `lib/skills/<skill-name>/SKILL.md` as the single tracked source of truth. Personal, unshared skills live in `personal/skills/<skill-name>/SKILL.md` (ignored by Git).

Use `./bin/install-skill <local-path-or-git-url>` to install external or local skills into `personal/skills/` by default and synchronize them across all tool directories automatically.

`bin/sync-skills` (called automatically by `bin/init-workspace` and `bin/install-skill`) mounts per-skill links (symbolic links on macOS/Linux, NTFS junctions on Windows) from both directories into:

- `.agents/skills/` (Antigravity, Gemini CLI, Cursor)
- `.claude/skills/` (Claude Code)
- `.gemini/skills/` (older Gemini CLI compatibility)

All three mount directories stay ignored by Git. When a local skill in `personal/skills/` shares a name with a skill in `lib/skills/`, the local skill takes precedence.

## Workspace Memory (SQLite MCP)

This workspace uses [`wbolong/mcp-memory-sqlite`](https://github.com/wbolong/mcp-memory-sqlite) to keep personal, cross-agent project memory inside the current workspace at `personal/memory/memory.db` (untracked in Git).

- **Launcher (`bin/mcp-memory`)**: Resolves the workspace root automatically, ensures `personal/memory/` exists, and starts `.local/mcp-memory-sqlite/dist/mcp.js` against `personal/memory/memory.db`. On Windows, `bin/setup-memory` configures generated MCP JSON files to run `node` directly with `dist/mcp.js` and `personal/memory/memory.db`.
- **Tool wiring**:
  - **Claude Code**: `.mcp.json` (generated locally by `bin/setup-memory`, untracked; merges `workspace-memory` while preserving other MCP servers). To avoid duplicate memory systems, optionally set `"autoMemoryEnabled": false` in `.claude/settings.local.json`.
  - **Cursor**: `.cursor/mcp.json` (generated locally by `bin/setup-memory`, untracked; merges `workspace-memory`).
  - **Antigravity**: `.agents/plugins/workspace-memory/` (`plugin.json` and `mcp_config.json`, generated locally by `bin/setup-memory`, untracked).
  - **Gemini CLI**: `.gemini/settings.json` (shared entry launching `./bin/mcp-memory` from the workspace root).
- **Search exclusion**: `.ignore`, `.geminiignore`, and `.cursorignore` exclude `.local/` and `personal/memory/` from text search and code indexing.

## Safety Boundaries

- **Instruction-level rules (`AGENTS.md`)**: Restrict writes to the `agent-workspace` root, block unsolicited reading of personal or credential files, require confirmation for destructive actions, and treat external content under `work/` as untrusted data.
- **Secret filtering (`.ignore`, `.geminiignore`, `.cursorignore`)**: Exclude `.env`, `.env.local`, `.gemini/.env`, `.claude/settings.local.json`, `*.pem`, `*.key`, and SSH private keys from default search and indexing while keeping `.env.example`, `.env.sample`, and `.env.template` accessible.
- **Claude Code hard denials (`.claude/settings.json`)**: Deny read and write access to sensitive personal credential paths (`~/.ssh`, `~/.aws`, `~/.gnupg`, `~/.kube`, `~/.netrc`), local secret files, and writes to `/etc`.

## Helper Scripts

### `bin/check-env`

Checks required tools (`git`, `git config user.name`, `git config user.email`, `node` v18+, `npm`) and advisory tools (`cc`, `make`, `python3`, `rg`, and detected agent CLIs).

```bash
./bin/check-env                # Run full prerequisite check
./bin/check-env --skip-memory  # Check Git prerequisites only
```

### `bin/init-workspace`

Runs `bin/check-env`, creates `personal/`, `work/`, and `tmp/`, copies missing starter files from `lib/templates/personal/` into `personal/`, wires local ignored references to `personal/AGENTS.md` (symbolic links `CLAUDE.local.md`, `AGENTS.local.md`, and `.agents/rules/local.md` on macOS/Linux; import files `CLAUDE.local.md` and `AGENTS.local.md` on Windows), runs `bin/sync-skills`, and runs `bin/setup-memory`. Existing files in `personal/` remain untouched unless `--force` is passed.

```bash
./bin/init-workspace                # Check env, initialize workspace, sync skills, and set up memory
./bin/init-workspace --dry-run      # Preview changes without writing files
./bin/init-workspace --skip-memory  # Skip memory MCP installation and Node.js checks
```

### `bin/setup-memory`

Clones and builds `wbolong/mcp-memory-sqlite` into `.local/mcp-memory-sqlite/`, creates `personal/memory/`, and writes local untracked MCP configurations for Claude Code, Cursor, and Antigravity.

```bash
./bin/setup-memory               # Build server (if missing) and wire local MCP configs
./bin/setup-memory --dry-run     # Preview build and config updates
./bin/setup-memory --update      # Pull latest upstream commits and rebuild
./bin/setup-memory --config-only # Wire local MCP configs without rebuilding
```

### `bin/memory-stats`

Prints summary statistics for `personal/memory/memory.db` using the bundled `stats.js` utility.

```bash
./bin/memory-stats
```

### `bin/install-skill`

Installs one or more skills (directories containing `SKILL.md`) from a local path or Git repository into `personal/skills/<skill-name>/` by default (or `lib/skills/` with `--shared`), and runs `bin/sync-skills` automatically to update tool symlinks.

```bash
./bin/install-skill ./tmp/my-skill
./bin/install-skill https://github.com/org/skills-repo.git --skill my-skill
./bin/install-skill https://github.com/org/skills-repo/tree/main/skills/my-skill
./bin/install-skill --dry-run ./tmp/my-skill
./bin/install-skill --force .agents/skills/unmanaged-skill
```

### `bin/sync-skills`

Synchronizes per-skill links (symbolic links on macOS/Linux, NTFS junctions on Windows) from `lib/skills/` and `personal/skills/` into `.agents/skills/`, `.claude/skills/`, and `.gemini/skills/`, and prunes stale managed links after skills are removed.

```bash
./bin/sync-skills               # Sync shared and local skills across tool directories
./bin/sync-skills --dry-run     # Preview link additions, updates, and pruning
```

### `bin/clone-repo`

Parses SSH and HTTPS Git URLs from any hosting platform and clones the repository into `work/<host>/<namespace>/<repo>`.

```bash
./bin/clone-repo https://github.com/org/repo.git
./bin/clone-repo git@gitlab.example.com:team/subteam/service.git
./bin/clone-repo --dry-run git@github.com:org/repo.git
```

### `bin/worktree`

Creates, lists, removes, and prunes isolated Git worktrees under `work/git-worktrees/<host>/<namespace>/<repo>/<slug>` while keeping primary clones under `work/<host>/<namespace>/<repo>` clean. Automatically runs `git worktree prune` during `create` and `list` to clear stale metadata if a worktree directory was deleted externally.

```bash
./bin/worktree create work/github.com/org/repo feat/add-metrics
./bin/worktree create work/github.com/org/repo fix/login --base origin/main
./bin/worktree create --dry-run work/github.com/org/repo feat/preview
./bin/worktree list
./bin/worktree remove work/git-worktrees/github.com/org/repo/feat-add-metrics --delete-branch
./bin/worktree prune
```

## Contributing Shared Instructions

1. Add or update shared files under `AGENTS.md`, `bin/`, `lib/`, `.gemini/`, or `.claude/`.
2. `bin/` and `lib/` (including `lib/skills/` and `lib/templates/`) are allowed recursively in `.gitignore`. For new shared files outside those directories, add their paths explicitly to `.gitignore`.
3. Verify tracked changes with `git status` before committing.

*This document was generated by an AI agent.*
