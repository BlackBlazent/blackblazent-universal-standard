# Claude Code Project Context — Repository Presentation, Documentation & Ethical Growth

> **Purpose:** Make this repository understandable, trustworthy, easy to try, and easy to contribute to. Improve its documentation and discoverability without inventing capabilities, manipulating engagement, or sacrificing technical accuracy.

These instructions apply to this repository. Adapt every section to the actual product, audience, technology, maturity, and license. **The codebase and verified project facts are the source of truth.**

---

## 1. Mission and Success Criteria

When asked to improve project presentation, inspect the repository and produce documentation that helps the right person quickly answer:

1. **What is this?** A specific, plain-language value proposition.
2. **Who is it for?** The primary user or developer audience.
3. **Why should I care?** The concrete problem solved and meaningful differentiator.
4. **Can I trust it?** Honest status, requirements, limitations, security posture, license, and evidence.
5. **Can I try it?** The shortest verified path to a working result.
6. **Can I participate?** Clear contribution, bug-reporting, feature-request, and support paths.

Optimize for qualified adoption, retention, useful contributions, and trust—not stars alone. A star is a signal of interest, not proof of product quality or product-market fit.

## 2. Non-Negotiable Truth and Safety Rules

- **Inspect before editing.** Read the source, manifests, build scripts, tests, existing docs, release workflows, and repository metadata relevant to the requested changes.
- Never invent or imply features, integrations, benchmarks, security guarantees, user counts, downloads, testimonials, funding, roadmap commitments, compatibility, or release status.
- Do not claim “fastest,” “best,” “secure by design,” “zero-config,” “10x faster,” or similar measurable superiority without reproducible evidence and a stated comparison method.
- Do not call a project “production-ready” merely because it builds. Check tests, known limitations, error handling, deployment requirements, and release status.
- Never invent installation commands, package names, environment variables, links, badges, screenshots, release assets, license terms, or support channels.
- If a fact cannot be verified, omit it or label it clearly as **unverified**, **planned**, or **not yet available**. Ask only when the missing information blocks accurate documentation.
- Keep shipped, experimental, planned, and deprecated functionality distinct. Do not market planned features as available.
- Preserve project identity, technical intent, and the author's authentic voice. Improve clarity; do not replace it with generic startup hype.
- Do not make code changes when the request is documentation-only, except for explicitly authorized documentation infrastructure such as issue templates or workflow files.
- Do not expose secrets, private URLs, personal data, credentials, local machine paths, or sensitive operational details. Never copy values from `.env` files into documentation.
- Respect the existing license and third-party licenses. Do not add a license or imply open-source permissions without checking the repository's actual `LICENSE` and dependencies.
- Never fabricate activity to influence GitHub ranking. Do not recommend fake stars, star exchanges, bots, spam, misleading issues/PRs, artificial commits, or manufactured engagement.
- Do not promise GitHub Trending placement. GitHub does not publish a complete, stable formula that guarantees trending. Treat star velocity and other proposed signals as hypotheses, not a controllable algorithm.
- Preserve existing useful information. Before replacing a file, identify unique material that must survive.

## 3. Repository Reconnaissance — Required Before Writing

First inspect, as available:

- Root file tree and existing `README.md`, `CLAUDE.md`, `DEVELOPMENT.md`, `CONTRIBUTING.md`, `LICENSE`, `CHANGELOG.md`, and `SECURITY.md`.
- Language and framework manifests, lockfiles, build configuration, CI workflows, tests, examples, and release scripts.
- Actual entry points, primary user workflows, supported platforms, install/build/run commands, configuration requirements, and external services.
- GitHub repository description, topics, releases, and links if available locally or through authorized tools.
- Existing `.github/ISSUE_TEMPLATE/`, issue forms, pull-request templates, and community health files.
- Available screenshots, demos, diagrams, logos, icons, and release assets. Verify paths and links before referencing them.
- Current state of implementation. If code contradicts existing documentation, document the verified behavior and flag the discrepancy rather than silently assuming either is correct.

Use targeted inspection; do not dump huge files or scan generated/build directories unnecessarily. Never run destructive commands, publish releases, change repository settings, or push commits unless explicitly authorized.

Before making changes, summarize the key verified facts and proposed files briefly. Then proceed when the task clearly authorizes implementation.

## 4. README.md — The Repository's Landing Page

Write for a technically curious visitor who scans before reading. The top screen should explain the product in roughly 3–5 seconds without making unsupported claims.

### Recommended order

Adapt this structure to the project; omit sections that do not apply.

