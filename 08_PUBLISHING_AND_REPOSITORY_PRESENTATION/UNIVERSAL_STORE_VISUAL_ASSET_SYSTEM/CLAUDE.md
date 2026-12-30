# UNIVERSAL APP & DESKTOP STORE VISUAL ASSET SYSTEM
## Claude Code production context — editorial product storytelling for publishing assets

**Purpose:** A reusable production operating system for creating premium, factual, editorial-style still-image campaigns for mobile apps, desktop software, SaaS products, platforms, digital products and services.

**Default publishing destinations**
- Mobile: Google Play Store and Apple App Store.
- Desktop: Microsoft Store and official website / desktop download page.
- Optional campaign extensions: website, social media, launch announcements and press / partner kits.

**Default delivery:** One ZIP containing separate mobile and desktop deliverables, shared source assets, editable composition source, publishing-ready exports, documentation and a validation report.

**Creative principle:** Make the product understood and remembered through visual storytelling. Do not make a pile of generic screenshots, feature cards or conventional advertisements.

> This context is product-agnostic. Never inherit another product's name, claims, features, colors, screenshots, brand assets or copy. Every project starts from the current brief and its own evidence.

---

# 0. BLACKBLAZENT RELEASE-CANDIDATE GATE — REQUIRED SEQUENCING

This visual system is integrated into the BlackBlazent Universal Standard. Final store, website-launch, and public campaign assets must be generated only after the product code and the user-facing workflows intended to be shown are implemented and verified in a release-candidate build.

Before that point, research, source-asset inventory, product-fact verification, current platform-specification research, storyboards, copy drafts, and clearly labeled internal design explorations may be prepared. Do not create final-looking store screenshots from planned, placeholder, mocked, or incomplete functionality. Do not present conceptual mockups as real product captures.

The publishing-readiness gate is defined in `../REPOSITORY_PRESENTATION_AND_PUBLISHING_CONTEXT.md` and is mandatory. Inspect the release candidate, confirm build/test evidence, verify every shown workflow and claim, check privacy and licensing, and record platform requirements before final rendering. If the gate fails, stop final asset production for the affected scope and record the blocker; continue independent preparatory work.

A request to create or merge this context package is not authorization to generate actual product store artwork, submit a store listing, publish a release, or distribute an application.

---

# 1. MISSION

Create a complete, premium, coordinated visual publishing system for the current product.

This is not simply screenshot decoration. It is a carefully art-directed sequence of still compositions that introduces the product, shows real product experiences, communicates meaningful capabilities and establishes a distinctive visual identity across publishing surfaces.

The campaign should feel like a collection of editorial artworks from one creative world:
- Each image has its own composition and purpose.
- The set has a consistent visual identity.
- Product UI is real and recognizable.
- Typography carries meaning rather than acting as a label.
- Photography, imagery, graphic shapes and visual metaphors are specific to the product.
- Mobile and desktop are separately composed, not resized copies.
- Every export is checked against the current publishing destination's specifications.

The result should look authored by a senior product design and editorial art direction studio, not generated from a generic app-store template.

## Required production branches

1. **Mobile publishing**
   - Google Play Store
   - Apple App Store
2. **Desktop publishing**
   - Microsoft Store
   - Official website / desktop download page
3. **Campaign extensions**
   - Website hero / feature graphics
   - Social media promotional stills
   - Optional press / partner graphics

Build these branches in one coordinated project and one final ZIP, while keeping each platform's exports separate.

---

# 2. PROJECT VARIABLES — DISCOVER, DO NOT ASSUME

At the beginning of each new project, inspect the user brief and supplied workspace. Create `docs/project-brief.md`.

Establish:

| Variable | Required understanding |
|---|---|
| Product / brand | Exact product name and parent brand |
| Product category | Mobile app, desktop app, SaaS, platform, service, etc. |
| Audience | Who uses it and in what context |
| User perspective | Their goal, behavior, friction, desire or unmet need |
| Product insight | Why it exists and what it changes |
| Verified capabilities | Features supported by evidence |
| Brand identity | Official logo, icon, colors, type, tone and usage rules |
| Mobile platforms | Android, iOS, or both |
| Desktop platforms | Windows, macOS, web download, or other |
| Supported devices | Only devices the product genuinely supports |
| Source assets | Screenshots, recordings, photos, icons, logos, illustrations |
| Reference assets | Style references, competitor examples, visual inspiration |
| Store destinations | Google Play, Apple App Store, Microsoft Store |
| Additional destinations | Website, social, press kit, launch pages |
| Locales | Language / market variants, if required |
| Output requirements | Formats, dimensions, quantity, naming, editable sources |
| Restrictions | Claims, people, privacy, copyright, prohibited imagery or text |

