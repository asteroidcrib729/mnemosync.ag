# Usage, Prerequisites & Parameter Reference

Prerequisites, pre-flight checks, complete CLI parameter reference, and quick-reference cheat sheet for Windows, Linux, and macOS.

## Prerequisites

- **OS & Script:**
  - **Windows:** [`MnemoSync-Windows.ps1`](../MnemoSync-Windows.ps1) (PowerShell / `powershell -ExecutionPolicy Bypass`)
  - **Linux:** [`MnemoSync-Linux.sh`](../MnemoSync-Linux.sh) (Bash, `${XDG_CONFIG_HOME:-$HOME/.config}/Antigravity IDE`)
  - **macOS:** [`MnemoSync-MacOS.sh`](../MnemoSync-MacOS.sh) (Bash/zsh, `~/Library/Application Support/Antigravity IDE`)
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

The Linux and macOS shell scripts share identical CLI flags and workflow. Make them executable once (`chmod +x *.sh`), ensure Antigravity is closed for write commands, and run:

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

For OS hash salts and path-matching differences, see [Architecture, Scope & Limitations](./architecture.md#platform-differences).
