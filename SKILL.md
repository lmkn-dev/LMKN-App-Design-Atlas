---
name: app-design-atlas
description: Design original premium app interfaces and optimize ethical onboarding, activation, time-to-value, conversion funnels and meaningful progress. Use for app design inspiration, visual direction, anti-AI-slop, UI/UX critique, design systems, mobile/web-app redesign, signup flow, retention, goal-gradient or endowed-progress design, onboarding analytics and A/B tests. Combines a curated atlas of 20 apps with a research-grounded activation engine; never clone proprietary interfaces or use deceptive progress.
---

# App Design Atlas + Activation Engine

Extract the reasons an experience feels excellent, not its pixels. Aim for a distinctive product with an intelligible mental model, intentional visual hierarchy, native-feeling behavior and a coherent design system.

## Choose the mode

- **Design:** Follow sections 1–6 for design research, visual direction, critique, or implementation.
- **Activation:** Read [activation-workflow.md](references/activation-workflow.md) and follow its full workflow for first-run journeys, funnel analysis, onboarding, progress, retention, and experiments.
- **Integrated product design (default for a full app or onboarding redesign):** Define the first valuable outcome and map the journey before choosing UI references. Follow sections 1–6 plus the activation workflow; apply a shared screen/state map and design tokens. Do not optimize visual polish independently of task completion.

Use only the modules relevant to the request; do not force onboarding changes into a purely visual task.

## 1. Establish product identity

Identify target user, main job, platform (native iOS/Android, PWA, desktop), usage frequency, brand, constraints, current design and most consequential screens. Choose the experience adjective pair (e.g., calm + precise, playful + tactile), and one undesirable trait to avoid (e.g., cluttered).

If redesigning, inspect the actual app and its components. Preserve information architecture, features, brand and accessibility unless asked to change them. Do not add random gradients, cards, floating decoration, glow or animation just to look premium.

## 2. Select references deliberately

Read [reference-atlas.md](references/reference-atlas.md). Choose 2–4 complementary seed apps:
- one for the core job/interaction structure,
- one for data or content presentation,
- one for brand, motion, or navigation if relevant.

For real design research, verify current official screenshots, product pages, videos or user-provided material via available tools. Record observed pattern, source, date, screenshot/screen if accessible, and whether observation or hypothesis. Do not claim to have seen current screenshots if not retrieved. If the visual environment is unavailable, design from product principles and label the reference associations as hypotheses.

Do not recreate an exact or visually indistinguishable proprietary UI, logos, characters, artwork, copy or assets. Derive a new composition, spacing, palette, components and interaction signatures suited to the user's own product.

## 3. Transform inspiration into an original system

Use the pattern pipeline:
1. Observe: identify a specific design decision.
2. Explain: connect it to user need, cognitive load, emotion, or interaction cost.
3. Abstract: express the pattern independently of its source.
4. Adapt: fit its behavior, semantics and information density to this product.
5. Differentiate: change visual vocabulary and composition; justify why.
6. Verify: define a measurable interaction/accessibility acceptance test.

Choose a distinctive design concept rather than blending all references. For each priority screen specify the one dominant action, information order, local navigation, state, and what not to add. Read [design-system.md](references/design-system.md) for systematic tokens, behavior and quality gates.

## 4. Connect the experience to activation

For an integrated redesign, define the first observable useful outcome, eliminate unnecessary steps, and identify the shortest legitimate path to value. Apply the five activation rules: clear goal, genuine initial momentum, quickest meaningful action, honest remaining work, and optional next milestone. Design progress, errors, back/skip, recovery and completion within the same visual system. Do not fabricate completed steps, hide costs or coerce consent.

For behavioral evidence and experiment design consult [behavioral-evidence.md](references/behavioral-evidence.md) and [implementation-and-experiments.md](references/implementation-and-experiments.md). Measure product value rather than onboarding clicks; if no analytics exist, label all hypotheses untested.

## 5. Produce the output the task calls for

- Inspiration request: reference matrix with links/observations, transferable concepts, anti-patterns, and an original direction.
- Critique: annotated hierarchy and interaction issues; rank by user impact; propose concrete changes and acceptance tests.
- New build/redesign: screen/state map and component plan; implement in the requested project if authorized. Reuse the existing stack and components where appropriate. Produce actual working UI rather than only a design description. Preserve real functionality.
- Design system: semantic tokens, reusable components and state variants, responsive rules, motion and accessibility contract.

When visual tools are available, inspect actual rendered screens at narrow, normal, wide and relevant OS settings; compare against the intended structure. Test keyboard/touch, focus, loading/error/empty states and contrast. Use lawful visual assets only. Do not fabricate screenshots or test results.

## 6. Quality gate

Evaluate each category on 0–3 with evidence (0 absent/broken, 1 weak, 2 sound, 3 exceptional, N/T not tested). Do not force an arbitrary target; state release blockers separately.
- Task clarity and first action
- Visual rhythm, typography and hierarchy
- Originality and coherent brand
- Interaction, navigation and feedback
- Data/state legibility and error recovery
- Accessibility and adaptable layout
- Performance and reduced-motion behavior

A polished screenshot cannot compensate for a broken task, illegible text or inaccessible controls. Before delivering, identify three decisions that make the design unique, three things deliberately omitted, and any unverified conditions.

For integrated work, deliver one coherent plan: original visual direction, first-value journey, screen/state and component map, progress semantics, prioritized implementation, activation metrics and evidence limits. Apply both the design and activation quality gates.
