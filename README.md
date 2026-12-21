# mnemosync.ag

[![CI](https://github.com/asteroidcrib729/mnemosync.ag/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/asteroidcrib729/mnemosync.ag/actions/workflows/ci.yml)
[![CodeQL](https://github.com/asteroidcrib729/mnemosync.ag/actions/workflows/codeql.yml/badge.svg?branch=main)](https://github.com/asteroidcrib729/mnemosync.ag/actions/workflows/codeql.yml)
[![Security](https://github.com/asteroidcrib729/mnemosync.ag/actions/workflows/security.yml/badge.svg?branch=main)](https://github.com/asteroidcrib729/mnemosync.ag/actions/workflows/security.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)

Cross-platform state, workspace, and SQLite/Protobuf/JSON artifact backup & migration CLI in **Bash** and **PowerShell** (Python 3 standard library only). Originally built to preserve **Antigravity IDE** workspaces, VS Code extension/editor state, local edit history, hot-exit backups, Antigravity 2.0 projects, and conversation metadata/search indexes after renaming or moving a project root directory:

- **Windows:** [`MnemoSync-Windows.ps1`](./MnemoSync-Windows.ps1)
- **Linux:** [`MnemoSync-Linux.sh`](./MnemoSync-Linux.sh)
- **macOS:** [`MnemoSync-MacOS.sh`](./MnemoSync-MacOS.sh)

## Table of Contents

- [How It Works](#how-it-works)
- [Example Dry-Run Output](#example-dry-run-output)
- [Features](#features)
- [Quick Start](#quick-start)
- [Overview & Scope of Changes](#overview--scope-of-changes)
- [Prerequisites](#prerequisites)
- [Parameter Reference](#parameter-reference)
- [Step-by-Step Execution Procedure](#step-by-step-execution-procedure)
  - [Step 1 — Close Antigravity & Rename the Folder on Disk](#step-1--close-antigravity--rename-the-folder-on-disk)
  - [Step 2 — Dry-Run (Preview)](#step-2--dry-run-preview)
  - [Step 3 — Apply Migration (`-Apply`)](#step-3--apply-migration--apply)
  - [Step 4 — Verify Results](#step-4--verify-results)
  - [Step 5 — Leftover Cleanup (`-Cleanup`)](#step-5--leftover-cleanup--cleanup)
- [Exit Codes](#exit-codes)
- [Backups, Automatic Rollback & Manual Recovery](#backups-automatic-rollback--manual-recovery)
- [Troubleshooting](#troubleshooting)
- [Known Limitations](#known-limitations)
- [Quick-Reference Cheat Sheet](#quick-reference-cheat-sheet)
- [License](#license)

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

- **Exact Platform Workspace Identity:** Computes the target `workspaceStorage/<md5>` hash the way Antigravity IDE does on each OS — lowercase-drive path + integer ms `birthtime` on Windows, path + `st_ino` on Linux, and path + integer ms `birthtime` on macOS — and writes a canonical `workspace.json`.
- **Full-Path Rewriting:** Matches the full old path (case-insensitively on Windows/macOS, case-sensitively on Linux) across raw paths, percent-encoded and double percent-encoded URIs, JSON-escaped paths, and recursive/base64-wrapped Protobuf wire messages.
- **Complete Storage Coverage:** Updates `workspaceStorage` (both single-folder and multi-root `.code-workspace` entries + files), `User/History` (VS Code Local History), `globalStorage` (`state.vscdb` + `storage.json`), `Backups` (`workspaces.json` + hot-exit `meta.json`), `.gemini/antigravity` & `.gemini/antigravity-ide` (`.db`, `.pb`, `.json`, `.md`, `.txt`, `.pbtxt`, including `conversation_summaries.db` `conversations_fts`), `.gemini/config/projects/*.json`, and `.gemini/projects.json`.
- **Overwrite Protection & Transactional Rollback:** Protects newer populated target `state.vscdb` files during re-apply unless `-OverwriteExistingState` / `--overwrite-existing-state` is passed, checks SQLite integrity before/after commits, and automatically restores per-file backups (`Migration_FileBackup_*`) on error alongside a full `User_AutoBackup_*` snapshot.
- **Optional On-Disk Rename (`-RenameOnDisk` / `--rename-on-disk`):** Validates Antigravity is closed, renames the project folder (including case-only renames on NTFS/APFS), migrates metadata, and rolls back the folder rename if anything fails.
- **Built-In Audit, Cleanup & Recovery:** Read-only `-Verify` / `--verify`, verification-gated `-Cleanup` / `--cleanup`, and one-command `-ListBackups` / `--list-backups` and `-Restore` / `--restore`.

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

# 3. Standalone verify, leftover cleanup, and backup restore
powershell -ExecutionPolicy Bypass -File .\MnemoSync-Windows.ps1 -NewProjectPath "$env:USERPROFILE\Downloads\Source-Code\new-project-name" -OldFolderName "old-project-name" -Verify
powershell -ExecutionPolicy Bypass -File .\MnemoSync-Windows.ps1 -NewProjectPath "$env:USERPROFILE\Downloads\Source-Code\new-project-name" -OldFolderName "old-project-name" -Cleanup -Apply
powershell -ExecutionPolicy Bypass -File .\MnemoSync-Windows.ps1 -ListBackups
```

### Linux (Bash)

```bash
chmod +x ./MnemoSync-Linux.sh

# 1. Dry-run preview
./MnemoSync-Linux.sh --new-project-path "$HOME/src/new-project-name" --old-folder-name "old-project-name"

# 2. Apply migration + automatic verification
./MnemoSync-Linux.sh --new-project-path "$HOME/src/new-project-name" --old-folder-name "old-project-name" --apply

# 3. Verify, cleanup, and backup restore
./MnemoSync-Linux.sh --new-project-path "$HOME/src/new-project-name" --old-folder-name "old-project-name" --verify
./MnemoSync-Linux.sh --new-project-path "$HOME/src/new-project-name" --old-folder-name "old-project-name" --cleanup --apply
./MnemoSync-Linux.sh --list-backups
```

### macOS (Terminal)

```bash
chmod +x ./MnemoSync-MacOS.sh

# 1. Dry-run preview
./MnemoSync-MacOS.sh --new-project-path "$HOME/Projects/new-project-name" --old-folder-name "old-project-name"

# 2. Apply migration + automatic verification
./MnemoSync-MacOS.sh --new-project-path "$HOME/Projects/new-project-name" --old-folder-name "old-project-name" --apply

# 3. Verify, cleanup, and backup restore
./MnemoSync-MacOS.sh --new-project-path "$HOME/Projects/new-project-name" --old-folder-name "old-project-name" --verify
./MnemoSync-MacOS.sh --new-project-path "$HOME/Projects/new-project-name" --old-folder-name "old-project-name" --cleanup --apply
./MnemoSync-MacOS.sh --list-backups
```

---

## Overview & Scope of Changes

When you rename or move a project directory, Antigravity stores workspace identity using an MD5 hash of the filesystem path concatenated with an OS-specific salt (lowercase-drive path + integer ms `birthtime` on Windows, path + `st_ino` on Linux, path + integer ms `birthtime` on macOS), plus URI and path references across VS Code state, hot-exit backups, protobuf blobs, and `.gemini` project/conversation files. Simply reopening the renamed folder causes Antigravity to treat it as a brand-new workspace or show a **"Different Workspace"** warning.

Each platform script preserves workspace state, extension state, sidebar entries, Antigravity 2.0 projects, and conversation metadata by matching the **full old path** (case-insensitively on Windows/macOS, case-sensitively on Linux except `projects.json`) across raw paths, percent-encoded and double percent-encoded URIs, JSON-escaped paths, and nested/base64-wrapped protobuf payloads, rewriting them to the new path.

### Locations Updated

| Target | Path (Windows example) | What Changes |
| --- | --- | --- |
| Workspace storage | `%APPDATA%\<AppDataFolderName>\User\workspaceStorage\<md5>` | Computes the IDE's target `<md5>` hash (for both folder and multi-root `.code-workspace` entries), creates canonical `workspace.json` (`file:///c%3A/...`, LF line endings), and copies state/extension data from the old hash folder unless target `state.vscdb` is newer and already populated. Also rewrites paths inside referenced `.code-workspace` files. |
| Global SQLite state | `%APPDATA%\<AppDataFolderName>\User\globalStorage\state.vscdb` | Updates `ItemTable` entries (such as `history.recentlyOpenedPathsList`, `antigravityUnifiedStateSync.sidebarWorkspaces` including nested base64 protobufs, terminal/extension history). Syncs `state.vscdb.backup` if present. |
| Workspace SQLite state | `%APPDATA%\<AppDataFolderName>\User\workspaceStorage\<md5>\state.vscdb` | Updates `ItemTable` entries referencing the old path and syncs `state.vscdb.backup` if present. |
| Local History | `%APPDATA%\<AppDataFolderName>\User\History\<hash>` | Migrates VS Code file timeline snapshots (`entries.json` `resource` URIs and files) into the new VS Code `stringHash` folder, merging entries if the target already exists. |
| Global JSON state | `%APPDATA%\<AppDataFolderName>\User\globalStorage\storage.json` | Traverses JSON and rewrites workspace/window path references. |
| Hot-exit backups | `%APPDATA%\<AppDataFolderName>\Backups\workspaces.json` & `Backups\<md5>\meta.json` | Updates `workspaces.json` and copies `Backups\<old_hash>` to `Backups\<new_hash>` (if not already present), rewriting `meta.json`. |
| Antigravity `.gemini` data | `%USERPROFILE%\.gemini\antigravity` & `%USERPROFILE%\.gemini\antigravity-ide` | Scans `.db` (SQLite tables plus `conversations_fts` in `conversation_summaries.db`), `.pb` (<= 50 MB), and `.json`, `.md`, `.txt`, `.pbtxt` (<= 10 MB). Skips `.system_generated`, `browser_recordings`, `tempmediastorage`, `node_modules`, `.git`, `cache`, `log`, `logs`, `bin`, `builtin`, `plugins`, `plugin_data`, `crashes`. |
| Antigravity 2.0 projects | `%USERPROFILE%\.gemini\config\projects\*.json` & `%USERPROFILE%\.gemini\projects.json` | Updates `projectResources` URIs, `permissionGrants` paths, project `name` (when matching the old folder name), and lowercase `projects.json` keys/values. |

---

## Prerequisites

- **OS & Script:**
  - **Windows:** [`MnemoSync-Windows.ps1`](./MnemoSync-Windows.ps1) (PowerShell / `powershell -ExecutionPolicy Bypass`)
  - **Linux:** [`MnemoSync-Linux.sh`](./MnemoSync-Linux.sh) (Bash, `${XDG_CONFIG_HOME:-$HOME/.config}/Antigravity IDE`)
  - **macOS:** [`MnemoSync-MacOS.sh`](./MnemoSync-MacOS.sh) (Bash/zsh, `~/Library/Application Support/Antigravity IDE`)
- **Python 3:** `python` / `py -3` (Windows) or `python3` (Linux/macOS) in `PATH` (standard library only — no third-party packages required).
- **External Terminal & Closed Apps (for write operations):**
  - Both the **Antigravity IDE** and the **Antigravity agent app** must be completely closed before running a migration dry-run/apply or `-Cleanup -Apply` / `--cleanup --apply`.
  - Run the script from an **external terminal** (not Antigravity's integrated terminal, because Antigravity processes will still be running).
  - **Exception (read-only modes):** `-Verify` / `--verify`, `-ListBackups` / `--list-backups`, `-Cleanup` / `--cleanup` *without* apply, and `-Restore` / `--restore` *without* apply are strictly read-only and are allowed while Antigravity is open (the script prints a `NOTE` reminding you that closing Antigravity yields the most reliable on-disk check).

### Pre-Flight Process & Lock Check

Before running a migration or cleanup apply on Windows, confirm no Antigravity processes or SQLite lock files remain:

```powershell
# 1. Must return nothing
Get-Process | Where-Object { $_.ProcessName -match "Antigravity" }

# 2. Must return nothing
Get-ChildItem -Path "$env:APPDATA\Antigravity IDE\User" -Recurse -Include "*.vscdb-wal", "*.vscdb-journal" -ErrorAction SilentlyContinue
```

---

## Parameter Reference

| Windows Parameter | POSIX Flag (Linux / macOS) | Type / Default | Required | Description |
| --- | --- | --- | --- | --- |
| `-NewProjectPath` | `--new-project-path` | `string` | Yes (Migrate) | Existing (already renamed/moved) project root directory, or the destination path when `-RenameOnDisk` / `--rename-on-disk` is set. |
| `-OldFolderName` | `--old-folder-name` | `string` | Yes (Migrate) | Old folder leaf name (e.g., `"old-name"`) or full old path (e.g., `"D:\OldParent\old-name"`). A leaf name is assumed to share the same parent directory as the new path. Case-only renames (e.g., `MyApp` -> `myapp`) are supported. |
| `-AppDataFolderName` | `--app-data-folder-name` | `string` (`"Antigravity IDE"`) | No | Subfolder under `%APPDATA%` (Windows), `${XDG_CONFIG_HOME:-$HOME/.config}` (Linux), or `~/Library/Application Support` (macOS). |
| `-Apply` | `--apply` | `switch` | No | Commits changes for migration, cleanup, or restore. Without it, runs as a read-only dry-run / preview. During migration, creates backups and runs the Verification Report automatically afterward. |
| `-Verify` | `--verify` | `switch` | No | Read-only audit that checks workspace hash, `workspace.json`, SQLite health and leftover old references, sidebar protobuf consistency, Local History, Antigravity 2.0 project link, and `.gemini` files. |
| `-Cleanup` | `--cleanup` | `switch` | No | Removes leftover old/duplicate `workspaceStorage` entries, migrated `Backups\<hash>` folders, and migrated `User\History` folders. Always runs verify first and refuses to delete if any check is `FAIL`. Never re-runs the migration itself. Preview by default; add apply to delete. |
| `-IncludeBackups` | `--include-backups` | `switch` | No | Used with cleanup: also includes aged script backups (`User_AutoBackup_*`, `Migration_FileBackup_*`, `.gemini\antigravity_AutoBackup_*`) older than `-KeepBackupDays` / `--keep-backup-days`. The newest backup of each kind is always kept. |
| `-KeepBackupDays` | `--keep-backup-days` | `int` (`7`, range `0`–`3650`) | No | Minimum age in days for `-IncludeBackups` / `--include-backups` to mark older backups for deletion. |
| `-OverwriteExistingState` | `--overwrite-existing-state` | `switch` | No | Forces copying old `workspaceStorage` state over a newer, already-populated target `state.vscdb`. By default, newer target UI state is protected from accidental re-apply overwrites. |
| `-RenameOnDisk` | `--rename-on-disk` | `switch` | No | Lets the script rename/move old folder -> new path on disk itself (after confirming Antigravity is closed and no SQLite locks exist), then migrates metadata. Rolls back the folder rename on failure. |
| `-ListBackups` | `--list-backups` | `switch` | Yes (ListBackups) | Lists available migration backup timestamps (`User_AutoBackup_*`, `Migration_FileBackup_*`, `antigravity_AutoBackup_*`) with sizes and manifest counts. Read-only. |
| `-Restore` | `--restore` | `switch` | Yes (Restore) | Restores a prior migration snapshot identified by `-BackupStamp` / `--backup-stamp`. Preview by default; add apply to commit. |
| `-BackupStamp` | `--backup-stamp` | `string` | Yes (Restore) | Backup timestamp (`yyyyMMdd_HHmmss`) to restore. |

### Disallowed Switch Combinations

The scripts immediately fail (`exit 1`) if you pass:

- `-Apply` / `--apply` together with `-Verify` / `--verify` (apply already runs verification after committing).
- `-Cleanup` / `--cleanup` together with `-Verify` / `--verify` (cleanup already runs verification first).
- `-IncludeBackups` / `--include-backups` without `-Cleanup` / `--cleanup`.
- `-ListBackups` / `--list-backups` together with `-Apply` / `--apply`.
- `-RenameOnDisk` / `--rename-on-disk` or `-OverwriteExistingState` / `--overwrite-existing-state` together with verify or cleanup.
- Mixing list-backups or restore with new-project-path / old-folder-name.

---

## Step-by-Step Execution Procedure

### Step 1 — Close Antigravity & Rename the Folder on Disk

1. Save any open files and close **all** Antigravity IDE windows and the Antigravity agent app (check the system tray / Task Manager / Activity Monitor for lingering `Antigravity` background processes).
2. Rename or move the project folder on disk (Explorer, `Rename-Item`, `Move-Item`, `mv`, etc.) — **or** leave it at the old path and add `-RenameOnDisk` / `--rename-on-disk` to Steps 2–3 so the script renames it safely for you.
   - If you have not renamed the folder yet and omit `-RenameOnDisk` / `--rename-on-disk`, dry-run/apply will refuse with: `The old path still exists on disk: ... Rename/move the folder first (or pass -RenameOnDisk).`
3. Open an **external** terminal and `cd` to the directory containing the script for your OS.

### Step 2 — Dry-Run (Preview)

Always preview first (omit `-Apply` / `--apply`). Nothing on disk is modified.

**Same-parent rename** (only the folder name changed):

```powershell
powershell -ExecutionPolicy Bypass -File .\MnemoSync-Windows.ps1 `
  -NewProjectPath "$env:USERPROFILE\Downloads\Source-Code\new-project-name" `
  -OldFolderName "old-project-name"
```

**Cross-parent move** (project moved to a different parent directory — pass the full old path):

```powershell
powershell -ExecutionPolicy Bypass -File .\MnemoSync-Windows.ps1 `
  -NewProjectPath "D:\Repos\new-project-name" `
  -OldFolderName "C:\OldFolder\old-project-name"
```

**Case-only rename** (e.g., `MyProject` -> `myproject` on Windows/macOS):

```powershell
powershell -ExecutionPolicy Bypass -File .\MnemoSync-Windows.ps1 `
  -NewProjectPath "C:\Repos\myproject" `
  -OldFolderName "MyProject"
```

#### What to Inspect in Dry-Run Output

Look for these tags in stdout before committing:

- `[Workspace]` — Shows `Source hash folder`, `Target hash folder` (or `Created target hash`), and `Copy state & extensions`. If an earlier broken run created an unused hash directory for the new folder, you will see `Ignoring entries for the new folder under unused hashes: ...`.
- `[Backups]` — Shows hot-exit backup folder migration (`Backups\<old_hash> -> Backups\<new_hash>`), if present.
- `[SQLite]` — Lists every database table/column/key to be updated (both `AppData` `state.vscdb` and `.gemini` `conversations\*.db`).
- `[JSON]` — `globalStorage/storage.json` and `Backups/workspaces.json`.
- `[Protobuf]` / `[Project]` / `[Metadata]` — `.pb`, Antigravity 2.0 project `.json`, `projects.json`, and text/markdown files under `.gemini`.
- Footer: `Items to update: <N>` and `Status: DRY RUN COMPLETE (re-run with -Apply to commit changes)`.

### Step 3 — Apply Migration (`-Apply`)

With Antigravity still completely closed, add `-Apply` (or `--apply` on Linux/macOS):

```powershell
powershell -ExecutionPolicy Bypass -File .\MnemoSync-Windows.ps1 `
  -NewProjectPath "$env:USERPROFILE\Downloads\Source-Code\new-project-name" `
  -OldFolderName "old-project-name" `
  -Apply
```

#### What Happens During `-Apply`

1. **Full `User` directory snapshot:** Copies `User` to `User_AutoBackup_<yyyyMMdd_HHmmss>`.
2. **Per-file backups:** Every individual file modified (including SQLite DBs via `sqlite3.Connection.backup()` and files under `.gemini`) is backed up into `Migration_FileBackup_<yyyyMMdd_HHmmss>` with an append-only `manifest.jsonl`.
3. **Workspace & Backups copy:** Creates the target `workspaceStorage\<md5>` and canonical `workspace.json` if missing, copies state/extension data, and copies hot-exit `Backups\<old_hash>`.
4. **Transactional SQLite updates:** Runs `PRAGMA integrity_check` before and after `BEGIN IMMEDIATE ... COMMIT`, executes `PRAGMA wal_checkpoint(TRUNCATE)`, and refreshes `state.vscdb.backup` if it exists.
5. **Automatic post-apply verification:** Runs the read-only Verification Report immediately after `Status: APPLIED SUCCESSFULLY`. Expect roughly 30 seconds total depending on the size of `.gemini/antigravity/conversations`.

> [!NOTE]
> If any unexpected exception occurs during `-Apply` / `--apply`, the engine automatically deletes newly tracked directories/files and restores every backed-up file from `Migration_FileBackup_<stamp>`.

### Step 4 — Verify Results

#### 4A. Automated Verification (`-Verify`)

Apply runs this automatically at the end, and you can re-run it standalone at any time (even while Antigravity is running):

```powershell
powershell -ExecutionPolicy Bypass -File .\MnemoSync-Windows.ps1 `
  -NewProjectPath "$env:USERPROFILE\Downloads\Source-Code\new-project-name" `
  -OldFolderName "old-project-name" `
  -Verify
```

#### Interpreting the Verification Report

| Check / Status | Meaning | Action Needed |
| --- | --- | --- |
| `[PASS] Workspace storage exists under the hash the IDE computes for the new folder` | The folder exists at the exact MD5 hash Antigravity calculates from path + OS salt. | None. |
| `[PASS] workspace.json points to the new folder (canonical URI)` | `workspace.json` matches the canonical URI form. (`[WARN]` if path matches but URI formatting is non-canonical; `[FAIL]` if wrong/missing.) | Re-run with apply if `[FAIL]`. |
| `[PASS] Workspace state database is healthy` / `no references to the old path` | `state.vscdb` passes `PRAGMA integrity_check` and has no leftover old-path entries. | Re-run with apply if `[FAIL]`. |
| `[PASS] Global state database is healthy` / `no references to the old path` | `globalStorage\state.vscdb` passes integrity check and has no old-path references. | Re-run with apply if `[FAIL]`. |
| `[PASS] New folder is in the recently-opened list` | `history.recentlyOpenedPathsList` contains the new path. (`[WARN]` if the folder hasn't been opened once yet.) | Open the folder once in Antigravity if `[WARN]`. |
| `[PASS] Sidebar workspace list is valid and lists the new folder consistently` | `sidebarWorkspaces` protobuf is valid and updated in **both** plain text and nested base64 entries. (`[FAIL]` if corrupted or only one copy updated.) | Re-run with apply if `[FAIL]`. |
| `[PASS] storage.json and hot-exit Backups contain no references to the old path` | `globalStorage\storage.json` and `Backups\workspaces.json` are clean. | Re-run with apply if `[FAIL]`. |
| `[PASS] An Antigravity project is linked to the new folder` | Found one `.gemini/config/projects/*.json` pointing to the new folder. (`[WARN]` if none or multiple.) | Expected `[WARN]` if the folder was never added as an Antigravity 2.0 project. |
| `[PASS] Project files ...` / `Workspace summary/index files ...` | No old path references remain in `config/projects`, `projects.json`, `.pb`, `agyhub*`, or `antigravity_state*`. | Re-run with apply if `[FAIL]`. |
| `[WARN] N conversation/metadata entries still mention the old path` | Old path strings still appear in conversation DBs or `.md`/`.txt` metadata (often chat messages quoting the old path). | Informational only; does not fail verification. |
| `[INFO] Extra workspace entries ...` / `Old workspace entry still on disk` | Harmless duplicate hash folder or old workspace safety copy still on disk. | Remove with cleanup once satisfied. |

**Verdicts:**

- `VERIFIED - all checks passed.` (`exit 0`)
- `VERIFIED with N warning(s) - the workspace link is intact; warnings are informational.` (`exit 0`)
- `NOT VERIFIED - N check(s) failed. Re-run with -Apply (Antigravity closed), then -Verify again.` (`exit 2`)

#### 4B. Visual Confirmation in Antigravity

Reopen the renamed folder in Antigravity and confirm:

1. **No "Different Workspace" warning** appears.
2. **Restored IDE state:** Previous open tabs, panel layout, and extension workspace state are intact.
3. **Sidebar & Recents:** The workspace appears under its new name/path in the sidebar and Recently Opened list.
4. **Projects & Conversations:** Your Antigravity 2.0 project and prior conversation threads remain linked to the renamed folder.

### Step 5 — Leftover Cleanup (`-Cleanup`)

After confirming everything works in Antigravity, use `-Cleanup` / `--cleanup` to safely remove old/stale workspace folders left behind on disk.

#### 5A. Preview Cleanup (Read-Only)

```powershell
powershell -ExecutionPolicy Bypass -File .\MnemoSync-Windows.ps1 `
  -NewProjectPath "$env:USERPROFILE\Downloads\Source-Code\new-project-name" `
  -OldFolderName "old-project-name" `
  -Cleanup
```

To also preview pruning aged backup directories created by the script:

```powershell
powershell -ExecutionPolicy Bypass -File .\MnemoSync-Windows.ps1 `
  -NewProjectPath "$env:USERPROFILE\Downloads\Source-Code\new-project-name" `
  -OldFolderName "old-project-name" `
  -Cleanup -IncludeBackups -KeepBackupDays 7
```

#### 5B. Execute Cleanup (`-Cleanup -Apply`)

Close Antigravity completely, then add `-Apply`:

```powershell
powershell -ExecutionPolicy Bypass -File .\MnemoSync-Windows.ps1 `
  -NewProjectPath "$env:USERPROFILE\Downloads\Source-Code\new-project-name" `
  -OldFolderName "old-project-name" `
  -Cleanup -Apply
```

With optional backup pruning:

```powershell
powershell -ExecutionPolicy Bypass -File .\MnemoSync-Windows.ps1 `
  -NewProjectPath "$env:USERPROFILE\Downloads\Source-Code\new-project-name" `
  -OldFolderName "old-project-name" `
  -Cleanup -Apply -IncludeBackups -KeepBackupDays 7
```

#### What `-Cleanup` Targets & Safety Rails

- **Targets removed:**
  1. `User/workspaceStorage/<old_hash>` (old workspace entry whose state was migrated).
  2. `User/workspaceStorage/<stale_hash>` (any unused hash folder pointing to the new path, such as leftovers from earlier runs).
  3. `Backups/<hash>` for those removed entries — **only if** `Backups/<live_hash>` exists on disk; otherwise `[KEEP]` is printed so unsaved hot-exit files are never lost.
  4. `User/History/<old_hash>` (migrated Local History folder when the target copy exists).
  5. *(Only when `-IncludeBackups` / `--include-backups` is passed)* `User_AutoBackup_<stamp>`, `Migration_FileBackup_<stamp>`, and `.gemini/antigravity_AutoBackup_<stamp>` older than `-KeepBackupDays` / `--keep-backup-days`.
- **Built-in safety rails:**
  - **Verification gate:** Runs verify first and **refuses** to delete anything (`exit 2`) if any check reports `FAIL`.
  - **Never re-runs migration:** Prevents overwriting newer workspace state accumulated after reopening the project.
  - **Live entry protection:** Enforces exact parent directory, 32-char hex or backup-timestamp regex match, non-symlink check, and explicitly forbids deleting `exp_dir` (the live target hash).
  - **Newest backup retention:** Even with `-IncludeBackups -KeepBackupDays 0`, the newest backup of each type (`User_AutoBackup`, `Migration_FileBackup`, `antigravity_AutoBackup`) is always kept (`[KEEP]`).

---

## Exit Codes

| Exit Code | Meaning |
| --- | --- |
| `0` | Success (dry-run completed, apply succeeded and verified, verify passed with 0 `FAIL`s, or cleanup preview/deletion succeeded). |
| `1` | Input validation error, disallowed parameter combination, Antigravity still running / SQLite lock files present (on write runs), Python missing, unhandled exception, or one or more cleanup deletions failed. |
| `2` | Verification reported one or more `FAIL` checks (either during verify, post-apply verification, or the cleanup safety gate where cleanup was refused). |

---

## Backups, Automatic Rollback & Manual Recovery

### Backup Artifacts Created by `-Apply`

1. **`<AppDataRoot>/User_AutoBackup_<yyyyMMdd_HHmmss>/`**
   Full recursive copy of the `User` directory taken before any edits.
2. **`<AppDataRoot>/Migration_FileBackup_<yyyyMMdd_HHmmss>/`**
   Contains numbered copies (`00001_state.vscdb`, `00002_storage.json`, etc.) of every individual file modified (including `.gemini` DBs, `.pb`, and `.json` files) plus `manifest.jsonl` recording each original path (`{"orig": "...", "backup": "..."}`) and newly created path (`{"created": "..."}`).

### Automatic Rollback

If a runtime error occurs inside the Python engine during apply:

- All files recorded in `manifest.jsonl` are restored in reverse order (after removing any `-wal`, `-shm`, or `-journal` sidecars).
- Any newly created files/directories tracked during the run are deleted.
- Check the console output to confirm `[Rollback] Original state restored.`

### One-Command Recovery (`-ListBackups` & `-Restore`)

1. **List available backup timestamps** (read-only):

   ```powershell
   powershell -ExecutionPolicy Bypass -File .\MnemoSync-Windows.ps1 -ListBackups
   ```

2. **Preview what `-Restore` will revert** (read-only):

   ```powershell
   powershell -ExecutionPolicy Bypass -File .\MnemoSync-Windows.ps1 -Restore -BackupStamp 20261126_120000
   ```

3. **Close Antigravity completely and restore:**

   ```powershell
   powershell -ExecutionPolicy Bypass -File .\MnemoSync-Windows.ps1 -Restore -BackupStamp 20261126_120000 -Apply
   ```

   Restore replaces `User` from `User_AutoBackup_<stamp>`, replays non-`User` files (such as `.gemini` and `Backups`) from `Migration_FileBackup_<stamp>/manifest.jsonl`, removes newly tracked files/folders, and runs `PRAGMA integrity_check` on every restored database.

### Manual Recovery

If you prefer to revert a migration manually without `-Restore`:

1. **Close Antigravity completely** (confirm via Task Manager / `Get-Process` / `ps`).
2. **Restore the `User` directory** from `User_AutoBackup_<stamp>`:

   ```powershell
   $stamp = "20261125_210000"  # replace with your backup timestamp
   $appRoot = "$env:APPDATA\Antigravity IDE"
   Remove-Item -LiteralPath "$appRoot\User" -Recurse -Force
   Copy-Item -LiteralPath "$appRoot\User_AutoBackup_$stamp" -Destination "$appRoot\User" -Recurse -Force
   ```

3. **Restore `.gemini` (and any other) modified files** from `Migration_FileBackup_<stamp>/manifest.jsonl`:

   ```powershell
   $stamp = "20261125_210000"  # replace with your backup timestamp
   $bakDir = "$env:APPDATA\Antigravity IDE\Migration_FileBackup_$stamp"
   $lines = Get-Content -LiteralPath "$bakDir\manifest.jsonl"
   [array]::Reverse($lines)
   foreach ($line in $lines) {
       $entry = $line | ConvertFrom-Json
       if ($entry.orig -and $entry.backup) {
           foreach ($ext in "-wal", "-shm", "-journal") {
               Remove-Item -LiteralPath ($entry.orig + $ext) -Force -ErrorAction SilentlyContinue
           }
           Copy-Item -LiteralPath $entry.backup -Destination $entry.orig -Force
       } elseif ($entry.created -and (Test-Path -LiteralPath $entry.created)) {
           Remove-Item -LiteralPath $entry.created -Recurse -Force
       }
   }
   ```

4. If you also ran cleanup apply after migrating, the old `workspaceStorage/<old_hash>` is still preserved inside `User_AutoBackup_<stamp>/workspaceStorage/`.

---

## Troubleshooting

| Symptom / Error | Cause & Resolution |
| --- | --- |
| `ERROR: Antigravity is currently running...` | Close all IDE and agent app windows, end remaining `Antigravity` tasks in Task Manager / Activity Monitor, and run the script from an external terminal. |
| `ERROR: Active SQLite lock files (.vscdb-wal / .vscdb-journal) found.` | Antigravity recently closed or left a background worker holding a SQLite WAL/journal file. Wait a few seconds or terminate remaining `Antigravity` processes, then verify no `.vscdb-wal` / `.vscdb-journal` files remain before retrying. |
| `ERROR: The old path still exists on disk: ...` | Rename or move the project folder on disk **first**, then run the script against the new path (or pass `-RenameOnDisk` / `--rename-on-disk`). |
| `ERROR: Python 3 is required in PATH...` | Install Python 3 and ensure `python` / `py -3` (Windows) or `python3` (Linux/macOS) resolves in `PATH`. |
| `Multiple vanished workspaceStorage folders match '<name>'` | Two or more missing workspaces share the same leaf folder name. Pass the **full old path** as `-OldFolderName` / `--old-folder-name`. |
| `[Workspace] No source workspaceStorage folder matched ...` | Verify the old folder name spelling, or pass the full old path if the folder was moved from another parent directory. Check `User/workspaceStorage/*/workspace.json`. |
| Opened the renamed folder *before* running the script | Still recoverable: close Antigravity and run apply normally. The script copies your old workspace state into the target hash folder (keeping `workspace.json`) and ignores/flags any mismatched hash folders for cleanup. |
| `NOT VERIFIED - N check(s) failed` (`exit 2`) after apply | Review the `[FAIL]` lines in the Verification Report. Most commonly Antigravity was open or a file was locked; close Antigravity and re-run apply, then verify again. |
| PowerShell blocks running `.ps1` (`ExecutionPolicy`) | Invoke with `powershell -ExecutionPolicy Bypass -File .\MnemoSync-Windows.ps1 ...`. |

---

## Known Limitations

- **Compressed or encrypted blobs:** Binary payloads that are compressed or encrypted cannot be decoded as protobuf or UTF-8 text and are left untouched.
- **SQLite special tables skipped:** `sqlite_*` internal tables, `WITHOUT ROWID` tables, and generic `VIRTUAL TABLE`s are skipped (except `conversations_fts` in `conversation_summaries.db`, whose `workspace` and `project` columns are updated and integrity-checked).
- **`.gemini` file size caps:** Protobuf `.pb` files larger than **50 MB** and `.json`/`.md`/`.txt`/`.pbtxt` files larger than **10 MB** are skipped during `.gemini` scanning.
- **Platform separation:** Each OS has its own native script ([`MnemoSync-Windows.ps1`](./MnemoSync-Windows.ps1) for Windows, [`MnemoSync-Linux.sh`](./MnemoSync-Linux.sh) for Linux, and [`MnemoSync-MacOS.sh`](./MnemoSync-MacOS.sh) for macOS) and must be executed on its matching OS.

---

## Quick-Reference Cheat Sheet

### Windows (`MnemoSync-Windows.ps1`)

```powershell
# 1. Dry-run preview (Antigravity closed)
powershell -ExecutionPolicy Bypass -File .\MnemoSync-Windows.ps1 -NewProjectPath "$env:USERPROFILE\Downloads\Source-Code\new-name" -OldFolderName "old-name"

# 2. Apply migration + automatic verification (Antigravity closed)
powershell -ExecutionPolicy Bypass -File .\MnemoSync-Windows.ps1 -NewProjectPath "$env:USERPROFILE\Downloads\Source-Code\new-name" -OldFolderName "old-name" -Apply

# 2b. Rename on disk AND migrate in one step (Antigravity closed)
powershell -ExecutionPolicy Bypass -File .\MnemoSync-Windows.ps1 -NewProjectPath "$env:USERPROFILE\Downloads\Source-Code\new-name" -OldFolderName "old-name" -RenameOnDisk -Apply

# 3. Standalone verification (read-only, safe anytime)
powershell -ExecutionPolicy Bypass -File .\MnemoSync-Windows.ps1 -NewProjectPath "$env:USERPROFILE\Downloads\Source-Code\new-name" -OldFolderName "old-name" -Verify

# 4. Leftover cleanup preview (read-only)
powershell -ExecutionPolicy Bypass -File .\MnemoSync-Windows.ps1 -NewProjectPath "$env:USERPROFILE\Downloads\Source-Code\new-name" -OldFolderName "old-name" -Cleanup

# 5. Delete verified leftovers + prune script backups older than 7 days (Antigravity closed)
powershell -ExecutionPolicy Bypass -File .\MnemoSync-Windows.ps1 -NewProjectPath "$env:USERPROFILE\Downloads\Source-Code\new-name" -OldFolderName "old-name" -Cleanup -Apply -IncludeBackups -KeepBackupDays 7

# 6. List backups and restore a prior migration snapshot (Antigravity closed for -Apply)
powershell -ExecutionPolicy Bypass -File .\MnemoSync-Windows.ps1 -ListBackups
powershell -ExecutionPolicy Bypass -File .\MnemoSync-Windows.ps1 -Restore -BackupStamp 20261126_120000 -Apply
```

### Linux & macOS (`--long-flag` Equivalents)

The Linux and macOS shell scripts share identical CLI flags and workflow. Make them executable once (`chmod +x *.sh`), ensure Antigravity is closed for write commands, and pass:

| Property | Linux (`MnemoSync-Linux.sh`) | macOS (`MnemoSync-MacOS.sh`) |
| --- | --- | --- |
| Data root | `${XDG_CONFIG_HOME:-$HOME/.config}/Antigravity IDE` | `$HOME/Library/Application Support/Antigravity IDE` |
| Workspace hash salt | Directory inode (`st_ino`) | Creation time in integer ms (`birthtime`) |
| Path matching | Case-sensitive (except `~/.gemini/projects.json`) | Case-insensitive |
| CLI flags | `--new-project-path`, `--old-folder-name`, `--app-data-folder-name`, `--apply`, `--verify`, `--cleanup`, `--include-backups`, `--keep-backup-days`, `--overwrite-existing-state`, `--rename-on-disk`, `--list-backups`, `--restore`, `--backup-stamp` | Same `--long-flag` interface as Linux |

```bash
# Linux (or replace with ./MnemoSync-MacOS.sh on macOS)
chmod +x ./MnemoSync-Linux.sh
./MnemoSync-Linux.sh --new-project-path "$HOME/src/new-name" --old-folder-name "old-name"
./MnemoSync-Linux.sh --new-project-path "$HOME/src/new-name" --old-folder-name "old-name" --apply
./MnemoSync-Linux.sh --new-project-path "$HOME/src/new-name" --old-folder-name "old-name" --verify
./MnemoSync-Linux.sh --new-project-path "$HOME/src/new-name" --old-folder-name "old-name" --cleanup --apply
./MnemoSync-Linux.sh --list-backups
./MnemoSync-Linux.sh --restore --backup-stamp 20261126_120000 --apply
```

## License

Licensed under the [MIT License](./LICENSE).
