# Security considerations

This is a source-based review of `df2fd58e0c37`, prepared 29 November 2026; it is not a security certification or exhaustive penetration test.

## Trust boundaries

- Borrower details and financial records are sensitive.
- Review storage and export encryption before real use; .mloan is a JSON package, not an encrypted container.
- Imports replace records and therefore require backup and validation.

## Known implementation limits

- Manual file exchange is not automatic synchronization or a conflict-free merge protocol.
- The tree retains old lib/screens and lib/services paths alongside the active lib/app and lib/data flow.
- A newer version number alone does not authenticate an import sender.

## Evidence

- [lib/main.dart](../lib/main.dart) — Active entry point.
- [lib/app/app.dart](../lib/app/app.dart) — Current application setup.
- [lib/app/state/app_state_controller.dart](../lib/app/state/app_state_controller.dart) — Workflow state.
- [lib/data/services/sync_file_service.dart](../lib/data/services/sync_file_service.dart) — Manual synchronization packages.
- [lib/data/local/database_helper.dart](../lib/data/local/database_helper.dart) — SQLite persistence.
- [android/app/src/main/kotlin/com/example/moneyloan/MainActivity.kt](../android/app/src/main/kotlin/com/example/moneyloan/MainActivity.kt) — Incoming file intents.
- [test/widget_test.dart](../test/widget_test.dart) — Placeholder test.

## Verification still required

The sole test asserts 1 + 1 == 2. Passing it provides no coverage of loan math, imports, permissions or Android file handling. Flutter was not available in the audit shell.

Replace the placeholder with loan-math and version/import tests, then perform an Android share/import/restore rehearsal.

Do not put credentials, real personal records or internal topology into public issues or demonstration artifacts. Report suspected sensitive-data exposure privately to the maintainers; no dedicated security contact or response SLA is asserted here.