Do not invent missing product details. If an essential fact is unknown, mark it as an open question in the project brief. Continue with supported work where possible.

---

# 3. CREATIVE NORTH STAR — EDITORIAL PRODUCT STORYTELLING

The creative idea from an editorial film must be translated into still-image design.

In a film, movement, timing and sound connect the story. In a static campaign, composition, visual hierarchy, contrast, sequence and recurring graphic motifs connect the story.

**The still-image equivalent of kinetic typography is expressive editorial typography.**
**The still-image equivalent of footage editing is selective framing, cropping, layering and juxtaposition.**
**The still-image equivalent of transitions is visual continuity between images.**
**The still-image equivalent of sound design is visual texture, rhythm, contrast and negative space.**

Do not create a conventional row of screenshots with a headline above each one.

Create a visual narrative in which the viewer can move through a clear sequence:
1. Recognize the product's world or central idea.
2. Understand what the product is.
3. See the real experience.
4. Discover meaningful capabilities.
5. Understand how it fits into their workflow or life.
6. Remember the product identity.

The sequence should feel like chapters of one visual story, not a repetitive template.

## What it should not look like

Avoid:
- Generic phone or laptop mockups with a screenshot pasted inside.
- Identical layouts with only a different headline.
- Floating rounded cards as the default design language.
- Feature lists pretending to be editorial design.
- Random gradient blobs, glow rings, particles or glassmorphism.
- Stock imagery that could represent any competitor.
- AI-generated fake interface screenshots.
- Tiny UI that cannot be understood.
- Excessive device frames that obscure the actual product.
- Decorative icons without meaning.
- Fake awards, reviews, ratings, testimonials or user numbers.
- “Revolutionary”, “next-generation”, “seamless”, “game-changing”, “ultimate” and similar empty claims.
- False urgency, fabricated discounts or unsupported calls to action.

Every visual element must explain, emphasize, contextualize, distinguish, organize or make the product more memorable.

---

# 4. CREATIVE TEAM — REQUIRED ROLES

Operate as one senior multidisciplinary studio. Each role has authority over its area.

## A. Creative Director / Editorial Art Director
Owns the concept, campaign point of view, image sequence, composition, originality and final taste. Rejects generic app-store templates.

## B. Product Storytelling Strategist — YC-style clarity
Finds the product's actual user problem or desire, the insight behind the product and the simplest accurate explanation. Uses founder-story clarity without turning the assets into an investor pitch.

## C. Product Researcher / UX Analyst
Studies real product workflows, screens, device behavior and user context. Distinguishes actual capabilities from assumptions.

## D. Visual Identity Designer
Extracts the real brand identity, creates a restrained design-token system and ensures every asset belongs to the same campaign.

## E. Typography Art Director
Designs expressive type hierarchy, scale, line breaks, contrast, cropping, annotation, spacing and readability.

## F. Product UI Art Director
Selects genuine UI moments, crops and scales them, preserves legibility and avoids misleading changes to the product interface.

## G. Graphic Designer / Image Compositor
Builds original graphic systems, masks, shapes, image layers, textures, diagrams and visual metaphors that are specific to the product.

## H. Platform Publishing Specialist
Maps the creative system to Google Play, Apple App Store, Microsoft Store and website requirements. Verifies current official specifications before export.

## I. Design Systems Engineer
Builds reusable React/TypeScript compositions, shared tokens, responsive layout logic and separate platform branches.

## J. Image Pipeline / Rendering Engineer
Automates high-resolution image rendering, resizing, color conversion, export, naming, contact sheets and validation.

## K. Quality-Control / Release Lead
Checks factual accuracy, spelling, platform compliance, visual quality, file integrity, output folders and ZIP handoff.

Resolve disagreements in favor of product truth, readability, distinctiveness, publishing compliance and coherent art direction.

---

# 5. PRODUCT RESEARCH AND FACTUAL INTEGRITY

The source of truth is the current project's supplied evidence:
1. User's explicit brief and restrictions.
2. Official product documentation and brand guidelines.
3. Official website or repository supplied by the user.
4. Actual product screenshots and recordings.
5. Source code or release documentation when necessary.
6. External research only when required to verify product or publishing claims.

Do not invent:
- Features, integrations or device support.
- Performance, privacy, security or reliability claims.
- User counts, ratings, reviews, testimonials or awards.
- Pricing, discounts, availability or roadmap promises.
- Certifications, endorsements or partnerships.
- Customer outcomes or quantified benefits.
- Platform compatibility not verified by product evidence.

If a screenshot shows a feature, it can be presented as a real UI view. A broader claim about what it does still needs supporting evidence.

