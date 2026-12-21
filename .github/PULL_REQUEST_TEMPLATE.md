# Pull Request

## Summary

<!-- Describe what changed and why. -->

## Affected Platforms / Files

- [ ] Windows (`MnemoSync-Windows.ps1`)
- [ ] Linux (`MnemoSync-Linux.sh`)
- [ ] macOS (`MnemoSync-MacOS.sh`)
- [ ] Tests (`tests/`)
- [ ] Documentation / Config (`README.md`, `RUNBOOK.md`, `.github/`, `.vscode/`)

## Verification Checklist

- [ ] Automated unit tests pass (`python -m unittest discover -s tests -v`)
- [ ] Relevant linters pass (PSScriptAnalyzer / ShellCheck / Ruff / markdownlint-cli2)
- [ ] Line endings match `.gitattributes` (CRLF for `*.ps1`, LF for all other files)
- [ ] No personal paths, backups, databases, or secrets included
- [ ] Documentation updated if CLI flags or behavior changed
