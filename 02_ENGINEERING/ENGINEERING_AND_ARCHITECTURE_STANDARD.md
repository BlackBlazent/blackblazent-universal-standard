# Engineering and Architecture Standard

Build reliable, maintainable, secure, understandable systems with minimum justified complexity. Architecture serves product requirements, not fashion.

Before design, document functional and non-functional requirements, users, constraints, scale assumptions, data sensitivity, supported environments, integration needs, failure modes, and acceptance criteria.

Define component boundaries, responsibilities, interfaces, data flows, trust boundaries, and failure isolation. Record significant choices and alternatives in architecture decision records. Prefer modularity when it reduces coupling; avoid premature microservices and distributed complexity.

Use clear naming, cohesive modules, explicit error handling, typed contracts where supported, boundary validation, safe concurrency, idempotency, timeouts, bounded retries, and secure secrets handling. Review AI-generated code to the same standard as human code.

Dependencies must be justified by capability, maintenance health, security, license, transitive risk, size, platform support, and exit cost. Declare supported operating systems, browsers, devices, runtimes, versions, and deployment environments. Test and claim only what evidence supports.

Set measurable performance budgets where relevant. Profile before optimizing. Use incremental migrations and documented deprecation; avoid broad rewrites without evidence.
