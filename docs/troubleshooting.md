# Troubleshooting

Common errors, symptoms, and resolutions when running `MnemoSync-Windows.ps1`, `MnemoSync-Linux.sh`, or `MnemoSync-MacOS.sh`.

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

For restoring a previous state after an error, see [Backups, Automatic Rollback & Recovery](./recovery.md).
