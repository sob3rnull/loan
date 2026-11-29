# Design decisions

## Evidence and interpretation

Observed design trades a hosted backend for manual sharing and version checks. This reduces infrastructure requirements but makes multi-device coordination and authenticity the user's responsibility. The current active entry point is explicit in lib/main.dart.

## Source anchors

- [lib/main.dart](../lib/main.dart) — Active entry point.
- [lib/app/app.dart](../lib/app/app.dart) — Current application setup.
- [lib/app/state/app_state_controller.dart](../lib/app/state/app_state_controller.dart) — Workflow state.
- [lib/data/services/sync_file_service.dart](../lib/data/services/sync_file_service.dart) — Manual synchronization packages.
- [lib/data/local/database_helper.dart](../lib/data/local/database_helper.dart) — SQLite persistence.
- [android/app/src/main/kotlin/com/example/moneyloan/MainActivity.kt](../android/app/src/main/kotlin/com/example/moneyloan/MainActivity.kt) — Incoming file intents.
- [test/widget_test.dart](../test/widget_test.dart) — Placeholder test.

## Trade-offs visible in the implementation

- Manual file exchange is not automatic synchronization or a conflict-free merge protocol.
- The tree retains old lib/screens and lib/services paths alongside the active lib/app and lib/data flow.
- A newer version number alone does not authenticate an import sender.

## Proposed improvement

Replace the placeholder with loan-math and version/import tests, then perform an Android share/import/restore rehearsal.

This proposal is retrospective reviewer analysis, not an accepted roadmap or an implemented feature. No record proving a comparison with unspecified alternative technologies was found in the reviewed material. Existing project guides remain the source for any explicitly documented original rationale.
