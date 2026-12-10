# Changelog

All notable changes are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

- Public name **Soma** (Greek σῶμα, "body"); the physics engine is now named Physis
  (formerly Continuum) (DECISIONS #10).
- The approach is named **Somatic Motion**: motion produced by the simulated body, not played
  back (README, DECISIONS #11).

### Added

- Design moved from Physis (pragma.component-physics, commit `342bec4`, Physis DECISIONS #51):
  `docs/design.md`, `docs/roadmap.md`, `DECISIONS.md` (#1–#9; #2–#6 carried from Physis #31–#35).
- The physics services this plugin asks from Physis (design §12).
- README, CONTRIBUTING, Apache-2.0 LICENSE.
