# Update and Maintenance Context

A product remains an engineering responsibility after release. Updates preserve working behavior, security, compatibility, data integrity, and user trust.

Cycle: `DISCOVER → COMPARE → ANALYZE → PLAN → MODIFY → TEST → REGRESSION TEST → VERIFY → DOCUMENT → MONITOR`.

Before updating, inspect implementation, versions, dependencies, issue history, architecture, migration state, and supported environments. Identify breaking changes and provider changes. Make incremental changes where practical; preserve compatibility or document migration. Maintain rollback.

After updating, run regression/compatibility tests, verify migrations, update documentation, record issues, and monitor outcomes.

Maintain relevant records: `UPDATE_CONTEXT.md`, `UPDATE_HISTORY.md`, `MAINTENANCE_LOG.md`, `BUG_FIX_LEDGER.md`, `COMPATIBILITY_MATRIX.md`, `MIGRATION_HISTORY.md`, and `DEPRECATION_POLICY.md`. Bug fixes record reproduction, impact, root cause, correction, regression test, residual risk, and evidence.
