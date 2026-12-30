# BlackBlazent Video Production Integration Context

**Status:** Integrated domain standard  
**Applies to:** Product films, launch videos, explainers, demos, trailers, educational videos, social video, music/lyric videos, interviews, and other authorized video deliverables.

## 1. Position in the BlackBlazent standard

This directory is the authoritative reusable video-production domain context. It operates beneath the organizational hierarchy in `00_GOVERNANCE/STANDARD_HIERARCHY.md` and must comply with universal engineering, design, security, IP, quality, and release standards.

Load:
1. `06_production_workflow/production_playbook_and_ai_context.md` for the general production workflow.
2. `UNIVERSAL_PRODUCT_FILM_CLAUDE.md` only when the requested deliverable is an editorial product film or closely related product launch film.
3. The relevant skill catalogs for editing, VFX, media engineering, React motion, and sound.
4. The current project's own context, source assets, technical environment, brand rules, and acceptance criteria.

The product-film context is a specialized creative workflow, not a requirement that every video be an editorial product film. Select the production method based on the actual brief and source materials.

## 2. Relationship to other domains

- `02_ENGINEERING/`: governs code quality, architecture, dependencies, reproducibility, and technical changes in video tooling or project repositories.
- `03_PRODUCT_INTELLIGENCE/`: informs audience, problem, positioning, competitor and market claims when product strategy or public claims are involved. Do not turn unvalidated hypotheses into video claims.
- `04_DESIGN_AND_EXPERIENCE/`: governs brand, typography, visual hierarchy, accessibility, and user experience.
- `05_SECURITY_AND_TRUST/`: governs privacy, consent, copyright, licensing, identity, and sensitive information in footage, audio, fonts, and assets.
- `06_PRODUCTION_AND_OPERATIONS/`: governs testing, quality assurance, reliability, delivery, and release authorization.
- `07_PRODUCT_AND_BUSINESS_GOVERNANCE/`: governs brand integrity, product lifecycle, cost and portfolio constraints.
- `08_PUBLISHING_AND_REPOSITORY_PRESENTATION/`: governs README and store assets. Video assets and store visuals are related publishing outputs but remain separate production systems.

If standards conflict, follow the hierarchy and record the conflict. Project-specific choices may specialize a universal standard but cannot silently waive mandatory controls.

## 3. Production selection and source-of-truth

Classify the requested video before choosing tools: live-footage edit, motion graphics, product UI demo, explainer, launch film, trailer, talking-head, interview, podcast, music/lyric, educational, hybrid, or another clearly described type.

Inspect the actual brief, repository, media, brand assets, permissions, and existing workflow. Do not assume Remotion, After Effects, ElevenLabs, FFmpeg, plugins, or community skills are installed or available. Treat catalogued slash-command names as workflow labels/examples unless their implementation is actually present. Verify tool versions, licensing, platform requirements, and current API behavior when material.

Use the project's existing architecture where practical. The uploaded catalog is a capability and vocabulary reference, not a mandate to install every tool or use every effect. Choose the simplest production stack that can meet the quality and delivery requirements.

## 4. Product truth and release-candidate gate

For videos that demonstrate or promote a software product:
- Ground feature statements, UI footage, supported-platform claims, performance statements, security claims, pricing, availability, and testimonials in verified project evidence.
- Inspect the actual implementation and capture real product behavior. Never fabricate interface states, customer outcomes, product capabilities, integrations, or metrics.
- Clearly label prototypes, concept films, mockups, and unreleased features when they are intentionally shown.
- A public-facing final product advertisement or launch film that presents the product as available or production-ready must be based on an implemented and verified release-candidate build. This is a claim-integrity gate, not a restriction on early creative exploration.
- Before the release candidate exists, teams may research, write scripts, create storyboards, build internal animatics, test motion systems, or produce concept videos, provided they are clearly marked internal/conceptual and do not misrepresent product readiness.
- Video QA and delivery do not authorize deployment, public posting, paid promotion, platform submission, or release. Follow explicit owner authorization and the applicable release gates.

This gate complements, but does not replace, the store-asset gate in `08_PUBLISHING_AND_REPOSITORY_PRESENTATION/`.

## 5. Production lifecycle

Use the following evidence-bearing loop, adapting scope to the brief:

`INTAKE → SOURCE INSPECTION → PRODUCT/CONTENT FACTS → CREATIVE STRATEGY → SCRIPT → STORYBOARD → ASSET PLAN → TECHNICAL PLAN → IMPLEMENTATION/EDIT → PREVIEW RENDER → FRAME/AUDIO REVIEW → REVISION → FINAL RENDER → TECHNICAL VALIDATION → DELIVERY/HANDOFF`

Do not force unnecessary paperwork for a small edit. For substantial productions, maintain project records such as:
- `docs/product-facts.md` or `docs/content-facts.md`
- `docs/creative-brief.md`
- `docs/storyboard.md`
- `docs/voiceover-script.md`
- `docs/asset-register.md`
- `docs/export-specification.md`
- `docs/qa-report.md`
- `docs/production-handoff.md`

Use only records that add traceability or practical value. Keep assumptions, user-provided claims, verified facts, and creative interpretation distinguishable.

## 6. Quality and delivery

A successful build or export command is not proof of a successful video. Inspect actual rendered frames and audio. Validate:
- Story clarity, factual accuracy, continuity, pacing, and scene completeness.
- Typography, spelling, captions, safe areas, contrast, legibility, and language.
- Framing, crop, aspect ratio, color, flicker, artifacts, transitions, and motion.
- Audio/video synchronization, dialogue intelligibility, music/SFX balance, clipping, loudness, and silence.
- Container, codecs, dimensions, frame rate, duration, sample rate, file integrity, and requested platform specification.
- Asset provenance, consent, privacy, copyright, and license obligations.

Render representative previews early. Re-render after corrections. Preserve source media and project files as required; do not overwrite original source assets. Report actual commands, outputs, checks, failures, and known limitations. Never claim inspection or verification that did not occur.

## 7. Reuse and adaptation

The contents of this directory are product-agnostic reference material. Do not inherit another project's palette, product facts, logo, narrative, UI, voice, or creative direction. Build each production from its own source materials. Reuse methods and code only when technically and legally appropriate.

The video-production system must remain compatible with the universal standards and project-specific engineering context. When the system itself is modified, inspect dependencies, preserve existing behavior, run relevant checks, and document decisions and limitations.

## 8. Owner authority

The AI may plan, research, script, edit, implement, render, test, and prepare deliverables within the granted scope. It must not publish, submit, distribute, spend money, make external commitments, or represent the work as officially released without the authorization required by the universal standard and project policy.
