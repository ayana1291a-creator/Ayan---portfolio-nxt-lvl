# AYAN — Portfolio NXT LVL

A cinematic, story-driven personal portfolio for AYAN. This project is designed to feel like an immersive digital journey—not a generic developer portfolio or template.

> **Core idea:** When someone visits AYAN's portfolio, they should remember the experience, not just the website.

## Creative Vision

The portfolio tells the story of a young creative mind evolving through design, video editing, web development, technology, and experimentation.

The central visual metaphor is an abstract anime-inspired character representing AYAN. Through a carefully art-directed, scroll-driven experience, the visitor follows the character's journey and eventually reaches AYAN's real identity, using an authentic photograph only when one is provided.

### Art Direction

- Dark luxury aesthetic: deep black, charcoal, white, and refined grey.
- Editorial typography and strong visual hierarchy.
- Cinematic atmosphere, layered depth, and intentional motion.
- Minimal interface elements with meaningful interactions.
- Human, authentic storytelling—not a generic AI-looking layout.
- Avoid excessive gradients, random glow effects, unnecessary glassmorphism, and repetitive card layouts.

## Planned Experience

1. **The Beginning** — A mysterious cinematic opening introduces the character and the portfolio's atmosphere.
2. **The Curiosity** — The character explores ideas, creativity, and technology.
3. **The Evolution** — The environment transforms as AYAN's interests and abilities develop.
4. **The Creation** — Introduce design, video editing, web development, AI exploration, and selected work.
5. **The Identity** — The abstract character transitions toward AYAN's real identity, with a real photograph only when supplied.

The scroll should feel like controlling a cinematic sequence, not simply moving through disconnected website sections.

## Website Sections

- Cinematic opening
- About AYAN
- Creative journey
- Skills and tools
- Selected projects
- Creative experiments and artwork
- Achievements and certifications
- Personal philosophy
- Contact and social links

All content must remain truthful. Do not invent professional experience, clients, awards, qualifications, project results, or credentials. Work in progress must be labelled clearly.

## Five-Phase Development Roadmap

We will build and review the portfolio one phase at a time. Each phase may contain multiple focused prompts.

| Phase | Name | Scope |
|---|---|---|
| **01** | Creative Foundation | Inspect the repository, establish the project architecture, design system, typography, visual direction, and responsive foundation. |
| **02** | Cinematic Experience | Build the abstract character-led story, scroll-linked scenes, depth, zoom transitions, and cinematic pacing. |
| **03** | Portfolio Content | Add About, journey, skills, tools, projects, artwork, achievements, and contact content using accurate information. |
| **04** | Advanced Interactions | Refine transitions, navigation, micro-interactions, motion details, and meaningful interactive elements. |
| **05** | Final Polish | Test responsiveness, accessibility, reduced-motion behavior, low-end Android performance, loading, and deployment readiness. |

**Completion rule:** Finish, test, and review each phase before moving to the next. Do not skip ahead or replace working project structure without a clear reason.

## Phase 01 — Creative Foundation

### Prompt 01: Creative Foundation & Project Architecture

Use this prompt in Bolt.new after connecting the GitHub repository.

