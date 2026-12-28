# Changelog

All notable changes to this project will be documented in this file.

## [0.44.0] - 2026-03-19

### Added
- Added new gallery entry point to open Video Editor directly from the device gallery.

## [0.45.0] - 2026-03-24

### Added
- Supports Video Editor SDK 1.50.1
- Introduce Templates Config

## [0.46.0] - 2026-04-01

### Added
- Supports Video Editor SDK 1.51.0
- Introduce Alignment Guidelines for Text and Sticker Effects

## [0.47.0] - 2026-04-24

### Added
- Supports Video Editor SDK 1.51.2
- Introduce Open Draft by ID Android

## [0.48.0] - 2026-05-05

### Added
- Supports Android Video Editor SDK 1.51.10

## [0.49.0] - 2026-05-11

### Added
- Supports iOS Video Editor SDK 1.51.3
- Introduce Templates Builder iOS

## [0.50.0] - 2026-05-22

### Added
- Supports Video Editor SDK 1.52.0

## [0.51.0] - 2026-07-06

### Added
- Supports Video Editor SDK 1.53.0

## [0.52.0] - 2026-08-03

### Added
- Supports iOS Video Editor SDK 1.53.1
- Supports Android Video Editor SDK 1.53.2

## [0.53.0] - 2026-08-03

### Added
- Supports Video Editor SDK 1.54.0

## [0.54.0] - 2026-09-08

### Added
- Supports iOS Video Editor SDK 1.54.1
- Supports Android Video Editor SDK 1.54.1

## [0.55.0] - 2026-09-11

### Added
- Supports iOS Video Editor SDK 1.54.2
- iOS PIP entry point (`openFromPip`) now works: migrated to the `cameraLayout` API that
  replaces the removed `pipVideoItem` launch param
- New `openFromCameraLayout` method (iOS only) to open the camera with a Camera Layout
  preselected

## [0.56.0] - 2026-11-09

### Added
- New `EditorConfig.supportsMaskEffects` option to hide masks in the editor on Android and iOS.
  It is independent of `CameraConfig.supportsMasks`, which only controls masks on the camera screen,
  default value is `true`.

## [0.57.0] - 2026-11-16

### Added
- Supports Video Editor SDK 1.55.0

## [0.58.0] - 2026-12-04

### Added
- Supports Video Editor SDK 1.55.1 (Android) and 1.55.2 (iOS)

## [0.59.0] - 2026-12-11

### Added
- Supports Video Editor SDK 1.55.2 (Android) and 1.55.3 (iOS)

## [0.60.0] - 2026-12-28

### Added
- Supports Video Editor SDK 1.55.3 (Android and iOS)

### Fixed
- Android: crash in the Speed tool in minified (R8) release builds
- Android: JUnit and MockK are no longer added to the app runtime dependencies