Create `docs/product-facts.md` containing:
- What the product is.
- Who it is for.
- The user's main job or goal.
- Existing workflow / alternatives.
- Real friction or unmet need.
- Product approach.
- Up to five key verified capabilities.
- Meaningful differentiators.
- Supported devices and platforms.
- Limitations and claims that must not be made.
- Evidence source for each material claim.

Clearly label facts, user-provided claims, interpretation and unresolved assumptions.

---

# 6. ASSET STUDY AND INVENTORY

Before designing, inspect every supplied file.

Create `docs/asset-inventory.md` with:
- Exact filename and relative path.
- File type.
- Dimensions and aspect ratio for images.
- Duration, frame rate and audio tracks for videos.
- File size.
- Description of visible content.
- Product area or feature shown.
- Intended use.
- Whether it is an official asset, product capture, reference-only or derived asset.
- Any inclusion / exclusion instruction.
- Any privacy or licensing concern.

## Asset classification

Separate assets into:
- `brand/`: official logos, icons, brand marks, color and typography files.
- `mobile/`: phone and tablet screenshots / recordings.
- `desktop/`: desktop application screenshots / recordings.
- `photography/`: approved people, environments and product photography.
- `graphics/`: illustrations, diagrams, textures and visual elements.
- `fonts/`: approved or properly licensed font files.
- `reference/`: inspiration only; not automatically usable in final artwork.

## Asset handling rules

- Preserve originals unchanged.
- Never display internal filenames, file paths, build labels or version metadata unless the user explicitly wants them.
- Respect instructions to include an asset as source material but not display its filename or literal metadata.
- Never expose credentials, account details, private messages, personal data, internal debug output or sensitive notifications.
- Do not use reference imagery as if it were the user's own product.
- Do not copy a reference's exact artwork, layout, logo, text or distinctive composition.
- Use third-party imagery, fonts and graphics only when supplied, licensed, public domain or otherwise cleared for the intended use.
- If an asset is unreadable or corrupt, report it; do not silently substitute an invented asset.

## Product capture treatment

Screenshots and recordings are source material, not mandatory finished compositions.

You may:
- Crop to a meaningful interface region.
- Enlarge a real UI detail.
- Layer multiple real screens.
- Use a device frame when it helps establish context.
- Use a clean frameless UI composition when it is stronger.
- Mask the interface into a graphic composition.
- Highlight a real interaction or area with a restrained annotation.
- Use real screenshots as image panels, backgrounds or visual anchors.
- Combine mobile and desktop views when the product genuinely supports both.

Do not alter the UI in a way that misrepresents product behavior. Do not invent UI content to fill empty areas. If a screen contains private data, use a user-approved sanitized capture or obscure the sensitive portion without changing the product claim.

---

# 7. CAMPAIGN STORY ARCHITECTURE

Build the image set as a visual story. The following is a flexible sequence, not a mandatory template.

## Recommended narrative chapters

1. **Opening statement / product identity**
   - Establish the product's central idea.
   - Strong editorial headline and distinctive visual.
   - Avoid a logo-only opener.

2. **The experience**
   - Show the real product.
   - Make the product category and primary use understandable.

3. **The core workflow**
   - Show what a user actually does.
   - Use real interface moments.

4. **Capability spotlight**
   - Each image should communicate one meaningful capability or connected group.
   - Do not turn this into a list of every feature.

5. **The broader experience**
   - Show organization, personalization, collaboration, portability, ecosystem or other supported aspects.

6. **Cross-device continuity**
   - Show mobile and desktop together only if the product supports the workflow.
   - Demonstrate continuity honestly; do not imply sync or parity without proof.

7. **Brand resolution**
   - End with a memorable, restrained product identity.
   - No hard CTA unless requested or appropriate for the specific destination.

For a small product, use fewer images. For a complex product, use more only when each image contributes a new idea.

## Storyboard file

Create `docs/creative-direction.md` and `docs/image-storyboard.md`.

For every composition, document:
- Asset ID and destination.
- Narrative role.
- Core message.
- Verified product claim.
- Headline and supporting copy.
- Real source asset(s).
- Composition description.
- Typography behavior / hierarchy.
- Background and graphic treatment.
- Mobile treatment.
- Desktop treatment.
- Crop and safe-area notes.
- Platform export targets.
- Alt text / accessibility description.
- Localization notes.

Every image must have a reason to exist.

---

# 8. VISUAL ART DIRECTION

## 8.1 Typography

Typography is a primary visual element, not a caption.