```text
# AYAN PORTFOLIO — PHASE 01
## Prompt 01: Creative Foundation & Project Architecture

Act as a senior frontend architect and award-winning digital experience designer.

We are beginning Phase 01 of AYAN — Portfolio NXT LVL.

GitHub repository:
https://github.com/ayana1291a-creator/Ayan---portfolio-nxt-lvl

### PRIMARY OBJECTIVE

Establish a professional, scalable foundation for a cinematic, story-driven personal portfolio.

This is NOT a request to build the entire website yet.

### STEP 1 — INSPECT BEFORE IMPLEMENTING

- Inspect the entire existing project structure.
- Identify the framework, dependencies, scripts and existing components.
- Check the current Git branch.
- Preserve useful existing work.
- Identify configuration problems before making changes.
- Do not blindly replace existing files.

### STEP 2 — ESTABLISH DESIGN SYSTEM

Create a consistent design system with:

Colors:
- Background: deep cinematic black.
- Secondary background: charcoal.
- Primary text: soft white.
- Secondary text: sophisticated grey.
- Accent: restrained silver or neutral tones.

Typography:
- Premium editorial typography.
- Strong contrast between display headings and body text.
- Consistent spacing and readable text.

Visual language:
- Dark luxury.
- Minimal and intentional.
- Cinematic atmosphere.
- Human-centered storytelling.
- No generic SaaS aesthetic.
- No excessive gradients or random glowing elements.

### STEP 3 — PROJECT ARCHITECTURE

Create a clean and maintainable component structure.

Separate:
- Components
- Sections
- Layout
- Styles
- Assets
- Animation utilities
- Configuration and content data

Use TypeScript if compatible with the existing setup.

Avoid unnecessary dependencies.

### STEP 4 — FOUNDATION UI

Build the initial visual foundation:

1. Minimal navigation system.
2. Elegant AYAN wordmark.
3. Cinematic introductory hero section.
4. Initial background atmosphere.
5. Typography and spacing system.
6. Responsive layout foundation.
7. Basic footer structure.

The hero should introduce the concept of a personal digital journey without prematurely implementing the full cinematic character sequence.

### STEP 5 — PERFORMANCE

The website must work smoothly on:
- Desktop browsers.
- Tablets.
- Android mobile devices, including lower-end devices.

Use lightweight effects, optimized assets and responsive typography.

Support reduced-motion preferences.

Avoid unnecessary video backgrounds and resource-heavy 3D effects at this stage.

### STEP 6 — QUALITY CHECK

Before finishing:

- Check for build errors.
- Check browser console errors.
- Test mobile responsiveness.
- Verify navigation and layout.
- Remove unused imports and broken references.
- Confirm that the project can run successfully.

### IMPORTANT RESTRICTIONS

- Do not build all five phases at once.
- Do not invent AYAN's personal achievements or experience.
- Do not use fake profile photographs.
- Do not create generic template sections.
- Do not compromise maintainability for visual effects.
- Do not overwrite working configuration without justification.

### FINAL DELIVERABLE

Complete Phase 01's foundation and report:

1. What files were created or modified.
2. Architecture and technology choices.
3. Features implemented.
4. Tests performed and their results.
5. Any remaining issues.

Stop after Phase 01. Wait for the next instruction before proceeding to Phase 02.
```

## Technical Direction

The implementation should use a maintainable modern React-based architecture.

- React and TypeScript.
- Tailwind CSS where it improves consistency and maintainability.
- Framer Motion and/or GSAP ScrollTrigger only where justified by the experience.
- Reusable components and clear project structure.
- Responsive layouts for desktop, tablet, and mobile.
- Optimized images, restrained animation workloads, and good performance on low-end Android devices.
- Accessible navigation and support for reduced-motion preferences.
- Avoid unnecessary dependencies and heavyweight effects.

The exact stack should be confirmed after inspecting the existing repository. Preserve useful existing work and configuration.

## Working Principles

1. Inspect the current repository before making changes.
2. Make focused, incremental changes rather than rewriting everything.
3. Keep the site functional at every development stage.
4. Test the result after each phase and fix regressions before proceeding.
5. Use placeholders when personal media or project details have not been supplied.
6. Never fabricate personal claims or present unfinished work as completed.
7. Prioritize a smooth, usable mobile experience alongside desktop visuals.
8. Keep code readable, maintainable, and easy to extend.

## Project Status

- [ ] Phase 01 — Creative Foundation
- [ ] Phase 02 — Cinematic Experience
- [ ] Phase 03 — Portfolio Content
- [ ] Phase 04 — Advanced Interactions
- [ ] Phase 05 — Final Polish

**Current status:** Planning documented. Phase 01 Prompt 01 is ready to use in Bolt.new. Development completion has not yet been verified.

---

*AYAN — A personal identity told through a digital experience.*