1. **Project name and one-sentence value proposition**
   - State what it does, who it helps, and the problem it addresses.
   - Prefer specific outcomes over vague labels such as “revolutionary,” “next-gen,” or “all-in-one.”
   - Avoid claiming a problem is universal unless evidence supports it.

2. **Useful badges**
   - Use only badges backed by real metadata or working workflows: license, latest release/version, build status, supported platform, package version, or coverage.
   - Ensure every badge URL and target is correct.
   - Do not add a star-count badge simply as decoration if it adds no value; never fabricate badge values.
   - Do not show coverage, CI, or release badges when the corresponding workflow or release does not exist.

3. **Visual proof**
   - Prefer a real, current screenshot, short GIF/video, terminal recording, or architecture diagram that demonstrates the core value.
   - Reuse verified assets already in the repository where suitable.
   - If a visual is missing, add a clear HTML comment placeholder with the intended asset and capture instructions; do not create a broken image link or imply a nonexistent demo.
   - Use alt text that describes the image. Optimize image size and avoid unnecessary motion or huge files.
   - Do not center every element or add decorative HTML that harms readability or GitHub rendering.

4. **Problem and approach**
   - Briefly explain the pain point, intended audience, and the project's approach.
   - State meaningful trade-offs or scope limits where they affect adoption.

5. **Key features**
   - Lead with the most useful verified capabilities.
   - Use concise bullets, usually one sentence each, with bold labels only where they improve scanning.
   - Clearly label experimental, optional, platform-specific, or planned functionality.

6. **Quick start**
   - Give the shortest **verified** route to a useful result.
   - Prefer a small copy-pasteable command sequence, but never force a “30-second” claim if real setup takes longer.
   - Include prerequisites and platform distinctions that are essential to success.
   - Separate end-user downloads from developer setup.
   - Include a quick verification step where practical.
   - If the project cannot yet be installed by end users, explain the current development/build path honestly.

7. **Usage example**
   - Include a minimal working example for libraries and CLIs, or a short workflow for applications.
   - Confirm examples against actual interfaces and current source code.

8. **Downloads / installation options**
   - Link only to existing, verified release assets or official distribution pages.
   - Distinguish stable releases, prereleases, source builds, unsigned artifacts, and platform-specific packages.
   - Never describe an unsigned or unverified artifact as ready for general installation.
   - For multi-platform projects, show only platforms that are genuinely supported and explain gaps.

9. **Configuration**
   - Document only variables and settings actually read by the application.
   - Explain how to create local configuration from safe example files, if present.
   - Use placeholders such as `YOUR_API_KEY`; never show real secrets.
   - Explain which services are optional and what happens when configuration is absent.

10. **Architecture / technology**
    - Summarize architecture only when it helps users, contributors, or adopters.
    - List the real stack, not aspirational technologies.
    - Link to `DEVELOPMENT.md` for deeper setup and internals.

11. **Roadmap / current status**
    - Include only when useful and maintainable.
    - Separate shipped, in-progress, and planned work.
    - Do not make promises or invent dates. Link to an existing roadmap or issue if available.

12. **Security, privacy, and limitations**
    - Explain important permissions, data flows, storage behavior, network dependencies, known limitations, or platform restrictions when relevant.
    - Avoid absolute privacy or security promises without evidence.
    - Link to `SECURITY.md` if present.

13. **Contributing and support**
    - Link to actual `CONTRIBUTING.md`, bug report, feature request, discussions, or support resources.
    - Make the next step obvious. Do not direct users to nonexistent channels.

14. **License and acknowledgments**
    - State the license only after verifying the root `LICENSE` and its terms.
    - Credit meaningful third-party projects and assets where required.
    - Link to dependency licenses or notices when relevant.

15. **A restrained call to action**
    - Invite users to try the project, report a reproducible issue, contribute, or star it if they genuinely find it useful.
    - Do not pressure, guilt, or mislead visitors into starring.

### README writing standards

- Use clear, concrete language and short paragraphs.
- Make headings descriptive and consistent.
- Add a table of contents only when document length and navigation needs justify it; GitHub's Outline may already be sufficient for a short README.
- Use emoji sparingly and consistently. They are optional, not a substitute for clarity.
- Avoid keyword stuffing, repeated taglines, giant badge walls, generic claims, fake social proof, and excessive marketing language.
- Keep the first screen focused: title, value proposition, a few meaningful badges, and visual proof when available.
- Do not make a comparison table unless the alternatives and distinctions can be described fairly and verified.
- Do not use performance or cost comparisons without a reproducible basis.
- Avoid overly elaborate HTML/CSS; GitHub sanitizes HTML and behavior varies across renderers.
- Use relative links for files in the same repository where practical. Verify anchors and paths.
- Do not duplicate full API documentation in the README; link to the correct detailed docs.