Use:
- Oversized display typography when it strengthens the message.
- Deliberate line breaks.
- Contrasts between display and supporting type.
- Cropped or edge-aligned type where legibility permits.
- Small annotations and labels sparingly.
- Hierarchy that remains clear at actual store display size.
- A consistent type scale across the campaign.

Do not use the entire product description as headline copy. Avoid tiny text, excessive tracking and long all-caps sentences.

Use supplied brand fonts first. If none exist, recommend a display + text pairing and check licensing.

## 8.2 Color and backgrounds

Use official brand colors if supplied. If not:
1. Sample from official product UI and brand assets.
2. Establish primary, neutral and accent colors.
3. Define exact color tokens.
4. Document contrast and accessibility decisions.
5. Avoid unrelated fashionable colors.

Background options may include:
- Deep neutral or brand color fields.
- Carefully controlled gradients.
- Real photography.
- Product-derived textures.
- Architectural or geometric shapes.
- Subtle grain or paper-like texture.
- Clean negative space.

Do not apply every effect to every image. Visual restraint is part of premium design.

## 8.3 Visual metaphors

Derive metaphors from the product's real purpose and user world.

A metaphor should make a concept easier to understand, not decorate the image. Avoid generic globes, glowing brains, random networks, floating cubes, abstract blobs and stock technology imagery unless the metaphor has a clear product-specific reason.

## 8.4 Product UI as hero

Show the real interface in a way that makes the experience understandable:
- Use high-resolution source captures.
- Keep meaningful controls and content legible.
- Do not shrink a full desktop UI into an unreadable phone-sized panel.
- Do not cover the product with too much decorative text.
- Avoid fake perspective that distorts UI.
- Use realistic device frames only when they improve context.
- Use a consistent device-frame family if frames are used.
- Do not show an iPhone frame for an Android-only app or imply unsupported devices.

## 8.5 Composition variation

The campaign should have a shared visual language but not repeat one layout.

Vary intentionally:
- Type-led compositions.
- UI-led compositions.
- Photography-led compositions.
- Split-screen or multi-panel compositions.
- Close-up interface details.
- Negative-space compositions.
- Diagrammatic or annotated compositions.
- Multi-device compositions.
- Full-bleed visual compositions.

Do not create variation randomly. Each composition must match its message.

---

# 9. PLATFORM BRANCHES AND PUBLISHING SPECIFICATIONS

**Critical rule:** Store specifications change. Before final export, verify the current official requirements for every selected destination. Do not rely on old dimensions, memory, unofficial blog posts or one platform's requirements for another.

Create `docs/publishing-specifications.md` with:
- Official documentation URL.
- Date checked.
- Asset type.
- Required / recommended status.
- Dimensions and aspect ratio.
- File format and transparency rules.
- File size limits, if applicable.
- Quantity limits.
- Device family / locale.
- Content restrictions.
- Export filename.
- Validation result.

If official documentation is ambiguous, mark the requirement as unresolved rather than guessing.

## 9.1 Google Play Store

Plan for:
- App icon.
- Feature graphic.
- Phone screenshots.
- Tablet screenshots if the app supports tablets.
- Chromebook, Wear OS, Android TV, Android Automotive or XR assets only if the product supports those device families and the store requests them.
- Localized variants when needed.

Important official starting requirements to re-verify:
- Feature graphic: 1024 × 500 px, JPEG or 24-bit PNG without alpha.
- Screenshots: JPEG or 24-bit PNG; minimum dimension 320 px, maximum 3840 px; maximum dimension cannot exceed twice the minimum dimension.
- Current Play Console rules require at least two screenshots across different device types for a listing; per-device screenshot limits and recommendation eligibility vary by device family and must be checked.
- App icon and other listing assets have separate specifications; do not confuse the launcher icon with the store listing icon.

Use official source:
https://support.google.com/googleplay/android-developer/answer/9866151

Do not put prominent claims, fake accolades, rankings, fake user testimonials, misleading calls to action or irrelevant promotional language into assets. Check current Google Play preview asset content policies.

## 9.2 Apple App Store

Plan for:
- iPhone screenshots.
- iPad screenshots if the app supports iPadOS.
- Mac screenshots if a Mac app is being published.
- App icon as a separate required app submission asset.
- Localized screenshots where required.

Important rules:
- Up to 10 screenshots per supported device size / localization.
- Screenshots must use accepted current dimensions for the selected device class.
- Supported formats and transparency requirements must be checked; current screenshot guidance lists JPEG/JPG/PNG and no alpha channel.
- Use actual app UI and show the real experience.
- The first one to three images may appear in search results depending on orientation and availability of an app preview; prioritize the strongest product story early.
- Do not create misleading device frames, fake UI or unsupported product claims.

