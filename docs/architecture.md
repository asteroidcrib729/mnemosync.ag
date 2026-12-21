# Architecture, Scope & Limitations

Technical overview of how `mnemosync.ag` preserves workspace identity, state, and metadata across Windows, Linux, and macOS.

For step-by-step usage, see [Migration Guide](./migration-guide.md) and [Usage & Parameters](./usage.md).

## Overview & Scope of Changes

When you rename or move a project directory, Antigravity stores workspace identity using an MD5 hash of the filesystem path concatenated with an OS-specific salt (lowercase-drive path + integer ms `birthtime` on Windows, path + `st_ino` on Linux, path + integer ms `birthtime` on macOS), plus URI and path references across VS Code state, hot-exit backups, protobuf blobs, and `.gemini` project/conversation files. Simply reopening the renamed folder causes Antigravity to treat it as a brand-new workspace or show a **"Different Workspace"** warning.

Each platform script preserves workspace state, extension state, sidebar entries, Antigravity 2.0 projects, and conversation metadata by matching the **full old path** (case-insensitively on Windows/macOS, case-sensitively on Linux except `projects.json`) across raw paths, percent-encoded and double percent-encoded URIs, JSON-escaped paths, and nested/base64-wrapped protobuf payloads, rewriting them to the new path.

## Locations Updated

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

## Platform Differences

| Property | Windows (`MnemoSync-Windows.ps1`) | Linux (`MnemoSync-Linux.sh`) | macOS (`MnemoSync-MacOS.sh`) |
| --- | --- | --- | --- |
| Data root | `%APPDATA%\Antigravity IDE` | `${XDG_CONFIG_HOME:-$HOME/.config}/Antigravity IDE` | `$HOME/Library/Application Support/Antigravity IDE` |
| Workspace hash salt | Lowercase-drive path + integer ms `birthtime` | Path + directory inode (`st_ino`) | Path + integer ms `birthtime` |
| Path matching | Case-insensitive | Case-sensitive (except `~/.gemini/projects.json`) | Case-insensitive |
| CLI style | PowerShell `-PascalCase` parameters | POSIX `--kebab-case` flags | POSIX `--kebab-case` flags |

## Known Limitations

- **Compressed or encrypted blobs:** Binary payloads that are compressed or encrypted cannot be decoded as protobuf or UTF-8 text and are left untouched.
- **SQLite special tables skipped:** `sqlite_*` internal tables, `WITHOUT ROWID` tables, and generic `VIRTUAL TABLE`s are skipped (except `conversations_fts` in `conversation_summaries.db`, whose `workspace` and `project` columns are updated and integrity-checked).
- **`.gemini` file size caps:** Protobuf `.pb` files larger than **50 MB** and `.json`/`.md`/`.txt`/`.pbtxt` files larger than **10 MB** are skipped during `.gemini` scanning.
- **Platform separation:** Each OS has its own native script ([`MnemoSync-Windows.ps1`](../MnemoSync-Windows.ps1) for Windows, [`MnemoSync-Linux.sh`](../MnemoSync-Linux.sh) for Linux, and [`MnemoSync-MacOS.sh`](../MnemoSync-MacOS.sh) for macOS) and must be executed on its matching OS.
