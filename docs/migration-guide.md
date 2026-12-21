# Migration, Verification & Cleanup Guide

Complete step-by-step procedure for migrating a renamed or moved Antigravity workspace, interpreting verification results, and safely cleaning up leftover entries.

See [Usage & Parameters](./usage.md) for prerequisites and full CLI flags, and [Backups & Recovery](./recovery.md) if you need to revert changes.

## Step 1 — Close Antigravity & Rename the Folder on Disk

1. Save any open files and close **all** Antigravity IDE windows and the Antigravity agent app (check the system tray / Task Manager / Activity Monitor for lingering `Antigravity` background processes).
2. Rename or move the project folder on disk (Explorer, `Rename-Item`, `Move-Item`, `mv`, etc.) — **or** leave it at the old path and add `-RenameOnDisk` / `--rename-on-disk` to Steps 2–3 so the script renames it safely for you.
   - If you have not renamed the folder yet and omit `-RenameOnDisk` / `--rename-on-disk`, dry-run/apply will refuse with: `The old path still exists on disk: ... Rename/move the folder first (or pass -RenameOnDisk).`
3. Open an **external** terminal and `cd` to the directory containing the script for your OS.

## Step 2 — Dry-Run (Preview)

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

### What to Inspect in Dry-Run Output

Look for these tags in stdout before committing:

- `[Workspace]` — Shows `Source hash folder`, `Target hash folder` (or `Created target hash`), and `Copy state & extensions`. If an earlier broken run created an unused hash directory for the new folder, you will see `Ignoring entries for the new folder under unused hashes: ...`.
- `[Backups]` — Shows hot-exit backup folder migration (`Backups\<old_hash> -> Backups\<new_hash>`), if present.
- `[SQLite]` — Lists every database table/column/key to be updated (both `AppData` `state.vscdb` and `.gemini` `conversations\*.db`).
- `[JSON]` — `globalStorage/storage.json` and `Backups/workspaces.json`.
- `[Protobuf]` / `[Project]` / `[Metadata]` — `.pb`, Antigravity 2.0 project `.json`, `projects.json`, and text/markdown files under `.gemini`.
- Footer: `Items to update: <N>` and `Status: DRY RUN COMPLETE (re-run with -Apply to commit changes)`.

## Step 3 — Apply Migration (`-Apply`)

With Antigravity still completely closed, add `-Apply` (or `--apply` on Linux/macOS):

```powershell
powershell -ExecutionPolicy Bypass -File .\MnemoSync-Windows.ps1 `
  -NewProjectPath "$env:USERPROFILE\Downloads\Source-Code\new-project-name" `
  -OldFolderName "old-project-name" `
  -Apply
```

### What Happens During `-Apply`

1. **Full `User` directory snapshot:** Copies `User` to `User_AutoBackup_<yyyyMMdd_HHmmss>`.
2. **Per-file backups:** Every individual file modified (including SQLite DBs via `sqlite3.Connection.backup()` and files under `.gemini`) is backed up into `Migration_FileBackup_<yyyyMMdd_HHmmss>` with an append-only `manifest.jsonl`.
3. **Workspace & Backups copy:** Creates the target `workspaceStorage\<md5>` and canonical `workspace.json` if missing, copies state/extension data, and copies hot-exit `Backups\<old_hash>`.
4. **Transactional SQLite updates:** Runs `PRAGMA integrity_check` before and after `BEGIN IMMEDIATE ... COMMIT`, executes `PRAGMA wal_checkpoint(TRUNCATE)`, and refreshes `state.vscdb.backup` if it exists.
5. **Automatic post-apply verification:** Runs the read-only Verification Report immediately after `Status: APPLIED SUCCESSFULLY`. Expect roughly 30 seconds total depending on the size of `.gemini/antigravity/conversations`.

> [!NOTE]
> If any unexpected exception occurs during `-Apply` / `--apply`, the engine automatically deletes newly tracked directories/files and restores every backed-up file from `Migration_FileBackup_<stamp>`.

## Step 4 — Verify Results

### 4A. Automated Verification (`-Verify`)

Apply runs this automatically at the end, and you can re-run it standalone at any time (even while Antigravity is running):

```powershell
powershell -ExecutionPolicy Bypass -File .\MnemoSync-Windows.ps1 `
  -NewProjectPath "$env:USERPROFILE\Downloads\Source-Code\new-project-name" `
  -OldFolderName "old-project-name" `
  -Verify
```

### Interpreting the Verification Report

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

### 4B. Visual Confirmation in Antigravity

Reopen the renamed folder in Antigravity and confirm:

1. **No "Different Workspace" warning** appears.
2. **Restored IDE state:** Previous open tabs, panel layout, and extension workspace state are intact.
3. **Sidebar & Recents:** The workspace appears under its new name/path in the sidebar and Recently Opened list.
4. **Projects & Conversations:** Your Antigravity 2.0 project and prior conversation threads remain linked to the renamed folder.

## Step 5 — Leftover Cleanup (`-Cleanup`)

After confirming everything works in Antigravity, use `-Cleanup` / `--cleanup` to safely remove old/stale workspace folders left behind on disk.

### 5A. Preview Cleanup (Read-Only)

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

### 5B. Execute Cleanup (`-Cleanup -Apply`)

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

### What `-Cleanup` Targets & Safety Rails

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

## Exit Codes

| Exit Code | Meaning |
| --- | --- |
| `0` | Success (dry-run completed, apply succeeded and verified, verify passed with 0 `FAIL`s, or cleanup preview/deletion succeeded). |
| `1` | Input validation error, disallowed parameter combination, Antigravity still running / SQLite lock files present (on write runs), Python missing, unhandled exception, or one or more cleanup deletions failed. |
| `2` | Verification reported one or more `FAIL` checks (either during verify, post-apply verification, or the cleanup safety gate where cleanup was refused). |
