# React-Based Video & Motion Promo Engineering

## 1. Purpose

This guide describes how to create promotional videos, explainers, software demonstrations, animated interface walkthroughs, launch films and motion-graphics videos using a pure React UI/component approach.

"Pure React UI" means the visual scenes are authored as reusable React components and rendered frame-by-frame by a video framework or equivalent renderer. It does not mean that CSS alone replaces a complete video codec/rendering pipeline.

## 2. Relevant framework and skill ecosystem

Study these project/skill labels and concepts:
- `remotion` — React/TypeScript video composition and rendering.
- `remotion-motion-graphics` — motion graphics, promos and logo animation workflows.
- `remotion-video-skill` — create videos using an existing codebase.
- `motion-composer-skill` — cinematic motion design using multiple frameworks.
- `video-shotcraft` — cinematic shot recipes.
- `launch-video` — launch/promotional films.
- `ui-mockup-video` — animated app interface demonstrations.
- `slack-demo-video` — animated software workflow demonstrations.
- `motion-broll` — motion-graphics B-roll.
- `motion-graphics` — animated explainers and motion graphics.
- `product-launch-motion` — website/UI-led launch videos.
- `launch-film` — brand launch films.
- `hyperframes` — HTML/CSS-oriented video production.
- `motion-design` — motion design principles.
- `gsap-core` — advanced GSAP animation.
- `lottie` — vector animation integration.

These are reference names and areas to investigate, not a guarantee of a universal command interface.

## 3. Promotional video workflows

- `/promo-video` — promotional video.
- `/product-promo` — product promotional video.
- `/app-promo` — application promo.
- `/software-demo` — software demonstration.
- `/product-launch` — launch film.
- `/brand-film` — brand identity film.
- `/brand-intro` — opening sequence.
- `/logo-animation` — logo animation.
- `/logo-reveal` — cinematic logo reveal.
- `/feature-showcase` — feature showcase.
- `/feature-highlight` — individual feature highlight.
- `/app-walkthrough` — application workflow walkthrough.
- `/website-showcase` — website showcase.
- `/dashboard-promo` — dashboard promo.
- `/mobile-app-promo` — mobile application promo.
- `/desktop-app-promo` — desktop software promo.
- `/saas-promo` — SaaS promotional video.
- `/explainer-video` — explanatory video.
- `/teaser-video` — short teaser.
- `/trailer-video` — cinematic trailer.
- `/demo-reel` — demo reel.
- `/announcement-video` — announcement.
- `/update-promo` — release/update showcase.
- `/call-to-action` — CTA sequence.
- `/end-card` — closing/end card.

## 4. React UI mockup and interaction features

Build real interface-like scenes using components, not just screenshots when an animated UI demonstration is required.

- React UI Mockup; Animated Dashboard; Animated Sidebar; Animated Navbar.
- Animated Cards; Animated Buttons; Animated Forms.
- Typing Simulation; Cursor Simulation; Click Simulation; Scroll Simulation.
- Drag-and-Drop Simulation; Loading Animation; Progress Animation.
- Modal Animation; Notification Animation; Tooltip Animation.
- Dropdown Animation; Tab Switching; Page Transition; App Navigation.
- Data Visualization; Chart Growth Animation; Table Animation.
- Search Animation; AI Chat Animation; Terminal Animation; Code Editor Animation.
- Browser Mockup; Phone Mockup; Desktop Mockup; Multi-Device Mockup.
- UI State Transition; Real Component Capture.

### UI realism checklist

- Show plausible cursor movement and click timing.
- Animate state changes only when the interaction is visible and understandable.
- Keep text legible at final output resolution.
- Do not invent product capabilities or data; use supplied source content or clearly generic demo data.
- Keep layout dimensions, typography and spacing consistent between shots.
- Avoid implausible cursor teleportation unless deliberately stylized.
- Use real app captures when authenticity matters and component mockups when full visual control is needed.

## 5. React motion and animation techniques

- Spring Animation; Interpolation; Easing Functions; Cubic Bezier.
- Stagger Animation; Sequential Animation; Parallel Animation; Delayed Animation.
- Entrance Animation; Exit Animation.
- Transform Animation; Opacity Animation; Scale Animation; Rotation Animation; Translate Animation; Skew Animation.
- Clip-Path Animation; Mask Animation; SVG Path Animation; SVG Morphing.
- Lottie Animation; Particle Animation; Gradient Animation; Mesh Gradient Animation.
- Blur Animation; Glow Animation; Parallax Animation; 2.5D Animation; 3D Transform.
- Camera Movement; Ken Burns Effect; Kinetic Typography; Word-Synchronized Captions.
- Number Counter Animation; Infinite Loop Animation; Seamless Loop; Idle Animation.
- Overshoot; Bounce; Elastic Motion; Motion Blur; Scene Transition.

