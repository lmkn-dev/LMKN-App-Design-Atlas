# Original design system and review

## Foundations
- Color: use semantic tokens (surface, raised, text, muted, accent, border, success, warning, danger, focus) with real light/dark pairs where appropriate; do not use color alone to convey status.
- Typography: choose readable type with 4–6 semantic sizes (display/title/section/body/label/caption), consistent line height and weight; prefer tabular numbers for comparable numeric data; avoid reducing important text to tiny captions.
- Spacing: create a deliberate scale (e.g. 4/8/12/16/24/32/48) and container gutters; group related controls through proximity and negative space, not a card around every element.
- Surfaces: distinguish interaction layers; use blur only when material separation benefits the user, with opaque fallback and adequate contrast. Limit elevation, shadows and borders to meaningful relationships.
- Icons: coherent stroke, size and semantics; pair unfamiliar or high-impact icons with labels. Avoid gratuitous icon backgrounds.
- Motion: animate changes of state, shared continuity, loading or confirmation; keep motion brief and interruptible, support reduced motion; no fake wait or obligatory flourish.

## Components and states
Specify primary/secondary/destructive action, text field, selection, tab/navigation, list item, sheet/dialog, feedback/banner, progress and loading/skeleton where required. For each: default, hover where relevant, pressed, keyboard focus, disabled, loading, selected, error, success; ensure understandable labels and correct hit areas. Design content-first empty state, retryable error, offline/stale state, permission denial, long localized labels and small screens.

## Layout and platform
Map safe areas, keyboard avoidance, responsive flow, scroll containers, content overflow, native back behavior, system text scaling, interaction focus, and touch/keyboard/screen-reader alternatives to gestures. Preserve browser navigation in PWAs; avoid scroll traps. Use browser/native capabilities honestly; do not promise unsupported native APIs.

## Anti-slop review
Reject generic hero + symmetrical cards + pervasive gradients when they do not support user jobs; repeated pill labels, unnecessary icons, fake analytics, oversized titles and decorative motion that obscures data. Ask what each visual layer communicates. A single strong typographic hierarchy beats several competing effects. Design the difficult screen with real data density, not just a pretty empty home.

## Implementation acceptance
- Core task can be completed without hidden gestures or unlabeled icons; predictable visible feedback.
- Test empty, typical, crowded, slow, failed, and denied states using real or clearly synthetic data.
- Check contrast, visible focus, reflow, large text, reduced motion, accessible name/state, and target sizes against relevant platform guidance. For web consult WCAG 2.2: https://www.w3.org/TR/WCAG22/
- Consult current platform guidance: https://developer.apple.com/design/human-interface-guidelines/
- No copied assets or near-identical layouts; inspect actual rendering where possible. Report what was not tested.
