# Reliability and Infrastructure Standard

Define availability, latency, throughput, recovery time, recovery point, and error budgets where relevant, based on customer needs and maturity.

Document environments, topology, dependencies, configuration, network boundaries, secrets, capacity, scaling, and ownership. Separate development, staging, and production where appropriate.

Use timeouts, bounded retries, backoff, circuit breaking, queue controls, idempotency, graceful degradation, and isolation where suitable. Avoid retry storms and cascading failures.

Define backup scope, frequency, retention, encryption, access, and restore testing. A backup is not verified until restoration is tested. Monitor resource usage and cost. Review infrastructure changes and validate rollback.