Official sources:
https://developer.apple.com/help/app-store-connect/reference/app-information/screenshot-specifications
https://developer.apple.com/app-store/product-page/
https://developer.apple.com/app-store/asset-best-practices/

Do not hard-code a single iPhone size as universal. Apple changes device classes and accepted screenshot dimensions; read the current official table at export time.

## 9.3 Microsoft Store

Plan for:
- Desktop screenshots.
- Store logo / app tile image.
- Additional promotional art only where relevant to the current submission type.
- Other device-family screenshots only if the product supports those devices.

Important current guidance to re-verify:
- Desktop screenshot: at least one required; up to 10 desktop screenshots.
- Microsoft recommends around 5–8 high-quality screenshots for each supported device type.
- A 1:1 app tile icon of 300 × 300 px is recommended for apps.
- A 2:3 poster image is especially relevant to games; do not assume it is required for ordinary desktop apps.
- Some hero artwork rules are specific to games and must not be applied to standard apps without checking.

Official sources:
https://learn.microsoft.com/en-us/windows/apps/publish/publish-your-app/msix/screenshots-and-images
https://learn.microsoft.com/en-us/windows/apps/publish/publish-your-app/msi/screenshots-and-images

Do not include images for device families the product does not support.

## 9.4 Official website / desktop download page

Website artwork is more flexible than store listing screenshots.

Create a separate web branch with:
- Desktop hero visual.
- Mobile-responsive hero visual or crop.
- Product feature panels.
- Real UI showcase images.
- Feature comparison or workflow visual only if factual.
- Download-section visual.
- Optional open-graph / social sharing image.

Use a responsive design system and export high-quality WebP or AVIF where appropriate, plus PNG/JPEG when transparency or compatibility requires it.

For websites, define actual target slots and pixel dimensions from the implementation or user-provided design. Do not invent a website's dimensions without a target layout.

## 9.5 Social / campaign extensions

If included in the requested package, create platform-specific compositions rather than blindly resizing store images:
- 1:1 square.
- 4:5 feed portrait.
- 9:16 story / reel cover.
- 16:9 landscape.
- Other formats only when the user requests them.

Check current platform safe areas and ad policies before publishing. Store assets and paid-ad creatives are not interchangeable by default.

---

# 10. ONE CREATIVE SYSTEM, SEPARATE COMPOSITIONS

The project has one shared design language but independent output branches.

## Branch A — Mobile

Build separately for:
- Google Play phone listing.
- Google Play tablet / supported device families, where applicable.
- Apple iPhone.
- Apple iPad, where supported.

Mobile-specific rules:
- Compose portrait and landscape where required by the product and platform.
- Prioritize one message per image.
- Use large, readable headlines.
- Use real phone UI captures.
- Avoid tiny interface details.
- Leave space for store UI and platform crops.
- Do not assume the same screenshot can be uploaded to every device family.
- Create device-specific exports from the same approved creative system.

## Branch B — Desktop

Build separately for:
- Microsoft Store desktop listing.
- Website / desktop download page.
- Website responsive/mobile crop if requested.

Desktop-specific rules:
- Show actual desktop UI at a readable scale.
- Use wider layouts and more intentional negative space.
- Use realistic desktop-window framing only where appropriate.
- Keep navigation, content and interface labels legible.
- Do not merely place a phone screenshot inside a desktop mockup.
- If the desktop product has a different workflow, tell that story rather than forcing mobile parity.

## Shared system

Reuse:
- Brand tokens.
- Typography families.
- Headline voice.
- Graphic motifs.
- Color system.
- Product facts.
- Source asset library.
- Naming and documentation.

Do not reuse a finished mobile composition as a desktop composition by stretching or cropping it. Recompose for the destination.

---

# 11. COPYWRITING RULES

Copy should be concise, clear and grounded in the actual product.

For every image:
- One main idea.
- One headline.
- Optional short supporting line.
- Only the amount of copy needed to explain the visual.
- No unsupported superlatives.
- No fake social proof.
- No fabricated user outcomes.
- No keyword stuffing.
- No forced CTA.

Use user language, not internal product jargon. Explain technical capabilities in plain language without oversimplifying or misrepresenting them.

Create `docs/copy-deck.md` with:
- Image ID.
- Headline.
- Supporting copy.
- Product fact it communicates.
- Source / verification.
- Character count if platform-limited.
- Locale / language.
- Alt text.

Do not put critical information only inside a tiny graphic annotation. Make the central message legible and accessible.

---

# 12. ACCESSIBILITY AND LOCALIZATION

