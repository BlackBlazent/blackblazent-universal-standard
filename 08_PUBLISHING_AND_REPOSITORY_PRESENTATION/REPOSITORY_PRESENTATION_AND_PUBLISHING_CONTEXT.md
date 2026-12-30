# Repository Presentation and Publishing Context

## Purpose

Every BlackBlazent software project must have a clear, accurate, maintainable repository README and a truthful publishing-asset workflow. This domain connects repository presentation, product facts, design, engineering verification, release governance, and store/website asset production.

## Relationship to other standards

This context is subordinate to the Standard Hierarchy and must be used with:
- `01_UNIVERSAL_OPERATING_CONTEXT/UNIVERSAL_OPERATING_CONTEXT.md` — inspect, execute, verify, document, and report honestly.
- `02_ENGINEERING/ENGINEERING_AND_ARCHITECTURE_STANDARD.md` — actual code and supported environments are the source of truth.
- `02_ENGINEERING/REQUIREMENTS_AND_CHANGE_GOVERNANCE.md` — distinguish shipped, in-progress, planned, and deprecated scope.
- `03_PRODUCT_INTELLIGENCE/PRODUCT_INTELLIGENCE_CONTEXT.md` — target audience, customer problem, positioning, and market claims must be evidence-led.
- `04_DESIGN_AND_EXPERIENCE/PRODUCT_DESIGN_AND_UX_STANDARD.md` — brand, originality, accessibility, and product-specific visual quality.
- `04_DESIGN_AND_EXPERIENCE/ACCESSIBILITY_AND_COMPATIBILITY_STANDARD.md` — truthful device/platform support and accessible communication.
- `05_SECURITY_AND_TRUST/CYBERSECURITY_AND_PRIVACY_STANDARD.md` — no secret, personal, or sensitive operational data in docs or visuals.
- `05_SECURITY_AND_TRUST/IP_LICENSING_AND_CONTRIBUTOR_POLICY.md` — rights, attribution, provenance, and licensing.
- `05_SECURITY_AND_TRUST/LEGAL_AND_REGULATORY_COMPLIANCE.md` — platform and jurisdiction obligations.
- `06_PRODUCTION_AND_OPERATIONS/PRODUCTION_AND_QUALITY_STANDARD.md` and `TESTING_AND_VALIDATION_METHODOLOGY.md` — evidence that code and behavior are ready.
- `06_PRODUCTION_AND_OPERATIONS/ACCEPTANCE_AND_RELEASE_GATES.md` — authorization and release criteria.
- `06_PRODUCTION_AND_OPERATIONS/UPDATE_AND_MAINTENANCE_CONTEXT.md` — keep documentation and assets current after updates.

## README is the default project entry point

Every software repository should contain a root `README.md` unless the repository type has a documented reason for another entry point. The README must be generated from inspection of the actual repository and verified product facts—not from assumptions, marketing aspirations, or a generic template.

Use `GITHUB_README_WRITER.md` as the detailed authoring workflow. Adapt its structure to the actual product type, maturity, audience, and license. It governs repository reconnaissance, README content, development/contribution docs, GitHub community files, metadata recommendations, visual proof, ethical discoverability, and final QA.

### Required README principles

- Inspect source, manifests, scripts, tests, docs, workflows, assets, and repository metadata before writing or revising.
- Explain what the product is, who it is for, the problem it addresses, current verified capabilities, how to try it, and how to contribute or get support where applicable.
- Use only verified commands, dependencies, platform claims, badges, release links, screenshots, integrations, performance claims, and license statements.
- Separate shipped, experimental, planned, deprecated, and unsupported functionality.
- Never expose credentials, secrets, private URLs, personal data, local machine paths, or sensitive infrastructure details.
- Preserve accurate existing information and project identity; avoid generic startup hype and keyword stuffing.
- README is a product-facing orientation page, not a substitute for detailed API, architecture, security, or development documentation.
- Keep README synchronized with actual product behavior after meaningful code, API, architecture, dependency, setup, release, or support changes.
- A final publishing-ready README must be checked against the release candidate. A working draft may exist earlier, but it must not imply unfinished functionality is shipped.

## Two distinct publication deliverables

### A. Repository documentation

README and contributor-facing documentation explain the real software and how to evaluate, run, build, use, and contribute to it. They can be improved throughout development, but final claims and install instructions must match the verified release candidate.

### B. Store and launch visual assets

The `UNIVERSAL_STORE_VISUAL_ASSET_SYSTEM/` is the canonical reusable production context for store listings and launch visuals across mobile, desktop, website, social, and press destinations where relevant.

**Final store/publishing assets are generated only after the project code and user-facing workflows are implemented and the product has reached a verified release-candidate state.** This is a mandatory sequencing gate.

Before that gate, the team may prepare creative research, asset inventory, product-fact documentation, platform-spec research, storyboards, and internal design explorations. These are planning artifacts, not final publishing assets. Any early mockups must be clearly marked internal/conceptual and must not be presented as actual product screenshots or ready-to-publish artwork.

## Publishing readiness gate

Before final store asset production begins, verify and record:
1. The intended release scope is implemented; no key showcased workflow is merely planned or a placeholder.
2. The release-candidate build exists and the relevant build process completed successfully.
3. Critical functional, regression, integration, and relevant platform/device tests have passed or documented exceptions are approved.
4. The exact screens and workflows to be shown exist in the release-candidate product.
5. Supported platforms, device families, features, and limitations are declared and evidence-backed.
6. Product name, logo, brand assets, fonts, and third-party asset rights are checked.
7. Product claims, copy, privacy/security statements, and compatibility claims are verified.
8. No private customer data, credentials, tokens, internal endpoints, or sensitive operational information appear in captures.
9. Current official destination specifications are researched and dated.
10. The authorized owner approves the publishing scope and any required external publication.

If any mandatory item fails, do not produce final assets for the affected claim, platform, or workflow. Continue independent research and preparation, and record the blocker.

## Visual production requirements

Follow the full `UNIVERSAL_STORE_VISUAL_ASSET_SYSTEM/CLAUDE.md` workflow. Its creative direction, research, roles, technical composition pipeline, platform branches, copy rules, quality control, and handoff requirements are incorporated by reference. Do not duplicate or silently weaken its detailed requirements.

- Product UI must come from the actual release-candidate application or verified captures.
- Never fabricate screens, functionality, testimonials, awards, user counts, performance, ratings, or platform support.
- Mobile and desktop compositions are art-directed separately; do not stretch a mobile composition into desktop or vice versa.
- Use current official store specifications at export time; record source URLs and date checked.
- Preserve source assets, editable composition source, provenance, licenses, and final exports separately.
- Generate exact-size outputs and inspect every final image.
- Package and reopen the final ZIP to verify contents and integrity.

## Post-release synchronization

After a product update, compare README claims, screenshots, store assets, compatibility declarations, product facts, and release notes against the new implementation. Update or retire stale assets. Never leave old screenshots implying removed or changed functionality.

## Authority and status

Creating README files or preparing assets does not authorize repository publication, store submission, deployment, or release. Those actions remain subject to the project's release authorization and platform account permissions.


## Related video deliverables

Video production is governed by `09_VIDEO_PRODUCTION/BLACKBLAZENT_VIDEO_PRODUCTION_INTEGRATION_CONTEXT.md`. Store artwork and video are separate deliverable systems: coordinate verified product facts, brand assets, and release readiness, but do not force video outputs into store-image templates or treat a rendered video as authorization to publish it.