## 6. Story, scene and shot composition

- Storyboard Generation; Scene Planning; Scene Sequencing; Scene Duration.
- Scene Transition Mapping; Hook Sequence; Problem-Solution Sequence.
- Product Reveal; Feature Sequence; Benefit Sequence; Social Proof Sequence.
- Statistics Sequence; Before-and-After Sequence; Comparison Sequence.
- CTA Sequence; Outro Sequence; Beat-Based Scene Timing.
- Narrative Pacing; Visual Hierarchy; Visual Continuity.

### Suggested generic promotional story structure

1. Hook — immediately establish curiosity or a visual promise.
2. Context — identify the audience, situation or problem.
3. Reveal — introduce the subject of the video.
4. Demonstration — show how it works through real or representative visuals.
5. Benefits — communicate value without unsupported claims.
6. Proof — show credible evidence, examples or results if supplied.
7. Summary — reinforce the central message.
8. CTA — provide the requested next action.
9. End card — close cleanly with a readable identity or message.

This is a flexible structure, not a mandatory formula.

## 7. React video architecture and rendering

- Composition System; Scene Components; Reusable Motion Components.
- Component-Based Timeline; Frame-Based Animation.
- FPS Management; Duration Management; Sequence Management.
- Transition Series; Video Layering; OffthreadVideo.
- Audio Component; Static Assets; Dynamic Props; Theme Provider; Font Management.
- Aspect Ratio Management; Render Composition; Render Still.
- Render MP4; Render Preview; Frame Extraction; Contact Sheet; Render Validation.

### Architecture guidelines

- Make each scene a component with explicit inputs.
- Centralize frame rate, dimensions, duration and brand-independent theme tokens.
- Use a composition/scene manifest to define order and timing.
- Prefer frame-derived animation values for deterministic rendering.
- Avoid relying on wall-clock time, random values without seeded determinism, or browser-only state that changes between renders.
- Preload fonts and media where supported.
- Keep visual components separate from media decoding and final encoding.
- Use explicit z-order/layering.
- Keep audio timing in the same project timebase as video.
- Use reusable transition components and effect primitives.
- Support multiple aspect ratios through responsive composition logic rather than simply stretching a finished video.

## 8. Animation implementation concepts

### Frame-based time

For a composition with frame rate `fps`, frame `f` corresponds to time:

`t = f / fps`

For a clip beginning at frame `startFrame`, local frame is:

`localFrame = currentFrame - startFrame`

Clamp or gate the animation outside its intended active interval.

### Interpolation

Use interpolation to map an input range to an output range, such as opacity 0→1, scale 0.9→1, or position offset→resting position. Define easing and clamp behavior explicitly.

### Determinism

- Seed random values.
- Avoid non-deterministic external state during rendering.
- Keep all scene timings reproducible.
- Make the same input props produce the same output frames.

## 9. Visual design and motion principles

- Hierarchy: make the most important message visually dominant.
- Contrast: ensure foreground/background readability.
- Rhythm: align motion to narrative and music.
- Restraint: avoid animating every element simultaneously.
- Consistency: use shared spacing, typography, color and easing tokens.
- Continuity: maintain visual relationships across scenes.
- Legibility: keep critical text on screen long enough to read.
- Accessibility: maintain sufficient contrast and avoid excessively rapid flashing.
- Purpose: every movement should communicate, guide attention or support the story.

## 10. Quality assurance

Inspect:
- Opening hook and first seconds.
- Text spelling, line breaks and safe margins.
- Font loading and fallback behavior.
- Component layout at the actual output dimensions.
- Scene duration and transition continuity.
- Cursor/interaction timing.
- Animation smoothness and frame pacing.
- Missing assets and failed media loads.
- Audio/video synchronization.
- Loudness and clipping.
- Final codec, frame rate, resolution and aspect ratio.
- Actual rendered video, not only the preview UI.

## 11. Generic deliverables

Depending on the brief, deliver:
- Source project and React components.
- Composition/scene manifest.
- Reusable motion components.
- Required assets and asset manifest.
- Preview render.
- Final render in requested formats.
- Separate audio stems if requested.
- Captions/subtitles if requested.
- README with build/render instructions.
- QA report and known limitations.
