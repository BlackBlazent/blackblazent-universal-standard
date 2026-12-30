# Production and Quality Standard

Do not knowingly release unfinished, materially broken, unsafe, or unverified functionality as complete. Zero tolerance means no knowingly misrepresented quality, not a claim that software can have zero defects.

Definition of done: acceptance criteria met, relevant tests passed, security/compatibility risks assessed, documentation synchronized, and known limitations recorded. Classify unresolved defects by severity and disposition.

Use automated-first testing where practical: unit, integration, API, regression, E2E, security, and performance. Manual testing remains necessary for visual quality, usability, accessibility, and real-world workflows.

Record exact build/test commands, environment, version, results, failures, and artifacts. Critical release risks block release. Never represent placeholders, demo behavior, or nonfunctional controls as production functionality.

## No fake completeness

No nonfunctional controls, placeholder data presented as real, hard-coded demo behavior represented as production, or hidden limitations. Clearly label prototypes and experimental features.

## Publishing-asset readiness

Final store and public launch assets must not be produced until the intended user-facing functionality is implemented and verified in a release-candidate build. Planning, research, source inventory, and clearly marked conceptual explorations may occur earlier. Every final screenshot and claim must match the actual release candidate. Follow `08_PUBLISHING_AND_REPOSITORY_PRESENTATION/REPOSITORY_PRESENTATION_AND_PUBLISHING_CONTEXT.md`.
