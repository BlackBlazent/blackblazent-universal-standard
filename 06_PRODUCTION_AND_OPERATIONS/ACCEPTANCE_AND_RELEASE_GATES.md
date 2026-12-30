# Acceptance and Release Gates

Official release, production deployment, public distribution, and irreversible publication require the project's documented authorization. Preparing a build or ZIP is not itself release authorization.

Review: requirements; functional completeness; architecture/data integrity; security/privacy; accessibility/compatibility; performance/reliability; IP/licensing; documentation/support; tests/evidence; deployment/migration/monitoring/rollback; known issues; and owner authorization.

Use `PASS`, `FAIL`, `NOT APPLICABLE`, or `BLOCKED`, with evidence and explanation. Critical security, data-loss, legal, or functional risks block release unless a lawful, explicitly authorized exception applies.

Record version, source identifier, build artifact, environment, migrations, configuration changes, tests, approvals, deployment, release notes, monitoring, and rollback reference.

## Packaging versus release

Creating a source archive, installer, or build artifact does not itself constitute authorization to publish or distribute it. Keep release status explicit.

## Store and launch asset gate

Final public store assets are a release-candidate activity. Verify the code/build, tests, real workflows, product claims, privacy, licensing, platform support, and current store requirements before final asset rendering. An incomplete build may be used for internal design exploration only when clearly labeled; it must not be represented as a final product capture. Store submission and publication still require separate owner authorization.
