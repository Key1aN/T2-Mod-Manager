# Changelog

This file records notable changes to the original T2 Mod Manager project.

## Unreleased — v0.1 development

The default branch contains the initial safety-first manager for the US/NA 32-bit PC edition of TMNT 2: Battle Nexus. This entry describes the existing development implementation, not a published stable GitHub Release.

### Added

- Windows WPF interface for selecting and verifying a game installation, adding a mod package, activation/deactivation, vanilla restoration and launching the game.
- SHA-256 verification of known retail files and immutable verified backups.
- Declarative `.t2mod` package validation, block-delta patching and AFS/LPAC processing.
- Resource-claim conflict detection, staging and journal-based recovery.
- Initial `Ultimate_Slashuur` package support and package-building tools.
- Automated Windows build, core safety tests and SHA-256 checksums for build artifacts.
- MIT licensing for original manager code and documentation, plus contributor and security guidance.

### Limitations

- v0.1 is scoped to the supported US/NA retail fingerprints and initial mod.
- The complete game-derived mod payload is not included in the repository.
- A stable public release and broader compatibility testing are not claimed here.
