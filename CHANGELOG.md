## 1.0.3

- **Swift Package Manager support**: Removed the hard-coded `pod update` step from the iOS build. Flutter 3.44+ defaults to SPM and no longer generates a Podfile, which made the previous `pod` call abort the whole deploy on SPM-only projects. `flutter build ipa` now handles iOS dependency resolution (CocoaPods or SPM) on its own.
- Fixed changelog newline escaping (a `..` cascade bug meant newlines were never escaped) and stopped Ruby-escaping the Android changelog, which is written to a plain text file consumed by `supply`.
- Escaped all user-supplied values interpolated into the generated iOS Fastfile (groups, feedback email, contact info, notes) to prevent broken/injected Ruby.
- Added clear validation errors for malformed `pubspec.yaml` versions instead of crashing with a `RangeError`.
- Removed a redundant Android APK rebuild during `beta` and clarified that Android beta produces a local APK (no Play Store beta upload lane).
- Improved command-failure messages to name the failed step.

## 1.0.2

- Fixed `--skip-build` flag not replacing %display_name% placeholder in iOS Fastfile
- Fixed skipBuild flag initialization timing issue

## 1.0.1

- Improved README documentation
- Added localized changelogs example (ar-SA, fr-FR, de-DE)
- Added documentation links for Fastlane, Apple API Key, and Google Service Account setup

## 1.0.0

- Initial release
- **Beta Mode**: Upload builds to TestFlight with optional external testing support
- **Update Mode**: Submit app updates to App Store Connect and Google Play Store
- Automatic version and build number incrementing
- Fastlane configuration generation
- Support for localized changelogs
- Platform selection (`-p ios` or `-p android`)
- Skip build option (`--skip-build`) to use existing artifacts