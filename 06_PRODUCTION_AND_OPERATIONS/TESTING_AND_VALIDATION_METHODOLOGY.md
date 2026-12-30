# Testing and Validation Methodology

Test effort follows business impact, security exposure, data sensitivity, complexity, change scope, and failure likelihood. Coverage percentages do not replace meaningful assertions.

Use unit, component, integration, contract, API, E2E, regression, accessibility, security, performance, load, stress, migration, recovery, and exploratory tests as appropriate.

Prefer deterministic tests. Detect flaky tests without hiding failures. Isolate environments and manage test data safely. Use mocks only at appropriate boundaries; retain real integration tests where needed. Test authorization failures, negative paths, boundaries, concurrency, retries, timeouts, partial failure, migrations, and rollback. Use failure injection or chaos testing only when justified and controlled.

Record scope, environment, version, exact command, result, gaps, and artifact. Distinguish automated, manual, simulated, and production-observed results. A green test suite does not prove market demand.
