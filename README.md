# T2 Mod Manager

**Safe, reversible mod installation for Teenage Mutant Ninja Turtles 2: Battle Nexus (2004).**

[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Windows build and tests](https://github.com/Key1aN/T2-Mod-Manager/actions/workflows/build-t2-mod-manager-v0.1.yml/badge.svg?branch=feature%2Ft2-mod-manager-v0.1)](https://github.com/Key1aN/T2-Mod-Manager/actions/workflows/build-t2-mod-manager-v0.1.yml)
![Windows x64](https://img.shields.io/badge/platform-Windows%20x64-0078D4)
![Development version](https://img.shields.io/badge/version-0.1%20development-orange)

T2 Mod Manager is an open-source Windows mod manager designed to help preserve and extend *TMNT 2: Battle Nexus*. Its goal is to make installing community-created mods safer and more approachable, without asking players to manually replace game files or maintain separate modified installations.

The manager validates the original installation, builds modded files from a verified backup, checks for conflicts and provides a path back to the vanilla game.

[**Development builds**](https://github.com/Key1aN/T2-Mod-Manager/actions/workflows/build-t2-mod-manager-v0.1.yml) · [**Report a problem**](https://github.com/Key1aN/T2-Mod-Manager/issues) · [**Contribute**](CONTRIBUTING.md) · [**Changelog**](CHANGELOG.md)

## Features

| Feature | What it does |
| --- | --- |
| Verified installation | Identifies supported retail files using exact SHA-256 fingerprints. |
| Safe mod activation | Rebuilds the selected mod state from verified vanilla backups. |
| Reversible changes | Supports deactivation and restoration of the original game files. |
| Conflict detection | Uses resource claims to identify incompatible file, archive, LPAC and executable-code modifications. |
| Transaction recovery | Stages and validates candidate files before installation, with a journal and rollback mechanism. |
| Declarative mod packages | Reads `.t2mod` ZIP packages containing manifests and inert payloads, not package-supplied scripts. |
| Windows interface | Provides a graphical workflow for verification, package installation, activation and game launching. |

## Compatibility

- **Operating system:** Windows 10/11 x64.
- **Game:** US/NA 32-bit PC edition of *TMNT 2: Battle Nexus* with the exact supported retail fingerprints below.
- **Game ownership:** A legally obtained copy of the game is required; the manager does not include the game.
- **Current scope:** v0.1 development, with initial support for `Ultimate_Slashuur`. Other editions and mods are not claimed to be supported.

## Download and use

### 1. Obtain the manager

The [Windows build workflow](https://github.com/Key1aN/T2-Mod-Manager/actions/workflows/build-t2-mod-manager-v0.1.yml) builds, tests and publishes a self-contained Windows x64 development artifact.

Open a successful workflow run, download its `T2-Mod-Manager-v0.1-win-x64-run-<run-number>` artifact and extract it. GitHub sign-in may be required, and Actions artifacts expire. The artifact includes `T2-Mod-Manager.exe` and generated SHA-256 checksums. Alternatively, build from source using the instructions below.

These are development builds, not a published stable GitHub Release.

### 2. Verify and back up your installation

1. Close the game and run `T2-Mod-Manager.exe`.
2. Click **Select Folder** and choose the directory containing your original `TMNT2.exe` and `TMNT.DAT`.
3. Click **Verify & Back Up**. Do not bypass fingerprint errors or manually replace verified backup files.

### 3. Add and activate a mod

1. Obtain a compatible `.t2mod` package from a trusted source that has permission to distribute it.
2. Click **Add .t2mod Package** and select the package.
3. Click **Activate** for Ultimate Slashuur, then wait for the manager to report completion.
4. Click **Launch Game** to play.

To disable the mod, close the game and click **Deactivate**. To return to the verified original installation, use **Restore Vanilla**. Keep an independent backup of your legally obtained game files as an additional precaution.

**Package availability:** This source repository contains the package manifest template and build information, not the complete ready-to-install game-derived mod payload. A manager build alone is not sufficient to install Ultimate Slashuur.

## First supported mod: Ultimate Slashuur

`Ultimate_Slashuur` is intended to make Slashuur playable with five boss moves and Adaptive Teleport v2. It does not enable MSAA, Intro Skip, widescreen or difficulty modifications.

The original development records describe a verified standalone executable and an expanded 77-chunk LPAC, with a deterministically rebuilt package containing an EXE delta, modded LPAC and declarative manifest. No original retail EXE or DAT archive is included in that package, and the LPAC payload is not included in this source repository.

See the [package notes](packages/Ultimate_Slashuur/README.md) and [package format](docs/PACKAGE_FORMAT.md) for technical details. Redistribution of game-derived payloads requires separate rights review.

## Build from source

Requirements: Windows 10/11 x64, Git and the .NET 10 SDK.

```powershell
git clone https://github.com/Key1aN/T2-Mod-Manager.git
cd T2-Mod-Manager
dotnet build T2-Mod-Manager.slnx -c Release
dotnet run --project tests/T2ModManager.Core.Tests -c Release
dotnet publish src/T2ModManager.App/T2ModManager.App.csproj `
  -c Release -r win-x64 --self-contained true `
  -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true `
  --output publish/T2-Mod-Manager-v0.1
```

The published application is available in `publish/T2-Mod-Manager-v0.1`. The [GitHub Actions workflow](.github/workflows/build-t2-mod-manager-v0.1.yml) also runs the core safety tests and produces checksummed artifacts.

## Architecture and documentation

| Directory | Purpose |
| --- | --- |
| [src/T2ModManager.App](src/T2ModManager.App) | Windows WPF user interface |
| [src/T2ModManager.Core](src/T2ModManager.Core) | Game validation, backups, archives, package parsing, conflicts and transactions |
| [src/T2ModManager.Packager](src/T2ModManager.Packager) | Package-building utilities |
| [tests/T2ModManager.Core.Tests](tests/T2ModManager.Core.Tests) | Core safety tests |
| [packages](packages) | Package templates and build documentation |
| [standalone-exe-source](standalone-exe-source) | Separate game-derived patch reconstruction records; subject to separate rights review |

- [Installation safety model](docs/SAFETY_MODEL.md)
- [Declarative package format](docs/PACKAGE_FORMAT.md)
- [Original US retail fingerprints](docs/ORIGINAL_US_FINGERPRINTS.md)
- [Release and build identifiers](docs/RELEASE_NAMES.md)
- [Changelog](CHANGELOG.md)

## First supported retail fingerprint

| File | Size | SHA-256 |
| --- | ---: | --- |
| `TMNT2.exe` | 4,796,416 | `b827478461e1687f9404679211fc2d2d47bd7222aeb81a8554bd793575a89564` |
| `TMNT.DAT` | 502,067,200 | `cadae3cea3ad60a1f61acf4984f47adb15efccc880fe82c254b332196caa04b2` |

See `docs/ORIGINAL_US_FINGERPRINTS.md` for the archive-entry fingerprint.
See `docs/RELEASE_NAMES.md` for the unique branch, workflow, artifact, binary,
symbol, and package names reserved for v0.1.

## Community and development

Maintained by [Key1aN](https://github.com/Key1aN). Bug reports, reproducible compatibility findings, documentation fixes and contributions to the original manager are welcome.

Read the [contribution guide](CONTRIBUTING.md) before submitting changes and the [security policy](SECURITY.md) for vulnerability reporting. For future development, priorities include improving the package workflow, expanding test coverage and investigating additional compatible mods and game editions. These are goals, not promised features or release dates.

## Public-release rule

Do not commit, package or publish original `TMNT2.exe`, original `TMNT.DAT` or extracted retail assets. Only distribute mod payloads and deltas for which the relevant rights have been established. A delta format alone does not establish permission to redistribute copyrighted material.

## Licensing

The original T2 Mod Manager source code and documentation are licensed under the [MIT License](LICENSE).

Copyright (c) 2026 Key1aN.

Third-party components remain subject to their respective licenses. The MIT License does not grant rights to original game files, copyrighted game assets, or third-party material that the project does not have permission to license. Game-derived mod payloads, binary patches and the separate standalone executable patch series must be assessed separately.

This is an unofficial fan-made project and is not affiliated with or endorsed by the game's publisher or rights holders.
