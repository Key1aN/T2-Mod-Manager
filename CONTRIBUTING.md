# Contributing to T2 Mod Manager

Contributions to the original mod manager are welcome. The project aims to make modding TMNT 2: Battle Nexus safer, more reproducible and easier to maintain.

## Getting started

1. Fork the repository and create a branch from `feature/t2-mod-manager-v0.1`.
2. Use Windows 10/11 x64 and the .NET 10 SDK.
3. Build and run the core safety tests:

   ```powershell
   dotnet build T2-Mod-Manager.slnx -c Release
   dotnet run --project tests/T2ModManager.Core.Tests -c Release
   ```

4. Keep changes focused, add regression tests where practical, and open a pull request describing the problem, solution and test results.

## Useful contributions

- Reproducible bug reports, documentation and accessibility improvements.
- Regression tests for package validation, archive processing, backup, rollback and conflict handling.
- Compatibility research based on legally obtained game files; report hashes and observations instead of uploading game files.
- Proposals for new declarative package operations and UI improvements.

## Safety and scope

Read the [installation safety model](docs/SAFETY_MODEL.md) and [package format](docs/PACKAGE_FORMAT.md) before modifying installation or package logic. Preserve hash checks, immutable verified backups, conflict checks and journal-based recovery. Never introduce package-provided executable scripts or unrestricted destination paths.

Do not upload retail executables, game archives, extracted assets, private information, or third-party code or payloads you lack permission to distribute. Changes to original manager code should be compatible with the [MIT License](LICENSE); game-derived material requires separate review.

## Reporting problems

Open an [issue](https://github.com/Key1aN/T2-Mod-Manager/issues) with the manager version or commit, Windows version, supported game edition, steps to reproduce, expected and observed behavior, and relevant sanitized error messages. For potential security issues, follow [SECURITY.md](SECURITY.md).