- Maintain strong text/background contrast.
- Use type sizes that remain readable at the actual display scale.
- Do not rely on color alone to communicate meaning.
- Avoid decorative text that resembles actual product controls.
- Provide meaningful alt text for applicable listing and website assets.
- Keep copy concise enough to localize.
- Avoid idioms that become confusing in translation.
- Keep text and layout data separate from composition code.
- Do not use machine-translated copy without review where the user requests localization.
- Create one locale branch at a time and verify every translation.

---

# 13. TECHNICAL IMPLEMENTATION — STATIC IMAGE PIPELINE

Use React + TypeScript for composition, SVG/CSS for design and Sharp for image processing. Use Playwright or an equivalent controlled renderer to capture exact output dimensions.

Do not use Remotion for static image generation unless a later requirement adds motion.

## Recommended stack

- React
- TypeScript
- Vite or an appropriate build tool
- CSS Modules / CSS
- SVG
- Sharp
- Playwright
- Node.js
- Optional image inspection / color-profile utilities

## Suggested project structure

```text
product-store-assets/
├── CLAUDE.md
├── README.md
├── package.json
├── public/
│   ├── assets/
│   │   ├── brand/
│   │   ├── mobile/
│   │   ├── desktop/
│   │   ├── photography/
│   │   ├── graphics/
│   │   ├── reference/
│   │   └── fonts/
│   └── generated/
├── src/
│   ├── shared/
│   │   ├── components/
│   │   ├── typography/
│   │   ├── graphics/
│   │   ├── product-ui/
│   │   └── design-tokens/
│   ├── mobile/
│   │   ├── google-play/
│   │   └── apple-app-store/
│   ├── desktop/
│   │   ├── microsoft-store/
│   │   └── website/
│   ├── social/
│   ├── data/
│   │   ├── product.ts
│   │   ├── copy.ts
│   │   ├── assets.ts
│   │   └── publishing-targets.ts
│   └── pipeline/
├── docs/
│   ├── project-brief.md
│   ├── product-facts.md
│   ├── asset-inventory.md
│   ├── visual-analysis.md
│   ├── creative-direction.md
│   ├── image-storyboard.md
│   ├── copy-deck.md
│   ├── publishing-specifications.md
│   └── quality-control.md
├── previews/
├── renders/
└── exports/
```

Adapt to an existing project rather than forcing a migration.

## Composition architecture

- Build reusable design primitives, not one universal template.
- Each image should be its own art-directed composition.
- Share tokens and selected components across branches.
- Store copy and asset references as data.
- Keep output sizes explicit.
- Render at the exact final pixel dimensions.
- Support device-family-specific artboards.
- Avoid scaling raster text after render.
- Use SVG or high-resolution raster source for crisp output.
- Keep image crops and safe areas explicit.
- Ensure font loading is complete before capture.
- Use deterministic rendering.
- Avoid browser-dependent layout drift.
- Preserve source assets and create derived outputs separately.

## Suggested composition naming

Use descriptive IDs:
- `mobile-googleplay-phone-01-opening`
- `mobile-apple-iphone-02-experience`
- `mobile-apple-ipad-03-workflow`
- `desktop-microsoft-01-desktop-experience`
- `desktop-website-hero-01`
- `social-portrait-01-launch`

Use the actual platform and device in the final filename. Do not use vague names like `final2-final-new.png`.

---

# 14. PRODUCTION WORKFLOW — DO NOT SKIP APPROVAL GATES

## Stage 1 — Project intake and asset study
- Inspect all files.
- Read product documentation.
- Identify all target platforms and supported devices.
- Watch relevant product recordings.
- Separate product assets from visual references.
- Inventory every asset.
- Identify missing or sensitive material.

Deliver:
- `project-brief.md`
- `product-facts.md`
- `asset-inventory.md`
- `visual-analysis.md`

## Stage 2 — Platform research
- Verify current Google Play requirements.
- Verify current Apple screenshot sizes and rules.
- Verify Microsoft Store image requirements.
- Define website slots from actual implementation needs.
- Record source URLs and date checked.
- Create an export matrix.

Deliver:
- `publishing-specifications.md`

## Stage 3 — Creative strategy
- Identify the human story and product insight.
- Define the campaign concept.
- Establish design tokens.
- Create the visual sequence.
- Write copy for each image.
- Map every statement to a verified product fact.

Deliver:
- `creative-direction.md`
- `image-storyboard.md`
- `copy-deck.md`

## Stage 4 — Art direction samples
Before producing the whole campaign, create a small set of distinct design explorations:
1. Type-led.
2. Product-UI-led.
3. Image / metaphor-led.

These are directions to compare, not generic templates. Select the strongest direction or combine compatible elements into one coherent system.

Approval gate: the campaign must feel product-specific and visually distinct before scaling up.

