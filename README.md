# Money Loan Sync — Offline loan records

An offline-first Flutter Android loan-record application with local SQLite persistence and manual versioned file exchange.

**Status:** Prototype or proof of concept. Source reviewed on 29 November 2026 at `df2fd58e0c37`. This status does not imply production readiness.

[Architecture](docs/architecture.md) · [Development log](docs/development-log.md) · [Design decisions](docs/design-decisions.md) · [Security](docs/security.md) · [Earlier project reference](docs/project-reference.md)

## What is implemented

| Location | Responsibility |
|---|---|
| [lib/main.dart](lib/main.dart) | Active entry point |
| [lib/app/app.dart](lib/app/app.dart) | Current application setup |
| [lib/app/state/app_state_controller.dart](lib/app/state/app_state_controller.dart) | Workflow state |
| [lib/data/services/sync_file_service.dart](lib/data/services/sync_file_service.dart) | Manual synchronization packages |
| [lib/data/local/database_helper.dart](lib/data/local/database_helper.dart) | SQLite persistence |
| [android/app/src/main/kotlin/com/example/moneyloan/MainActivity.kt](android/app/src/main/kotlin/com/example/moneyloan/MainActivity.kt) | Incoming file intents |
| [test/widget_test.dart](test/widget_test.dart) | Placeholder test |

**Stack:** Flutter, Dart, Provider, sqflite, Android platform channels, share_plus.

## Setup and run

Commands below start in the repository root unless an explicit directory change is shown.

Flutter/Dart and Android tooling are required. pubspec.yaml declares Dart ^3.5.0. No cloud service is required for local records. Use synthetic borrower data.

```powershell
flutter pub get
flutter analyze
flutter test
flutter run
```

## Verification

The sole test asserts 1 + 1 == 2. Passing it provides no coverage of loan math, imports, permissions or Android file handling. Flutter was not available in the audit shell.

Runtime tests were not rerun for this repository during the documentation audit. Commands and source paths were checked against the snapshot; environment-dependent behavior remains unverified.

## Known limitations

- Manual file exchange is not automatic synchronization or a conflict-free merge protocol.
- The tree retains old lib/screens and lib/services paths alongside the active lib/app and lib/data flow.
- A newer version number alone does not authenticate an import sender.

## Proposed next step

Replace the placeholder with loan-math and version/import tests, then perform an Android share/import/restore rehearsal.

## License

No project license file is present at the repository root in this snapshot. No new license has been selected; retain all existing third-party notices.
