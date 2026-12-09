# Building from source

## Requirements

- Flutter 3.50.1 (stable channel) — Dart SDK >= 3.4.0 < 4.0.0
- Android SDK with a device or emulator (Android build)
- macOS with Xcode 15+ (iOS build)

## Getting the code

```
git clone https://github.com/qasimgulzar/inventree-management-app.git
cd inventree-management-app
flutter pub get
```

## Running

```
flutter run                        # attached device / emulator
flutter run -d <device-id>         # pick a specific target
```

If you run on an emulator, the host machine is reachable at `http://10.0.2.2:<port>`.

## Tests and analysis

```
flutter analyze --no-fatal-infos
flutter test
```

## Release builds

Android APK:

```
flutter build apk --release
# build/app/outputs/flutter-apk/app-release.apk
```

The default Android build is signed with the debug keystore. Add your own signing config in
`android/app/build.gradle.kts` before distributing.

iOS (unsigned):

```
flutter build ios --release --no-codesign
```

## Automated releases (CI)

`.github/workflows/release.yml` runs on every push to `main` (and manually via
workflow_dispatch):

1. **android** — analyze, test, build the release APK, upload as an artifact.
2. **ios** — build on a macOS runner with `--no-codesign` and package the app as an IPA
   (`Payload/Runner.app` zip), upload as an artifact.
3. **publish** — downloads both artifacts and creates a GitHub release tagged
   `v<version>-build.<run_number>` with `inventreemanager-v…build.<n>.apk` and
   `-unsigned.ipa`.

The version comes from `pubspec.yaml`; the build number is the GitHub Actions run number.

## Regenerating the KiCad dataset

The bundled dataset (`assets/kicad/kicad_libraries.json.gz`) is generated from the public KiCad
libraries:

```
python3 tool/generate_kicad_dataset.py
```

It shallow-clones `kicad-symbols` and `kicad-footprints` (needs `git` and network) and writes
names, descriptions, keywords, and footprint metadata — no symbol graphics. The result is
committed so builds and the app run offline.
