# Changelog

All notable changes to this package are documented in this file. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [0.1.7] - 2026-12-25

### Changed

- Depends on ui 0.9.0.

### Fixed

- Android: `use_steps_between` asks for the permission once; denied, it asked again each time.

## [0.1.6]

### Changed

- Depends on ui 0.8.1.

## [0.1.5]

### Changed

- Depends on ui 0.8.0.

### Changed

- The README says the package counts steps on iOS and Android only (`StepsUnavailable` on the
  web and the desktops) and that it is in Preview, tested against stand-ins.

## [0.1.4]

### Added

- `pedometer_supported()`: whether the device counts steps, before any hook is used. True on
  an iPhone with step counting and an Android phone with the step counter sensor; false on a
  simulator, the web and the desktop.
- CI builds the example on the native desktop hosts (`tools/ci_desktop.sh`).
- A platform table in the README.

### Fixed

- Native desktop builds (macOS, Linux, Windows) of an app using the package link: the package
  has native code for them, which answers `StepsUnavailable` to every use, since computers
  have no step counter. Before, the link failed on the missing externs.
