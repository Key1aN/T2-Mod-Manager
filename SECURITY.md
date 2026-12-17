# Security policy

T2 Mod Manager modifies local game files. Protecting the user's installation and backups is a core design goal.

## Supported development scope

The current v0.1 development branch is the target for security fixes. There is no commitment to support older experimental builds.

## Reporting a vulnerability

If GitHub's private vulnerability reporting is enabled, use the repository's [Security tab](https://github.com/Key1aN/T2-Mod-Manager/security) to submit a private report. Otherwise, open an [issue](https://github.com/Key1aN/T2-Mod-Manager/issues) requesting a private reporting channel without publishing exploit details.

Include the version or commit, affected component, reproduction conditions and potential impact. Do not attach retail game files, personal information or live malicious payloads.

## Scope

Reports involving unsafe archive paths, package validation bypasses, unauthorized file writes, hash verification, backup integrity, conflict checking or failed transaction recovery are particularly useful. See the [installation safety model](docs/SAFETY_MODEL.md).

Only use packages from sources you trust. Verification checks integrity and supported operations; it is not a guarantee that every third-party payload is safe.