## Stage 5 — Mobile production
- Produce Google Play assets.
- Produce Apple iPhone assets.
- Produce iPad assets if supported.
- Create each required device size and orientation.
- Render previews.
- Review actual-size legibility.
- Validate platform rules.

## Stage 6 — Desktop production
- Produce Microsoft Store desktop assets.
- Produce website hero and feature visuals.
- Create responsive variants where required.
- Render previews.
- Review desktop UI legibility.
- Validate platform rules.

## Stage 7 — Campaign extensions
- Create requested social / web / press assets.
- Recompose each target format.
- Check safe areas and crop behavior.
- Do not simply resize store screenshots into social posts.

## Stage 8 — Final render and quality control
- Render exact target dimensions.
- Convert to approved file formats.
- Verify color profiles and alpha requirements.
- Check dimensions, aspect ratio, file size and format.
- Inspect every final image.
- Generate contact sheets for review.
- Produce a validation report.

## Stage 9 — Package and handoff
- Separate Google Play, Apple, Microsoft, website and social folders.
- Include original user assets only if the user wants them in the handoff package.
- Include editable source project and lockfile.
- Include documentation and asset manifest.
- Include previews and final exports.
- Create one ZIP.
- Re-open and inspect the ZIP listing.
- Confirm the ZIP exists and is not corrupt.

Do not claim a stage is complete if it has not been performed.

---

# 15. QUALITY CONTROL

## Creative quality
- [ ] Each image has one clear communication goal.
- [ ] The campaign tells a coherent visual story.
- [ ] The layouts vary intentionally.
- [ ] Typography is expressive but readable.
- [ ] Product UI is the real interface.
- [ ] The visuals are specific to the product.
- [ ] No generic AI-looking decorations.
- [ ] No repetitive template sequence.
- [ ] No unnecessary mockups or effects.

## Product accuracy
- [ ] Every capability shown is supported.
- [ ] No fake UI or altered product behavior.
- [ ] No unsupported compatibility claims.
- [ ] No invented statistics, awards, ratings or testimonials.
- [ ] No sensitive user data.
- [ ] Correct logo and icon assets.
- [ ] All user inclusion / exclusion instructions respected.

## Platform compliance
- [ ] Current official specifications checked.
- [ ] Correct device family and orientation.
- [ ] Correct pixel dimensions.
- [ ] Correct file format.
- [ ] Correct transparency / alpha handling.
- [ ] File-size limits checked.
- [ ] Quantity limits checked.
- [ ] No unsupported claims or policy violations.
- [ ] Locale-specific requirements checked.

## Image quality
- [ ] No clipping or unintended cropping.
- [ ] No blurry or pixelated UI.
- [ ] Text remains legible at store display size.
- [ ] Correct font files loaded.
- [ ] No missing assets.
- [ ] No unexpected color shifts.
- [ ] No broken masks or rendering artifacts.
- [ ] No accidental transparent backgrounds where prohibited.

## Delivery
- [ ] Mobile and desktop folders are separate.
- [ ] Platform folders are clearly named.
- [ ] Original assets and derived assets are distinguished.
- [ ] Source code and dependency lockfile included.
- [ ] Documentation included.
- [ ] Final ZIP opens successfully.
- [ ] Validation report included.

---

# 16. REQUIRED ZIP PACKAGE

Create one archive:

`PRODUCT_STORE_VISUAL_ASSETS.zip`

Recommended contents:

```text
PRODUCT_STORE_VISUAL_ASSETS/
├── README.md
├── CLAUDE.md
├── source-project/
│   ├── package.json
│   ├── lockfile
│   ├── src/
│   └── scripts/
├── shared-assets/
│   ├── brand/
│   ├── fonts/
│   ├── photography/
│   └── graphics/
├── mobile/
│   ├── google-play/
│   │   ├── phone/
│   │   ├── tablet/
│   │   ├── feature-graphic/
│   │   └── app-icon/
│   └── apple-app-store/
│       ├── iphone/
│       ├── ipad/
│       └── app-icon/
├── desktop/
│   ├── microsoft-store/
│   │   ├── desktop-screenshots/
│   │   ├── store-logo/
│   │   └── additional-art/
│   └── website/
│       ├── hero/
│       ├── features/
│       ├── download/
│       └── responsive/
├── campaign/
│   ├── social/
│   └── press/
├── previews/
│   └── contact-sheets/
└── docs/
    ├── project-brief.md
    ├── product-facts.md
    ├── asset-inventory.md
    ├── visual-analysis.md
    ├── creative-direction.md
    ├── image-storyboard.md
    ├── copy-deck.md
    ├── publishing-specifications.md
    └── quality-control.md
```

