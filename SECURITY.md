# Security Policy

## Supported Versions

Security fixes are applied to the latest commit on the `main` branch.

| Version / Branch | Supported |
| --- | --- |
| `main` | Yes |
| Older commits | No |

## Reporting a Vulnerability

Please **do not** open a public issue for security vulnerabilities.

Instead, report suspected vulnerabilities privately using GitHub Security Advisories:

- [Open a private security advisory](https://github.com/asteroidcrib729/mnemosync.ag/security/advisories/new)

Include as much detail as helpful to reproduce the issue (OS, shell/Python version, command flags, and expected vs. actual behavior). Remove any private paths, tokens, or personal data from logs before sharing.

## Security & Safety Design

This repository consists of local, offline CLI scripts (`MnemoSync-Windows.ps1`, `MnemoSync-Linux.sh`, `MnemoSync-MacOS.sh`) using only the Python 3 standard library:

- **No network calls or telemetry** during execution.
- **No third-party runtime dependencies** required.
- **Read-only by default** (`-Apply` / `--apply` is required to write, clean up, or restore).
- **Pre-flight safety checks** refuse writes while Antigravity processes or SQLite lock files (`.vscdb-wal` / `.vscdb-journal`) are present.
- **Integrity & rollback safeguards** create timestamped backups (`User_AutoBackup_*`, `Migration_FileBackup_*`, `antigravity_AutoBackup_*`), validate SQLite `PRAGMA integrity_check` before and after writes, and roll back modified files on error.
- **Automated security checks** run in GitHub Actions via CodeQL (`actions` + `python` including extracted embedded engines), Gitleaks secret scanning, Ruff SAST rules, ShellCheck, PSScriptAnalyzer, `actionlint`, and `zizmor`.
