# Contributing

Thank you for contributing to `mnemosync.ag`.

## Repository Layout

- `MnemoSync-Windows.ps1` — Native Windows PowerShell + embedded Python 3 engine (CRLF line endings).
- `MnemoSync-Linux.sh` — Native Linux Bash + embedded Python 3 engine (LF, executable `0755`).
- `MnemoSync-MacOS.sh` — Native macOS Bash/zsh + embedded Python 3 engine (LF, executable `0755`).
- `tests/test_migration.py` — Automated regression tests for Windows.
- `tests/test_posix_migration.py` — Static cross-platform tests plus native Linux and macOS end-to-end tests.
- `README.md` — Concise project overview, quick start, and documentation index.
- `docs/` — Topic-based guides (architecture, usage/parameters, migration guide, recovery, troubleshooting).

## Contribution Guidelines

1. **Preserve line endings and file modes.** Follow `.editorconfig` and `.gitattributes`:
   - `*.ps1`: CRLF
   - `*.sh`, `*.py`, `*.md`, `*.yml`, `*.json`, `*.jsonc`, `*.toml`: LF
   - `MnemoSync-Linux.sh` and `MnemoSync-MacOS.sh`: executable bit (`100755`)
2. **Maintain cross-OS parity where applicable.** Changes to migration behavior, path rewriting, verification, backup/restore, or CLI flags should be reflected consistently across the affected OS scripts and tests.
3. **Zero third-party runtime dependencies.** The migration scripts and embedded Python engines must rely strictly on the Python 3 standard library and built-in OS tools.
4. **Add regression coverage.** Add or update tests in `tests/` for bug fixes and new features.
5. **Keep changes scoped and clean.** Never commit personal paths, SQLite databases, backup directories, or secrets.

## Local Checks

Run the checks matching your platform before opening a pull request:

### Python Tests & Ruff

```bash
python3 -m unittest discover -s tests -v   # Use `python` on Windows
ruff check tests/
```

### Markdown Lint

```bash
npx --yes markdownlint-cli2 "**/*.md" "LICENSE" "!node_modules/**"
```

### PowerShell (Windows)

```powershell
$ps = (Resolve-Path '.\MnemoSync-Windows.ps1').Path
$parseErrors = $null
[void][System.Management.Automation.Language.Parser]::ParseFile($ps, [ref]$null, [ref]$parseErrors)
Invoke-ScriptAnalyzer -Path $ps -ExcludeRule PSAvoidUsingWriteHost -Severity Warning, Error
```

### Bash & ShellCheck (Linux / macOS)

```bash
bash -n ./MnemoSync-Linux.sh ./MnemoSync-MacOS.sh
shellcheck ./MnemoSync-Linux.sh ./MnemoSync-MacOS.sh
```

## Pull Request Process

- Target the `main` branch.
- Fill out the pull request template clearly and note which OSes were tested locally.
- Ensure CI (`CI`, `CodeQL`, and `Security`) passes before merging.
