---
name: animation
description: >-
  display studio web animation in one skill: our conventions (scroll-reveal presets, Lenis smooth scroll on the GSAP
  ticker, page transitions, reduced motion, cleanup, Nuxt and vanilla adapters) plus Emil Kowalski's craft guidance
  (when and how to animate, easing, durations, springs, gestures, review and audit of motion code).
  Use when the user asks to add, standardise, review or improve animation: scroll reveals, smooth scrolling, page
  transitions, hover/press feedback, drawers and popovers, "make it feel premium", performance or reduced-motion
  problems. For the GSAP API itself use the gsap skill.
  Keywords: scroll reveal, v-reveal, data-reveal, Lenis, page transition, easing, spring, prefers-reduced-motion,
  animation performance, review animations, animation audit, Nuxt, vanilla.
license: MIT
metadata:
  author: display studio
---

# Animation

One animation system for all display studio sites: subtle, long-and-soft, transform/opacity only, no layout shift.
Two layers: **our conventions** (`rules/`, first-party) say what the defaults are and how to wire them; **Emil's guides**
(`references/`, vendored) say whether it feels right and how to review it.

## How to use

1. Read [principles](rules/principles.md) — the non-negotiables.
2. Pick the building block you need:
   - Reveal on scroll → [reveal-presets](rules/reveal-presets.md)
   - Smooth scroll → [smooth-scroll](rules/smooth-scroll.md)
   - Route/page changes → [page-transitions](rules/page-transitions.md)
   - Accessibility, teardown, HMR → [reduced-motion-and-cleanup](rules/reduced-motion-and-cleanup.md)
3. Wire it into the project with one adapter:
   - Nuxt → [adapters/nuxt](rules/adapters/nuxt.md)
   - Vanilla / any other stack → [adapters/vanilla](rules/adapters/vanilla.md)
4. Skim [gotchas](rules/gotchas.md) before shipping.
5. For taste, review and audit, read the matching guide in `references/` (table below).

The Ryoma values (presets, Lenis config, transition timings) are project-proven defaults: tune per project, but change
them deliberately and in one place. The vanilla adapter is new code written against the same preset contract.
Conventions are distilled from the Ryoma frontend (`ryoma-frontend`, `docs/`).

## Emil Kowalski guides

Pick by need: decide whether and how to animate, and review motion → `emil-design-eng`; audit a codebase, find places
worth animating, review or fix motion → `improve-animations`; several elements moving together → `choreograph`; drag,
swipe, sheets → `gestures`; content that jumps → `fix-layout-shift`; name an effect precisely → `animation-vocabulary`;
velocity, momentum, springs → `apple-design`.

<!-- BEGIN TOPICS -->
| topic | use it when |
| --- | --- |
| [`emil-design-eng`](references/emil-design-eng.md) | Build and polish UI motion and the invisible details that make an interface feel great. Decides whether something should animate, then picks the tool, properties, easing, duration, and exit, and writes it. Use when adding or changing an animation, transition, hover or press state, when polishing a popover, dropdown, tooltip, modal, toast, button, or card, or when asked what would make a component or page feel better. For React Native use animate-expo. |
| [`improve-animations`](references/improve-animations.md) | Review, audit, and fix motion that already exists, in a diff, a component, or a whole app. Use when asked to review or improve animations, when one is janky, choppy, or drops frames, when asked why it's slow or whether `will-change` helps, when motion jumps, restarts, or ignores clicks if interrupted, when there's too much animation, or to find what should animate and doesn't. For building one new animation use [emil-design-eng](references/emil-design-eng.md). |
| [`choreograph`](references/choreograph.md) | Coordinate several elements that animate together — decide what moves, in what order, how much they overlap, and what stays still — so a group reads as one intentional motion instead of a pile of separate animations. Use when building or fixing a staggered list, a hero entrance, a view swap inside a container, a multi-step flow, an element leaving while its siblings close the gap, a morph between rich states, or any interaction with several moving parts (icon + background + lines, panel + content, items flying into a target). Triggers on — stagger, sequence, choreography, "one after another", crossfade, AnimatePresence mode, hero entrance, multi-step, useAnimate, "feels mechanical", "too much going on", "feels slow to open". |
| [`gestures`](references/gestures.md) | Build drag, swipe, and sheet interactions that track the finger 1:1 and stay interruptible. Use when building or fixing anything the user drags, swipes, flings, holds, or dismisses with a gesture — drawers, sheets, swipe-to-dismiss toasts and cards, drag-to-reorder, pull-to-refresh, hold-to-confirm — or when a gesture feels laggy, disconnected from the finger, jumps on release, or can't be caught mid-animation. Triggers on — gesture, drag, swipe, fling, sheet, snap points, Base UI Drawer, Vaul, Motion drag props, rubber-band, pull to refresh, hold to delete, touch-action, "doesn't follow my finger", "jumps when I let go", "can't grab it mid-animation". |
| [`fix-layout-shift`](references/fix-layout-shift.md) | Fix interfaces that move when they shouldn't, in one component or across a whole app — content that jumps when fonts, images, or data arrive, buttons that move right before you click them, text that jitters when a number updates, a label change that pushes its neighbors. Use for any layout shift, CLS, or jumpy content, even in a small snippet, and for flicker on load. For a whole app, it loads every page on a slow connection at mobile and desktop widths, records each shift with the elements that moved, fixes the cause instead of the symptom, and records a before/after video. For motion that feels wrong or drops frames use [improve-animations](references/improve-animations.md). |
| [`animation-vocabulary`](references/animation-vocabulary.md) | Reverse-lookup glossary that turns a vague description of a web animation or motion effect into its exact term ("the bouncy thing when a popover opens" → Pop in; "the iOS rubber-band scroll" → Rubber-banding). Use when the user asks "what's it called when…", or describes a motion effect without knowing its name and wants the right word to prompt an AI or designer with. For naming an effect, not designing or building one. |
| [`apple-design`](references/apple-design.md) | Apple's approach to interface design and fluid, physical motion, translated for the web. Use when building or reviewing gesture-driven UI, spring animations, drag/swipe/sheet interactions, momentum and interruptible transitions, translucent materials and depth, typography (optical sizing, tracking, leading), reduced-motion, or the design foundations (feedback, spatial consistency, restraint) behind Apple-style interfaces. |
<!-- END TOPICS -->

## Source

`references/` is generated from `emilkowalski/skills` (MIT, © Emil Kowalski), vendored under `vendor/emil-skills`, by
`scripts/sync-vendored.mjs`. Do not edit it by hand. `rules/` is first-party.