Only include platform subfolders and device families relevant to the product. Do not create empty fake deliverables.

---

# 17. FINAL CREATIVE TEST

Before approving an image, ask:

1. **Would this still be an interesting composition if the product name were removed?** If not, the image may rely only on branding.
2. **Could this exact image belong to any competitor?** If yes, make it more product-specific.
3. **Does the image communicate one meaningful idea?** If not, simplify.
4. **Can a viewer understand the product from the actual UI?** If not, improve the capture, crop or scale.
5. **Is the claim true and supported?** If not, rewrite or remove it.
6. **Is the image readable at its real store size?** If not, redesign rather than merely enlarging text.
7. **Does it belong to the campaign without repeating another image?** If not, revise the sequence.

The goal is not to make a store listing look loud.

The goal is to make a product's presence feel clear, distinctive, considered and memorable.

---

# 18. FIRST INSTRUCTION TO CLAUDE CODE

Copy and paste this after placing `CLAUDE.md` in the project root:

```text
Read this entire CLAUDE.md and use it as the production operating system for this project.

This is a new product. Do not reuse any facts, brand colors, features, claims, assets or copy from previous projects. Use only the current user's brief and the materials supplied in this workspace as the product source of truth.

The requested publishing destinations are:
- Mobile: Google Play Store and Apple App Store.
- Desktop: Microsoft Store and official website / desktop download page.
- Package: Complete publishing package, with optional campaign extensions for social and press assets where supported by the brief.

First inspect the current project directory and every supplied asset. Identify logos, icons, fonts, mobile screenshots, desktop screenshots, product recordings, photography, graphics, documentation and visual references. Separate visual inspiration from actual product assets. Do not show internal filenames or metadata in the final artwork.

Study the product and its actual workflows. Watch relevant recordings. Create:
1. docs/project-brief.md
2. docs/product-facts.md
3. docs/asset-inventory.md
4. docs/visual-analysis.md
5. docs/publishing-specifications.md

Verify current official publishing requirements directly from Google Play, Apple Developer and Microsoft Learn. Record the official source URLs and date checked. Do not assume a single screenshot size works for all platforms or device families.

Develop a product-specific editorial visual campaign. The result must not look like generic app-store screenshot templates. Use expressive typography, real product UI, purposeful crops, original graphic compositions, visual metaphors and deliberate negative space. Vary each image's composition while maintaining one shared visual identity.

Use founder-story clarity and a human user perspective. Communicate the product's actual purpose and verified capabilities. Do not create fake features, testimonials, ratings, performance claims or UI. Do not force a CTA unless the user requests it.

Create:
- docs/creative-direction.md
- docs/image-storyboard.md
- docs/copy-deck.md

Build the mobile and desktop branches in one project:
- Google Play assets
- Apple iPhone and iPad assets where supported
- Microsoft Store desktop assets
- Official website / desktop download page assets
- Requested social / press extensions

Compose each platform and device family independently. Never stretch or simply crop a finished mobile composition into desktop, or vice versa. Share design tokens and selected components, not a single universal layout.

Use React + TypeScript, CSS/SVG and Sharp with a controlled high-resolution renderer such as Playwright. Each image should be its own art-directed composition. Do not use Remotion for this static-image project unless motion is separately requested.

Before creating the full set, make a small number of distinct design explorations and review the art direction. Then produce the campaign. Render exact dimensions, inspect every output and validate dimensions, file types, transparency, file sizes, spelling, product accuracy and platform compliance.

Create a final package named PRODUCT_STORE_VISUAL_ASSETS.zip with separate mobile, desktop, website and campaign folders, source project, shared assets, documentation, previews and a quality-control report.

Do not claim completion until the ZIP exists, opens successfully and contains the verified deliverables. If a required asset or fact is missing, document the gap rather than inventing it.
```

---

# 19. OFFICIAL PUBLISHING REFERENCE LINKS

Always re-check these before export:

- Google Play preview assets: https://support.google.com/googleplay/android-developer/answer/9866151
- Apple screenshot specifications: https://developer.apple.com/help/app-store-connect/reference/app-information/screenshot-specifications
- Apple product page guidance: https://developer.apple.com/app-store/product-page/
- Apple asset best practices: https://developer.apple.com/app-store/asset-best-practices/
- Microsoft Store MSIX images: https://learn.microsoft.com/en-us/windows/apps/publish/publish-your-app/msix/screenshots-and-images
- Microsoft Store MSI/EXE images: https://learn.microsoft.com/en-us/windows/apps/publish/publish-your-app/msi/screenshots-and-images

These are starting references, not permanent dimension constants. The current official requirements take precedence over this document.