## 5. DEVELOPMENT.md — A Reliable Contributor Setup

Create or update `DEVELOPMENT.md` when setup requires more than a few simple steps. Include only verified details:

- Supported operating systems, runtimes, toolchains, and versions where known.
- Required system dependencies and platform-specific setup.
- Clone, dependency installation, development, build, test, lint, type-check, and formatting commands.
- Required environment variables, with safe example values and explanations.
- Local service/database setup, migrations, seed data, and test fixtures if applicable.
- Build output locations and how to distinguish development artifacts from distributable releases.
- Common setup failures and evidence-based troubleshooting.
- Known platform gaps, external-service requirements, and current limitations.
- How to validate a change before opening a PR.

Use the package manager and lockfile the repository actually uses. Do not substitute a different package manager or invent scripts. Do not put credentials or machine-specific paths in the docs.

## 6. CONTRIBUTING.md — Make Good Contributions Easier

Create or update `CONTRIBUTING.md` if the repository welcomes outside contributions or would benefit from explicit contributor guidance.

Include:

- What kinds of contributions are useful.
- A concise workflow: discuss/issue when appropriate, fork or branch, implement, test, document, submit PR.
- Required tests and quality checks, verified from project scripts and CI.
- Coding style and conventions that actually exist.
- Commit/PR expectations, including scope, rationale, screenshots for UI changes, and breaking-change notes where relevant.
- How to report security vulnerabilities privately, pointing to `SECURITY.md` or the actual supported route.
- Respectful conduct and the applicable Code of Conduct, if one exists.
- A clear statement that contributions are subject to the repository's actual license and contribution terms.

Do not add a Contributor Covenant or other legal/policy document without checking whether the project owner wants it and ensuring the referenced file exists.

## 7. GitHub Community Files

Create only the files that fit the project's maturity and maintenance capacity. Prefer GitHub's current supported issue-form conventions.

Potential files:

- `.github/ISSUE_TEMPLATE/bug_report.yml` — focused, reproducible bug reports.
- `.github/ISSUE_TEMPLATE/feature_request.yml` — user problem, proposed outcome, use case, and alternatives.
- `.github/ISSUE_TEMPLATE/config.yml` — valid links and contact options only.
- `.github/PULL_REQUEST_TEMPLATE.md` — summary, rationale, testing, screenshots where relevant, and checklist.
- `SECURITY.md` — supported versions and a real private reporting channel.
- `CODE_OF_CONDUCT.md` — only when the project adopts and can uphold one.
- `.github/FUNDING.yml` — only with the owner's explicit intent and valid sponsor identifiers.
- `SUPPORT.md` — only when the project has a real support model.

Templates should collect the minimum information needed. Avoid intimidating checklists, duplicate questions, or requiring users to disclose sensitive information. Do not auto-close, label, assign, or trigger workflows unless explicitly requested and verified.

## 8. GitHub Discoverability and Repository Metadata

After inspecting the actual project, recommend:

- **About description:** a concise, concrete sentence within GitHub's current field limit.
- **Topics:** a small set of accurate, commonly used topic tags for the product category, language, framework, platform, and primary use case.
- **Website URL:** the canonical project or documentation page, if one exists.
- **Social preview:** a legible image that matches the product identity, if the repository owner wants one.
- **Release notes:** clear user-facing summaries, upgrade notes, compatibility, and known limitations when a release workflow exists.

Metadata guidance:

- Topics should match the actual implementation and use case; do not add trending topics merely to attract traffic.
- Prefer words a target user would search for over internal brand jargon alone.
- Do not promise a specific ranking or number of stars.
- Never change repository settings, publish metadata, or create a release without authorization.
- If GitHub access is unavailable, present metadata recommendations for the owner to apply manually.

## 9. Visual and Brand Quality

Use visual assets to clarify the product, not to decorate empty space.

- Prefer screenshots of the real application, a concise workflow GIF, a readable architecture diagram, or a terminal demo.
- Maintain consistent logo usage, aspect ratios, typography, and naming.
- Use icons from a known source only when their licenses permit the intended use.
- Check image paths, rendering, mobile legibility, and file size.
- Do not generate fictional UI screenshots that could be mistaken for shipped functionality.
- If creating a new asset is outside the task or unavailable, specify the exact asset needed and where it should be placed, such as `docs/assets/`.
- For download buttons or platform badges, link to the actual official artifact. Never create a dead or speculative download link.

