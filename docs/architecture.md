# Architecture

Reviewed 29 November 2026 at `df2fd58e0c37`.

An offline-first Flutter Android loan-record application with local SQLite persistence and manual versioned file exchange.

## Component and data flow

```mermaid
flowchart LR
  U["Flutter screens"] --> C["App state controller"] --> R["Repositories"] --> D["SQLite"]
  C --> F["Versioned .mloan package"] --> S["Android share or file import"]
```

- [lib/main.dart](../lib/main.dart) — Active entry point.
- [lib/app/app.dart](../lib/app/app.dart) — Current application setup.
- [lib/app/state/app_state_controller.dart](../lib/app/state/app_state_controller.dart) — Workflow state.
- [lib/data/services/sync_file_service.dart](../lib/data/services/sync_file_service.dart) — Manual synchronization packages.
- [lib/data/local/database_helper.dart](../lib/data/local/database_helper.dart) — SQLite persistence.
- [android/app/src/main/kotlin/com/example/moneyloan/MainActivity.kt](../android/app/src/main/kotlin/com/example/moneyloan/MainActivity.kt) — Incoming file intents.
- [test/widget_test.dart](../test/widget_test.dart) — Placeholder test.

## Runtime and dependencies

Flutter, Dart, Provider, sqflite, Android platform channels, share_plus.

Flutter/Dart and Android tooling are required. pubspec.yaml declares Dart ^3.5.0. No cloud service is required for local records. Use synthetic borrower data.

## Boundaries and limitations

- Manual file exchange is not automatic synchronization or a conflict-free merge protocol.
- The tree retains old lib/screens and lib/services paths alongside the active lib/app and lib/data flow.
- A newer version number alone does not authenticate an import sender.

See [security](security.md) for trust boundaries and [design decisions](design-decisions.md) for trade-offs.
