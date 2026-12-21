# mnemosync.ag

[![CI](https://github.com/asteroidcrib729/mnemosync.ag/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/asteroidcrib729/mnemosync.ag/actions/workflows/ci.yml)
[![CodeQL](https://github.com/asteroidcrib729/mnemosync.ag/actions/workflows/codeql.yml/badge.svg?branch=main)](https://github.com/asteroidcrib729/mnemosync.ag/actions/workflows/codeql.yml)
[![Security](https://github.com/asteroidcrib729/mnemosync.ag/actions/workflows/security.yml/badge.svg?branch=main)](https://github.com/asteroidcrib729/mnemosync.ag/actions/workflows/security.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

Cross-platform state, workspace, and SQLite/Protobuf/JSON artifact backup & migration CLI in **Bash** and **PowerShell** (Python 3 standard library only). Originally built to preserve **Antigravity IDE** workspaces, VS Code extension/editor state, local edit history, hot-exit backups, Antigravity 2.0 projects, and conversation metadata/search indexes after renaming or moving a project root directory:

- **Windows:** [`MnemoSync-Windows.ps1`](./MnemoSync-Windows.ps1)
- **Linux:** [`MnemoSync-Linux.sh`](./MnemoSync-Linux.sh)
- **macOS:** [`MnemoSync-MacOS.sh`](./MnemoSync-MacOS.sh)

## How It Works

```mermaid
flowchart LR
    A["Source Profile (workspaceStorage, SQLite, Protobuf, JSON, History)"] --> B["Pre-Flight & Dry-Run (app closed, lock check, preview)"]
    B --> C["Snapshot Backup (User_AutoBackup & per-file backup)"]
    C --> D["Transactional Migrate (OS MD5 hash & path rewrite)"]
    D --> E["Read-Only Verify (integrity & leftover audit)"]
    E -->|PASS| F["Optional Cleanup (prune old entries/backups)"]
    E -->|FAIL / Error| G["Restore / Rollback (automatic or --restore)"]
```

## Example Dry-Run Output

Running without `-Apply` / `--apply` validates the environment and previews every change without modifying disk state:

```text
[Workspace] Source hash folder : aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
[Workspace] Created target hash: df3ac1bb1dd70a4f7a7997e6b8d12f9f
[Workspace] Copy state & extensions: aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa -> df3ac1bb1dd70a4f7a7997e6b8d12f9f (preserving workspace.json)
[Backups]   Migrate hot-exit folder: aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa -> df3ac1bb1dd70a4f7a7997e6b8d12f9f
[SQLite]    globalStorage/state.vscdb -> ItemTable.value [history.recentlyOpenedPathsList]
[SQLite]    workspaceStorage/aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa/state.vscdb -> ItemTable.value [memento/workbench.parts.editor]
[JSON]      globalStorage/storage.json
[JSON]      Backups/workspaces.json
[SQLite]    .gemini/antigravity/conversation_summaries.db -> conversation_summaries.workspace_uris [rowid=1]
[SQLite]    .gemini/antigravity/conversation_summaries.db -> conversations_fts [conversation_id=c1]
[Project]   .gemini/config/projects/1.json

Items to update: 7
Status: DRY RUN COMPLETE (re-run with -Apply to commit changes)
```

## Features

- **Exact Platform Workspace Identity:** Matches each OS's `workspaceStorage/<md5>` hash formula (lowercase-drive path + integer ms `birthtime` on Windows, path + `st_ino` on Linux, path + integer ms `birthtime` on macOS) and writes canonical `workspace.json`.
- **Full-Path & Wire-Level Rewriting:** Rewrites full old paths across raw paths, percent/double-percent-encoded URIs, JSON-escaped strings, and recursive/base64-wrapped Protobuf messages.
- **Complete Storage Coverage:** Covers `workspaceStorage` (single-folder and multi-root `.code-workspace`), `User/History`, `globalStorage`, `Backups`, `.gemini/antigravity` & `.gemini/antigravity-ide` (including `conversations_fts`), `.gemini/config/projects/*.json`, and `.gemini/projects.json`.
- **Safe by Default:** Read-only dry-run unless `-Apply` / `--apply` is passed, overwrite protection for newer populated target `state.vscdb`, SQLite integrity checks, snapshot backups, and automatic rollback on failure.
- **Optional On-Disk Rename:** `-RenameOnDisk` / `--rename-on-disk` safely renames/moves the folder (including case-only renames on NTFS/APFS) and rolls back if migration fails.
- **Audit, Cleanup & Recovery:** Built-in `-Verify` / `--verify`, verification-gated `-Cleanup` / `--cleanup`, `-ListBackups` / `--list-backups`, and `-Restore` / `--restore`.

## Requirements

- **OS & Shell:** PowerShell (Windows), Bash (Linux), or Bash/zsh (macOS)
- **Python 3:** `python` / `py -3` (Windows) or `python3` (Linux/macOS) in `PATH` — standard library only
- **Closed Apps (for write operations):** Close Antigravity IDE and the Antigravity agent app completely and run from an external terminal

## Quick Start

> Rename or move your project folder on disk **first** while Antigravity is closed (or pass `-RenameOnDisk` / `--rename-on-disk`).

### Windows (PowerShell)

```powershell
# 1. Dry-run preview (no changes written)
powershell -ExecutionPolicy Bypass -File .\MnemoSync-Windows.ps1 `
  -NewProjectPath "$env:USERPROFILE\Downloads\Source-Code\new-project-name" `
  -OldFolderName "old-project-name"

# 2. Apply migration + automatic verification
powershell -ExecutionPolicy Bypass -File .\MnemoSync-Windows.ps1 `
  -NewProjectPath "$env:USERPROFILE\Downloads\Source-Code\new-project-name" `
  -OldFolderName "old-project-name" `
  -Apply
```

### Linux (Bash)

```bash
chmod +x ./MnemoSync-Linux.sh
./MnemoSync-Linux.sh --new-project-path "$HOME/src/new-project-name" --old-folder-name "old-project-name"
./MnemoSync-Linux.sh --new-project-path "$HOME/src/new-project-name" --old-folder-name "old-project-name" --apply
```

### macOS (Terminal)

```bash
chmod +x ./MnemoSync-MacOS.sh
./MnemoSync-MacOS.sh --new-project-path "$HOME/Projects/new-project-name" --old-folder-name "old-project-name"
./MnemoSync-MacOS.sh --new-project-path "$HOME/Projects/new-project-name" --old-folder-name "old-project-name" --apply
```

## Documentation

In-depth documentation is organized by topic under [`docs/`](./docs/):

| Guide | Contents |
| --- | --- |
| [Architecture, Scope & Limitations](./docs/architecture.md) | Storage locations updated, OS hash/matching differences, and known limitations |
| [Usage, Prerequisites & Parameters](./docs/usage.md) | Pre-flight checks, full Windows/POSIX flag reference, disallowed combinations, and cheat sheet |
| [Migration, Verification & Cleanup Guide](./docs/migration-guide.md) | Step-by-step workflow (dry-run, apply, verify, cleanup), Verification Report table, and exit codes |
| [Backups, Automatic Rollback & Recovery](./docs/recovery.md) | Backup artifacts, automatic rollback, one-command `-Restore`, and manual recovery steps |
| [Troubleshooting](./docs/troubleshooting.md) | Common errors, causes, and resolutions |

See also [CONTRIBUTING.md](./CONTRIBUTING.md) for contributor checks and [SECURITY.md](./SECURITY.md) for security reporting.

## License

Licensed under the [MIT License](./LICENSE).
