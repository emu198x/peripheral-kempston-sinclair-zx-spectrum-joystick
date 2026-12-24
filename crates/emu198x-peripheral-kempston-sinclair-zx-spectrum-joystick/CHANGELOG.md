# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.2](https://github.com/emu198x/peripheral-kempston-sinclair-zx-spectrum-joystick/compare/emu198x-peripheral-kempston-sinclair-zx-spectrum-joystick-v0.1.1...emu198x-peripheral-kempston-sinclair-zx-spectrum-joystick-v0.1.2) - 2026-12-24

### Added

- offer the crate under MIT or Apache-2.0

## [0.1.1] - 2026-12-02

### Changed

- Released from its own repository, [emu198x/peripheral-kempston-sinclair-zx-spectrum-joystick](https://github.com/emu198x/peripheral-kempston-sinclair-zx-spectrum-joystick), with its history. No change to the code since 0.1.0.

## 0.1.0

### Added

- Implements the `Peripheral` trait from `emu198x-bus-sinclair-zx-spectrum`,
  where it moved from the family's glue crate; the crate no longer depends on
  `common-sinclair-zx-spectrum`.
- First release under the `emu198x-peripheral-kempston-sinclair-zx-spectrum-joystick` name. Until now the crate was
  `peripheral-kempston-joystick`, versioned with the Emu198x suite and unpublished; the entries below are from that name.

## [0.2.0](https://github.com/emu198x/emu198x/releases/tag/peripheral-kempston-joystick-v0.2.0) - 2026-06-04

### Other

- *(release)* independent per-machine versioning, baseline 0.2.0
- Open Emu198x for public release
- Kempston joystick input routing (Seam 2)
- Lift Kempston joystick to a Peripheral, migrate all hosting machines
