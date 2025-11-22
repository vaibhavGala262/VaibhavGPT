<!-- Copilot instructions for working with this Flutter project -->
# Copilot / AI Contributor Notes

This is a small, multi-platform Flutter app generated from the default template. Keep instructions concise and action-oriented — target quick edits, build/test loops, and where to look for platform-specific code.

- **Entry point:** `lib/main.dart` (root `MyApp` → `MyHomePage`). Use hot reload/hot restart for iterative UI changes; comments in `main.dart` include `TRY THIS` examples.
- **Dependencies & metadata:** `pubspec.yaml` (run `flutter pub get` after edits).
- **Linting / analysis:** `analysis_options.yaml` and the `flutter_lints` dev dependency are active. Run `flutter analyze` and `dart format .` before proposing large refactors.

Build & run (platform-specific)

- Quick dev run (any platform with attached device/emulator):
  - `flutter pub get`
  - `flutter run -d <device-id>`
- Android (Windows):
  - From repository root: `cd android; .\gradlew.bat assembleDebug` (requires JDK + Android SDK; `local.properties` holds SDK path).
  - Or from root: `flutter build apk` then `flutter install` on target device.
- iOS (macOS required): `flutter build ios` or `flutter run -d <iOS-device>` (open `ios/Runner.xcworkspace` for Xcode work).
- Web: `flutter run -d chrome`
- Desktop (Windows/macOS/Linux): `flutter run -d windows|macos|linux` depending on host platform.

Testing & CI

- Run unit/widget tests: `flutter test` (there is a sample at `test/widget_test.dart`).
- When adding tests, keep them in `test/` and follow Dart naming: `*_test.dart`.

Project structure & patterns to follow

- Typical Flutter app layout: UI code lives in `lib/`. Avoid moving the entrypoint; editors and tooling assume `lib/main.dart`.
- Native integration points:
  - Android: `android/` (Kotlin DSL: `build.gradle.kts`, `gradlew` wrappers).
  - iOS: `ios/Runner/*` (Objective-C/Swift bridging code and `Info.plist`).
  - Desktop: `windows/`, `linux/`, `macos/` contain platform runners and CMake files.
- Build artifacts appear under `build/` — commit only source, not build outputs.

Conventions & caution

- This project uses the default Flutter template and `flutter_lints`; follow existing lint rules found in `analysis_options.yaml`.
- Don't add or upgrade dependencies in `pubspec.yaml` without running `flutter pub get` and verifying `flutter analyze` + `flutter test` locally.
- Gradle files use Kotlin DSL (`*.kts`); keep edits minimal and prefer using `flutter` commands for most Android tasks unless Kotlin/Gradle changes are required.

Where to look for common tasks/examples

- Quick UI tweak: `lib/main.dart` — open `MyHomePage` and `MyApp`.
- Add assets or fonts: update `pubspec.yaml` under `flutter:` → `assets:` / `fonts:` and run `flutter pub get`.
- Native permissions/configs: `android/app/src/main/AndroidManifest.xml` and `ios/Runner/Info.plist`.

When uncertain, verify locally

- Recommended quick checks after any change:
  - `flutter pub get`
  - `flutter analyze`
  - `dart format .`
  - `flutter test`

If you need to change build settings or add plugins, mention platform implications (e.g., update `AndroidManifest.xml`, `Info.plist`, and re-run `pod install` in `ios/` on macOS: `cd ios; pod install`).

---
If any section is unclear or you'd like more examples (e.g., CI snippets, emulator device IDs, or integration-test setup), tell me which area to expand.