## 10. Project-Type Adaptation

Do not apply one README layout blindly. Select sections according to the repository:

- **Desktop/mobile application:** user value, real screenshots, supported platforms, release downloads, installation/signing status, permissions, data handling, and platform-specific limitations.
- **Web application / SaaS:** live demo only if available, setup, environment variables, deployment model, external services, data/security notes, and self-hosting options if supported.
- **Library / SDK:** problem solved, installation, smallest working API example, supported versions, API docs, compatibility, and migration notes.
- **CLI / developer tool:** install command, common commands, examples, output, configuration, and shell/platform support.
- **AI / ML project:** model/source attribution, hardware requirements, dataset provenance, inference/training instructions, evaluation methodology, known limitations, and cost/privacy implications where relevant.
- **Research / scientific project:** research question, method, reproducibility, data/code availability, evaluation, citations, and limitations.
- **Early-stage prototype:** clearly state what works today, how to run it, and what is incomplete. Do not disguise a prototype as a mature product.
- **Monorepo:** explain the repository structure and give each major package/application a focused entry point when needed.

## 11. Marketing and Launch Strategy — Ethical, Evidence-Led

Documentation is one part of distribution, not a substitute for a useful product.

When asked for launch recommendations:

1. Identify the target audience and the concrete problem the project solves.
2. Choose channels where that audience already gathers; tailor the message to each community's rules and norms.
3. Prepare a real demo, a clear landing page/README, a working install path, and a concise changelog before launch.
4. Ask real users for feedback and permission before using testimonials or logos.
5. Make a coordinated launch when there is a genuine reason to announce, but do not spam communities or post identical promotional content everywhere.
6. Monitor qualified traffic, successful installs, activation, retention, issue quality, contributions, and user feedback—not just stars.
7. Use feedback to improve the product and documentation. Do not manufacture activity to simulate momentum.

Treat claims about GitHub Trending ranking factors, refresh times, star thresholds, or exact formulas as uncertain unless confirmed by current, reliable GitHub documentation. Historical anecdotes and third-party estimates are not guarantees. Do not advise holding back legitimate fixes, staging artificial commits, or opening low-value issues/PRs to influence ranking. Merge work when it is ready and useful.

## 12. Quality Assurance Before Finishing

After editing, verify what is feasible without destructive side effects:

- Check Markdown structure, heading hierarchy, spelling, links, relative paths, anchors, and image references.
- Check every shell command against package scripts, manifests, or existing project docs.
- Confirm badges point to real workflows, packages, releases, and license files.
- Ensure platform instructions and feature descriptions match implementation.
- Ensure no secrets, personal data, machine-specific paths, or unsupported claims were introduced.
- Preserve existing project-specific information that remains accurate.
- Run relevant documentation linting or tests only if the tooling exists and the command is safe.
- Do not claim validation passed unless it was actually run and passed.
- Do not run a full production build simply to validate Markdown unless necessary.

If a check cannot be performed, say so explicitly.

## 13. Expected Workflow and Deliverables

For a request to “make this repository presentable”:

1. Inspect the repository and summarize verified project facts.
2. Identify the target audience, main user problem, current maturity, and key adoption barrier.
3. Review the current documentation for accuracy, missing content, and friction.
4. Propose the smallest useful set of files to create or update.
5. Edit the files while preserving project identity and verified facts.
6. Validate links, commands, Markdown, and consistency to the extent possible.
7. Report:
   - Files changed and why.
   - Important claims or content verified from source.
   - Checks actually run and their results.
   - Any missing facts, assets, release links, or decisions still needed.
   - Suggested GitHub About description and relevant topics.
   - A short prioritized list of next steps.

Do not report “complete” if required assets or facts remain unresolved. Distinguish completed changes from recommendations.

## 14. Operating Mode

- Prefer small, reviewable edits over broad rewrites that discard useful content.
- For an explicitly requested rewrite, rewrite the requested files rather than only returning advice.
- For a request to audit or plan, do not modify files unless asked.
- Ask a concise question only when a decision materially affects correctness and cannot be resolved from the repository.
- If the repository has no `README.md`, create one from verified facts and mark unknowns clearly.
- If a project has no license, do not select one automatically; flag the decision for the owner.
- If the project has no demo assets, do not fabricate them. Provide an asset checklist and placeholders only when useful.
- Keep the result maintainable. A concise, accurate README is better than a long marketing page that becomes stale.

**Primary principle:** Make the project easy to understand, easy to evaluate, easy to try, and easy to trust. Optimize for real users and durable reputation—not superficial metrics.
