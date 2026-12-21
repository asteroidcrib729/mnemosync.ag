# Backups, Automatic Rollback & Recovery

How `mnemosync.ag` snapshots data before committing changes, rolls back automatically on errors, and supports both one-command and manual recovery.

## Backup Artifacts Created by `-Apply`

1. **`<AppDataRoot>/User_AutoBackup_<yyyyMMdd_HHmmss>/`**
   Full recursive copy of the `User` directory taken before any edits.
2. **`<AppDataRoot>/Migration_FileBackup_<yyyyMMdd_HHmmss>/`**
   Contains numbered copies (`00001_state.vscdb`, `00002_storage.json`, etc.) of every individual file modified (including `.gemini` DBs, `.pb`, and `.json` files) plus `manifest.jsonl` recording each original path (`{"orig": "...", "backup": "..."}`) and newly created path (`{"created": "..."}`).

## Automatic Rollback

If a runtime error occurs inside the Python engine during apply:

- All files recorded in `manifest.jsonl` are restored in reverse order (after removing any `-wal`, `-shm`, or `-journal` sidecars).
- Any newly created files/directories tracked during the run are deleted.
- Check the console output to confirm `[Rollback] Original state restored.`

## One-Command Recovery (`-ListBackups` & `-Restore`)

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

On Linux/macOS, use `--list-backups`, `--restore --backup-stamp <yyyyMMdd_HHmmss>`, and `--apply`.

Restore replaces `User` from `User_AutoBackup_<stamp>`, replays non-`User` files (such as `.gemini` and `Backups`) from `Migration_FileBackup_<stamp>/manifest.jsonl`, removes newly tracked files/folders, and runs `PRAGMA integrity_check` on every restored database.

## Manual Recovery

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
